# Apache Cassandra for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Apache Cassandra](https://github.com/apache/cassandra)
— a distributed NoSQL wide-column database —
for TerraMaster NAS devices running TOS 7.0+.

Single container running as a single node: no
replication or redundancy, and it cannot join a
cluster. Data stays in the app folder; no external
database is needed. There is no web interface:
connect with a CQL client or driver on the CQL
native port. Authentication is disabled and the
protocol is unencrypted, so anyone who can reach
the port has full read/write/delete access.
Packaged from the official Docker Hub image,
`cassandra:5.0.9` (amd64 + arm64).

## License

Apache Cassandra is released under the
**Apache-2.0** license; see `upstream-LICENSE.txt`.

## First run

WARNING: use it only on a trusted LAN and never
expose it to the internet. It is a Java application
with high memory use (heap capped at 1 GB). The
first download is about 168 MB.

## Package contents

The submitted package (`cassandra-fe2131art.tar.gz`,
one per architecture) contains `config.ini`,
`docker-compose.yml`, `cassandra-fe2131art.lang`
and `cassandra-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.
