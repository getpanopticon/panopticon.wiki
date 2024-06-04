You can use Docker to run Panopticon. You can either use the published images (tagged as `ghcr.io/akeeba/panopticon:latest`), or build an image from source.

> ⚠️ The instructions on this page apply from version 1.1.4 onwards.

## Quick start

The main repository comes with [a Docker Compose YAML file](https://github.com/akeeba/panopticon/blob/main/docker-compose.yml) showing both possibilities.

> **Why Docker Compose?** The Docker image only contains the web server, php executable, and the Panopticon application. It does not contain a database server, but it requires one. You need some sort of container orchestration to provide the database server; we use Docker Compose as it's fairly simple.

First, copy the file [`.env.docker.dist`](https://github.com/akeeba/panopticon/blob/main/.env.docker.dist) to `.env.docker`, placed in the same directory as the Docker Compose YAML file. This is the configuration file for your dockerized Panopticon installation.

Running `docker compose up -d` will bring up the services. You can access Panopticon as `http://localhost:4280`. You will need to wait a few seconds to a few minutes before Panopticon is ready.

The default username is `admin`, and the default password is `admin`. We strongly advise customising that in your `.env.docker` file.

## Using Podman instead of Docker

In theory, it _should_ work. However, we have not tested with Podman, therefore we cannot officially support it.

## Customising and extending the Docker Compose file

Most of the customisation is possible by editing the environment variables in your `.env.docker` file.

If you want to change or add services, we strongly recommend [using an override YAML file](https://docs.docker.com/compose/multiple-compose-files/merge/) (`docker-compose.override.yml`) instead of editing the `docker-compose.yml` directly. The override files will be automatically _excluded_ from being part of your Git working copy, and from being copied into the Docker image.

## Using published images instead of building from sources

The default setup of the `php` service is to build Panopticon from sources. If you would rather use the published images you need to remove the `build` key from the service and add the `image` key to it. This is recommended for production deployment.

The way to do this in an override file, e.g. `docker-compose.override.yml`, is like so:

```yaml
version: "3.5"

services:
  php:
    build: !reset null
    image: ghcr.io/akeeba/panopticon:latest
```

## Volumes

The Docker Compose YAML file defines three [Docker volumes](https://docs.docker.com/storage/volumes/):

* **`panopticon_mysql`** This is mounted onto the database server's container, containing the MySQL data directory.
* **`panopticon_usercode`** This is mounted onto the application's `user_code` directory, used for [advanced customisation](Advanced-Customisation-%28User-Code%29.md). You don't _need_ to provide a location for it unless you are going to provide user code, custom CSS, template overrides, etc.
* **`panopticon_config`** This is mounted onto the application's `config` folder which is where Panopticon expects to find `config.php` or `.env` configuration files when running under Docker.

> ❗ When running Panopticon outside of Docker, it expects its configuration files to be in the root folder of its installation. When running Panopticon inside Docker, it expects its configuration files to be in the `config` folder. This lets us place the configuration in a separate volume, therefore allow it to survive updates. The magic happens in the `defines.php` file when defining the `APATH_CONFIGURATION` PHP constant and is based on the existence of the `src/.not_docker` file.

The idea behind using volumes is that mutable, user-defined data is stored separately to the application itself, allowing it to survive updates and/or rebuilds.

On this note, you may want to create volumes for the `cache`, `log`, and `tmp` folders as well. To do that, you will have to do service overrides in your Docker Compose override YAML file, e.g. `docker-compose.override.yml`. For example:

```yaml
version: "3.5"

services:
  php:
    volumes:
      - panopticon_cache:/var/www/html/cache
      - panopticon_log:/var/www/html/log
      - panopticon_tmp:/var/www/html/tmp
```

Please note that due to the way Docker parses override files, the volumes defined in the override are _added to_ the ones defined in the main Docker Compose file. If you want to _replace_ the volumes you need to use the `!override` flag [as explained in Docker's documentation](https://docs.docker.com/compose/compose-file/13-merge/#replace-value).

Finally, a note on what becomes very obvious in hindsight, but it's easy to miss at first. If you want to do a complete reset of your Panopticon installation, losing all data, you MUST remove the created volumes, not just the containers.

## Bind mounts

If you would rather use [bind mounts](https://docs.docker.com/storage/bind-mounts/) instead of volumes, you will have to do service overrides in your Docker Compose override YAML file, e.g. `docker-compose.override.yml`. For example, this overrides all three standard volumes:

```yaml
version: "3.5"

services:
  php:
    volumes:
      - type: bind
        source: /opt/panopticon/user_code
        target: /var/www/html/user_code
      - type: bind
        source: /opt/panopticon/config
        target: /var/www/html/config
  mysql:
    volumes:
      - type: bind
        source: /opt/panopticon/db
        target: /var/lib/mysql
```

Bind mounts make most sense for the `user_code` folder, and _maybe_ the `config` folder. The former lets you work with advanced overrides very easily, the latter allows you to back up your Panopticon configuration which along with a database backup make for a complete backup of your installation.

## FrankenPHP with Caddy

We provide an [alternate Docker Compose file](https://github.com/akeeba/panopticon/blob/main/docker-compose-frankenphp.yml) which uses [FrankenPHP](https://frankenphp.dev/) and Caddy instead of PHP-FPM and Apache.

While this should provide much better performance, especially if you have hundreds of sites, it's not as thoroughly tested as the standard variant using PHP-FPM and Apache. We consider it _experimental_. Use at your own risk.

Kindly note that if you do use this variant, you should replace `/var/www/html` with `/app/public` in all examples and instructions you see on this page.

## TLS termination

The Docker images do NOT come with HTTPS set up. You will have to use your own TLS terminator, e.g. an NginX service configured as a reverse proxy, perhaps with Let's Encrypt (certbot) providing the TLS certificates.

In this case, the web server will _not_ be seeing that it's running under HTTPS because, technically, the web server is serving everything under plain old HTTP. This will cause a "mixed content" warning on your browser.

To avoid this problem you must set Panopticon's `live_site` configuration variable to use the HTTPS schema. For example, let's assume that you are hosting Panopticon at `panopticon.example.com`.

If you are using a `config.php` file, edit it and change the `$live_site` line to `$live_site = 'https://panopticon.example.com/';`

If you are using a `.env` file, edit it and change the `PANOPTICON_LIVE_SITE` line to `PANOPTICON_LIVE_SITE=https://panopticon.example.com/`

Remember to restart the container after making a configuration change.

## Email

The default dockerized installation of Panopticon comes with email disabled. 

You need go to Administration, System Configuration to configure and enable email sending. Since you are running inside a container we strongly advise that you use SMTP with an external SMTP server.

If you are using a `.env` file to configure Panopticon you will instead need to set up the environment variables you see under the Email section in the sample `.env.dist` file in Panopticon's repository.

## Adjusting the number of CRON jobs

By default, Panopticon will only install one (1) CRON job. This is enough for a small handful of sites, but absolutely nowhere near enough if you are scheduling backups, PHP file change scanner runs, and / or have many sites.

You can adjust the number of CRON jobs by changing the `PANOPTICON_CRON_JOBS` environment variable in your Docker Compose YAML file. Please make sure this is a positive integer that is equal or greater than zero. Invalid values will have unpredictable results!

If you change your mind after initialising Panopticon you can edit the CRON jobs with:

```bash
docker exec -it $(docker ps | grep panopticon-php | awk '{print $1}' | tail -n1) su panopticon -c crontab -e
```

You can add more CRON jobs by duplicating the last non-empty line as many times as necessary.

## Running CLI commands

You can run Panopticon's CLI commands directly on the container using

```bash
docker exec -it $(docker ps | grep panopticon-php | awk '{print $1}' | tail -n1) su panopticon -c "/usr/local/bin/php /var/www/html/cli/panopticon.php YOUR_COMMAND" 
```

where `YOUR_COMMAND` is your CLI command and its arguments.

In both cases, commands which interact (read from, or write to) files do so with files _in the container_. We recommend using the path `/var/www/html/user_code`. This is the internal path which corresponds to the `panopticon_usercode` Docker volume or bind mount. This will make it easier to transfer files between your Panoptiocn installation and your host.

## Updates

> ⚠️ The integrated updater in Panopticon is disabled under Docker as it can make a mess.

Before updating Panopticon we recommend backing up its database, and its configuration file. This allows for a fairly simple rollback if something goes wrong.

When using Panopticon in a Docker container you need to first fetch or build the new version's image.

If you are using a prebuilt image run

```bash
docker image pull ghcr.io/akeeba/panopticon:latest 
```

If you are building from sources, run

```bash
docker compose build --no-cache php
```

You then need to pause all running tasks, restart the container, update the database, and unpause the tasks:

```bash
docker exec -it $(docker ps | grep panopticon-php | awk '{print $1}' | tail -n1) su panopticon -c "/usr/local/bin/php /var/www/html/cli/panopticon.php task:pause" 
docker compose restart
sleep 5
docker exec -it $(docker ps | grep panopticon-php | awk '{print $1}' | tail -n1) su panopticon -c "/usr/local/bin/php /var/www/html/cli/panopticon.php database:update" 
docker exec -it $(docker ps | grep panopticon-php | awk '{print $1}' | tail -n1) su panopticon -c "/usr/local/bin/php /var/www/html/cli/panopticon.php task:unpause" 
```

## Upgrading from old versions

Docker support between Panopticon versions 1.0.0 and 1.1.3 inclusive was marked as experimental. This means that you will need to a bit of extra work to upgrade from these older versions into the new Panopticon versions.

Before doing anything else, we strongly recommend that you back up your Panopticon database. You can do that from the Administration, Database Backups page in Panopticon itself.

To migrate to the new architecture you will have to take the following actions.

1. Run `docker cp $(docker ps | grep panopticon-php | awk '{print $1}' | tail -n1):/var/www/html/config.php ./config.php` to copy your `config.php` out of the container.
1. Destroy your Panopticon installation with `docker compose down`. The database data SHOULD survive this process as it was already being placed into a Docker Volume since the earliest versions of Panopticon, and the database data volume is NOT removed with this command.
1. Follow the Quick Start to bring up a new instance of Panopticon
1. Copy your `config.php` file back to the container: `docker cp ./config.php $(docker ps | grep panopticon-php | awk '{print $1}' | tail -n1):/var/www/html/config/config.php`  
1. Restart your Panopticon installation with `docker compose stop` followed by `docker compose start`.
1. Wait for half a minute, then run `docker exec -it $(docker ps | grep panopticon-php | awk '{print $1}' | tail -n1) su panopticon -c "/usr/local/bin/php /var/www/html/cli/panopticon.php database:update"` to update the database, should it be necessary (it's okay to run this command if it's not necessary, it won't do any harm).
