# Upgrade from 3.1 to 3.2 #

System requirements:
- PHP 8.0.2, 8.1.x, 8.2.x
- PHP extensions: json, pcntl, pdo, pdo_mysql, posix, simplexml, fileinfo, zip
- Docker. Tested with Docker version 20.10.21. Docker Desktop is not supported (network mode `host` required)

### 1. Update shell environment ###

Update your `~/.bash_aliases` (for example, run `subl ~/.bash_aliases`) or another respective file to contain
the following environment variables (change paths if needed):

```shell
export DOCKERIZER_PROJECTS_ROOT_DIR=${HOME}/misc/apps/
export DOCKERIZER_SSL_CERTIFICATES_DIR=${HOME}/misc/certs/
# Deprecated. Keeping this for compatibility with old Docker composition. Will be removed in the 3.3 version
export SSL_CERTIFICATES_DIR=$DOCKERIZER_SSL_CERTIFICATES_DIR
```

Remove old variable `PROJECTS_ROOT_DIR`.

Update you [Bash aliases](https://github.com/DefaultValue/dockerizer_for_php/wiki/Bash-aliases).

Run `source ~/.bashrc` in all opened terminal windows to apply changes. Alternatively, you can restart your computer.

### 2. Upgrade Dockerizer ###

```shell
# Navigate to the Dockerizer directory
cd "${DOCKERIZER_PROJECTS_ROOT_DIR}"dockerizer_for_php/
# Use `git checkout 3.2` if you don't want to upgrade to the latest version
git pull origin master
# You can upgrade PHP based on https://github.com/DefaultValue/ubuntu_post_install_scripts/
composer install
```

### 3. Shut down deprecated infrastructure composition ###

Shared MySQL containers are deprecated since the Dockerizer 3 release. Now we're completely removing them.
**Dump all databases that you still need before proceeding.**

```shell
# Shutdown deprecated containers
cd "${DOCKERIZER_PROJECTS_ROOT_DIR}"docker_infrastructure/local_infrastructure/
docker-compose down --volumes

# Initialize new Traefik container
cd "${DOCKERIZER_PROJECTS_ROOT_DIR}"
mkdir ./traefik-reverse-proxy/
cd ./traefik-reverse-proxy/
php "${DOCKERIZER_PROJECTS_ROOT_DIR}dockerizer_for_php/bin/dockerizer" composition:build-from-template --template=traefik
mv ./.dockerizer/reverse-proxy/* ./
rm -rf ./.dockerizer/
docker-compose up -d
# At this point Traefik must be available: http://traefik.docker.local/

# Move SSL certificates configuration to the new directory
mv "${DOCKERIZER_PROJECTS_ROOT_DIR}"docker_infrastructure/local_infrastructure/configuration/certificates.toml ./traefik/configuration/certificates.toml
cat ./traefik/configuration/certificates.toml

# Configure DOCKERIZER_TRAEFIK_SSL_CONFIGURATION_FILE
printf '\nDOCKERIZER_TRAEFIK_SSL_CONFIGURATION_FILE=%straefik-reverse-proxy/traefik/configuration/certificates.toml' "${DOCKERIZER_PROJECTS_ROOT_DIR}" >> ${DOCKERIZER_PROJECTS_ROOT_DIR}dockerizer_for_php/.env.local
# Manually remove deprecated variable `TRAEFIK_SSL_CONFIGURATION_FILE` from the `.env.local` file in the Dockerizer root directory
subl "${DOCKERIZER_PROJECTS_ROOT_DIR}"dockerizer_for_php/.env.local

# You can now remove the deprecated infrastructure project
rm -rf "${DOCKERIZER_PROJECTS_ROOT_DIR}"docker_infrastructure/
```

### Optional: update all Docker images ###

We highly recommend updating all images to the latest versions. The easiest way to do this is to shut down all compositions
and run `docker image prune -a` command. This will remove all unused (and thus just all) images. Fresh images will be
downloaded when you start the compositions again.

Note that only data volumes will be preserved. Any changes made inside the images will be lost.

# After upgrade #

IMPORTANT! You can leave existing compositions as is. They will work, but you won't be able to use the new features
related to databases. Remember that future upgrade will anyway require you to update your compositions.

### Easier approach: Generate compositions again ###

**We recommend to generate compositions once again with the new version of Dockerizer.** This is safer and easier.
You can also generate a new composition alongside the old one and compare them to know the difference.

```shell
# 1. Navigate to your project root
cd "${DOCKERIZER_PROJECTS_ROOT_DIR}"<project_directory>/
# 2. Dump the database if you need. Don't do this inside the composition directory! It will be removed later.
# Single quotes in bash are escaped as '"'"' (single-double-single-double-single)
docker exec <container> mysqldump -u<user> -p<password> <database> --routines --events --triggers --no-tablespaces --insert-ignore --skip-lock-tables | sed 's/DEFINER=[^*]*\*/\*/g' | gzip > dump.sql.gz
# 3. Stop existing composition and remove volumes
cd ./dockerizer/<composition_directory>/
docker-compose -f docker-compose.yaml -f docker-compose-dev-tools.yaml down --volumes
# 4. Generate new composition with the new version of Dockerizer from the project root
# Remember to add `--with-environment=<env>` option not to overwrite the default `prod` composition.
cd ./../../
php "${DOCKERIZER_PROJECTS_ROOT_DIR}"dockerizer_for_php/bin/dockerizer composition:build-from-template --with-environment=<env> -f
# 5. Ensure all customizations (if any) are present in the new composition. These can be additional services, custom Dockerfiles, etc.
# 6. Enter the correct MySQL DB name, user, and password for MySQL and PHPMyAdmin services.
# Remember that single quotes (`'`), double quotes (`"`), and backslash (`\`) in the password are not supported!
# Replace `$` with `$$` in the YAML files.
cd ./dockerizer/<composition_directory>/
subl ./../../app/etc/env.php docker-compose.yaml docker-compose-dev-tools.yaml
# 7. Start the composition and ensure it works as expected
docker-compose -f docker-compose.yaml -f docker-compose-dev-tools.yaml up -d --force-recreate
# Check MySQL logs and ensure that DB and user were created
docker logs <container> | grep 'Entrypoint'
docker exec -it <container> mysql -u<user> -p
# 8. Import database
cd ./../../
php "${DOCKERIZER_PROJECTS_ROOT_DIR}"dockerizer_for_php/bin/dockerizer docker:mysql:import-db dump.sql.gz -c <container> -f
```

*Tip for Magento developers.* We strongly recommend using `--with-environment=<env>` and keeping its value the same
as `env.*.php` file name. We will add a new command to run the instance locally quickly. To do that, we need
the environment name to match the file name. This will allow us to run the instance with a single command
without any questions to the user.

### Another approach: Update existing compositions ###

To have the full power of the new version and be ready for the next upgrade, you need to do the following:
1. Replace `SSL_CERTIFICATES_DIR` with `DOCKERIZER_SSL_CERTIFICATES_DIR` in the existing compositions.
2. Update MyQL and PHPMyAdmin container configuration:
```yaml
services:
  mysql:
    environment:
      MYSQL_RANDOM_ROOT_PASSWORD: 1
      MYSQL_DATABASE: magento_db
      MYSQL_USER: magento_user
      MYSQL_PASSWORD: 'password'

  phpmyadmin:
    environment:
      PMA_HOSTS: mysql
      PMA_USER: magento_user
      PMA_PASSWORD: 'password'
      PMA_ABSOLUTE_URI: 'http://pma-prod-example.local/'
```

Use `MYSQL_` prefix for the following containers:
- `mysql` - any version
- `mariadb` - 10.1.x

Use `MARIADB_` prefix for the following containers:
- `mariadb` - 10.2 and later
- `bitnami/mariadb` - 10.1 and later

Optionally, add network aliases to the SSL termination web server in your compositions (Nginx or Apache):
```yaml
version: '3.7'
services:
  nginx-proxy:
    container_name: example.local-prod
    image: 'nginx:latest'
    restart: always
    networks:
      default:
        aliases:
          - example.local
          - www.example.local
```
And remove `extra_hosts` directives except this one: `host.docker.internal:host-gateway` (used for xDebug).