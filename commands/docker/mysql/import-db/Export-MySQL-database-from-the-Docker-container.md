**Command**: `docker:mysql:export-db`

### Description ###

Dump database from the MySQL Docker container.

### Usage ###

Example usage:

```shell
php bin/dockerizer docker:mysql:connect -c <container>
```

Options:
- `-c` (`--container`, required): container name or ID.
- `-e` (`--exec`, optional): connect instead of returning a connection string.

### How it works ###

By default, this command will return a dump command instead of executing it. To execute the dump command,
use the `-e` (`--exec`) option.

Dump is saved to the current directory. Dump name includes DB name, date and time for easier file identification. For example: `db_name_Y-m-d_H-i-s.sql`

The command will remove `DEFINER` from the dump automatically. Thus, you can safely import dumps to different servers
that have other credentials and connection permissions.

### Required environment variables ###

Inside a Docker container:  `MYSQL_USER`/`MYSQL_PASSWORD`/`MYSQL_DATABASE` or respective MariaDB environment variables.