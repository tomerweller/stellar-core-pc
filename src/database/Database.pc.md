## Pseudocode: stellar-core/src/database/Database.cpp

Database wrapper providing connection management, prepared statement caching, schema upgrades, connection pooling, and backend-specific configuration (SQLite/PostgreSQL).

CONST MIN_SQLITE_MAJOR_VERSION = 3
CONST MIN_SQLITE_MINOR_VERSION = 45
CONST MIN_POSTGRESQL_MAJOR_VERSION = 9
CONST MIN_POSTGRESQL_MINOR_VERSION = 5

### registerDrivers (static)

```
fn registerDrivers():
  GUARD gDriversRegistered → return
  register_factory_sqlite3()
  ifdef USE_POSTGRES:
    register_factory_postgresql()
  gDriversRegistered = true
```

### DatabaseConfigureSessionOp (helper class)

```
fn doSqliteSpecificOperation(sq):
  vers = sqlite3_libversion_number()
  GUARD vers < MIN_SQLITE_VERSION
    → error badSqliteVersion(vers)

  PRAGMA journal_mode = WAL
  "FULL is needed as to ensure durability"
  PRAGMA wal_autocheckpoint = 10000
  "busy_timeout gives room for external processes
   that may lock the database for some time"
  PRAGMA busy_timeout = 10000
  "adjust caches"
  PRAGMA cache_size = -20000   // 20000 pages
  PRAGMA mmap_size = 104857600 // 100 MB map
  "Register the sqlite carray() extension
   we use for bulk operations."
  sqlite3_carray_init(conn)

fn doPostgresSpecificOperation(pg):  // ifdef USE_POSTGRES
  vers = PQserverVersion(conn)
  GUARD vers < MIN_POSTGRESQL_VERSION
    → error badPgVersion(vers)
  SET SESSION CHARACTERISTICS AS TRANSACTION
    ISOLATION LEVEL SERIALIZABLE
```

### Database (constructor)

```
fn Database(app):
  registerDrivers()
  open()
```

### open

```
fn open():
  mSession.open(app.config.DATABASE.value)
  op = DatabaseConfigureSessionOp(mSession)
  doDatabaseTypeSpecificOperation(mSession, op)
```

### applySchemaUpgrade

```
fn applySchemaUpgrade(vers):
  clearPreparedStatementCache(mSession, true)
  begin transaction

  switch vers:
    22: dropSupportTransactionFeeHistory()
        REF: TransactionSQL::dropSupportTransactionFeeHistory
    23: historyManager.dropSQLBasedPublish()
        dropSupportUpgradeHistory()
    24: DROP TABLE IF EXISTS pubsub
        migrateToSlotStateTable()
    25: "Remove deprecated dbbackend entry"
        DELETE FROM storestate
          WHERE statename = 'dbbackend'
    default:
      → error "Unknown DB schema version"

  commit transaction
```

### upgradeToCurrentSchema

```
fn upgradeToCurrentSchema():
  vers = getDBSchemaVersion()
  if vers < MIN_SCHEMA_VERSION:
    → error "DB schema too old"
  if vers > SCHEMA_VERSION:
    → error "DB schema newer than application"

  while vers < SCHEMA_VERSION:
    vers += 1
    applySchemaUpgrade(vers)
    putSchemaVersion(vers)

  ASSERT: vers == SCHEMA_VERSION
```

### getDBSchemaVersion

```
fn getDBSchemaVersion():
  ASSERT: threadIsMain()
  vers = persistentState.getState(
    kDatabaseSchema)
  vers = parse as unsigned long
  GUARD vers == 0
    → error "No DB schema version found,
             try stellar-core new-db"
  → vers
```

### putSchemaVersion

```
fn putSchemaVersion(vers):
  persistentState.setState(
    kDatabaseSchema, toString(vers))
```

### Timer accessors (getInsertTimer, getSelectTimer, getDeleteTimer, getUpdateTimer, getUpsertTimer)

```
fn get{Insert|Select|Delete|Update|Upsert}Timer(entityName):
  mQueryMeter.Mark()
  → metrics.NewTimer(
      "database", "{op}", entityName).TimeScope()
```

### setCurrentTransactionReadOnly

```
fn setCurrentTransactionReadOnly():
  if !isSqlite():
    execute "SET TRANSACTION READ ONLY"
```

### isSqlite

```
fn isSqlite():
  → config.DATABASE.value contains "sqlite3://"
```

### getSimpleCollationClause

```
fn getSimpleCollationClause():
  if isSqlite(): → ""
  else:          → " COLLATE \"C\" "
```

### canUsePool

```
fn canUsePool():
  → config.DATABASE.value != "sqlite3://:memory:"
```

### clearPreparedStatementCache

```
fn clearPreparedStatementCache(session,
                               assertOnlySession):
  lock mStatementsMutex

  if assertOnlySession:
    ASSERT: mCaches.size() <= 1
    if mCaches.size() == 1:
      ASSERT: first cache key == session name

  "Flush all prepared statements; in sqlite they
   represent open cursors and will conflict with
   any DROP TABLE commands issued below"
  for each (query, statement) in
      mCaches[session.name]:
    statement.clean_up(true)
    mStatementsSize.dec()

  mCaches.erase(session.name)
```

### initialize

```
fn initialize():
  clearPreparedStatementCache(mSession, true)

  if isSqlite():
    "delete the sqlite file directly if possible"
    fn = locate "main" database file via
         PRAGMA database_list
    if fn exists:
      close session
      remove fn
      open()

  "normally you do not want to touch this section
   as schema updates are done in applySchemaUpgrade"
  dropSupportUpgradeHistory()
  OverlayManager.dropAll()
  PersistentState.dropAll()
  LedgerHeaderUtils.dropAll()
  "No need to re-create txhistory, will be dropped
   during upgradeToCurrentSchema anyway"
  dropSupportTxHistory()
  HistoryManager.dropAll()
  HerderPersistence.dropAll()
  BanManager.dropAll()
  putSchemaVersion(MIN_SCHEMA_VERSION)
```

### getSession / getRawSession

```
fn getSession():
  "global session can only be used from main thread"
  ASSERT: threadIsMain()
  → mSession

fn getRawSession():
  → getSession().session()
```

### getPool

```
fn getPool():
  if !mPool:
    GUARD !canUsePool()
      → error "Can't create connection pool"
    n = hardware_concurrency()
    mPool = new connection_pool(n)
    for i in 0..n:
      sess = mPool.at(i)
      sess.open(config.DATABASE.value)
      op = DatabaseConfigureSessionOp(sess)
      doDatabaseTypeSpecificOperation(sess, op)

  ASSERT: mPool exists
  → *mPool
```

### getPreparedStatement

```
fn getPreparedStatement(query, session):
  lock mStatementsMutex

  cache = mCaches[session.name]
  if query not in cache:
    p = new statement(session)
    p.alloc()
    p.prepare(query)
    cache.insert(query, p)
    mStatementsSize.inc()
  else:
    p = cache[query]

  → StatementContext(p)
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 420    | 170        |
| Functions     | 20     | 20         |
