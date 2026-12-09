# Apache Kvrocks for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Apache Kvrocks](https://github.com/apache/kvrocks)
— a persistent key/value database on RocksDB,
Redis-protocol compatible — for TerraMaster NAS
devices running TOS 7.0+.

Single container; data stays in the app folder, no
external database, and a minimal `kvrocks.conf` is
created on first start. There is no web interface:
use a Redis client. A random password is generated
on first start and saved as `.password` in the app
folder (`requirepass`); use AUTH and keep it
private. Not every Redis feature is supported.
Packaged from the official Docker Hub image,
`apache/kvrocks:2.13.0` (amd64 + arm64).

## License

Apache Kvrocks is released under the **Apache-2.0**
license; see `upstream-LICENSE.txt`.

## First run

WARNING: the protocol is unencrypted, so use it
only on a trusted LAN and never expose it to the
internet. The first download is about 65 MB.

## Package contents

The submitted package (`kvrocks-fe2131art.tar.gz`,
one per architecture) contains `config.ini`,
`docker-compose.yml`, `kvrocks-fe2131art.lang` and
`kvrocks-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.
