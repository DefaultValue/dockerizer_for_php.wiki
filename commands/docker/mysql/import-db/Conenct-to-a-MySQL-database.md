**Command**: `docker:mysql:connect`

### Description ###

Connect to a MySQL database or return a connection string. Returns approximate connection string on failure.

### Usage ###

Example usage:

```shell

```shell
php bin/dockerizer docker:mysql:connect -c <container>
```

Options:
- `-c` (`--container`, required): container name or ID.
- `-f` (`--force`, optional): connect instead of returning a connection string.

### Required environment variables ###

Inside a Docker container:  `MYSQL_USER`/`MYSQL_PASSWORD`/`MYSQL_DATABASE` or respective MariaDB environment variables.