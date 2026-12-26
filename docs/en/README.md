<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# mysql

**A client for MySQL and MariaDB databases**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

A client that speaks the MySQL protocol itself, written entirely in SultanC, so it needs no other library on the computer. Every name of its interface exists in Arabic and in English.

## Features

- Connections over TCP and Unix sockets, and over TLS 1.3 with checks of the server's certificate and name
- Sign-in with `caching_sha2_password`, `mysql_native_password`, `sha256_password`, `client_ed25519`, `parsec` and `mysql_clear_password`
- Text statements, and prepared statements with their values kept apart, with a cache for repeated ones
- Results read whole, or row by row when they are large
- Transactions with isolation levels, and a connection pool that threads share
- Stored procedures, multiple results, and loading of the local files that are allowed
- zlib compression of the traffic, and time limits for connecting and for reading and writing

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add mysql
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `mysql.connection` | `ماي_إس_كيو_إل.اتصال` | Opening and closing a connection, and sending statements |
| `mysql.option` | `ماي_إس_كيو_إل.خيارات` | Connection options, from the program or from a URL |
| `mysql.result` | `ماي_إس_كيو_إل.نتائج` | Rows, and what the server reports about a statement |
| `mysql.column` | `ماي_إس_كيو_إل.عمود` | Names, types and attributes of columns |
| `mysql.value` | `ماي_إس_كيو_إل.قيمة` | Values sent and read, dates and times among them |
| `mysql.statement` | `ماي_إس_كيو_إل.جمل_محضرة` | Prepared statements |
| `mysql.transaction` | `ماي_إس_كيو_إل.معاملات` | Transactions and isolation levels |
| `mysql.pool` | `ماي_إس_كيو_إل.مجمع` | The connection pool |
| `mysql.error` | `ماي_إس_كيو_إل.أخطاء` | Errors of the connection and of the server |
| `mysql.authentication` | `ماي_إس_كيو_إل.استيثاق` | Sign-in plugins |
| `mysql.rsa_oaep` | `ماي_إس_كيو_إل.آر_إس_إيه_أو_إيه_إي_بي` | Encryption of the password under the server's key |
| `mysql.transport` | `ماي_إس_كيو_إل.ناقل` | Sockets and TLS connections |
| `mysql.packet` | `ماي_إس_كيو_إل.حزم` | The protocol's packets and their compression |
| `mysql.wire` | `ماي_إس_كيو_إل.ترميز` | Reading and writing the fields of packets |

## Notes

- TLS is used by default when the server offers it, without a check of its certificate. The TLS option asks for the checks.
- A server that supports only TLS 1.2 or older, such as MySQL 5.7, is reached with TLS turned off.
- Text is exchanged as UTF-8, in the character set `utf8mb4`.
- Tested with MySQL 8.0 and 9.7, and MariaDB 10.11 and 11.8.

## Dependencies

Installed automatically: [bigint](https://github.com/supax0/bigint), [checksum](https://github.com/supax0/checksum), [compression](https://github.com/supax0/compression), [crypto](https://github.com/supax0/crypto), [data_encoding](https://github.com/supax0/data_encoding), [tls](https://github.com/supax0/tls), [uri](https://github.com/supax0/uri)

## License

[MIT](../../LICENSE)
