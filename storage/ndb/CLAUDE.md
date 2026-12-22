# CLAUDE.md: MySQL NDB Cluster internals, for systems developers

<!--
How this file was generated (so that you or another AI agent can regenerate it):
  Source : https://github.com/mysql/mysql-server, branch 9.7,
           commit 1da8b0f6775ab4bfcc0112d2b5dba644fa804a6c (version 9.7.4.1)
  Scope  : storage/ndb/ and its interface to the server layer.
  Method : read the plugin, NDB API, kernel VM and block sources, their exec*
           handler lists and in-source design comments (NdbcntrMain.cpp,
           QmgrMain.cpp, ndb_schema_dist.h, ndb_global_schema_lock.cc, mt.cpp).
  Static reading only. Nothing was built or run. Protocol sequences are
  summaries of the normal path; read the handlers before relying on an edge case.
  Companion file: ../../CLAUDE.md
-->

Paths are relative to `storage/ndb/` unless they start with `sql/` or `mysql-test/`.

## 1. Big picture

```
 mysqld                                        data node (ndbmtd)
 +-----------------------------+   signals    +-------------------------------+
 | SQL layer                   |   (TCP/SHM)  | recv threads                  |
 |   handler / handlerton      |              |   -> job buffers              |
 |  ha_ndbcluster  (plugin/)   |              | tc:   DBTC, DBSPJ             |
 |  NDB API        (src/ndbapi)| <==========> | ldm:  DBLQH DBACC DBTUP DBTUX |
 |  binlog thread, schema dist |              | main/rep: DICT DIH QMGR SUMA  |
 +-----------------------------+              | send threads, NDBFS io        |
                                              +-------------------------------+
 ndb_mgmd (src/mgmsrv): configuration, node ids, cluster log, default arbitrator
```

A mysqld is an ordinary NDB API client node. Everything the plugin can do, it
does through the NDB API.

| Path | Contents |
|---|---|
| `plugin/` | `ha_ndbcluster` handler and all server-side NDB features |
| `include/ndbapi/`, `src/ndbapi/` | Client library |
| `src/kernel/vm/` | Virtual machine: scheduler, threads, signals, memory |
| `src/kernel/blocks/` | The kernel blocks |
| `include/kernel/` | Block numbers, signal numbers, `signaldata/` layouts |
| `src/common/transporter/` | Node-to-node transport |
| `src/common/debugger/` | Signal names and printers |
| `src/mgmsrv/`, `src/mgmapi/`, `src/mgmclient/` | Management |
| `test/` | NDBAPI test programs (`ndbapi/`), autotest (`run-test/`) |

## 2. The server plugin

### Key objects

| Object | Lifetime | Role |
|---|---|---|
| `ha_ndbcluster` | per open table | Handler implementation |
| `Thd_ndb` (`ndb_thd_ndb.h`) | per connection | `Ndb` object, current `NdbTransaction *trans`, batching state |
| `NDB_SHARE` (`ndb_share.h`) | per table per mysqld | Shared state, event and binlog setup |
| `Ndb_cluster_connection` | pool | API nodes; `ndb_cluster_connection_pool` sets the count |

### Statement and transaction flow

1. `external_lock()` or `start_stmt()` calls `start_statement()`, which registers
   NDB in the server transaction.
2. The `NdbTransaction` starts immediately or on first use (distribution-aware
   placement of the transaction coordinator, `ndb_optimized_node_selection`).
3. Handler calls **define** operations. They are sent only on
   `execute(NoCommit)` or `execute(Commit)`; see `execute_no_commit()`,
   `execute_no_commit_ie()` and `execute_commit()` in `ha_ndbcluster.cc`.
4. `ndbcluster_commit()` executes the commit and closes the transaction.

`Thd_ndb::m_unsent_bytes` and `m_batch_size` control batching. In autocommit,
execution can be deferred so that the last operation and the commit travel
together (`m_handler`, read-before-write removal). If you add a data path, decide
explicitly when it must execute: reading results, checking duplicate keys and
`IGNORE` semantics all need a round trip.

### Access method mapping

| Handler access | NDB operation |
|---|---|
| Primary key read (`pk_read`) | TCKEYREQ lookup |
| Unique index read (`unique_index_read`) | TCINDXREQ through the unique index |
| Range on ordered index (`ordered_index_scan`) | Index scan (SCAN_TABREQ) |
| Full scan (`full_table_scan`) | Table scan (SCAN_TABREQ) |
| MRR (`multi_range_read_*`) | Batch of lookups and multi-range scans |
| Pushed join (`index_read_pushed`) | `NdbQuery`, evaluated by DBSPJ |

### Pushdown

* Conditions: `ha_ndbcluster_cond.cc` translates `Item` trees into
  `NdbScanFilter` / `NdbInterpretedCode`, run in DBTUP's interpreter.
* Joins: `ndbcluster_push_to_engine()` uses `ndb_pushed_builder_ctx`
  (`ha_ndbcluster_push.cc`) to check pushability (`is_pushable_with_root`,
  `is_pushable_as_child`) and build an `NdbQueryDef` (`build_query`).

### DDL, schema distribution and dictionary sync

`ha_ndbcluster::create` and the inplace ALTER methods follow this shape:

1. `Ndb_schema_dist_client::prepare()`.
2. Change the NDB dictionary inside a schema transaction
   (`Ndb_schema_trans_guard`, or `beginSchemaTrans()` / `endSchemaTrans()`).
3. Update the local server DD (`Ndb_dd_client`).
4. Distribute to the other MySQL servers.

Atomic DDL: NDB schema changes commit at once, so `Ndb_DDL_transaction_ctx` logs
what was done and reverses it if the server rolls back. `post_ddl` finishes the job.

**Schema distribution** is a protocol over NDB tables and events:

```
client thread        coordinator (own binlog thread)     participants (other mysqld)
  write row to mysql.ndb_schema  ----- event ---------->  apply to local DD/caches
                     <---- event on mysql.ndb_schema_result ---- insert result row
  all replied, failed or timed out:
                     update ndb_schema row, type SOT_CLEAR_SLOCK
  client wakes up
```

`SCHEMA_OP_TYPE` values in `ndb_schema_dist.h` are on the wire between servers:
never renumber, only append. Code: `Ndb_schema_dist_client` and
`Ndb_schema_event_handler` in `ha_ndbcluster_binlog.cc`. Node failure and
unsubscribe wake waiting clients (`check_wakeup_clients`).

**Global schema lock (GSL)**: an exclusive row lock on the `BACKUP_SEQUENCE` row
of `sys.SYSTAB_0` (`ndb_global_schema_lock.cc`). It can deadlock against server
MDL; a timeout while this server is a schema participant is treated as a deadlock.

### Binlog thread

`Ndb_binlog_thread::do_run()` owns two `Ndb` objects:

* `s_ndb`: schema events (`mysql.ndb_schema`), drives schema distribution.
* `i_ndb`: data events, injected into the server binlog one epoch per transaction
  (`handle_events_for_epoch`, `handle_data_event`, `commit_trans`).

It also maintains `mysql.ndb_apply_status` and `mysql.ndb_binlog_index` (epoch to
binlog position), and checks metadata that needs synchronising. Losing the event
stream writes an incident event, so replicas stop instead of silently diverging.
Blocking this thread stalls both DDL and binlogging.

### Other plugin parts

`ndb_metadata_*`, `ndb_dd_sync.*` (DD reconciliation), `ha_ndb_index_stat.cc`
(statistics thread), `ha_ndbinfo*.cc` (`ndbinfo` engine), `ndb_stored_grants.cc`
(shared users and grants), `ndb_applier.cc` and `ndb_conflict*.cc` (replica side).

## 3. NDB API

`Ndb_cluster_connection` -> `Ndb` -> `NdbTransaction` -> `NdbOperation`,
`NdbScanOperation`, `NdbIndexScanOperation`, `NdbQuery`, plus
`NdbDictionary` and `NdbEventOperation`.

* An `Ndb` object is used by one thread at a time.
* Define, then execute. `executeAsynchPrepare()` builds signals,
  `sendPreparedTransactions()` sends them; synchronous `execute()` is this plus a wait.
* `TransporterFacade` owns sockets and the receive and send threads. Each user of
  signals is a `trp_client`; `PollGuard` manages waiting, and a client thread may
  take over the receive role while it waits.
* Reply dispatch is in `Ndbif.cpp` (`TCKEYCONF`, `SCAN_TABCONF`, `TRANSID_AI`, ...).
  Result rows arrive as `TRANSID_AI` straight from the data block, not through TC.

## 4. The kernel virtual machine

### Blocks and addresses

A block is a C++ class derived from `SimulatedBlock` with private state, driven
only by signals. A `BlockReference` is `(blockNumber << 16) | nodeId`, and the
16-bit block number holds the main block number plus an **instance**
(`numberToRef(main, instance, node)`, `refToMain`, `refToInstance`, `refToNode`).
Instance 0 of a multi-instance block is a **proxy** (`LocalProxy` subclass) that
fans requests out to the workers and gathers replies.

| Block (number) | Responsibility |
|---|---|
| DBTC (0xF5) | Transaction coordinator, triggers for unique indexes and foreign keys |
| DBDIH (0xF6) | Distribution: fragment to node map, GCP, LCP, restart and takeover |
| DBLQH (0xF7) | Local query handler: fragment operations, REDO log, replica protocol |
| DBACC (0xF8) | Hash index on primary key, row locks |
| DBTUP (0xF9) | Tuple storage, attribute read/write, interpreter, triggers |
| DBDICT (0xFA) | Metadata and schema transactions |
| NDBCNTR (0xFB) | Start phases, node restart orchestration |
| QMGR (0xFC) | Membership, heartbeats, failure agreement, arbitration |
| NDBFS (0xFD) | Asynchronous file system |
| CMVMI (0xFE) | Interface to the VM, configuration, events |
| TRIX (0xFF) | Index build and table reorganisation helper |
| DBUTIL (0x100) | Internal transactions and sequences for kernel code |
| SUMA (0x101) | Subscriptions: the source of NDB events |
| DBTUX (0x102) | Ordered indexes (T-tree) |
| TSMAN, LGMAN, PGMAN (0x103-0x105) | Disk data: tablespaces, undo log, page buffer |
| RESTORE (0x106) | Restore local checkpoints |
| DBINFO (0x107) | `ndbinfo` scans |
| DBSPJ (0x108) | Pushed joins |
| THRMAN, TRPMAN (0x109, 0x10A) | Per-thread and per-receive-thread management |
| BACKUP (0xF4) | Backup and LCP writing |
| DBQLQH..QRESTORE (0x10B-0x110) | Query and recover thread variants of the LDM blocks |

Numbers are in `include/kernel/BlockNumbers.h`; blocks are created in
`src/kernel/SimBlockList.cpp`.

### Threads

`ndbmtd` thread types: `main`, `rep`, `ldm`, `query`, `recover`, `tc`, `recv`,
`send`, `io`, `ixbld`, `watchdog` (`vm/mt_thr_config.cpp`). `mt_add_thr_map()` in
`vm/mt.cpp` maps block instances to threads:

* DBLQH, DBACC, DBTUP, DBTUX, BACKUP, RESTORE instance *i*: an LDM thread.
* DBTC, DBSPJ instance *i*: a TC thread.
* `DBQ*`, QBACKUP, QRESTORE: query and recover threads.
* TRPMAN: receive threads. THRMAN: every thread.

With few CPUs several roles share one thread, so never assume two blocks run on
different threads, or on the same one.

Query threads can execute operations on data owned by an LDM instance. Shared
LDM structures are therefore protected by fragment-level access rules; check
`m_is_in_query_thread` and the DBLQH/DBACC concurrency comments before touching
fragment state.

### Signals

* Header (`SignalHeader`): signal number (GSN), receiver, sender reference,
  length, trace, section count, fragment info.
* Short part: up to 25 words over the wire (`Signal25`). Internal `Signal`
  storage is larger.
* Long part: up to 3 sections, chains of 60-word `SectionSegment`s, owned via
  `SectionHandle`. The receiver must release or forward them.
* Large payloads are split: `sendFragmentedSignal`,
  `sendBatchedFragmentedSignal`, reassembled with `assembleFragments()`.

Sending:

| Call | Meaning |
|---|---|
| `sendSignal(ref, gsn, signal, len, JBB)` | Asynchronous, local or remote |
| `JBA` | High priority job buffer; use sparingly, for control traffic |
| `sendSignalWithDelay` | Local timer |
| `EXECUTE_DIRECT` / `c_acc->execACCKEYREQ(signal)` | Synchronous call into a block **in the same thread** |
| `PACKED_SIGNAL` | Several small COMMIT/COMPLETE/LQHKEYCONF messages in one |

Rules of the model:

* A handler runs to completion and must be short. Break long work into pieces
  with `CONTINUEB` to yourself ("real-time break").
* `signal` is one buffer reused by sends and direct calls. Copy what you need
  before calling either.
* Signals from one thread to one thread at the same priority arrive in order.
  There is no ordering across different paths; synchronise explicitly
  (`SYNC_THREAD_REQ`, `SYNC_PATH_REQ`).
* State is kept in records from fixed pools and referenced by 32-bit index
  (`ptrCheckGuard`, `getPtr`), not by waiting on a stack.
* Request/reply uses `...REQ` / `...CONF` / `...REF`, carrying `senderRef` and
  `senderData`. Every REQ must handle the peer failing before it answers
  (`SafeCounter`, `RequestTracker`, or explicit NODE_FAILREP handling).
* `ndbrequire()` always crashes the node on failure; `ndbassert()` only in debug
  builds. `jam()` records the execution path for crash traces: add it in new
  branches.

### Transporters

`src/common/transporter/`: TCP, shared memory, loopback and multi-transporter.
`TransporterRegistry` does `prepareSend`, `performSend`, `pollReceive` and
`performReceive`. The wire format is `Protocol6`
(`TransporterInternalDefinitions.hpp`); messages are at most 32 KiB.

## 5. Data distribution

A table is split into fragments (partitions) through a hash map. Each fragment
has a primary and backup replicas inside one **node group**. TC hashes the
distribution key (MD5) and asks DIH for the nodes (`execDIGETNODESREQ`, a direct
call). `getInstanceNo(node, instanceKey)` picks the LDM instance on that node.
Table variants: `READ_BACKUP` (reads may use backups), `FULLY_REPLICATED` (a copy
in every node group, maintained by triggers).

Each LDM stores rows in DBTUP, the primary key hash index in DBACC and ordered
indexes in DBTUX. A **unique index** is a hidden table maintained by triggers
through TC, so its row may live on other nodes.

## 6. Protocols

### Key operation and commit (two replicas: P primary, B backup)

```
Prepare   API --TCKEYREQ--> TC --LQHKEYREQ--> LQH(P) --LQHKEYREQ--> LQH(B)
          LQH: ACC lock (ACCKEYREQ), TUP change (TUPKEYREQ), REDO prepare
          LQH(B) --LQHKEYCONF--> TC           data: TRANSID_AI --> API
Commit    API asks (Commit flag or TC_COMMITREQ)
          TC --DIVERIFYREQ--> DIH             assigns the global checkpoint id
          TC --COMMIT--> LQH(B) --COMMIT--> LQH(P) --COMMITTED--> TC
          TC --> API  TCKEYCONF / TC_COMMITCONF
Complete  TC --COMPLETE--> LQH(B) --COMPLETE--> LQH(P) --COMPLETED--> TC
Cleanup   API --TC_COMMIT_ACK--> TC           releases commit-ack markers
```

This is a two-phase commit with **linear** messaging along the replica chain:
prepare runs primary to backup, commit and complete run in reverse. For
`READ_BACKUP` and fully replicated tables the API reply waits for the complete
phase (`sendApiLateCommitSignal`), so backup reads see the change.

Deadlocks are resolved by timeout in TC (`TransactionDeadlockDetectionTimeout`);
there is no wait-for graph.

**TC failure**: a surviving TC takes over, rebuilds transaction state from LQH
(`LQH_TRANSREQ`) and commits or aborts. The API learns the outcome through
`TCKEY_FAILCONF` / `TCKEY_FAILREF`. New per-transaction or per-operation state
in TC or LQH must be reconstructible or discardable by this takeover.

### Indexes, triggers, foreign keys

DBTUP fires triggers. `FIRE_TRIG_ORD` goes to TC for unique indexes, foreign
keys, fully replicated copies and reorganisation (`executeTriggers` and friends),
and to SUMA for events. Ordered index maintenance stays inside the LDM
(`TuxMaintReq`, DBTUP to DBTUX).

### Scan

```
API --SCAN_TABREQ--> TC --DIH_SCAN_TAB_REQ--> DIH       fragments and locations
TC --SCAN_FRAGREQ--> LQH (per fragment, in parallel)
LQH --TRANSID_AI--> API      LQH --SCAN_FRAGCONF--> TC --SCAN_TABCONF--> API
API --SCAN_NEXTREQ--> TC --> LQH                        next batch, or close
```

Flow control is by batch: LQH sends no more rows until asked.

### Pushed join

The API sends a serialized query tree (`signaldata/QueryTree.hpp`, node types
`QN_LOOKUP`, `QN_SCAN_FRAG`) with TCKEYREQ or SCAN_TABREQ. TC hands it to DBSPJ
as LQHKEYREQ or SCAN_FRAGREQ. SPJ builds a tree of operations (`OpInfo`:
lookup, scan fragment), issues child LQHKEYREQ / SCAN_FRAGREQ using parent
column values, and rows flow directly to the API, which joins them.

### Global checkpoints and epochs

The master DIH drives this periodically.

```
GCP_PREPARE -> all DIH   (hold back new commit verifications)
GCP_COMMIT  -> all DIH   (switch epoch)
TC finishes transactions of the old epoch -> GCP_TCFINISHED -> GCP_NODEFINISH
SUB_GCP_COMPLETE_REP     (event consumers: the epoch is complete)
less often: GCP_SAVEREQ -> LQH flushes REDO; the GCI is now recoverable
```

An epoch is 64 bits: `gci_hi` (global checkpoint, the unit of disk durability
and system restart) and `gci_lo` (micro checkpoint, the unit of event and binlog
consistency). A commit is durable in memory on all replicas at once, but on disk
only after the next saved GCI.

### Local checkpoints

`START_LCP_REQ` from the master DIH, then `LCP_FRAG_ORD` per fragment replica to
LQH, BACKUP writes the data, `LCP_FRAG_REP` to DIH, `LCP_COMPLETE_REP`. LCPs
allow the REDO log to be truncated. Recovery restores an LCP, applies the disk
data UNDO log, then executes REDO up to the chosen GCI.

### Events

API creates and subscribes through DICT and SUMA (`SUB_CREATE_REQ`,
`SUB_START_REQ`). Triggers in DBTUP send changes to SUMA, which sends
`SUB_TABLE_DATA` to subscribers and `SUB_GCP_COMPLETE_REP` when an epoch is
complete. SUMA replicas buffer until acknowledged and hand over on node failure.

### Schema transactions (DBDICT)

`SCHEMA_TRANS_BEGIN_REQ`, one or more operations, `SCHEMA_TRANS_END_REQ`. The
master DICT drives participants with `SCHEMA_TRANS_IMPL_REQ` through parse,
prepare, then commit and complete, or abort. Each operation type is a
`Dbdict::OpInfo` with `m_parse`, `m_subOps`, `m_prepare`, `m_commit`,
`m_complete`, `m_abortParse`, `m_abortPrepare`. Local blocks receive
`..._IMPL_REQ` signals. To add a schema operation, add an `OpInfo` and record
type; follow `CreateTableRec`.

### Membership and failure (QMGR)

* The master (president) is the node with the lowest dynamic id. Most protocols
  have a master role and need master takeover.
* Data nodes heartbeat each other (`CM_HEARTBEAT`); API nodes register with
  `API_REGREQ`.
* Failure agreement: `FAIL_REP`, then `PREP_FAILREQ` (the failed set may grow and
  restart the round), then `COMMIT_FAILREQ`. NDBCNTR spreads `NODE_FAILREP` to
  blocks, and each reports completion with `NF_COMPLETEREP`.
* A possible network partition is resolved by node group rules and an arbitrator
  (`ARBIT_*`).

### Node start and restart

NDBCNTR runs `STTOR` / `NDB_STTOR` phases; each block acts in the phases it needs
and replies with `STTORRY` / `NDB_STTORRY`. For a node restart, broadly:

1. Lock the metadata, `START_PERMREQ` to the master.
2. `START_MEREQ`: copy distribution and dictionary information, then
   `INCL_NODEREQ` so the node takes part in GCPs and metadata changes.
3. `START_COPYREQ`: `START_FRAGREQ` restores LCPs, UNDO, REDO; then fragments are
   synchronised from the live replica (`COPY_FRAGREQ`, `COPY_ACTIVEREQ`).
4. An LCP makes the node recoverable again.

The long comment in `src/kernel/blocks/ndbcntr/NdbcntrMain.cpp` is the best
description. `blocks/NodeRestart.txt` and `Start.txt` are older.

## 7. Extending NDB

### Add a signal

1. `include/kernel/GlobalSignalNumbers.h`: define `GSN_X`, update `MAX_GSN`.
2. `src/common/debugger/signaldata/SignalNames.cpp`: add the name.
3. `include/kernel/signaldata/X.hpp`: a struct with `SignalLength`; optionally a
   printer registered in `SignalDataPrint.cpp`.
4. In the block: declare `execX`, register with `addRecSignal(GSN_X, &Block::execX)`.
5. Multi-instance block: decide how the proxy routes it.
6. Start with `jamEntry()`. Release long sections. Handle REF and node failure.

### Change a protocol safely

Rolling upgrade runs mixed versions. Append words to a signal and check
`signal->getLength()`, never reorder or reuse fields, and gate new behaviour with
a `ndbd_*()` predicate in `include/ndb_version.h.in` applied to the peer's version.
Do the same for API-facing signals: old API with new data node and the reverse.

### A feature that spans the stack

| Layer | Typical change |
|---|---|
| Server | parser or handler hook (`sql/`) |
| Plugin | `ha_ndbcluster`, schema distribution, binlog, sysvar |
| NDB API | public header, `NdbDictionaryImpl`, operation builder |
| Protocol | `signaldata/`, `ndb_version.h.in` |
| Kernel | DBDICT metadata, then TC, LQH, TUP; DIH for distribution |
| Recovery | REDO, LCP, backup/restore, node restart, TC takeover |
| Visibility | `ndbinfo` (`vm/Ndbinfo.cpp`), error codes (`src/ndbapi/ndberror.cpp`), config parameters |
| Tools | `ndb_desc`, `ndb_restore`, `ndb_show_tables` |

A new table property must travel through DictTabInfo, DICT, the NDB API, the
plugin's create and discovery paths, backup and restore.

### Questions to answer in every kernel design

* What happens if each participating node fails at each step, including the master?
* What happens with concurrent node restart, LCP, GCP, backup and online ALTER?
* Is it bounded: memory from which pool, and what happens when it is exhausted?
* Is each execution slice short, and where are the real-time breaks?
* Does it work with several LDM and TC instances, query threads and one-thread configs?

## 8. Test and debug

* MTR: `mysql-test/suite/ndb*`, run `./mtr --suite=ndb` from the build's `mysql-test`.
* NDB API tests: `test/ndbapi/` (`testBasic`, `testDict`, `testNodeRestart`, ...)
  built on NDBT (`NDBT_TESTSUITE`), run against a live cluster.
* Autotest: `test/run-test/` (ATRT) with the test lists `daily-*--*-tests.txt`.
* Unit tests: `NDB_ADD_TEST` / TAP programs named `*-t`.
* Error injection: `ERROR_INSERTED(n)` in blocks, triggered from tests
  (`NdbRestarter`) or `ndb_mgm`. Check `blocks/ERROR_codes.txt` for the next free
  number.
* `DUMP` codes (`DumpStateOrd.hpp`, `execDUMP_STATE_ORD`) print or poke block state.
* After a crash read the `ndbd` error log and the trace files (jam and signal log).
  The `ndbinfo` database exposes live counters and resource use.
