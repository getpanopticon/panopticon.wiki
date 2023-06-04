# Installation

Akeeba Panopticon can be installed with different methods, depending on the use case and skill level of the user installing it. If unsure, follow the instructions for the Web installer.

## Before you begin

### Check the server requirements

Please make sure that the server you will be installing Panopticon on meets [its minimum requirements](https://github.com/akeeba/panopticon/wiki#requirements).

### Prepare for setting up CRON jobs

Panopticon is only really useful if you can _automate_ it. As part of the installation you will have to create CRON jobs. Panopticon supports both CLI CRON jobs (preferred) and web-based CRON jobs. You will need to collect the following information from your hosting company or systems administrator:

1. Does your server support CLI CRON jobs?
   1. What is the path to the PHP CLI binary for the same PHP version you are using to run Panopticon. Throughout this documentation it is referred to as `/path/to/cli` .
   2. What is the maximum execution time for CRON jobs? If they are unsure, ask them to tell you what is the `ulimit -t` for your hosting account's user.
   3. Do you need to make any changes to the CRON configuration (e.g. change the `SHELL` or `HOME` variable) to allow CRON jobs to run, and if so how. This is necessary on a minority of hosts, e.g. ScalaHosting.
2. Does your server support web-based (URL) CRON jobs?
   1. What is the time limit for web-based (URL) CRON jobs?

If your host supports CLI CRON jobs and the execution time limit is at least 60 seconds (or your host can modify the time limit to be at least as much), please do use that.

### Prepare a new domain, or subdomain

Finally, make sure you install Panopticon **on its own domain, or subdomain**, separate from your other sites. This means that if you are using a subdomain, the subdomain's web root must be _outside_ the web root of any other site, NOT a subdirectory of another site. Do NOT install it in a subdirectory of an existing site; you will make your life miserable and things won't work correctly.

> ℹ️ **HTTPS is strongly recommended**. While not strictly necessary, we strongly recommend that you use HTTPS to access your Panopticon installation. Ask your host how to enable it on your site. Most hosts support integration with the “[Let's Encrypt](https://letsencrypt.org/)” service which issues free-of-charge SSL/TLS certificates, necessary to enable HTTPS on your (sub)domain.

### Make sure you have a database and a database user

Panopticon needs a MySQL or MariaDB database to install its database tables. You will need to collect the following information (ask your host, or consult your hosting control panel):
* Database host name. Usually `localhost` or `127.0.0.1` (these two are _not_ the same; they have different meanings), but it may be an external hostname such as `database1.example.com`
* Database user name
* Password for the database user
* Name of the database itself

While you can reuse a database shared with another site, using a different table naming prefix for your Panopticon installation, it's not idea. If at all possible, create a new database. If you're not sure how, ask your host. They should have a tutorial.

> ❗️**IMPORTANT** On most hosting control panels you need to create a database, then create a database user, _and then_ connect that user to the database. In this last step make sure to give _all available permissions_ to the database user. Otherwise, you might end up unable to connect to your database, or create tables in it.

## Web installer

Download the installation package [from the Releases page](https://github.com/akeeba/panopticon/releases). The latest version is listed towards the top of the page. Please note that items marked as “pre-release” are testing versions; you may not want to use them on a production environment.

Extract the ZIp file you downloaded into your server's web root. In most cases it's called `public_html`, `htdocs`, `www`, or is named after the domain or subdomain name you are installing Panopticon on.

Now visit the URL of the (sub)domain where you installed Panopticon. If your subdomain is `monitoring.example.com` visit `https://monitoring.example.com`. Then, follow the instructions on your screen.

## Install from Git

If you are an advanced user you can download Panopticon directly from Git. On top of [the minimum requirements](https://github.com/akeeba/panopticon/wiki#requirements) you will also need:
* Command-line access to your server, e.g. over SSH.
* [Composer](https://getcomposer.org/) installed, and in your path. We recommend using the latest Composer version.
* [NPM](https://www.npmjs.com/) installed, and in your path. We recommend using Node.js version 16 or later.

Clone the repository. We recommend cloning either the `main` branch, or a specific version. For example:
```bash
git clone -b main --depth 1 https://github.com/akeeba/panopticon.git my_folder 
```
for the main branch, or
```bash
git clone -b tags/1.0.0 --depth 1 https://github.com/akeeba/panopticon.git my_folder 
```
for version 1.0.0. Please note that `my_folder` is the path where the repository will be cloned, i.e. the web root of the (sub)domain where you want to install Panopticon.

After the clone is complete you need to go into that folder and run `composer install`. For example:
```bash
cd my_folder
composer install
```

This will automatically retrieve all dependencies, run `npm install`, and prepare the static resources (CSS, JavaScript, web fonts, images, etc).

You can now run the web installer, or use the [CLI Setup](https://github.com/akeeba/panopticon/wiki/CLI-setup) method to install and start using Panopticon.

## Install via Composer

You can get Panopticon using Composer's `create-project` command.

Assuming that your web root is in `/var/www/panopticon` you can run:
```bash
composer create-project akeeba/panopticon /var/www/panopticon
```

This automatically retrieves the download package (minus the vendor folder and static dependencies), and runs `composer install` which —as noted in “Install from Git”— not only downloads all the dependencies, but also runs `npm install` and prepares all static resources. 

When this command is done you can either run the web installer, or use the [CLI Setup](https://github.com/akeeba/panopticon/wiki/CLI-setup) method to install and start using Panopticon.

# Updates

We release new versions of Akeeba Panopticon fairly regularly, to address issues and to introduce new features. Like installation, we offer several options to update Panopticon. If unsure, “Update over the web” is for you. 

## Update over the web

Panopticon regularly checks for updates, downloading this information from GitHub, using GitHub's API. If Panopticon reports that updates are stuck, please ask your host to allow non-cached access to `api.github.com` for your site.

### Automatic update

You should see a message that a new version of Panopticon is available on Panopticon's main page, upon logging in as a superuser (that's the default user type created when installing Panopticon).

Click on that button to see the new version information. Then click on the button on that page to download and install the new version.

That's it. Really.

### Manual update

If for any reason Panopticon is unable to find, download, or install the update you can install it manually.

> ⚠️ **WARNING!** Do NOT downgrade (install an earlier version of) Akeeba Panopticon unless we explicitly ask you to. As a general rule, we neither test, nor support downgrades Things may break spectacularly if you do that. 

The Panopticon installation package is _also_ its update package. Download the latest installation package [from the Releases page](https://github.com/akeeba/panopticon/releases). The latest version is listed towards the top of the page. Please note that items marked as “pre-release” are testing versions; you may not want to use them on a production environment.

Delete the folders `media`, and `vendor` from your Panopticon installation. 

Extract the installation package on top of your existing Panopticon installation.

Finally, log into your Panopticon installation as a superuser.

That's it!

## Update via CLI

> ❗ **IMPORTANT!** Composer does not have a way of updating an installation created with `create-project`. You need to use the self-update described here.

Run the Panopticon CLI command `selfupdate:run`. For example:
```bash
/path/to/php /var/www/panopticon/cli/panopticon.php selfupdate:run
```
This checks if there is any newer version of Panopticon available and installs it. Then, it runs all the post-installation code necessary.

If that fails, download the latest installation package of Panopticon [from the Releases page](https://github.com/akeeba/panopticon/releases). Delete the folders `media`, and `vendor`. Extract the update package on top of your existing installation. Then run the Panopticon CLI command `selfupdate:cleanup`. For example:
```bash
/path/to/php /var/www/panopticon/cli/panopticon.php selfupdate:cleanup
```

## Updates via Git

You can either `git pull` (if you're on the main branch), or switch to a different tag with Git (e.g. `git checkout -b tags/1.0.1` to check out version 1.0.1).

> ❗️**IMPORTANT** Unlike the manual CLI update described above, you _MUST NOT_ delete the `media`, and `vendor` folders. The former is automatically cleaned up by Git itself. The latter is automatically cleaned up in the next step.

Afterward, run `composer install` to complete the update. We use Composer event hooks to automate all the necessary post-upgrade actions.