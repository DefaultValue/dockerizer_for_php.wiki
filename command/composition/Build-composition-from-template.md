# `composition:build-from-template` #

### Description ###

Build a Docker composition from a template that describes the composition services and their configuration.

### Usage ###

Example usage:

```shell
php ~/misc/apps/dockerizer_for_php/bin/dockerizer composition:build-from-template \
    --template=magento_2.4.6_nginx_varnish_apache \
    --domains='awesome-project.com www.awesome-project.com' \
    --required-services='php_8_2_apache,mariadb_10_6_persistent' \
    --with-environment=prod \
    --with-mysql_database=awesome_project_db \
    --with-mysql_user=awesome_project_user \
    --with-mysql_random_password='q1w2E#R$' \
    -n
```

The result is stored to: `<current_directory>/.dockerizer/awesome-project.com-prod/`. Use `--with-environment` option
to generate and share environment-specific compositions for your project.

In the nearest version, templates will be extracted into the separate repository. You'll be able to add and manager your own templates.

### Command options ###

- `--path` (optional): set the path to the project root directory. Default: `getcwd()`.
- `--dump` (options): write the result files to the filesystem. Default: `true`. Is used internally by the `magento:setup` command. Dry run mode may be added later.
- `--domains` (required): a list of project domains. For now, it is required even for the CLI compositions. Maybe this will be changed in the future.
- `--template` (required): a template name. Check available templates here: Check available templates here: [composition templates](https://github.com/DefaultValue/dockerizer_for_php/tree/master/templates/vendor/defaultvalue/dockerizer-templates/composition).
- `--required-services` (optional): a list of required services.
- `--optional-services` (optional): a list of optional services.
- `-f` (`--force`, optional): force the command to stop and delete existing files if any.

You can enter `templates`, `domains`, `required-services`, `optional-services` in the interactive mode.

The command will select a service automatically if there is only one option available. For example, if some Magento
version supports only one Elasticsearch version, the command will select it automatically. If there are multiple options,
the command will ask you to select one.

### How it works ###

Docker compose service configurations (Apache, Nginx, MySQL, etc.) are stored in `/templates/vendor/**/service/`
directory, one file per service. These files contain `{{parameters}}` that are replaced with the actual values.

Composition templates are stored in `/templates/vendor/**/composition/` directory. They describe which services can be
used together, and default `{{parameter}}` values. You can override these values with the command options like
`--with-parameter=new_value`. For example, this way you can change the MySQL version or the web root directory.
This is especially useful for automation when there is no need, and way to ask the user for the values or edit files manually.

As a result, your composition consists of the following files:
- `docker-compose.yml` - the main composition file.
- `docker-compose-dev-tools.yml` - composition file with development tools.
- All files mounted to the container. For example, Apache service mounts a virtual host file (see `/templates/vendor/defaultvalue/dockerizer-templates/service/php/apache/virtual-host.conf`), or Varnish mounts a VCL file.

Every service may be configured for a specific platform. This is why there are, for example:
- `magento*` templates for Magento 2 and `dv_varnish_magento` service configured for Magento 2 and mounting its VCL file.
- `shopware*` templates for Shopware 5/6 and `dv_varnish_shopware_6*` services configured for Shopware 6 and mounting a different VCL file.

The directory `/templates/vendor/**/dev-tools/` contains services that extend or modify the main composition. For example,
`/templates/vendor/defaultvalue/dockerizer-templates/dev_tools/phpmyadmin.yaml` adds phpMyAdmin to your composition. This
way, you can configure your own set of development tools specially for your compositions and services.

This is a production-like composition: `docker-compose -f docker-compose.yaml up -d`. It works better for CI/CD, for QA, etc.

Running the same with development tools like xDebug and phpMyAdmin: `docker-compose -f docker-compose.yaml -f docker-compose-dev-tools.yaml up -d --force-recreate`.

### Required environment variables ###

- `SSL_CERTIFICATES_DIR` in the `docker-compose.yaml` - the directory where SSL certificates are stored.