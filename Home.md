The following instructions apply to not-yet-released [v2](https://github.com/cbandy/travis-oracle/milestones/v2.0.0).

It is also possible to download and install [Instant Client][].

```yaml
- ORACLE_COOKIE=ic_linuxx8664
```

[Instant Client]: http://www.oracle.com/technetwork/database/features/instant-client/index.html

### Instant Client 12.1.0.2.0 Basic + SDK

```yaml
- ORACLE_FILE='instantclient/121020/oracle-instantclient12.1-basic-12.1.0.2.0-1.x86_64.rpm' download.sh
- ORACLE_FILE='instantclient/121020/oracle-instantclient12.1-devel-12.1.0.2.0-1.x86_64.rpm' download.sh
- sudo apt-get -qq install libaio1 rpm
- sudo rpm --install --nodeps oracle-instantclient12.1-*.rpm
```

Libraries and header files are in `/usr/lib/oracle/12.1/client64/lib/` and `/usr/include/oracle/12.1/client64/`, respectively.