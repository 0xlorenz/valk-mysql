
# Documentation

Namespaces: [main](#main)

---

# main

## Enums for 'main'

```js
// Wire-protocol compression mode.
+ enum CompressionMode { none, zlib, zstd, auto }
// Transaction isolation level for `Connection.begin_with` and `Connection.with_transaction`.
+ enum IsolationLevel { default, read_uncommitted, read_committed, repeatable_read, serializable }
// How a connection uses TLS.
+ enum SslMode { disable, prefer, require, verify_ca, verify_full }
// The kind of data stored inside a `Value`.
+ enum TYPE { null, int, uint, float, string, bytes, array }
```

### CompressionMode

Wire-protocol compression mode.

### IsolationLevel

Transaction isolation level for `Connection.begin_with` and `Connection.with_transaction`.

### SslMode

How a connection uses TLS.

### TYPE

The kind of data stored inside a `Value`.

## Functions for 'main'

```js
// Maps common MySQL charset/collation names (case-insensitive) to their protocol collation id.
+ fn charset_id(name: String) u8 !Error
// Extracts `sql.ColumnarRows` from a MySQL-backed `sql.Rows` for zero-map scanning via `sql.RowScanner[T].scan_columnar_all` / `each_columnar_row`, or returns null for other drivers.
+ fn columnar_rows(rows: Rows) ?ColumnarRows
// Connects and logs in.
+ fn connect(host: String, user: String, password: String, db: ?String, port: u32 (3306), ssl: SslMode (SslMode.prefer)) Connection !Error
// Connects and logs in using full `ConnectOptions` (timeouts, charset, TLS, safety limits).
+ fn connect_options(options: ConnectOptions) Connection !Error
// Connects and logs in over a Unix domain socket.
+ fn connect_unix(socket_path: String, user: String, password: String, db: ?String (null)) Connection !Error
// Connects and logs in using a MySQL URL (`mysql://user:pass@host:3306/db?param=value`).
+ fn connect_url(dsn: String) Connection !Error
// Connects and logs in with the TLS settings in `ssl`, such as a CA file to check the server certificate against, or a client certificate.
+ fn connect_with(host: String, user: String, password: String, db: ?String, port: u32 (3306), ssl: SslOptions) Connection !Error
// Converts any supported Valk value (integers, unsigned integers, floats, booleans, strings, `json.Value`, nullable variants, and arrays) into a `Value`.
+ fn convert(ndata: $T) Value
// Returns the connection as a `sql.Db`, the database type of the `valk-sql` package.
+ fn database(con: Connection) Db
// Escapes `input` for safe inclusion inside a MySQL single- or double-quoted string literal (escaping NUL, `\n`, `\r`, `\`, `'`, `"`, and `\x1a`).
+ fn escape_string(input: local &[u8]) String
// Writes the MySQL-escaped form of `input` directly into `out` and returns the bytes written.
+ fn escape_string_into(input: local &[u8], out: Writer) uint !io:IoError
// Parses a MySQL connection URL (`mysql://user:pass@host:3306/db?param=value`) into `ConnectOptions`.
+ fn parse_url(dsn: String) ConnectOptions !Error
// Quotes a MySQL table, database, or column identifier with backticks (`` `name` ``), doubling internal backticks and splitting dotted names (`db.table` -> `` `db`.`table` ``).
+ fn quote_identifier(name: local &[u8]) String
// Writes a backtick-quoted MySQL identifier directly into `out` and returns the bytes written.
+ fn quote_identifier_into(name: local &[u8], out: Writer) uint !io:IoError
// Escapes `input` and wraps it in MySQL single quotes (`'...'`).
+ fn quote_string(input: local &[u8]) String
// Writes `input` escaped and wrapped in single quotes directly into `out` and returns the bytes written.
+ fn quote_string_into(input: local &[u8], out: Writer) uint !io:IoError
```

### charset_id

Maps common MySQL charset/collation names (case-insensitive) to their protocol collation id.

Accepts numeric ids (e.g. `"45"`, `"255"`) as well as common names (`"utf8mb4"`,
`"utf8mb4_general_ci"`, `"utf8mb4_unicode_ci"`, `"utf8mb4_0900_ai_ci"`, `"utf8mb4_bin"`,
`"utf8"`, `"utf8mb3"`, `"latin1"`, `"ascii"`, `"binary"`). Throws `.connect` on unknown names.

### columnar_rows

Extracts `sql.ColumnarRows` from a MySQL-backed `sql.Rows` for zero-map scanning via
`sql.RowScanner[T].scan_columnar_all` / `each_columnar_row`, or returns null for other drivers.

### connect

Connects and logs in.

`host` may be a host name, an IP address, or a Unix domain socket path starting with `/`
(for example `/var/run/mysqld/mysqld.sock`). TLS is used over TCP when the server offers it,
without checking the certificate; `prefer` skips TLS over Unix domain sockets. `connect_with`
takes other `SslOptions`, and `connect_options` / `connect_url` expose timeouts, charset,
and safety limits.

### connect_options

Connects and logs in using full `ConnectOptions` (timeouts, charset, TLS, safety limits).

### connect_unix

Connects and logs in over a Unix domain socket.

### connect_url

Connects and logs in using a MySQL URL (`mysql://user:pass@host:3306/db?param=value`).

### connect_with

Connects and logs in with the TLS settings in `ssl`, such as a CA file to check the server
certificate against, or a client certificate.

### convert

Converts any supported Valk value (integers, unsigned integers, floats, booleans, strings,
`json.Value`, nullable variants, and arrays) into a `Value`.

### database

Returns the connection as a `sql.Db`, the database type of the `valk-sql` package.

Everything `valk-sql` offers — the query builder, migrations, pools, rows read into your own
classes — then works on this database, and the same code runs on SQLite or Postgres by
opening it with their driver instead.

The connection itself stays usable: this is a view of it, not a replacement.

```valk
use sql
use mysql

let db = mysql.database(mysql.connect("127.0.0.1", "user", "password", "app", 3306) ! panic("%{E.message}"))
db.exec("INSERT INTO users (name) VALUES (?)", .{ sql.Value.of("Ada") }) ! panic("%{E.message}")
```

### escape_string

Escapes `input` for safe inclusion inside a MySQL single- or double-quoted string literal
(escaping NUL, `\n`, `\r`, `\`, `'`, `"`, and `\x1a`).

Prefer parameterized queries (`query`, `prepare`) over manual escaping whenever possible.

### escape_string_into

Writes the MySQL-escaped form of `input` directly into `out` and returns the bytes written.

### parse_url

Parses a MySQL connection URL (`mysql://user:pass@host:3306/db?param=value`) into `ConnectOptions`.

Supported query parameters:
- `ssl-mode` / `ssl_mode` / `tls`: `disable`/`false`, `prefer`, `require`/`true`, `verify_ca`, `verify_full`
- `ssl-ca` / `ca_file`, `ssl-cert` / `certificate_file`, `ssl-key` / `private_key_file`, `ssl-key-password` / `key_password`, `ssl-server-name` / `server_name`
- `connect_timeout_ms` / `connectTimeout`, `read_timeout_ms` / `readTimeout`, `write_timeout_ms` / `writeTimeout`
- `charset` (name or numeric collation id)
- `multi_statements` / `multiStatements`, `found_rows` / `foundRows`
- `max_packet_size`, `max_cached_statements`, `max_execution_time_ms`
- `compress` / `compression` (`none`/`false`, `zlib`/`true`, `zstd`, `auto`), `zstd_level`
- `allow_cleartext_passwords`, `allow_local_infile`
- `socket` (overrides `host` with a Unix domain socket path)

### quote_identifier

Quotes a MySQL table, database, or column identifier with backticks (`` `name` ``),
doubling internal backticks and splitting dotted names (`db.table` -> `` `db`.`table` ``).

### quote_identifier_into

Writes a backtick-quoted MySQL identifier directly into `out` and returns the bytes written.

### quote_string

Escapes `input` and wraps it in MySQL single quotes (`'...'`).

### quote_string_into

Writes `input` escaped and wrapped in single quotes directly into `out` and returns the bytes written.

## Classes for 'main'

```js
// Connection settings for `connect_options` and `connect_url`.
+ class ConnectOptions {
    // Allows `mysql_clear_password` over unencrypted TCP connections (always allowed over TLS or Unix sockets).
    + allow_cleartext_passwords: bool
    // Enables `CLIENT_LOCAL_FILES` for opt-in `LOAD DATA LOCAL INFILE` handlers / allowlists.
    + allow_local_infile: bool
    // MySQL client collation id sent during handshake (default `45` = `utf8mb4_general_ci`).
    + charset: u8
    // Wire-protocol compression mode (`none`, `zlib`, `zstd`, or `auto`).
    + compression: CompressionMode
    // Extra key/value pairs merged into `CLIENT_CONNECT_ATTRS` (alongside `_client_name`, `_client_version`, `_os`).
    + connect_attrs: ?Map[String]
    // Timeout in milliseconds for establishing the socket and TLS handshake; 0 waits without limit.
    + connect_timeout_ms: uint
    // Optional default database (schema) to select during handshake.
    + db: ?String
    // Whether to request `CLIENT_FOUND_ROWS` (report matched rows instead of changed rows).
    + found_rows: bool
    // Host name, IP address, or Unix domain socket path starting with `/`.
    + host: String
    // Maximum number of prepared statements cached automatically by `Connection.query()` (0 disables caching).
    + max_cached_statements: uint
    // Optional server-side SELECT execution timeout in milliseconds (`SET SESSION max_execution_time`; 0 leaves default).
    + max_execution_time_ms: uint
    // Maximum allowed inbound MySQL packet payload size in bytes (DoS limit; 0 uses the 64 MiB default).
    + max_packet_size: uint
    // Whether to request `CLIENT_MULTI_STATEMENTS` (disable for SQL-injection defense-in-depth).
    + multi_statements: bool
    // MySQL account password.
    + password: String
    // TCP port (ignored for Unix domain sockets).
    + port: u32
    // Timeout in milliseconds for socket reads; 0 waits without limit.
    + read_timeout_ms: uint
    // Optional MySQL session system variables applied immediately after connecting via `SET SESSION`.
    + session_vars: ?Map[?Value]
    // TLS settings.
    + ssl: SslOptions
    // MySQL account username.
    + user: String
    // Timeout in milliseconds for socket writes; 0 waits without limit.
    + write_timeout_ms: uint
    // Compression level for `CompressionMode.zstd` / `auto` (1..9, default 3).
    + zstd_level: u8
}
```

### ConnectOptions

Connection settings for `connect_options` and `connect_url`.

```valk
let con = mysql.connect_options(mysql.ConnectOptions {
    host: "127.0.0.1"
    user: "test"
    password: "root"
    db: "app"
    read_timeout_ms: 15000
    multi_statements: false
}) ! panic("%{E.message}")
```

#### allow_cleartext_passwords

Allows `mysql_clear_password` over unencrypted TCP connections (always allowed over TLS or Unix sockets).

#### allow_local_infile

Enables `CLIENT_LOCAL_FILES` for opt-in `LOAD DATA LOCAL INFILE` handlers / allowlists.

#### charset

MySQL client collation id sent during handshake (default `45` = `utf8mb4_general_ci`).

#### compression

Wire-protocol compression mode (`none`, `zlib`, `zstd`, or `auto`).

#### connect_attrs

Extra key/value pairs merged into `CLIENT_CONNECT_ATTRS` (alongside `_client_name`, `_client_version`, `_os`).

#### connect_timeout_ms

Timeout in milliseconds for establishing the socket and TLS handshake; 0 waits without limit.

#### db

Optional default database (schema) to select during handshake.

#### found_rows

Whether to request `CLIENT_FOUND_ROWS` (report matched rows instead of changed rows).

#### host

Host name, IP address, or Unix domain socket path starting with `/`.

#### max_cached_statements

Maximum number of prepared statements cached automatically by `Connection.query()` (0 disables caching).

#### max_execution_time_ms

Optional server-side SELECT execution timeout in milliseconds (`SET SESSION max_execution_time`; 0 leaves default).

#### max_packet_size

Maximum allowed inbound MySQL packet payload size in bytes (DoS limit; 0 uses the 64 MiB default).

#### multi_statements

Whether to request `CLIENT_MULTI_STATEMENTS` (disable for SQL-injection defense-in-depth).

#### password

MySQL account password.

#### port

TCP port (ignored for Unix domain sockets).

#### read_timeout_ms

Timeout in milliseconds for socket reads; 0 waits without limit.

#### session_vars

Optional MySQL session system variables applied immediately after connecting via `SET SESSION`.

#### ssl

TLS settings.

#### user

MySQL account username.

#### write_timeout_ms

Timeout in milliseconds for socket writes; 0 waits without limit.

#### zstd_level

Compression level for `CompressionMode.zstd` / `auto` (1..9, default 3).

```js
// A live connection to a MySQL or MariaDB server.
+ class Connection {
    // Number of rows affected by the last write statement.
    ~ affected_rows: uint
    // Whether the connection has been closed.
    ~ closed: bool
    // Prints protocol debug information when true.
    + debug: bool
    // Prints raw packet bytes when `debug` is true.
    + debug_bytes: bool
    // Auto-increment id generated by the last `INSERT`.
    ~ last_inserted_id: uint
    // Counts the statements that have run, so that the rows of a query can tell whether another statement took the connection from under them.
    ~+ query_serial: uint

    // Explicitly allowlists an exact local file path for `LOAD DATA LOCAL INFILE`.
    + fn allow_infile_path(path: String) void
    // Starts a transaction (`START TRANSACTION`).
    + fn begin() void !Error
    // Starts a transaction with the isolation level and access mode in `options`.
    + fn begin_with(options: TxOptions) void !Error
    // Binds a named parameter (`:name`) for the next `Connection.query` call.
    + fn bind(name: String, value: $T) void
    // Appends a positional parameter (`?`) for the next `Connection.query` call.
    + fn bindv(value: $T) void
    // Re-authenticates on the existing connection as `user` using `COM_CHANGE_USER` (`0x11`), resetting session state, active transactions, and server-side prepared statements.
    + fn change_user(user: String, password: String, db: ?String (null), charset: ?u8 (null)) void !Error
    // Clears staged positional (`bindv`) and named (`bind`) parameters.
    + fn clear_binds() void
    // Removes all registered `LOAD DATA LOCAL INFILE` readers, handlers, and allowlisted paths.
    + fn clear_infile_handlers() void
    // Closes cached prepared statements that have not been used for more than 3 seconds.
    + fn clear_old_statements() void
    // Closes the connection, sending a best-effort `COM_QUIT` first so the server does not count clean disconnects as aborted clients.
    + fn close() void
    // Returns a copy of the current resultset's column names.
    + fn column_names() Array[String]
    // Returns a copy of the current resultset's MySQL column type codes (`0..255`).
    + fn column_types() Array[uint]
    // Commits the current transaction (`COMMIT`).
    + fn commit() void !Error
    // Returns whether wire-protocol compression (`zlib` or `zstd`) is active on this connection.
    + fn compression_enabled() bool
    // Returns the active wire-protocol compression mode (`none`, `zlib`, or `zstd`).
    + get compression_mode: CompressionMode
    // The server-assigned thread / connection id.
    + get connection_id: uint
    // High-performance zero-copy streaming query: passes each row as a `RowView` to `handler`, stopping early when `handler` returns `false`, draining remaining rows cleanly, and returning the number of rows visited.
    + fn each_row(q: String, binds: ?Map[?Value], handler: local fn(RowView)(bool !Error)) uint !Error
    // Convenience streaming query: fetches each row into a single reused `Map[Value]` and passes it to `handler`, stopping early when `handler` returns `false`, and returning the row count.
    + fn each_row_map(q: String, binds: ?Map[?Value], handler: local fn(Map[Value])(bool !Error)) uint !Error
    // Runs a SQL statement that does not return rows and returns `affected_rows`.
    + fn exec(q: String, binds: ?Map[?Value] (null)) uint !Error
    // Fetches all remaining rows of the current resultset as an array of column-name maps.
    + fn fetch_all() Array[Map[Value]] !Error
    // Fetches the first remaining row of the current resultset, or `null` if there are none, and drains any remaining rows.
    + fn fetch_one() ?Map[Value] !Error
    // Fetches the next row into `row`, reusing `row` across calls.
    + fn fetch_row(row: Map[Value]) bool !Error
    // Fetches the next row as positional `Value` entries into `out` (cleared first), avoiding `Map` hashing overhead.
    + fn fetch_row_values(out: Array[Value]) bool !Error
    // High-performance row iterator: fetches the next row and returns a bounds-checked, zero-copy `RowView` over the receive buffer, or `null` at the end of the result set.
    + fn fetch_row_view() ?RowView !Error
    // Fetches the first column of the first remaining row, or `null` if there are no rows, and drains any remaining rows.
    + fn fetch_scalar() ?Value !Error
    // Returns whether the server reported additional result sets waiting after the current one (for multi-statement queries or stored procedures via `CALL`).
    + fn has_more_results() bool
    // Returns whether the server reports an active transaction (`SERVER_STATUS_IN_TRANS`).
    + get in_transaction: bool
    // Optional human-readable status message reported by the server on the most recent OK packet (for example `"Records: 3  Duplicates: 0  Warnings: 0"`).
    + get info: String
    // Returns whether the connected server identifies itself as MariaDB.
    + get is_mariadb: bool
    // Returns whether the most recently completed result set carried stored-procedure `OUT` parameter values (`SERVER_PS_OUT_PARAMS`).
    + fn is_out_params() bool
    // Terminates another connection on the server (`KILL CONNECTION <id>`).
    + fn kill_connection(target_connection_id: uint) void !Error
    // Cancels the currently running query on another connection (`KILL QUERY <id>`).
    + fn kill_query(target_connection_id: uint) void !Error
    // Advances to the next result set in a multi-statement query or stored procedure call.
    + fn next_result() bool !Error
    // Checks whether the server is alive using the lightweight `COM_PING` protocol command.
    + fn ping() bool
    // Prepares a statement on the server, to run many times with other values each time.
    + fn prepare(sql: String) Statement !Error
    // Prepares a statement on the server using MySQL's native positional `?` placeholders.
    + fn prepare_positional(sql: String) Statement !Error
    // Runs a SQL query with optional named parameter bindings (`:name`).
    + fn query(q: String, binds: ?Map[?Value] (null)) void !Error
    // Runs `q` and returns all rows of the first result set.
    + fn query_all(q: String, binds: ?Map[?Value] (null)) Array[Map[Value]] !Error
    // Runs `q`, returns its first row (or `null` when empty), and drains remaining rows.
    + fn query_one(q: String, binds: ?Map[?Value] (null)) ?Map[Value] !Error
    // Runs `q`, returns the first column of its first row (or `null` when empty), and drains remaining rows.
    + fn query_scalar(q: String, binds: ?Map[?Value] (null)) ?Value !Error
    // Registers a custom callback for `LOAD DATA LOCAL INFILE` requests.
    + fn register_infile_handler(handler: ?fn(String)(Reader !Error)) void
    // Registers an in-memory or streaming `io.Reader` to satisfy `LOAD DATA LOCAL INFILE` requests for `name` (without touching the local filesystem).
    + fn register_infile_reader(name: String, reader: Reader) void
    // Releases savepoint `name` (`RELEASE SAVEPOINT`).
    + fn release_savepoint(name: String) void !Error
    // Rewrites `:name` and `?` placeholders in `query` using the currently bound values, leaving single-quoted strings, double-quoted strings, backtick identifiers, and SQL comments (`#`, `-- `, `/* ... */`) untouched.
    + fn replace_named_params(query: String) String !Error
    // Resets session state on the server (`COM_RESET_CONNECTION`) without re-authenticating, rolling back active transactions, clearing temporary tables/session variables, and releasing server-side prepared statements. Useful before returning a connection to a pool.
    + fn reset_connection() void !Error
    // Rolls back the current transaction (`ROLLBACK`).
    + fn rollback() void !Error
    // Rolls back the current transaction to savepoint `name` (`ROLLBACK TO SAVEPOINT`).
    + fn rollback_to(name: String) void !Error
    // Creates a savepoint inside the current transaction (`SAVEPOINT`).
    + fn savepoint(name: String) void !Error
    // Switches the connection's default database (schema) using `COM_INIT_DB`.
    + fn select_db(db: String) void !Error
    // Server status flags reported by the server on the most recent packet.
    + get server_status: uint
    // The server version string reported in the initial handshake greeting.
    + get server_version: String
    // Sets the server-side query execution timeout in milliseconds (`SET SESSION max_execution_time` on MySQL, `SET SESSION max_statement_time` in seconds on MariaDB). Pass `0` to disable.
    + fn set_max_execution_time(timeout_ms: uint) void !Error
    // Sets the socket read timeout in milliseconds (0 waits without limit).
    + fn set_read_timeout(timeout_ms: uint) void
    // Sets one or more MySQL session system variables (`SET SESSION name = value, ...`).
    + fn set_session_vars(vars: Map[?Value]) void !Error
    // Sets both socket read and write timeouts in milliseconds (0 waits without limit).
    + fn set_timeouts(read_timeout_ms: uint, write_timeout_ms: uint) void
    // Sets the socket write timeout in milliseconds (0 waits without limit).
    + fn set_write_timeout(timeout_ms: uint) void
    // Returns whether the connection runs over TLS.
    + fn ssl_enabled() bool
    // Runs `body` inside a transaction, committing if it returns normally or rolling back and rethrowing if `body` throws an `Error`.
    + fn transaction(body: fn(Connection)(!Error)) void !Error
    // Warning count reported by the server on the most recent command or resultset.
    + get warning_count: uint
    // Runs `body` inside a named savepoint, releasing it on normal return or rolling back to it and rethrowing if `body` throws an `Error`.
    + fn with_savepoint(name: String, body: local fn(Connection)(!Error)) void !Error
    // Runs `body` inside a transaction configured by `options` using a non-allocating `local fn` callback, committing on normal return or rolling back and rethrowing on error.
    + fn with_transaction(body: local fn(Connection)(!Error), options: TxOptions (TxOptions {})) void !Error
}
```

### Connection

A live connection to a MySQL or MariaDB server.

#### affected_rows

Number of rows affected by the last write statement.

#### closed

Whether the connection has been closed.

#### debug

Prints protocol debug information when true.

#### debug_bytes

Prints raw packet bytes when `debug` is true.

#### last_inserted_id

Auto-increment id generated by the last `INSERT`.

#### query_serial

Counts the statements that have run, so that the rows of a query can tell whether
another statement took the connection from under them.

#### allow_infile_path

Explicitly allowlists an exact local file path for `LOAD DATA LOCAL INFILE`.

Any server-requested filename not explicitly registered or allowlisted is rejected.
Requires `ConnectOptions.allow_local_infile: true`.

#### begin

Starts a transaction (`START TRANSACTION`).

#### begin_with

Starts a transaction with the isolation level and access mode in `options`.

#### bind

Binds a named parameter (`:name`) for the next `Connection.query` call.

#### bindv

Appends a positional parameter (`?`) for the next `Connection.query` call.

#### change_user

Re-authenticates on the existing connection as `user` using `COM_CHANGE_USER` (`0x11`),
resetting session state, active transactions, and server-side prepared statements.

#### clear_binds

Clears staged positional (`bindv`) and named (`bind`) parameters.

#### clear_infile_handlers

Removes all registered `LOAD DATA LOCAL INFILE` readers, handlers, and allowlisted paths.

#### clear_old_statements

Closes cached prepared statements that have not been used for more than 3 seconds.

#### close

Closes the connection, sending a best-effort `COM_QUIT` first so the server does not
count clean disconnects as aborted clients.

#### column_names

Returns a copy of the current resultset's column names.

#### column_types

Returns a copy of the current resultset's MySQL column type codes (`0..255`).

#### commit

Commits the current transaction (`COMMIT`).

#### compression_enabled

Returns whether wire-protocol compression (`zlib` or `zstd`) is active on this connection.

#### compression_mode

Returns the active wire-protocol compression mode (`none`, `zlib`, or `zstd`).

#### connection_id

The server-assigned thread / connection id.

#### each_row

High-performance zero-copy streaming query: passes each row as a `RowView` to `handler`,
stopping early when `handler` returns `false`, draining remaining rows cleanly, and
returning the number of rows visited.

#### each_row_map

Convenience streaming query: fetches each row into a single reused `Map[Value]` and passes
it to `handler`, stopping early when `handler` returns `false`, and returning the row count.

#### exec

Runs a SQL statement that does not return rows and returns `affected_rows`.

Any unread result sets are drained automatically.

#### fetch_all

Fetches all remaining rows of the current resultset as an array of column-name maps.

#### fetch_one

Fetches the first remaining row of the current resultset, or `null` if there are none,
and drains any remaining rows.

#### fetch_row

Fetches the next row into `row`, reusing `row` across calls.

Returns `false` at the end of the current result set. Call `next_result()` to advance
to subsequent result sets in multi-statement queries.

#### fetch_row_values

Fetches the next row as positional `Value` entries into `out` (cleared first),
avoiding `Map` hashing overhead.

#### fetch_row_view

High-performance row iterator: fetches the next row and returns a bounds-checked,
zero-copy `RowView` over the receive buffer, or `null` at the end of the result set.

Avoids allocating `Map[Value]` and per-column `Value` / `String` objects. The returned
`RowView` becomes invalid on the next fetch, query, `next_result`, or `close`.

#### fetch_scalar

Fetches the first column of the first remaining row, or `null` if there are no rows,
and drains any remaining rows.

#### has_more_results

Returns whether the server reported additional result sets waiting after the current one
(for multi-statement queries or stored procedures via `CALL`).

#### in_transaction

Returns whether the server reports an active transaction (`SERVER_STATUS_IN_TRANS`).

#### info

Optional human-readable status message reported by the server on the most recent OK packet
(for example `"Records: 3  Duplicates: 0  Warnings: 0"`).

#### is_mariadb

Returns whether the connected server identifies itself as MariaDB.

#### is_out_params

Returns whether the most recently completed result set carried stored-procedure `OUT`
parameter values (`SERVER_PS_OUT_PARAMS`).

#### kill_connection

Terminates another connection on the server (`KILL CONNECTION <id>`).

#### kill_query

Cancels the currently running query on another connection (`KILL QUERY <id>`).

#### next_result

Advances to the next result set in a multi-statement query or stored procedure call.

Drains any unread rows of the current result set first. Returns `true` if another
result set with columns is ready to fetch, or `false` when no more result sets remain.

#### ping

Checks whether the server is alive using the lightweight `COM_PING` protocol command.

Returns `false` if the connection is closed or the server does not respond with OK.

#### prepare

Prepares a statement on the server, to run many times with other values each time.

The server parses the SQL once, here; running the statement only sends its values, and
its rows come back in the binary protocol. Values go in by name, `:name`; a name used
twice takes the same value. For raw positional `?` placeholders, use `prepare_positional`.

```valk
let find = con.prepare("SELECT * FROM users WHERE id = :id") ! panic("%{E.message}")
defer find.close()
find.query(.{ "id" => 1 }) ! panic("%{E.message}")
let users = con.fetch_all() ! panic("%{E.message}")
```

#### prepare_positional

Prepares a statement on the server using MySQL's native positional `?` placeholders.

Execute with `Statement.query_args` / `run_args` or the zero-allocation slot methods
(`bind_int`, `bind_string`, `bind_bytes`, `query_bound`, `run_bound`).

#### query

Runs a SQL query with optional named parameter bindings (`:name`).

Parameterized queries are automatically prepared and cached on the server when
needed (for non-inlined parameters such as floats, binary bytes, NULLs, or strings
with special characters). Read any returned rows with `fetch_row`, `fetch_row_view`,
`fetch_row_values`, `fetch_all`, `fetch_one`, or `fetch_scalar`.

#### query_all

Runs `q` and returns all rows of the first result set.

#### query_one

Runs `q`, returns its first row (or `null` when empty), and drains remaining rows.

#### query_scalar

Runs `q`, returns the first column of its first row (or `null` when empty), and drains remaining rows.

#### register_infile_handler

Registers a custom callback for `LOAD DATA LOCAL INFILE` requests.

The callback receives the server-requested filename and must return an `io.Reader`
(or throw `Error` to reject the request). Pass `null` to clear the callback.
Requires `ConnectOptions.allow_local_infile: true`.

#### register_infile_reader

Registers an in-memory or streaming `io.Reader` to satisfy `LOAD DATA LOCAL INFILE`
requests for `name` (without touching the local filesystem).

Requires `ConnectOptions.allow_local_infile: true`.

#### release_savepoint

Releases savepoint `name` (`RELEASE SAVEPOINT`).

#### replace_named_params

Rewrites `:name` and `?` placeholders in `query` using the currently bound values,
leaving single-quoted strings, double-quoted strings, backtick identifiers, and SQL
comments (`#`, `-- `, `/* ... */`) untouched.

#### reset_connection

Resets session state on the server (`COM_RESET_CONNECTION`) without re-authenticating,
rolling back active transactions, clearing temporary tables/session variables, and
releasing server-side prepared statements. Useful before returning a connection to a pool.

#### rollback

Rolls back the current transaction (`ROLLBACK`).

#### rollback_to

Rolls back the current transaction to savepoint `name` (`ROLLBACK TO SAVEPOINT`).

#### savepoint

Creates a savepoint inside the current transaction (`SAVEPOINT`).

#### select_db

Switches the connection's default database (schema) using `COM_INIT_DB`.

#### server_status

Server status flags reported by the server on the most recent packet.

#### server_version

The server version string reported in the initial handshake greeting.

#### set_max_execution_time

Sets the server-side query execution timeout in milliseconds (`SET SESSION max_execution_time`
on MySQL, `SET SESSION max_statement_time` in seconds on MariaDB). Pass `0` to disable.

#### set_read_timeout

Sets the socket read timeout in milliseconds (0 waits without limit).

#### set_session_vars

Sets one or more MySQL session system variables (`SET SESSION name = value, ...`).

Variable names must contain only ASCII letters, digits, and underscores.

#### set_timeouts

Sets both socket read and write timeouts in milliseconds (0 waits without limit).

#### set_write_timeout

Sets the socket write timeout in milliseconds (0 waits without limit).

#### ssl_enabled

Returns whether the connection runs over TLS.

#### transaction

Runs `body` inside a transaction, committing if it returns normally or rolling back
and rethrowing if `body` throws an `Error`.

#### warning_count

Warning count reported by the server on the most recent command or resultset.

#### with_savepoint

Runs `body` inside a named savepoint, releasing it on normal return or rolling back to it
and rethrowing if `body` throws an `Error`.

#### with_transaction

Runs `body` inside a transaction configured by `options` using a non-allocating `local fn`
callback, committing on normal return or rolling back and rethrowing on error.

```js
// Thrown by every operation of this package.
+ union Error {
    connect(String)
    handshake(String)
    unsupported(String)
    error(String, uint, String)

    // MySQL server error number (e.g. `1062` for duplicate key), or `0` when none applies.
    + get error_code: uint
    // Human-readable error message.
    + get message: String
    // Five-character SQLSTATE code (e.g. `"23000"`), or `""` when none applies.
    + get sqlstate: String
    // Formats the error as its message string.
    + fn to_string() String
}
```

### Error

Thrown by every operation of this package.

- `connect(message)`: the TCP or Unix socket connection, or TLS setup, failed.
- `handshake(message)`: logging in failed.
- `unsupported(message)`: the server asked for something this package does not implement.
- `error(message, error_code, sqlstate)`: the server reported an error, or a query or
  protocol error occurred. `error_code` holds the server's number (such as 1062 for a
  duplicate key, or 0 when there is none), and `sqlstate` the five-character state (such as
  `23000`, or `""`).

#### error_code

MySQL server error number (e.g. `1062` for duplicate key), or `0` when none applies.

#### message

Human-readable error message.

#### sqlstate

Five-character SQLSTATE code (e.g. `"23000"`), or `""` when none applies.

#### to_string

Formats the error as its message string.

```js
// A bounds-checked, zero-copy view over the current fetched row inside the connection's receive buffer, returned by `Connection.fetch_row_view()`.
+ class RowView {
    // Number of columns in this row.
    + get column_count: uint
    // Looks up a column index by name (case-sensitive).
    + fn column_index(name: String) uint !Error
    // Returns the name of column `col`.
    + fn column_name(col: uint) String !Error
    // Reads column `col` as a boolean (`1`, `"1"`, or `"true"` is true; false for NULL).
    + fn get_bool(col: uint) bool !Error
    // Like `get_bool`, but returns `null` when column `col` is SQL `NULL`.
    + fn get_bool_or_null(col: uint) ?bool !Error
    // Returns a zero-copy byte slice of column `col` directly inside the receive buffer for text-protocol rows and binary string/BLOB/DECIMAL/JSON/ENUM/SET/BIT columns.
    + fn get_bytes(col: uint) local &[u8] !Error
    // Reads column `col` as a 64-bit float without heap allocations (0.0 for NULL).
    + fn get_float(col: uint) float !Error
    // Like `get_float`, but returns `null` when column `col` is SQL `NULL`.
    + fn get_float_or_null(col: uint) ?float !Error
    // Reads column `col` as a signed 64-bit integer without heap allocations (0 for NULL).
    + fn get_int(col: uint) int !Error
    // Like `get_int`, but returns `null` when column `col` is SQL `NULL`.
    + fn get_int_or_null(col: uint) ?int !Error
    // Reads column `col` as a `String` (`""` for NULL).
    + fn get_string(col: uint) String !Error
    // Like `get_string`, but returns `null` when column `col` is SQL `NULL`.
    + fn get_string_or_null(col: uint) ?String !Error
    // Reads column `col` as an unsigned 64-bit integer without heap allocations (0 for NULL).
    + fn get_uint(col: uint) uint !Error
    // Like `get_uint`, but returns `null` when column `col` is SQL `NULL`.
    + fn get_uint_or_null(col: uint) ?uint !Error
    // Materializes column `col` as a `Value`.
    + fn get_value(col: uint) Value !Error
    // Returns whether column `col` is SQL `NULL`.
    + fn is_null(col: uint) bool !Error
    // Returns whether this view still points to the connection's current row.
    + fn is_valid() bool
}
```

### RowView

A bounds-checked, zero-copy view over the current fetched row inside the connection's
receive buffer, returned by `Connection.fetch_row_view()`.

Unlike `fetch_row(Map[Value])`, reading columns through `RowView` does not allocate a
`Map`, `Value` wrappers, or `String` copies for numeric/byte fields.

A `RowView` is valid only until the next fetch, query, `next_result`, or `close` on the
connection; accessing a stale `RowView` safely throws an `Error`.

#### column_count

Number of columns in this row.

#### column_index

Looks up a column index by name (case-sensitive).

#### column_name

Returns the name of column `col`.

#### get_bool

Reads column `col` as a boolean (`1`, `"1"`, or `"true"` is true; false for NULL).

#### get_bool_or_null

Like `get_bool`, but returns `null` when column `col` is SQL `NULL`.

#### get_bytes

Returns a zero-copy byte slice of column `col` directly inside the receive buffer for
text-protocol rows and binary string/BLOB/DECIMAL/JSON/ENUM/SET/BIT columns.

For binary numeric/date/time columns, formats into the connection's scratch buffer and
returns a view of it (valid until the next `get_bytes` call). Returns an empty slice for NULL.

#### get_float

Reads column `col` as a 64-bit float without heap allocations (0.0 for NULL).

#### get_float_or_null

Like `get_float`, but returns `null` when column `col` is SQL `NULL`.

#### get_int

Reads column `col` as a signed 64-bit integer without heap allocations (0 for NULL).

#### get_int_or_null

Like `get_int`, but returns `null` when column `col` is SQL `NULL`.

#### get_string

Reads column `col` as a `String` (`""` for NULL).

#### get_string_or_null

Like `get_string`, but returns `null` when column `col` is SQL `NULL`.

#### get_uint

Reads column `col` as an unsigned 64-bit integer without heap allocations (0 for NULL).

#### get_uint_or_null

Like `get_uint`, but returns `null` when column `col` is SQL `NULL`.

#### get_value

Materializes column `col` as a `Value`.

#### is_null

Returns whether column `col` is SQL `NULL`.

#### is_valid

Returns whether this view still points to the connection's current row.

```js
// The rows of one query (implements both `sql.Rows` and `sql.ColumnarRows`), populated directly from the zero-copy `RowView` scanner.
+ class SqlRows is Rows, ColumnarRows {
    + fn close() void
    + fn column_names() Array[String]
    + fn next(row: Map[Value]) bool !Error
    + fn next_values(out: Array[Value]) bool !Error
}
```

### SqlRows

The rows of one query (implements both `sql.Rows` and `sql.ColumnarRows`), populated directly
from the zero-copy `RowView` scanner.

```js
// TLS settings for `connect_with` and `ConnectOptions`.
+ class SslOptions {
    // A PEM file with CA certificates to trust besides the system store, for a server certificate from a private CA. Used in `verify_ca` and `verify_full` modes.
    + ca_file: ?String
    // A PEM file with the client certificate, optionally followed by the intermediate certificates, for an account that requires one (`REQUIRE X509`).
    + certificate_file: ?String
    // The password of an encrypted private key.
    + key_password: String
    // How TLS is used.
    + mode: SslMode
    // The PEM private key of `certificate_file`. Null reads it from `certificate_file`.
    + private_key_file: ?String
    // Optional server host name override for TLS SNI and `verify_full` certificate matching.
    + server_name: ?String
}
```

### SslOptions

TLS settings for `connect_with` and `ConnectOptions`.

#### ca_file

A PEM file with CA certificates to trust besides the system store, for a server
certificate from a private CA. Used in `verify_ca` and `verify_full` modes.

#### certificate_file

A PEM file with the client certificate, optionally followed by the intermediate
certificates, for an account that requires one (`REQUIRE X509`).

#### key_password

The password of an encrypted private key.

#### mode

How TLS is used.

#### private_key_file

The PEM private key of `certificate_file`. Null reads it from `certificate_file`.

#### server_name

Optional server host name override for TLS SNI and `verify_full` certificate matching.

```js
// A statement prepared once on the server and run as often as needed, made by `Connection.prepare` (named `:name` placeholders) or `Connection.prepare_positional` (positional `?` placeholders).
+ class Statement {
    // Whether this statement has been closed.
    ~ closed: bool
    // Server-side cursor batch size (`0` streams all rows eagerly; `> 0` opens `CURSOR_TYPE_READ_ONLY` and fetches this many rows per `COM_STMT_FETCH` round-trip).
    + fetch_size: uint
    // The SQL the statement was prepared from.
    ~+ sql: String

    // Sets parameter `index` (0-based) to a boolean (`1` or `0`) in place without allocating.
    + fn bind_bool(index: uint, value: bool) void !Error
    // Sets parameter `index` (0-based) to binary bytes (`BLOB`).
    + fn bind_bytes(index: uint, value: local &[u8]) void !Error
    // Sets parameter `index` (0-based) to a 64-bit float in place without allocating.
    + fn bind_float(index: uint, value: float) void !Error
    // Sets parameter `index` (0-based) to a signed 64-bit integer in place without allocating.
    + fn bind_int(index: uint, value: int) void !Error
    // Sets parameter `index` (0-based) to `NULL` in place without allocating.
    + fn bind_null(index: uint) void !Error
    // Sets parameter `index` (0-based) to a text string in place.
    + fn bind_string(index: uint, value: String) void !Error
    // Sets parameter `index` (0-based) to an unsigned 64-bit integer in place without allocating.
    + fn bind_uint(index: uint, value: uint) void !Error
    // Releases the statement on the server. Running it afterwards throws.
    + fn close() void
    // Number of result columns reported by the server when this statement was prepared.
    + get column_count: uint
    // Returns a copy of the column names reported when this statement was prepared.
    + fn column_names() Array[String]
    // Runs the statement with named `values` and streams each row as a zero-copy `RowView` to `handler`, returning the number of rows visited.
    + fn each_row(values: ?Map[?Value], handler: local fn(RowView)(bool !Error)) uint !Error
    // Runs the statement with positional `args` and streams each row as a zero-copy `RowView` to `handler`, returning the number of rows visited.
    + fn each_row_args(args: local &[Value], handler: local fn(RowView)(bool !Error)) uint !Error
    // Runs the statement with its reusable bind slots and streams each row as a zero-copy `RowView` to `handler`, returning the number of rows visited.
    + fn each_row_bound(handler: local fn(RowView)(bool !Error)) uint !Error
    // Number of parameter placeholders (`?` or `:name`) expected by this statement.
    + get param_count: uint
    // Runs the statement with `values` bound to its `:name` placeholders. Rows, if any, are read with `fetch_row`, `fetch_row_view`, or `fetch_all` of the connection.
    + fn query(values: ?Map[?Value] (null)) void !Error
    // High-performance fast path: runs the statement with positional `args` in placeholder order, avoiding `Map[?Value]` allocation and name lookups.
    + fn query_args(args: local &[Value]) void !Error
    // Zero-allocation fast path: runs the statement using the values currently stored in the statement's reusable bind slots (`bind_int`, `bind_string`, `bind_bytes`, `send_long_data`, ...).
    + fn query_bound() void !Error
    // Resets the statement on the server (`COM_STMT_RESET`), clearing any buffered `COM_STMT_SEND_LONG_DATA` payloads and closing any open cursor, and resets local bind slots.
    + fn reset() void !Error
    // Resets all reusable bind slots to `NULL` and clears any pending long-data flags.
    + fn reset_binds() void
    // Runs the statement and returns how many rows it changed. `last_inserted_id` of the connection holds the id an insert wrote.
    + fn run(values: ?Map[?Value] (null)) uint !Error
    // High-performance fast path: runs the statement with positional `args` and returns how many rows it changed.
    + fn run_args(args: local &[Value]) uint !Error
    // Executes the prepared statement once for each positional argument row in `rows` and returns the total `affected_rows` across all executions.
    + fn run_batch(rows: local &[Array[Value]]) uint !Error
    // Executes the prepared statement once for each named parameter map in `rows` and returns the total `affected_rows` across all executions.
    + fn run_batch_named(rows: local &[Map[?Value]]) uint !Error
    // Zero-allocation fast path: runs the statement using the reusable bind slots and returns how many rows it changed.
    + fn run_bound() uint !Error
    // Streams all bytes from `reader` into parameter `param_index` via `COM_STMT_SEND_LONG_DATA` in chunks of `chunk_size` bytes (default 64 KiB) and returns the total bytes sent.
    + fn send_long_data(param_index: uint, reader: Reader, chunk_size: uint (65536)) uint !Error
    // Streams one chunk of bytes for parameter `param_index` using `COM_STMT_SEND_LONG_DATA` (`0x18`). May be called repeatedly before `query_bound` / `run_bound` (or `query_args` / `run_args`) so multi-megabyte BLOB/TEXT values do not need to be buffered in full.
    + fn send_long_data_chunk(param_index: uint, data: local &[u8]) void !Error
    // Configures server-side cursor fetching (`rows == 0` disables cursor mode).
    + fn set_fetch_size(rows: uint) void
}
```

### Statement

A statement prepared once on the server and run as often as needed, made by
`Connection.prepare` (named `:name` placeholders) or `Connection.prepare_positional`
(positional `?` placeholders).

For maximum throughput, reuse typed bind slots (`bind_int`, `bind_string`, `bind_bytes`,
`query_bound`, `run_bound`) or positional slices (`query_args`, `run_args`) alongside
`Connection.fetch_row_view()`. For convenience, use `query(.{ "name" => value })` and
`run(.{ "name" => value })`.

`close` releases the statement on the server; closing the connection releases them all.

```valk
let insert = con.prepare("INSERT INTO users (name, age) VALUES (:name, :age)") ! panic("%{E.message}")
defer insert.close()
each people as person {
    insert.run(.{ "name" => person.name, "age" => person.age }) ! panic("%{E.message}")
}
```

#### closed

Whether this statement has been closed.

#### fetch_size

Server-side cursor batch size (`0` streams all rows eagerly; `> 0` opens
`CURSOR_TYPE_READ_ONLY` and fetches this many rows per `COM_STMT_FETCH` round-trip).

#### sql

The SQL the statement was prepared from.

#### bind_bool

Sets parameter `index` (0-based) to a boolean (`1` or `0`) in place without allocating.

#### bind_bytes

Sets parameter `index` (0-based) to binary bytes (`BLOB`).

#### bind_float

Sets parameter `index` (0-based) to a 64-bit float in place without allocating.

#### bind_int

Sets parameter `index` (0-based) to a signed 64-bit integer in place without allocating.

#### bind_null

Sets parameter `index` (0-based) to `NULL` in place without allocating.

#### bind_string

Sets parameter `index` (0-based) to a text string in place.

#### bind_uint

Sets parameter `index` (0-based) to an unsigned 64-bit integer in place without allocating.

#### close

Releases the statement on the server. Running it afterwards throws.

#### column_count

Number of result columns reported by the server when this statement was prepared.

#### column_names

Returns a copy of the column names reported when this statement was prepared.

#### each_row

Runs the statement with named `values` and streams each row as a zero-copy `RowView`
to `handler`, returning the number of rows visited.

#### each_row_args

Runs the statement with positional `args` and streams each row as a zero-copy `RowView`
to `handler`, returning the number of rows visited.

#### each_row_bound

Runs the statement with its reusable bind slots and streams each row as a zero-copy
`RowView` to `handler`, returning the number of rows visited.

#### param_count

Number of parameter placeholders (`?` or `:name`) expected by this statement.

#### query

Runs the statement with `values` bound to its `:name` placeholders. Rows, if any, are
read with `fetch_row`, `fetch_row_view`, or `fetch_all` of the connection.

Every placeholder needs a value; a name without one throws.

#### query_args

High-performance fast path: runs the statement with positional `args` in placeholder
order, avoiding `Map[?Value]` allocation and name lookups.

#### query_bound

Zero-allocation fast path: runs the statement using the values currently stored in the
statement's reusable bind slots (`bind_int`, `bind_string`, `bind_bytes`, `send_long_data`, ...).

#### reset

Resets the statement on the server (`COM_STMT_RESET`), clearing any buffered
`COM_STMT_SEND_LONG_DATA` payloads and closing any open cursor, and resets local bind slots.

#### reset_binds

Resets all reusable bind slots to `NULL` and clears any pending long-data flags.

#### run

Runs the statement and returns how many rows it changed. `last_inserted_id` of the
connection holds the id an insert wrote.

#### run_args

High-performance fast path: runs the statement with positional `args` and returns how
many rows it changed.

#### run_batch

Executes the prepared statement once for each positional argument row in `rows` and
returns the total `affected_rows` across all executions.

#### run_batch_named

Executes the prepared statement once for each named parameter map in `rows` and
returns the total `affected_rows` across all executions.

#### run_bound

Zero-allocation fast path: runs the statement using the reusable bind slots and returns
how many rows it changed.

#### send_long_data

Streams all bytes from `reader` into parameter `param_index` via `COM_STMT_SEND_LONG_DATA`
in chunks of `chunk_size` bytes (default 64 KiB) and returns the total bytes sent.

#### send_long_data_chunk

Streams one chunk of bytes for parameter `param_index` using `COM_STMT_SEND_LONG_DATA`
(`0x18`). May be called repeatedly before `query_bound` / `run_bound` (or `query_args` /
`run_args`) so multi-megabyte BLOB/TEXT values do not need to be buffered in full.

#### set_fetch_size

Configures server-side cursor fetching (`rows == 0` disables cursor mode).

```js
// Options for opening a transaction via `Connection.begin_with` or `Connection.with_transaction`.
+ struct TxOptions {
    // Requests a consistent snapshot immediately (`WITH CONSISTENT SNAPSHOT`).
    + consistent_snapshot: bool
    // Isolation level for this transaction (`default` keeps the session default).
    + isolation: IsolationLevel
    // Opens a read-only transaction (`START TRANSACTION READ ONLY`).
    + read_only: bool
}
```

### TxOptions

Options for opening a transaction via `Connection.begin_with` or `Connection.with_transaction`.

#### consistent_snapshot

Requests a consistent snapshot immediately (`WITH CONSISTENT SNAPSHOT`).

#### isolation

Isolation level for this transaction (`default` keeps the session default).

#### read_only

Opens a read-only transaction (`START TRANSACTION READ ONLY`).

```js
// A dynamically typed SQL value used for query parameters and fetched cells.
+ class Value {
    // Returns a binary/BLOB `Value` copied from `data` (preserving embedded NUL bytes).
    + static fn bytes(data: local &[u8]) Value
    // Returns whether the value holds an array of values for `IN (:ids)` expansion.
    + fn is_array() bool
    // Returns whether the value holds raw binary bytes.
    + fn is_bytes() bool
    // Returns whether the value holds a floating-point number.
    + fn is_float() bool
    // Returns whether the value holds a signed integer.
    + fn is_int() bool
    // Returns whether the value is `NULL`.
    + fn is_null() bool
    // Returns whether the value holds text.
    + fn is_string() bool
    // Returns whether the value holds an unsigned 64-bit integer.
    + fn is_uint() bool
    // Returns a `NULL` value.
    + static fn null() Value
    // Returns a boolean `Value` (encoded as integer `1` or `0` for MySQL).
    + static fn of_bool(v: bool) Value
    // Returns a floating-point `Value`.
    + static fn of_float(v: float) Value
    // Returns a signed integer `Value`.
    + static fn of_int(v: int) Value
    // Returns a text string `Value`.
    + static fn of_string(v: String) Value
    // Returns an unsigned 64-bit integer `Value` (sent with MySQL's unsigned flag in prepared statements).
    + static fn of_uint(v: uint) Value
    // Converts the value to a `bool` (`1` or `"true"` / `"1"` is true).
    + fn to_bool() bool
    // Like `to_bool`, but returns `null` when the value is `NULL`.
    + fn to_bool_or_null() ?bool
    // Returns the raw bytes of the value (for strings/bytes without copying; numbers formatted as text).
    + fn to_bytes() &[u8]
    // Like `to_bytes`, but returns `null` when the value is `NULL`.
    + fn to_bytes_or_null() ?&[u8]
    // Converts the value to a `float` (returns 0 on NULL or non-numeric text).
    + fn to_float() float
    // Like `to_float`, but returns `null` when the value is `NULL`.
    + fn to_float_or_null() ?float
    // Converts the value to a signed `int` (returns 0 on NULL or non-numeric text).
    + fn to_int() int
    // Like `to_int`, but returns `null` when the value is `NULL`.
    + fn to_int_or_null() ?int
    // Decodes a string/bytes value as JSON, or wraps numbers in a `json.Value`.
    + fn to_json() Value
    // Like `to_json`, but returns `null` when the value is `NULL`.
    + fn to_json_or_null() ?(Value)
    // Converts the value to a `String`.
    + fn to_string() String
    // Like `to_string`, but returns `null` when the value is `NULL`.
    + fn to_string_or_null() ?String
    // Converts the value to an unsigned `uint` (returns 0 on NULL, negative int, or non-numeric text).
    + fn to_uint() uint
    // Like `to_uint`, but returns `null` when the value is `NULL`.
    + fn to_uint_or_null() ?uint
}
```

### Value

A dynamically typed SQL value used for query parameters and fetched cells.

#### bytes

Returns a binary/BLOB `Value` copied from `data` (preserving embedded NUL bytes).

#### is_array

Returns whether the value holds an array of values for `IN (:ids)` expansion.

#### is_bytes

Returns whether the value holds raw binary bytes.

#### is_float

Returns whether the value holds a floating-point number.

#### is_int

Returns whether the value holds a signed integer.

#### is_null

Returns whether the value is `NULL`.

#### is_string

Returns whether the value holds text.

#### is_uint

Returns whether the value holds an unsigned 64-bit integer.

#### null

Returns a `NULL` value.

#### of_bool

Returns a boolean `Value` (encoded as integer `1` or `0` for MySQL).

#### of_float

Returns a floating-point `Value`.

#### of_int

Returns a signed integer `Value`.

#### of_string

Returns a text string `Value`.

#### of_uint

Returns an unsigned 64-bit integer `Value` (sent with MySQL's unsigned flag in prepared statements).

#### to_bool

Converts the value to a `bool` (`1` or `"true"` / `"1"` is true).

#### to_bool_or_null

Like `to_bool`, but returns `null` when the value is `NULL`.

#### to_bytes

Returns the raw bytes of the value (for strings/bytes without copying; numbers formatted as text).

#### to_bytes_or_null

Like `to_bytes`, but returns `null` when the value is `NULL`.

#### to_float

Converts the value to a `float` (returns 0 on NULL or non-numeric text).

#### to_float_or_null

Like `to_float`, but returns `null` when the value is `NULL`.

#### to_int

Converts the value to a signed `int` (returns 0 on NULL or non-numeric text).

#### to_int_or_null

Like `to_int`, but returns `null` when the value is `NULL`.

#### to_json

Decodes a string/bytes value as JSON, or wraps numbers in a `json.Value`.

#### to_json_or_null

Like `to_json`, but returns `null` when the value is `NULL`.

#### to_string

Converts the value to a `String`.

#### to_string_or_null

Like `to_string`, but returns `null` when the value is `NULL`.

#### to_uint

Converts the value to an unsigned `uint` (returns 0 on NULL, negative int, or non-numeric text).

#### to_uint_or_null

Like `to_uint`, but returns `null` when the value is `NULL`.
