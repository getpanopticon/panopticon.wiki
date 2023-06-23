## Server requirements

Please make sure that the server you will be installing Panopticon on meets [its minimum requirements](Home.md#requirements).

## CRON jobs

Panopticon is only really useful if you can _automate_ it. As part of the installation you will have to create a CRON job.

Check if your host allows you to set up CRON jobs. Both CLI CRON jobs (preferred) and URL-based CRON jobs will do. If your host offers neither of these options, or if it does not allow you to run CRON jobs once every minute, you will need to find a different hosting provider.

## Domain, or subdomain

Panopticon needs to be installed **on its own domain, or subdomain**, separate from your other sites.

If you use a subdomain, please make sure its root folder is _outside_ the web root of any other site, i.e. not a subdirectory of another site.

> ℹ️ **HTTPS is strongly recommended**. Panopticon has privileged access to all of your sites. For security reasons, we recommend that you only use HTTPS to access your Panopticon installation. Ask your host how to enable it on your site. Most hosts support integration with the “[Let's Encrypt](https://letsencrypt.org/)” service which issues _free-of-charge_ SSL/TLS certificates, necessary to enable HTTPS on your (sub)domain.

## Database

Panopticon needs a MySQL or MariaDB database to install its database tables. You will need to collect the following information (ask your host, or consult your hosting control panel):

* Database host name. Usually `localhost` or `127.0.0.1` (these two are _not_ the same; they have different meanings), but it may be an external hostname such as `database1.example.com`
* Database username
* Password for the database user
* The name of the database itself

While you can reuse a database shared with another site, using a different table naming prefix for your Panopticon installation, it's not ideal. If at all possible, create a new database. If you're not sure how, ask your host. They should have a tutorial.

> ❗️**IMPORTANT** On most hosting control panels you need to create a database, then create a database user, _and then_ connect that user to the database. In this last step make sure to give _all available permissions_ to the database user. Otherwise, you might end up unable to connect to your database, or create tables in it.

## Next steps

You can now [get Panopticon](Get-Panopticon.md).