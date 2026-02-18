# database

Database abstraction layer for stellar-core, providing connection management, prepared statement caching, schema upgrades, and connection pooling across SQLite and PostgreSQL backends. It also includes utilities for connection string sanitization and batch deletion of old ledger data.

## Key Files

- [Database.pc.md](Database.pc.md) — Core database wrapper: driver registration, session configuration, connection pooling, and backend-specific setup (SQLite WAL/journaling, PostgreSQL)
- [DatabaseUtils.pc.md](DatabaseUtils.pc.md) — Batch deletion of old ledger entries from database tables by sequence number

## Architecture

The `Database` class is the central entry point, handling driver registration, session configuration (SQLite pragmas, PostgreSQL settings), and connection pooling. Utility modules sit alongside it: `DatabaseConnectionString` redacts credentials from connection strings for safe logging, and `DatabaseUtils` provides a helper for efficiently purging old ledger rows in bounded batches.

## All Files

| File | Description |
|------|-------------|
| [Database.pc.md](Database.pc.md) | Connection management, prepared statement caching, schema upgrades, and backend-specific configuration |
| [DatabaseConnectionString.pc.md](DatabaseConnectionString.pc.md) | Redacts passwords from database connection strings for safe logging |
| [DatabaseUtils.pc.md](DatabaseUtils.pc.md) | Batch deletion of old ledger entries by sequence number |
