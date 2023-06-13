# `docker:mysql:reconstruct-db` #

### Description ###

Reconstruct a DB container from the metadata file, and push it to the registry.

See [Gitlab pipeline to build images](https://github.com/DefaultValue/dockerizer_for_php/wiki/3.-Gitlab-pipeline-to-build-images)

### Usage ###

Example usage:

```shell
php bin/dockerizer docker:mysql:reconstruct-db
```

All the stuff is based on the environment variables from the pipeline configuration or the ones passed in the
pipeline trigger request.

### Command options ###

- `--test-mode` (optional): Enable test mode. Default: `false`.
- `-m` (`--metadata`, optional): Metadata file content (for test only).

In the test mode this command will:
- Use the DB dump in `<project_root>/var/tmp/database.sql.gz`. You must place it there manually.
- Will not interact with the Docker registry.

### How it works ###

See [Gitlab pipeline to build images](https://github.com/DefaultValue/dockerizer_for_php/wiki/3.-Gitlab-pipeline-to-build-images)

### Required environment variables ###

See [Gitlab pipeline to build images](https://github.com/DefaultValue/dockerizer_for_php/wiki/3.-Gitlab-pipeline-to-build-images)