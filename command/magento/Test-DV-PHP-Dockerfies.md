# `magento:test-dockerfiles` #

Ensure Docker PHP images can be assembled and serve Magento as expected.

### Deprecation notice ###

This command is deprecated and will be removed in the future. It does the same as `magento:test-templates` but uses
Dockerfiles instead of pre-built images. Build images locally and use `magento:test-templates` instead.

### Description ###

Internal use only!

This command tests Dockerfiles by installing Magento with custom Dockerfiles which we develop and support
(currently these are PHP 7.4+ images). Development Dockerfile is still built based on the production DockerHub image!

This command extends [magento:test-templates](https://github.com/DefaultValue/dockerizer_for_php/wiki/Test-Magento-templates)
and calls all its functionality under the hood. There are only two differences:

1. While compiling a composition, this command replaces PHP images with Dockerfiles located in the `${DOCKERIZER_PROJECTS_ROOT_DIR}docker_infrastructure/templates/php/` (see `/src/Docker/Compose/Composition/PostCompilation/Modifier/TestDockerfile.php`).
2. A list of magento version, templates and software is limited to just a several variations (see `$hardcodedInstallationParameters` array in the command if you ever need this).

### Usage ###

```shell
php bin/dockerizer magento:test-dockerfiles
```

See [magento:test-templates](https://github.com/DefaultValue/dockerizer_for_php/wiki/Test-Magento-templates) for more details.