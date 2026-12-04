# `bdk_sqlite`

This crate features the `Store` type, a SQLite store for persisting BDK change
sets. It is built on [`sqlite-thin`], a small safe wrapper around SQLite.

## Example

```rust,no_run
use bdk_sqlite::Store;
use bdk_wallet::bitcoin;
use bdk_wallet::{KeychainKind, Wallet};
use bitcoin::Network;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Create `Store`.
    let mut db = Store::new("test.db")?;

    let descriptor = "wpkh([e273fe42/84'/1'/0']tpubDCmr3Luq75npLaYmRqqW1rLfSbfpnBXwLwAmUbR333fp95wjCHar3zoc9zSWovZFwrWr53mm3NTVqt6d1Pt6G26uf4etQjc3Pr5Hxe9QEQ2/0/*)";
    let change_descriptor = "wpkh([e273fe42/84'/1'/0']tpubDCmr3Luq75npLaYmRqqW1rLfSbfpnBXwLwAmUbR333fp95wjCHar3zoc9zSWovZFwrWr53mm3NTVqt6d1Pt6G26uf4etQjc3Pr5Hxe9QEQ2/1/*)";

    // Create `Wallet`.
    let mut wallet = Wallet::create(descriptor, change_descriptor)
        .network(Network::Signet)
        .create_wallet(&mut db)?;

    println!(
        "Address: {}",
        wallet.reveal_next_address(KeychainKind::External),
    );

    // Persist wallet state to SQLite database.
    wallet.persist(&mut db)?;

    Ok(())
}
```

## Async

With the `async` feature enabled, `AsyncStore` implements
[`AsyncWalletPersister`]. It owns a dedicated worker thread and does not depend
on a particular async runtime.

```rust,ignore
use bdk_sqlite::AsyncStore;
use bdk_wallet::bitcoin;
use bdk_wallet::{KeychainKind, Wallet};
use bitcoin::Network;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut db = AsyncStore::new("test.db").await?;

    let mut wallet = Wallet::create(descriptor, change_descriptor)
        .network(Network::Signet)
        .create_wallet_async(&mut db)
        .await?;

    println!(
        "Address: {}",
        wallet.reveal_next_address(KeychainKind::External),
    );

    wallet.persist_async(&mut db).await?;

    Ok(())
}
```

## Features

* `blocking` - Provides the blocking `Store`, which implements [`WalletPersister`]. Enabled by default.
* `async` - Provides `AsyncStore`, which implements [`AsyncWalletPersister`] using a dedicated worker thread.
* `wallet` - Provides change set support for `bdk_wallet`. Enabled by default.
* `bundled` - Compiles SQLite from source instead of linking the system library. Enabled by default.

The `blocking` and `async` features are additive and may be enabled together.

## SQLite and `libsqlite3-sys`

`bdk_sqlite` does not pick a [`libsqlite3-sys`] version. [`sqlite-thin`]
declares the SQLite C functions it calls itself and uses `libsqlite3-sys` only
to build and link SQLite. It accepts any `libsqlite3-sys` from 0.28 on
(`>=0.28`) and uses whichever version the rest of your dependency graph
selects.

`libsqlite3-sys` declares `links = "sqlite3"`, so a build can contain only one
version of it. Because `bdk_sqlite` accepts so many versions, it does not
conflict with other crates in your build that depend on `libsqlite3-sys`; they
all share one `libsqlite3-sys` and one copy of SQLite. If nothing else in the
graph constrains it, Cargo picks the newest compatible `libsqlite3-sys`
release. To see which version your build uses, run:

```sh
cargo tree -i libsqlite3-sys
```

How SQLite is linked follows the `libsqlite3-sys` features enabled anywhere in
the graph:

* With `bundled` (the default), SQLite is compiled from source.
* With default features disabled and `bundled` left off, the system SQLite is
  linked. Cargo features are additive, so if any other crate enables
  `libsqlite3-sys/bundled`, SQLite is still compiled from source.
* For other `libsqlite3-sys` features, such as `bundled-sqlcipher` or
  `bundled-sqlcipher-vendored-openssl`, add `libsqlite3-sys` as a direct
  dependency and enable them there.

## Migrations

Schema migrations are embedded in the crate and applied automatically. Applied
versions are recorded in a `schema_migrations` table. Databases created by
earlier sqlx-based releases are imported once, read-only, from the legacy
`_sqlx_migrations` table so existing wallets are never re-migrated.

## MSRV

The Minimum Supported Rust Version (MSRV) is 1.85.0.

[`sqlite-thin`]: https://crates.io/crates/sqlite-thin
[`libsqlite3-sys`]: https://crates.io/crates/libsqlite3-sys
[`WalletPersister`]: https://docs.rs/bdk_wallet/latest/bdk_wallet/trait.WalletPersister.html
[`AsyncWalletPersister`]: https://docs.rs/bdk_wallet/latest/bdk_wallet/trait.AsyncWalletPersister.html
