# valk-mysql

Pure-Valk MySQL and MariaDB client (protocol v10) — binary prepared statements, zero-copy row scanning, TLS, transactions, and `valk-sql` support with zero C dependencies.

**[Example](example/) · [API Reference](docs/api.md) · [Full API](docs/api-full.md)**

## Install

Requires Valk 0.12.0 or newer.

```sh
vman install github.com/0xlorenz/valk-mysql
```

## Quick start

```rust
use mysql

let db = mysql.connect("127.0.0.1", "user", "password", "dbname", 3306) ! panic(E.message)
defer db.close()

// Named parameters, IN (:ids) array expansion, and one-shot fetch helpers
let changed = db.exec("UPDATE users SET name = :name WHERE id = :id", .{ "name" => "Ada", "id" => 1 }) ! panic(E.message)
let users = db.query_all("SELECT id, name FROM users WHERE id IN (:ids)", .{ "ids" => Array[uint]{ 1, 2, 3 } }) ! panic(E.message)
let total = db.query_scalar("SELECT COUNT(*) FROM users") ! panic(E.message)

// Binary-protocol prepared statements
let insert = db.prepare("INSERT INTO users (name) VALUES (:name)") ! panic(E.message)
defer insert.close()
insert.run(.{ "name" => "Grace" }) ! panic(E.message)
println("inserted id: %{db.last_inserted_id}, changed: %{changed}, total: %{total}")

// Transactions with isolation levels and savepoints
db.with_transaction(fn(c: mysql.Connection) !mysql.Error {
    c.exec("INSERT INTO accounts (id, balance) VALUES (1, 100)") !>
    c.with_savepoint("sp1", fn(sc: mysql.Connection) !mysql.Error {
        sc.exec("UPDATE accounts SET balance = balance - 10 WHERE id = 1") !>
    }) !>
}, mysql.TxOptions { isolation: mysql.IsolationLevel.read_committed }) ! panic(E.message)
```

## Highlights

- **Ergonomic querying** — Named (`:name`), positional (`?`), staged (`bind`/`bindv`), and `IN (:ids)` array parameters with `exec`, `query_all`, `query_one`, `query_scalar`, `fetch_row`, and streaming `each_row` / `each_row_map`.
- **Binary prepared statements** — Server-side `prepare` / `prepare_positional`, reusable zero-alloc bind slots, bulk `run_batch`, `COM_STMT_SEND_LONG_DATA` streaming, and read-only server cursors (`set_fetch_size`).
- **Zero-copy `RowView` scanning** — Scan directly over the connection's receive buffer via `fetch_row_view()` (with query/row serial safety) or reusable `fetch_row_values(out)` without `Map` hashing.
- **Transactions & full protocol** — `with_transaction`, `with_savepoint`, explicit multi-resultset boundaries (`has_more_results` / `next_result`), opt-in `LOAD DATA LOCAL INFILE`, `ping`, `select_db`, `reset_connection`, `change_user`, and `kill_query`.
- **Auth, TLS, sockets & compression** — `caching_sha2_password` (fast + RSA-OAEP), `mysql_native_password`, `sha256_password`, `mysql_clear_password`, `SslMode` (`prefer`/`require`/`verify_ca`/`verify_full`/`disable` + mTLS), Unix domain sockets, and `zlib`/`zstd` wire compression.
- **DSN URLs & safety limits** — `connect_url` and `connect_options` with connect/read/write timeouts, `max_execution_time_ms`, `max_packet_size`, `max_cached_statements`, `multi_statements: false`, and typed `mysql.Error` (`error_code`, `sqlstate`).
- **Drop-in `valk-sql` driver** — `mysql.database(con)` adapts any connection to [valk-sql](https://github.com/0xlorenz/valk-sql) (`sql.Db` + `sql.ColumnarRows`) for portable query building, migrations, pools, and struct scanning.

<details>
<summary><strong>Ergonomic vs. high-performance APIs &amp; benchmarks</strong></summary>

| Task | Ergonomic API | High-Performance API |
| :--- | :--- | :--- |
| Fetch rows | `query_all`, `query_one`, `query_scalar`, `fetch_row(map)` | `fetch_row_view()` (zero-copy `RowView`), `fetch_row_values(out)`, `each_row` |
| Prepared statements | `prepare("... :name ...")` + `query(.{...})` / `run(.{...})` | `prepare_positional("... ? ...")` + `bind_int`/`bind_bytes` + `query_bound`/`run_bound`, `run_batch` |
| Large payloads & results | `Value.bytes(...)`, `fetch_all()` | `stmt.send_long_data(idx, reader)`, `stmt.set_fetch_size(rows)` server cursors |
| Escaping | Bound parameters | `escape_string`, `quote_string`, `quote_identifier` (plus zero-alloc `_into` variants) |

```rust
let find = db.prepare_positional("SELECT id, name, balance FROM users WHERE org_id = ?") ! panic(E.message)
defer find.close()
find.bind_int(0, 42) ! panic(E.message)
find.query_bound() ! panic(E.message)

while true {
    let row = db.fetch_row_view() ! panic(E.message)
    if !isset(row) : break
    let id = row.get_int(0) ! panic(E.message)
    let name = row.get_bytes(1) ! panic(E.message) // zero-copy &[u8]
    let balance = row.get_float(2) ! panic(E.message)
}
```

Single-connection throughput against local MariaDB 13 (`bench/`, ops/sec): **select by id** — `query`: 37,900 · prepared: 47,600; **insert in tx** — `query`: 46,200 · prepared: 52,100.

</details>

<details>
<summary><strong>Connection options, TLS, Unix sockets &amp; values</strong></summary>

```rust
// Full options (timeouts, compression, charset, session vars, SQLi defense)
let db = mysql.connect_options(mysql.ConnectOptions {
    host: "127.0.0.1"
    user: "app"
    password: "secret"
    db: "mydb"
    read_timeout_ms: 30000
    compression: mysql.CompressionMode.auto // .zlib, .zstd, .auto
    multi_statements: false
    max_execution_time_ms: 10000
}) ! panic(E.message)

// DSN URL, verified TLS, or Unix domain socket
let db2 = mysql.connect_url("mysql://app:secret@127.0.0.1:3306/mydb?ssl-mode=verify_ca&compress=auto") ! panic(E.message)
let db3 = mysql.connect_with("db.example.com", "user", "pw", "app", 3306, mysql.SslOptions {
    mode: mysql.SslMode.verify_full
    ca_file: "/etc/mysql/ca.pem"
}) ! panic(E.message)
let db4 = mysql.connect_unix("/var/run/mysqld/mysqld.sock", "user", "pw", "app") ! panic(E.message)
```

- **Values**: `mysql.Value` handles `NULL`, signed `int`, unsigned 64-bit `uint`, `float`, text strings (`DECIMAL`, `DATE`/`DATETIME`, `JSON`, `ENUM`, `SET`), and raw binary bytes (`BLOB`/`VARBINARY`/`BIT`, preserving NUL bytes) via `Value.of_*` / `Value.bytes` / `mysql.convert(v)`, `is_*()`, and `to_*()` / `to_*_or_null()`.
- **Multi-resultsets & local infile**: Advance stacked queries or stored-procedure results with `has_more_results()` / `next_result()`. Enable `allow_local_infile: true` and `register_infile_reader(name, reader)` for safe `LOAD DATA LOCAL INFILE`.

</details>

<details>
<summary><strong>Using with <code>valk-sql</code> &amp; error handling</strong></summary>

```rust
use sql
use mysql

let db = mysql.database(mysql.connect("127.0.0.1", "user", "password", "app", 3306) ! panic(E.message))
db.exec("INSERT INTO users (name, age) VALUES (:name, :age)", .{ "name" => "Ada", "age" => 36 }) ! panic(E.message)
let rows = db.all("SELECT * FROM users WHERE age > :age", .{ "age" => 18 }) ! panic(E.message)
```

`mysql.SqlRows` also implements `sql.ColumnarRows` via `mysql.columnar_rows(rows)` for zero-map scanning with `sql.RowScanner[T]`.

Every fallible operation throws `mysql.Error`: `.connect(message)`, `.handshake(message)`, `.unsupported(message)`, or `.error(message, error_code, sqlstate)` (inspect `E.message`, `E.error_code`, and `E.sqlstate`).

</details>

## Development

```sh
make deps                 # Fetch valk-sql into vendor/
make server               # Start local MySQL in Docker on port 3306
make test                 # Run integration tests (127.0.0.1:3306, user test / pass root)
make lint                 # Lint with --deny-warnings
make example              # Build and run example/main.valk
make docs                 # Regenerate docs/api.md and docs/api-full.md
make server-down          # Stop and remove the Docker MySQL container
valk build ./bench --run  # Run benchmarks
```

## License

[MIT](LICENSE).
