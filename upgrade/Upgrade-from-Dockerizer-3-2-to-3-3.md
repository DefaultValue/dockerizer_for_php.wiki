# Upgrade from 3.2 to 3.3 #

System requirements:
- PHP 8.0.2, 8.1.x, 8.2.x, 8.3.x
- PHP extensions: curl, json, pcntl, posix, simplexml, fileinfo, zip (see `composer.json` for the latest information)
- Docker & docker compose. Tested with Docker version 20.10.21 and 24.0.7.

Dockerizer 3.3.x is fully compatible with the software and configurations for the 3.2.x version. You can upgrade
without any changes to your existing compositions or the host OS by just pulling the latest version of Dockerizer
and running `composer install`:

```shell
# Navigate to the Dockerizer directory
cd "${DOCKERIZER_PROJECTS_ROOT_DIR}"dockerizer_for_php/
git reset --hard HEAD
git checkout master
git pull origin master --no-rebase
composer install
```