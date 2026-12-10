# James-sqlx

Async SQL toolkit for Rust with compile-time checked queries, maintained as
the database layer of [James](https://github.com/RetroPeter/James).

This repository is pinned to version 0.8.6 with a widened `libsqlite3-sys`
version bound, so it can be used alongside `rusqlite` 0.37.

## Features

- Async/await API on top of `tokio`
- Compile-time checked queries without a DSL
- SQLite, PostgreSQL and MySQL/MariaDB drivers
- Built-in connection pooling, row streaming and statement caching
- Nested transactions with save points

## Usage in James

James uses the `sqlx-core` and `sqlx-sqlite` crates directly from this
repository, pinned to a specific commit:

```toml
[workspace.dependencies]
sqlx-core   = { git = "https://github.com/RetroPeter/James-sqlx", rev = "<commit>" }
sqlx-sqlite = { git = "https://github.com/RetroPeter/James-sqlx", rev = "<commit>" }
```

## Safety

The PostgreSQL and MySQL drivers contain no unsafe code. The SQLite driver
calls the SQLite C API through `libsqlite3-sys`, which requires `unsafe`.

## License

Third-party license notices are listed in
[THIRD-PARTY-LICENSES](THIRD-PARTY-LICENSES).
