# Upgrade from 3.1 to 3.2 #

System requirements:
- PHP 8.0.2, 8.1.x, 8.2.x
- PHP extensions: json, pcntl, pdo, pdo_mysql, posix, simplexml, fileinfo, zip
- Docker. Tested with Docker version 20.10.21. Docker Desktop is not supported (network mode `host` required)

### 1. Upgrade OS software if needed ###

See `Appendix A: Software upgrade script`

### 2. Update shell environment ###

Update your `~/.bash_aliases` (for example, run `subl ~/.bash_aliases`) or another respective file to contain
the following environment variables (change paths if needed):

```shell
export DOCKERIZER_PROJECTS_ROOT_DIR=${HOME}/misc/apps/
export DOCKERIZER_SSL_CERTIFICATES_DIR=${HOME}/misc/certs/
# Deprecated. Keeping this for compatibility with old Docker composition. Will be removed in the 3.3 version
export SSL_CERTIFICATES_DIR=$DOCKERIZER_SSL_CERTIFICATES_DIR
```

Remove the old variable `PROJECTS_ROOT_DIR`.

It is better to review and update all [Bash aliases](https://github.com/DefaultValue/dockerizer_for_php/wiki/Bash-aliases).

Run `source ~/.bashrc` in all opened terminal windows to apply changes. Alternatively, you can restart your computer.

### 3. Upgrade Dockerizer ###

```shell
# Navigate to the Dockerizer directory
cd "${DOCKERIZER_PROJECTS_ROOT_DIR}"dockerizer_for_php/
git reset --hard HEAD
git checkout master
git pull origin master --no-rebase
# You can upgrade PHP based on https://github.com/DefaultValue/ubuntu_post_install_scripts/
composer install
```

### 4. Shut down deprecated infrastructure composition ###

Shared MySQL containers have been deprecated since the Dockerizer 3 release. Now we're completely removing them.

**Dump all databases that you still need (if any)**:

```shell
# Single quotes in bash are escaped as '"'"' (single-double-single-double-single)
docker exec <container> mysqldump -u<user> -p'<password>' <database> \
    --routines --events --triggers --no-tablespaces --insert-ignore --skip-lock-tables \
    | sed 's/DEFINER=[^*]*\*/\*/g' > <database>.sql
```

Replace the deprecated infrastructure with the new one containing just Traefik reverse proxy:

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
# At this point, Traefik must be available: http://traefik.docker.local/

# Move the SSL certificates configuration to the new directory
mv "${DOCKERIZER_PROJECTS_ROOT_DIR}"docker_infrastructure/local_infrastructure/configuration/certificates.toml ./traefik/configuration/certificates.toml
cat ./traefik/configuration/certificates.toml

# Configure DOCKERIZER_TRAEFIK_SSL_CONFIGURATION_FILE
printf '\nDOCKERIZER_TRAEFIK_SSL_CONFIGURATION_FILE=%straefik-reverse-proxy/traefik/configuration/certificates.toml' "${DOCKERIZER_PROJECTS_ROOT_DIR}" >> ${DOCKERIZER_PROJECTS_ROOT_DIR}dockerizer_for_php/.env.local
# Manually remove deprecated variable `TRAEFIK_SSL_CONFIGURATION_FILE` from the `.env.local` file in the Dockerizer root directory
subl "${DOCKERIZER_PROJECTS_ROOT_DIR}"dockerizer_for_php/.env.local

# You can now remove the deprecated infrastructure project
rm -rf "${DOCKERIZER_PROJECTS_ROOT_DIR}"docker_infrastructure/
```

### 5. Update all Docker images (optional) ###

We highly recommend updating all images to the latest versions. The easiest way to do this is to shut down all compositions
(except Traefik) and run `docker image prune -a -f` command. This will remove all unused (and thus just all) images.
Fresh images will be downloaded when you start the compositions again.

```shell
# Check there are no running or stopped containers left
docker ps -a
# Remove all stopped containers
docker container prune -a -f
# Remove all unused images
docker image prune -a -f
```

Note that only data volumes will be preserved. Any changes made inside the images will be lost.

# After upgrade #

IMPORTANT! You can leave existing compositions as is. They will work, but you won't be able to use the new features
related to databases. Remember that future upgrades will anyway require you to update your compositions.

### Easier approach: Generate compositions again ###

**We recommend generating compositions once again with the new version of Dockerizer.** This is safer and easier.
You can also generate a new composition alongside the old one and compare them to know the difference.

```shell
# 1. Navigate to your project's root
cd "${DOCKERIZER_PROJECTS_ROOT_DIR}"<project_directory>/
# 2. Dump the database if you need. Don't do this inside the composition directory! It will be removed later.
# Single quotes in bash are escaped as '"'"' (single-double-single-double-single)
docker exec <container> mysqldump -u<user> -p'<password>' <database> \
    --routines --events --triggers --no-tablespaces --insert-ignore --skip-lock-tables \
    | sed 's/DEFINER=[^*]*\*/\*/g' > dump.sql
# 3. Stop existing composition and remove volumes
cd ./.dockerizer/<composition_directory>/
docker-compose -f docker-compose.yaml -f docker-compose-dev-tools.yaml down --volumes
# 4. Generate new composition with the new version of Dockerizer from the project root
# Remember to add `--with-environment=<env>` option not to overwrite the default `prod` composition.
# Remember that single quotes (`'`), double quotes (`"`), and backslash (`\`) in the password are not supported!
cd ./../../
php "${DOCKERIZER_PROJECTS_ROOT_DIR}"dockerizer_for_php/bin/dockerizer composition:build-from-template -f \
    --domains='<domains-with-and-without-www>'
    --with-mysql_database=<database> \
    --with-mysql_user=<user> \
    --with-mysql_random_password='<password>' \
    --with-environment=<env>
# 5. Ensure all customizations (if any) are present in the new composition. These can be additional services, custom Dockerfiles, etc.
# 6. Start the composition and ensure it works as expected
cd ./.dockerizer/<composition_directory>/
docker-compose -f docker-compose.yaml -f docker-compose-dev-tools.yaml up -d --force-recreate
# Check MySQL logs and ensure that DB and user were created
# Replacing container name with a Dockerizer command that extracts is from the composition by service name
docker logs $(DOCKERIZER composition:get-container-name mysql) | grep 'Entrypoint'
# Dockerizer replacement for `docker exec -it <container> mysql -u<user> -p <database>`
CONNECT -e
# 7. Import database. Dockerizer replacement for several commands that copy the dump to the container and import it
IMPORTDB -e ../../magento_db.sql
```

**Pro advice.** We strongly recommend using `--with-environment=<env>` and keeping its value the same
as `env.*.php` file name. We will add a new command to run the instance locally quickly. To do that, we need
the environment name to match the file name. This will allow us to run the instance with a single command
without any questions to the user.

### Another approach: Update existing compositions ###

To have the full power of the new version and be ready for the next upgrade, you need to do the following:
1. Replace `SSL_CERTIFICATES_DIR` with `DOCKERIZER_SSL_CERTIFICATES_DIR` in the existing compositions.
2. Update MySQL and PHPMyAdmin container configuration:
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

# Appendix A: Software upgrade script #

```shell
#!/bin/bash
set -e

# Remove PHP and NodeJS
sudo apt purge php* -y
sudo rm -rf /etc/php/ || true
sudo apt purge nodejs -y

sudo apt update
sudo apt upgrade -y
sudo apt autoremove -y

# Allow Dockerizer to write to `/etc/hosts` without asking for a password
# This is unsafe, but better than keeping the root password in a plain text file
sudo setfacl -m "${USER}":rw /etc/hosts

# === Upgrade NodeJS ===
curl -fsSL https://deb.nodesource.com/setup_16.x | sudo -E bash -
sudo apt update
sudo apt install nodejs -y

# === Install PHP 8.1. Replace with 8.2 if need. ===
sudo apt install \
    php8.1-bz2 \
    php8.1-cli \
    php8.1-common \
    php8.1-curl \
    php8.1-intl \
    php8.1-mbstring \
    php8.1-mysql \
    php8.1-opcache \
    php8.1-readline \
    php8.1-ssh2 \
    php8.1-xml \
    php8.1-xdebug \
    php8.1-zip \
    --no-install-recommends -y
sudo apt remove composer -y
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php composer-setup.php
php -r "unlink('composer-setup.php');"
sudo mv composer.phar /usr/bin/composer

   printf "\n>>> Creating ini files for the development environment >>>\n"
IniDirs='/etc/php/*/*/conf.d/'
for IniDir in ${IniDirs};
do
    printf 'Creating %s999-custom-config.ini\n' "${IniDir}"
    sudo rm -f "${IniDir}"999-custom-config.ini || true
    printf 'error_reporting=E_ALL & ~E_DEPRECATED
display_errors=On
display_startup_errors=On
ignore_repeated_errors=On
cgi.fix_pathinfo=1
max_execution_time=3600
session.gc_maxlifetime=84600

opcache.enable=1
opcache.validate_timestamps=1
opcache.revalidate_freq=1
opcache.max_wasted_percentage=10
opcache.memory_consumption=256
opcache.max_accelerated_files=20000

xdebug.mode=debug
xdebug.remote_handler=dbgp
xdebug.discover_client_host=0
xdebug.show_error_trace=1
xdebug.start_with_request=yes
xdebug.max_nesting_level=256
xdebug.log_level=0\n' | sudo tee "${IniDir}"999-custom-config.ini > /dev/null
done

IniDirs=/etc/php/*/cli/conf.d/
for IniDir in ${IniDirs};
do
echo "memory_limit=2G
" | sudo tee -a ${IniDir}999-custom-config.ini >> /dev/null
done

# === Upgrade Magento Coding Standard toolset ===
cd "${PROJECTS_ROOT_DIR}"magento-coding-standard/
git config core.fileMode false
git reset --hard HEAD
git checkout master
git pull origin master --no-rebase
composer install
npm install
```