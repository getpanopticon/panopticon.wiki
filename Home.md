## Akeeba Panopticon

Site monitoring. Self-hosted and easy.

**[Get Started](https://github.com/akeeba/panopticon/wiki/Installation-and-Update)** • [Downloads](https://github.com/akeeba/panopticon/releases) • [Documentation](https://github.com/akeeba/panopticon/wiki) • [Issues](https://github.com/akeeba/panopticon/issues)

### What's that?

Akeeba Panopticon is a standalone PHP application. You install on a domain or subdomain separate from your sites. You can then use it to monitor and manage your sites remotely.

Panopticon is the Open Source alternative to proprietary third party services. With Panopticon **you own your data**. You don't have to trust a third party with full access to your sites, and your clients' sites. You don't have to pay a third party a fee for every site you monitor. 

Currently, it supports sites running on Joomla 4 and later.

### Who's it for?

Site integrators and web agencies with dozens to hundreds of sites who want to keep their costs under control.

Privacy–minded users with at least a moderate experience in web site management, and likely fewer than a dozen sites, who would rather not rely on a third party service.

### Requirements

The server running Panopticon must meet the following minimum requirements:

* PHP 8.1 or later; PHP 8.2 recommended
* MySQL 5.7 or later, or MariaDB 10.7 or later; MySQL 8.0 recommended
* Able to run CRON jobs, either command-line (preferred) or URLs with a frequency of once every minute

The sites being monitored (running the Panopticon Connector) must meet the following minimum requirements:
* Joomla 4.0 or later
* PHP 7.2 or later
* The Joomla! API application must not be disabled