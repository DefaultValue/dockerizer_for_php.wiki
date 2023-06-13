# `docker:mysql:generate-metadata` #

### Description ###

Generate DB metadata file for a given container. This metadata can be used to reconstruct the same container.
Metadata includes:
- Original vendor image name (`mysql`, `bitnami/mariadb:10.3`, etc.).
- All environment variables from the running container (thus, they include DB name, username, password, etc.).
- Mount destination of the `my.cnf` file. We need it because it differs between images.
- Actually, a `my.cnf` file content.
- Target image name to identify where to store the dump.

Supported MySQL images are:
- `mysql`
- `mariadb`
- `bitnami/mariadb`
- Other images based on the above ones

Check for more information: [Building MySQL images with DB: how it works](https://github.com/DefaultValue/dockerizer_for_php/wiki/1.-Building-MySQL-images-with-DB)

### Usage ###

Example usage:

```shell
php bin/dockerizer docker:mysql:generate-metadata <container_name>
```

### Command arguments ###

- `<container_name>` (first argument): MySQL container name.
- `--target-image` (optional): target image name. If not specified, the command will ask for it interactively.

There are several ways to supply Docker image name:
- Explicitly pass is via the `--target-image` option
- Declare it as a Docker container label `com.default-value.docker.registry.target-image`
- Enter it manually when asked (interactive mode only)

We recommend adding the environment name as a target image suffix, for example:
`my-docker-registry.com:5000/namespace/repository/database-dev`. E.g., add `-dev`, `-staging`, `-prod`
to make distinguishing DBs easier.

### Required environment variables ###

Inside a Docker container:  `MYSQL_USER`/`MYSQL_PASSWORD`/`MYSQL_DATABASE` or respective MariaDB environment variables.
Without them, it will be impossible to generate a new image with the proper credentials.
