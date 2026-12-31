# vamp_mysql

Use Blood’s `sql.Db` API with MySQL. The adapter is written in Blood 0.0.24 and links to MariaDB Connector/C 3.x for the MySQL wire protocol. Each `Open` layer owns one connection. Queries use the connector’s [prepared statement parameter bindings](https://mariadb.com/docs/connectors/mariadb-connector-c/api-prepared-statement-functions/mysql_stmt_bind_param) and [result bindings](https://mariadb.com/docs/connectors/mariadb-connector-c/api-prepared-statement-functions/mysql_stmt_bind_result).

## Install

The CLI skips the [local setup](https://github.com/VampiricHQ/web/blob/main/CONTRIBUTING.md#extension-setup) prompt because [setup.blood](setup.blood) declares no tasks. Supply connection settings and review your SQL dialect before applying any migrations.

Install MariaDB Connector/C with its development library (`libmariadb`). This experimental release targets little-endian LP64 systems. Tests used Linux x86-64, Connector/C 3.4.12 and MySQL 8.4.13. The native binding layout is specific to Connector/C. Do not substitute Oracle’s `libmysqlclient`.

```sh
blood pkg add github:VampiricHQ/vamp_mysql@v0.0.1 --caps Clock --allow-ffi
```

Use the standard `sql` package in your app. Review native access before linking. The connector has access to the network, Unix sockets and the CA files you configure.

## Query a table

```blood
priv fn event_title(config: vamp_mysql.Config, id: i64) -> str fails { sql.Error } {
    provide { vamp_mysql.Native } {
        provide { vamp_mysql.Open(config) } {
            sql"SELECT title FROM events WHERE id = $id".scalar<str>()?
        }
    }
}
```

Your app supplies the password from its secret store. Use a local Unix socket or a verified TLS endpoint. Choose the database, host, CA file and user from trusted server configuration.

```blood
let local = vamp_mysql.Config {
    endpoint: .Socket("/run/mysqld/mysqld.sock"),
    database: "garden", user: "garden", password,
}
```

For a managed MySQL database such as RDS or Aurora MySQL, pass the database endpoint hostname and the provider’s current trusted CA bundle. The example uses a reserved hostname. Cloud deployments have not been tested.

```blood
let remote = vamp_mysql.Config {
    endpoint: .Tls { host: "db.example.org", port: 3306, ca: "/etc/garden/db-ca.pem" },
    database: "garden", user: "garden", password,
    timeout_seconds: 5,
}
```

TCP requires TLS with certificate verification. The connector disables automatic reconnection and local file loading. The timeout applies to connect, read and write operations.

## Transactions

Keep a connection open for the lifetime of one database worker. Use a separate layer for each independent worker. Database calls block the calling worker. Typed SQL interpolation binds values, including text containing quotes, Unicode and embedded NUL bytes. For `sql.exec`, use `?` markers and a separate array of `sql.Val` values. Keep identifiers and SQL structure in application code.

```blood
priv fn reserve(id: i64) -> i64 needs { sql.Db } fails { sql.Error } {
    sql.tx_write(|mut tx: sql.Tx| -> i64 {
        tx.exec(sql"UPDATE events SET seats = seats - 1 WHERE id = $id AND seats > 0")?
    })?
}
```

Use InnoDB. A failed statement in a managed transaction requires a full rollback. Other work cannot use that connection until the transaction finishes. Managed savepoints support explicit rollback before errors. Deferred and immediate modes both start a regular MySQL transaction. Exclusive mode is unsupported.

## Boundaries

- Issue one statement per call, including `exec_script`. DDL runs outside managed transactions because MySQL can commit it implicitly. Use MySQL-specific schema changes. This adapter does not generate or convert application migrations.
- Queries begin with a supported SQL verb. Stored procedures, session commands, leading comments, multi-statement scripts and raw transaction controls are outside this release.
- Binary columns return bytes. Integer columns, including booleans, return signed 64-bit integers. Floating-point columns return doubles. Exact decimals and date/time fields return text. SQL NULL is preserved.
- Limits are 256 parameters, 1 MiB of statement text, 16 MiB of parameter storage including alignment, 64 result columns, 64 KiB per result field, 16 MiB total result payload and 50,000 rows. Oversized fields return a decoding error. Select smaller projections and use pagination.
- There is no automatic connection pool, failover, IAM token generator or retry policy. Replace a disconnected layer and decide at the application boundary whether an operation is safe to retry.

## Verify

Run `blood check --frozen`, `blood lint` and `blood test --engine native`. Live tests are opt-in and use connection-local temporary tables. Run them only against a disposable MySQL instance.

- Set `VAMP_MYSQL_TEST_SOCKET` to a private, isolated MySQL Unix socket with a database named `vamp_fixture` and a fixture-only local root account without a password. Disable networking on this instance.
- For the separate TLS test, set `VAMP_MYSQL_TEST_TLS_PORT`, `VAMP_MYSQL_TEST_CA` and `VAMP_MYSQL_TEST_PASSWORD`. The fixture connects to 127.0.0.1 as `fixture` and requires a certificate for that address. It checks that an unavailable CA is rejected first.

MIT licensed.
