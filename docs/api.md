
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

```js
// The rows of one query (implements both `sql.Rows` and `sql.ColumnarRows`), populated directly from the zero-copy `RowView` scanner.
+ class SqlRows is Rows, ColumnarRows {
    + fn close() void
    + fn column_names() Array[String]
    + fn next(row: Map[Value]) bool !Error
    + fn next_values(out: Array[Value]) bool !Error
}
```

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
