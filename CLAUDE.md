# CLAUDE.md: MySQL Server 9.7, for systems developers

<!--
How this file was generated (so that you or another AI agent can regenerate it):
  Source : https://github.com/mysql/mysql-server, branch 9.7,
           commit 1da8b0f6775ab4bfcc0112d2b5dba644fa804a6c (version 9.7.4.1)
  Scope  : sql/ (server layer) and its interface to storage/ndb only.
           Other storage engines were deliberately not analysed.
  Method : read sql/handler.h, sql/handler.cc, sql/sql_parse.cc, sql/sql_select.cc,
           sql/sql_optimizer.cc, sql/lock.cc, sql/iterators/ and the
           hook registrations in storage/ndb/plugin/.
  Static reading only. Nothing was built or run.
  Companion file: storage/ndb/CLAUDE.md
-->

This file is about extending the server, not using it. NDB internals are in
[storage/ndb/CLAUDE.md](storage/ndb/CLAUDE.md); read it for any change under `storage/ndb/`.

## Map

| Path | Contents |
|---|---|
| `sql/` | Parser, resolver, optimizer, executor, transactions, binlog, replication, DD |
| `sql/handler.h`, `sql/handler.cc` | Storage engine API (`handlerton`, `handler`) and `ha_*` coordination |
| `sql/sql_parse.cc` | Command dispatch |
| `sql/join_optimizer/` | `AccessPath` tree and the hypergraph optimizer |
| `sql/iterators/` | Executor (`RowIterator` subclasses) |
| `sql/dd/` | Transactional data dictionary |
| `include/`, `mysys/`, `strings/` | Shared headers, portability, charsets |
| `share/` | Error messages and other shared data |
| `storage/ndb/` | NDB Cluster: server plugin, NDB API, data node kernel, management |
| `mysql-test/suite/ndb*` | MTR tests for NDB |

## Statement path

```
client protocol
  do_command()                       sql/sql_parse.cc
    dispatch_command()               COM_QUERY, COM_STMT_EXECUTE, ...
      dispatch_sql_command()         parse to LEX
        mysql_execute_command()      switch on sql_command
          Sql_cmd_dml::execute()     sql/sql_select.cc
            prepare                  resolve names, open tables, acquire MDL
            lock tables              handler::ha_external_lock()
            optimize                 JOIN::optimize(), builds AccessPath tree
              JOIN::push_to_engines()  handlerton::push_to_engine
            execute_inner            CreateIteratorFromAccessPath(), RowIterator loop
          end of statement           commit or rollback through ha_*_trans()
```

Per-connection state is in `THD` (`sql/sql_class.h`). An engine keeps its own
per-connection object in `thd->ha_data[hton->slot]`; NDB's is `Thd_ndb`.

## Storage engine API

Two objects, both in `sql/handler.h`:

* `handlerton`: one per engine. A struct of function pointers for engine-wide
  work (transactions, DDL, discovery, binlog, pushdown). Filled in by the plugin
  init function (`ndbcluster_init()` for NDB).
* `handler`: one per open table instance. A virtual class for row access, DDL on
  one table, cost estimates and capabilities. NDB's is `ha_ndbcluster`.

The server calls the non-virtual `handler::ha_*()` wrappers. These do
instrumentation, locking assertions and binlogging, then call the virtual method.
**Override the virtual, call the `ha_` wrapper.**

### `handlerton` hooks that NDB sets

| Hook | NDB function | Purpose |
|---|---|---|
| `create` | `ndbcluster_create_handler` | New `ha_ndbcluster` |
| `commit`, `rollback` | `ndbcluster_commit`, `ndbcluster_rollback` | Transaction end |
| `close_connection` | `ndbcluster_close_connection` | Free `Thd_ndb` |
| `post_ddl` | `ndbcluster_post_ddl` | Finish or undo atomic DDL |
| `discover`, `table_exists_in_engine` | `ndbcluster_discover`, ... | Tables created through another MySQL server |
| `drop_database` | `ndbcluster_drop_database` | |
| `alter_tablespace` | `ndbcluster_alter_tablespace` | Disk data objects |
| `push_to_engine` | `ndbcluster_push_to_engine` | Join and condition pushdown |
| `binlog_func`, `binlog_log_query`, `acl_notify` | in `ha_ndbcluster_binlog.cc` | Binlog and grant distribution |
| `notify_alter_table`, `notify_exclusive_mdl` | registered late | Take a cluster-wide schema lock when MDL X is taken |

NDB does **not** set `prepare`, so it takes no part in XA-style two-phase commit
as a preparing participant.

NDB flags: `HTON_SUPPORTS_ATOMIC_DDL`, `HTON_SUPPORTS_FOREIGN_KEYS`,
`HTON_TEMPORARY_NOT_SUPPORTED`, `HTON_NO_BINLOG_ROW_OPT`.

### `handler` method groups

| Group | Methods |
|---|---|
| Lifecycle | `open`, `close`, `reset`, `extra` |
| Statement and transaction | `external_lock`, `start_stmt`, `store_lock` |
| Table scan | `rnd_init`, `rnd_next`, `rnd_pos`, `position` |
| Index access | `index_init`, `index_read_map`, `index_next`, `index_prev`, `read_range_first` |
| Batched ranges (MRR, BKA) | `multi_range_read_info`, `multi_range_read_init`, `multi_range_read_next` |
| Writes | `write_row`, `update_row`, `delete_row`, `start_bulk_insert`, `end_bulk_insert`, `start_bulk_update`, `bulk_update_row`, `exec_bulk_update`, `delete_all_rows` |
| Pushdown | `cond_push`, `idx_cond_push`, `number_of_pushed_joins`, `member_of_pushed_join`, `index_read_pushed`, `index_next_pushed` |
| Optimizer | `info`, `records_in_range`, `scan_time`, `read_time`, `table_scan_cost`, `table_flags`, `index_flags` |
| DDL | `create`, `delete_table`, `rename_table`, `truncate`, `check_if_supported_inplace_alter`, `prepare_inplace_alter_table`, `inplace_alter_table`, `commit_inplace_alter_table` |

Rows cross the API in the server record format (`table->record[0]`, `record[1]`).
`table->read_set` and `write_set` say which columns matter. NDB maps these to
`NdbRecord` layouts to avoid copying column by column.

## Transactions

Registration: an engine calls `trans_register_ha()` when it first takes part in
a statement or transaction. NDB does this from `start_statement()`, called by
`external_lock()` or `start_stmt()`.

`ha_commit_trans(thd, all)` (`sql/handler.cc`):

1. Count read-write engines.
2. For read-write transactions, take the `MDL_key::COMMIT` intention lock.
3. If more than one read-write engine takes part and 2PC is allowed, call `tc_log->prepare()`.
4. Call `tc_log->commit()`, which reaches `ha_commit_low()` and each `hton->commit`.

`all == false` means end of statement, `all == true` means end of transaction.
In autocommit mode the statement commit is the real commit. An engine's commit
hook must handle both: `ndbcluster_commit()` returns early for a statement end
inside an explicit transaction.

The binlog is a participant in this machinery too (`tc_log` is the binlog when
binary logging is on).

## Table locks, MDL and the data dictionary

* Metadata locks (MDL, `sql/mdl.h`) protect object definitions within one server
  only. Cluster-wide exclusion for NDB comes from the NDB global schema lock.
* `external_lock(F_RDLCK|F_WRLCK)` starts a statement in the engine and
  `external_lock(F_UNLCK)` ends it. Under `LOCK TABLES` the server calls
  `start_stmt()` instead.
* Table definitions live in the server data dictionary (`dd::Table`), passed to
  DDL methods. NDB keeps the authoritative definition in the cluster dictionary
  and each MySQL server keeps a copy in its own DD, stamped with the NDB object
  id and version. A mismatch leads to reinstalling the definition from NDB.

## Optimizer and executor

The optimizer produces an `AccessPath` tree
(`sql/join_optimizer/access_path.h`); `CreateIteratorFromAccessPath()` turns it
into `RowIterator` objects. This applies to both the old optimizer and the
hypergraph optimizer.

Pushdown happens after the plan is chosen and before iterators are created:
`JOIN::push_to_engines()` calls `hton->push_to_engine(thd, root_path, join)`.
The engine may mark subtrees as evaluated in the engine and remove the pushed
conditions from the server plan. For the hypergraph optimizer the call comes
from `sql/join_optimizer/finalize_plan.cc`. Single-table `UPDATE` and `DELETE`
call `handler::cond_push()` directly.

A new pushdown feature therefore touches: the engine's push hook, any new
`AccessPath` type it must understand, `EXPLAIN` output, and optimizer trace.
Pushdown must never change results: what the engine cannot evaluate exactly has
to stay in the server.

## Binary log and replication

Normal engines rely on the server writing row events while the statement runs on
this server. That misses changes made by other MySQL servers or by native NDB
API programs. NDB therefore **injects** the binlog from the cluster's event
stream: a dedicated NDB binlog thread receives events from all nodes and writes
them through the `injector` class (`sql/rpl_injector.h`), one binlog transaction
per cluster epoch. The thread is described in `storage/ndb/CLAUDE.md`.

The replica side of NDB replication (epochs in `mysql.ndb_apply_status`,
conflict detection) hooks into the server applier through `Ndb_replica` and
`Ndb_applier` in `storage/ndb/plugin/`.

## Plugin registration

`storage/ndb/plugin/ha_ndbcluster.cc` ends with `mysql_declare_plugin(ndbcluster)`,
which declares three plugins: `ndbcluster`, `ndbinfo` and
`ndb_transid_mysql_connection_map`. System variables are declared with
`MYSQL_SYSVAR_*` / `MYSQL_THDVAR_*`, status variables in `ndb_status_vars`. The
plugin is built by `storage/ndb/CMakeLists.txt` (`MYSQL_ADD_PLUGIN`).

## Extending the server: checklists

**New SQL syntax**: grammar (`sql/sql_yacc.yy`), lexer keywords (`sql/lex.h`),
parse tree node (`sql/parse_tree_nodes.*`), an `Sql_cmd` subclass or `LEX`
field, privilege checks, binlogging behaviour, and error messages in
`share/messages_to_clients.txt`.

**Engine-specific table or column options**: NDB currently parses
`COMMENT='NDB_TABLE=...'` through `NDB_Modifiers`
(`storage/ndb/plugin/ndb_modifiers.cc`). Check `ha_ndbcluster.cc` for the
existing modifiers before adding syntax.

**New handler capability**: add the virtual with a safe default in
`sql/handler.h`, gate it with a `table_flags()` bit or hton flag, then implement
it in `ha_ndbcluster`. Engines that do not implement it must behave as before.

**New error from NDB**: NDB errors are defined in
`storage/ndb/src/ndbapi/ndberror.cpp` and mapped to server errors by
`ndb_to_mysql_error()`.

## Build and test

```bash
cmake -S . -B ../build -DWITH_NDB=ON -DWITH_DEBUG=1
```

```bash
cmake --build ../build -j
```

```bash
cd ../build/mysql-test && ./mtr --suite=ndb
```

MTR names a single test `suite.name`, for example `ndb.ndb_basic`. Add a test as
a `t/<name>.test` and `r/<name>.result` pair; `./mtr --record` writes the result
file. Review a recorded result before committing it.

## Working rules

* Follow the surrounding style; the repository has a `.clang-format`.
* `DBUG_TRACE`, `DBUG_PRINT` and `DBUG_EXECUTE_IF` provide tracing and fault
  injection in debug builds. Use them for testing error paths.
* Anything that crosses servers or nodes (schema distribution codes, signal
  layouts, system table columns) is a compatibility surface. Online upgrade runs
  mixed versions, so gate new behaviour on the peer's version.
* Keep NDB-specific logic in `storage/ndb/`. Change `sql/` only through a
  generic interface.
