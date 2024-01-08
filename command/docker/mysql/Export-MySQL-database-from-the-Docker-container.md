# `docker:mysql:export-db` #

### Description ###

Dump database from the MySQL Docker container.

### Usage ###

Example usage:

```shell
php bin/dockerizer docker:mysql:export-db -c <container>
```

Advanced usage with aliases:

```shell
# Export a global variable containing the path to your projects root directory
export DOCKERIZER_PROJECTS_ROOT_DIR=${HOME}/misc/apps/
# Alias to run Dockerizer from any directory
alias DOCKERIZER='php -d xdebug.start_with_request=trigger ${DOCKERIZER_PROJECTS_ROOT_DIR}dockerizer_for_php/bin/dockerizer'
# Run `EXPORTDB -e -a` to export create a compressed dump of a MySQL database.
# You should be in the directory containing `docker-compose.yaml` file.
alias EXPORTDB='DOCKERIZER docker:mysql:export-db -c $(DOCKERIZER composition:get-container-name mysql)'
```

### Command options ###

- `-c` (`--container`, required): Container name or ID.
- `-e` (`--exec`, flag): Create a dump instead of returning respective commands.
- `-a` (`--archive`, flag): Archive dump with `gzip`.

### How it works ###

By default, this command will return a dump command instead of executing it. To execute the dump command,
use the `-e` (`--exec`) option.

Dump is saved to the current directory. Dump name includes DB name, date and time for easier file identification. For example: `db_name_Y-m-d_H-i-s.sql`

The command will remove `DEFINER` from the dump automatically. Thus, you can safely import dumps to different servers
that have other credentials and connection permissions.

### Required environment variables ###

Inside a Docker container:  `MYSQL_USER`/`MYSQL_PASSWORD`/`MYSQL_DATABASE` or respective MariaDB environment variables.