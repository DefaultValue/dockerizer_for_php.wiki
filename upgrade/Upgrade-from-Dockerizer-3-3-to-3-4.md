# Upgrade from 3.3 to 3.4 #

System requirements:
- PHP >=8.2 && <=8.5
- PHP extensions: curl, json, pcntl, posix, simplexml, fileinfo, zip (see `composer.json` for the latest information)
- Docker & docker compose v2

Dev dependencies:
- NodeJS >=24.0.0

CLI commands to upgrade Dockerizer:

```shell
# Navigate to the Dockerizer directory
cd "${DOCKERIZER_PROJECTS_ROOT_DIR}"dockerizer_for_php/
git reset --hard HEAD
git fetch origin
git checkout main
git pull origin main --no-rebase
composer install
# No `npm install` because these are only dev dependencies
```

## Traefik upgrade & labels update

Migrate from Traefik 2.x to 3.x.:

```shell
docker pull traefik:v3.6.12
cd "${DOCKERIZER_PROJECTS_ROOT_DIR}traefik-reverse-proxy/"
docker compose down
# Replace the line containing `traefik:v2` with `traefik:v3.6.12`
sed -i'' -e 's/traefik:v[0-9][0-9.]*/traefik:v3.6.12/g' docker-compose.yaml
docker compose up -d --force-recreate
```

Visit [http://traefik.docker.local/dashboard/](http://traefik.docker.local/dashboard/) to check if Traefik is running and the dashboard is accessible. You should see the new version in the top right corner of the dashboard.

IMPORTANT! Traefik upgrade requires you to update existing compositions to use the new `Host` format for the `traefik.http.routers.*.rule` labels. We recommend manually updating labels from this:

```yaml
Host(`example.com`,`www.example.com`)
```

To this:

```yaml
Host(`example.com`) || Host(`www.example.com`)
```

Remember to restart compositions after updating labels!