Sometimes you may run into some problems when you try to connect a new site to Panopticon, or you may “suddenly” get an error, as diagnosed by the Connection Doctor page. In here, we will tell you some of the comment problems and how to troubleshoot them.

## Problems which are not specific to the CMS

### The URL is not allowed on this installation

You are told that the site URL is not allowed on this installation, and the site is not saved.

This does not mean there is anything wrong with the site itself. It means that whoever administers this Akeeba Panopticon installation has set up the **Forbidden IP Ranges** option, described in [[System Configuration]], and the URL you entered points at an address inside one of the ranges they listed.

The error does not tell you which address was rejected. This is deliberate; otherwise it would be possible to map out the administrator's internal network by adding sites one at a time and watching which ones are refused.

If you administer this installation yourself, look in your [log files](Working-with-log-files) — the rejected host is recorded there — and review the ranges you configured. It is easy to lock yourself out of monitoring your own machines by listing a range such as `192.168.0.0/16` when your sites actually live on your local network.

If somebody else administers this installation, check that you typed the URL correctly. If you are sure it is right, contact them; only they can tell you whether the address is meant to be off-limits.

### You are not allowed to use the Connection Doctor

The Connection Doctor option is missing, or you are told you may not use it.

The administrator of this Akeeba Panopticon installation has restricted who may run it, using the **Connection Doctor access** option described in [[System Configuration]]. From version 2.6.0 the default is that only Superusers and the Managers of the site (members of a group with the Manager role for the site) can use it. Self-serve users, who add and manage their own sites, can use it only if the administrator chose the “Superusers, Managers and Self-serve users” value. Administrators typically leave it off when the people adding sites are not the people running the installation.

The Connection Doctor shows the raw response received from a site, so an administrator who lets other people add their own sites may reasonably decide not to expose it to them. If you cannot use it, you will need to ask them to diagnose the connection for you.

## Connection troubleshooting on Joomla! sites

### Extensions breaking the Joomla! API application
![Joomla! 4](https://img.shields.io/badge/Joomla!-4.x-navy?logo=joomla&logoColor=black&labelColor=%23ccccdd) ![Joomla! 5](https://img.shields.io/badge/Joomla!-5.x-%236666ff?logo=joomla&logoColor=black&labelColor=%23ccccdd) ![Joomla! 6](https://img.shields.io/badge/Joomla!-6.x-%236666ff?logo=joomla&logoColor=black&labelColor=%23ccccdd)

Some third party plugins — especially those in the `system`, `content`, `actionlog`, and `behaviour` folders which are loaded by Joomla! on every request — break the Joomla! API application in subtle, non-obvious ways. For example, they may set the document to HTML instead of JSON, replace the database driver, etc. These extensions are inherently incompatible with Joomla! 4.x and later versions as they break the API application entirely.

Start by disabling one system plugin at a time _as long as it's not a plugin which is part of Joomla! itself_. Note down each plugin you disable. After disabling each plugin, retry the connection. When the connection succeeds you will know that the problem plugin was the last one you disabled. Remember to re-enable all other plugins you had disabled during this process!

If you have such an extension you will have to contact its developer to get it fixed. You may want to link them to [this article from June 2022](https://www.dionysopoulos.me/common-mistakes-writing-joomla-plugins.html) which explains what the common problems are, and how to fix them.

### Extensions breaking the Joomla! output
![Joomla! 3](https://img.shields.io/badge/Joomla!-3.x-green?logo=joomla&logoColor=black&labelColor=%23ccccdd)

Some third party plugins — especially those in the `system`, `content`, `actionlog`, and `behaviour` folders which are loaded by Joomla! on every request — break the Joomla! frontend output in subtle, non-obvious ways. For example, they may set the document to HTML instead of what is defined in the Joomla! document (JSON, raw, ...), emit PHP notices and warnings, etc. These extensions are inherently incompatible with Joomla! 3.x as they break the way Joomla! is sipposed to work.

Start by disabling one system plugin at a time _as long as it's not a plugin which is part of Joomla! itself_. Note down each plugin you disable. After disabling each plugin, retry the connection. When the connection succeeds you will know that the problem plugin was the last one you disabled. Remember to re-enable all other plugins you had disabled during this process!

If you have such an extension you will have to contact its developer to get it fixed. You may want to link them to [this article from June 2022](https://www.dionysopoulos.me/common-mistakes-writing-joomla-plugins.html) which explains what the common problems are, and how to fix them.

### Panopticon reports an error with a plugin

![Joomla! 4](https://img.shields.io/badge/Joomla!-4.x-navy?logo=joomla&logoColor=black&labelColor=%23ccccdd) ![Joomla! 5](https://img.shields.io/badge/Joomla!-5.x-%236666ff?logo=joomla&logoColor=black&labelColor=%23ccccdd) ![Joomla! 6](https://img.shields.io/badge/Joomla!-6.x-%236666ff?logo=joomla&logoColor=black&labelColor=%23ccccdd)

You will see an error in the process step "Unauthenticated access (can I even access the API at all?)" with the HTTP Body referencing a plugin, and giving you contact information to its developer. This is really one of the previous two cases and Panopticon's connector was able to find out which plugin causes the problem.

If you have such an extension you will have to contact its developer to get it fixed. You may want to link them to [this article from June 2022](https://www.dionysopoulos.me/common-mistakes-writing-joomla-plugins.html) which explains what the common problems are, and how to fix them.

### Out-of-date connector

![Joomla! 3](https://img.shields.io/badge/Joomla!-3.x-green?logo=joomla&logoColor=black&labelColor=%23ccccdd)
![Joomla! 4](https://img.shields.io/badge/Joomla!-4.x-navy?logo=joomla&logoColor=black&labelColor=%23ccccdd)
![Joomla! 5](https://img.shields.io/badge/Joomla!-5.x-%236666ff?logo=joomla&logoColor=black&labelColor=%23ccccdd)

We release new versions of the Connector when new PHP and Joomla! versions come out. Keep in mind that both Joomla! and PHP change over time. We typically try to be proactive, releasing new versions a few weeks to a couple of months _before_ a new PHP or Joomla! version is officially released. However, we can't possibly catch all unknown issues all the time. 

If the connection to your site ‘suddenly’ broke start troubleshooting by checking if there's an update to the connector available, and if so install it on your site.

### Out-of-date or missing Joomla! core files

![Joomla! 3](https://img.shields.io/badge/Joomla!-3.x-green?logo=joomla&logoColor=black&labelColor=%23ccccdd)
![Joomla! 4](https://img.shields.io/badge/Joomla!-4.x-navy?logo=joomla&logoColor=black&labelColor=%23ccccdd)
![Joomla! 5](https://img.shields.io/badge/Joomla!-5.x-%236666ff?logo=joomla&logoColor=black&labelColor=%23ccccdd) ![Joomla! 6](https://img.shields.io/badge/Joomla!-6.x-%236666ff?logo=joomla&logoColor=black&labelColor=%23ccccdd)

It is possible that something you, your host, or a third party did to your site resulted in some core Joomla! files getting removed, or corrupt. 

On Joomla! 4.x and later, go to System, Update, Joomla! and click on "Reinstall Joomla! core files". Follow the instructions to refresh Joomla's core files.

On Joomla! 3.x, go to Components, Joomla! Update and click on "Reinstall Joomla! core files". Follow the instructions to refresh Joomla's core files.

### Disabled API application, `webservices` plugins, or `api-authentication` plugins

![Joomla! 4](https://img.shields.io/badge/Joomla!-4.x-navy?logo=joomla&logoColor=black&labelColor=%23ccccdd)
![Joomla! 5](https://img.shields.io/badge/Joomla!-5.x-%236666ff?logo=joomla&logoColor=black&labelColor=%23ccccdd) ![Joomla! 6](https://img.shields.io/badge/Joomla!-6.x-%236666ff?logo=joomla&logoColor=black&labelColor=%23ccccdd)

Back in February 2023 there was [a security issue with the Joomla! API application which was blown out of proportion](https://www.dionysopoulos.me/joomla-428-security-fix-not-end-of-world.html). This led some people to disable the entire API application, or plugins related to the API application.

If you have put code in your .htaccess file – either directly, or through a third party tool such as Admin Tools Professional – which blocks access to the `api` directory of your site you need to remove it.

If you have a .htaccess file inside the `api` directory itself, remove it.

Go to the backend of your site and make sure that the following plugins are enabled, and their access is set to Public:

* `System - Panopticon Troubleshooting Aid` (provided by Panopticon's connector).
* `Web Services - Panopticon` (provided by Panopticon's connector).
* `Web Services - Installer` (provided by Joomla!).
* `API Authentication - Web Services Joomla Token` (provided by Joomla!, required for secure, token-based authentication to the Joomla! API).
* `User - Joomla API Token` (provided by Joomla!, lets you see and manage the API token).

If any of these plugins is disabled, _or if its Access is set to anything other than Public_, you will run into connection problems with your site. The connector itself will try to detect and report these issues, but there are cases it might fail to identify the problem.

### Erroneous menu item

![Joomla! 4](https://img.shields.io/badge/Joomla!-4.x-navy?logo=joomla&logoColor=black&labelColor=%23ccccdd)
![Joomla! 5](https://img.shields.io/badge/Joomla!-5.x-%236666ff?logo=joomla&logoColor=black&labelColor=%23ccccdd) ![Joomla! 6](https://img.shields.io/badge/Joomla!-6.x-%236666ff?logo=joomla&logoColor=black&labelColor=%23ccccdd)

If you have a menu item with the alias `api` you need to remove, or rename it. Otherwise, it _may_ prevent access to Joomla's API application in your site's `api` folder.

Please remember that deleting the item is not enough. You will need to empty the menu items trash to completely remove a menu item.

### You have recently restored a backup, transferred your site, changed its secret key in the `configuration.php` file, or reset your API token

![Joomla! 3](https://img.shields.io/badge/Joomla!-3.x-green?logo=joomla&logoColor=black&labelColor=%23ccccdd)
![Joomla! 4](https://img.shields.io/badge/Joomla!-4.x-navy?logo=joomla&logoColor=black&labelColor=%23ccccdd)
![Joomla! 5](https://img.shields.io/badge/Joomla!-5.x-%236666ff?logo=joomla&logoColor=black&labelColor=%23ccccdd) ![Joomla! 6](https://img.shields.io/badge/Joomla!-6.x-%236666ff?logo=joomla&logoColor=black&labelColor=%23ccccdd)

In all of those cases, the secret key is changed. Whenever this happens, the API token changes as well. In this case, you need to copy the new token to Panopticon.

### The token is disabled

![Joomla! 4](https://img.shields.io/badge/Joomla!-4.x-navy?logo=joomla&logoColor=black&labelColor=%23ccccdd)
![Joomla! 5](https://img.shields.io/badge/Joomla!-5.x-%236666ff?logo=joomla&logoColor=black&labelColor=%23ccccdd) ![Joomla! 6](https://img.shields.io/badge/Joomla!-6.x-%236666ff?logo=joomla&logoColor=black&labelColor=%23ccccdd)

Do keep in mind that the Super User has the option to regenerate or disable the token linked with their user account at any time. Do not assume it's unchanged and enabled; check, and double check. The simplest issues are always the most frequent ones.

### You copied the token partially

![Joomla! 3](https://img.shields.io/badge/Joomla!-3.x-green?logo=joomla&logoColor=black&labelColor=%23ccccdd)
![Joomla! 4](https://img.shields.io/badge/Joomla!-4.x-navy?logo=joomla&logoColor=black&labelColor=%23ccccdd)
![Joomla! 5](https://img.shields.io/badge/Joomla!-5.x-%236666ff?logo=joomla&logoColor=black&labelColor=%23ccccdd) ![Joomla! 6](https://img.shields.io/badge/Joomla!-6.x-%236666ff?logo=joomla&logoColor=black&labelColor=%23ccccdd)

The token is pretty long and will overflow the textbox it's displayed in, making it tricky to check if you have copied it in its entirety. Moreover, do note that the API Token may end with one or more equal signs (`=`); when you double-click on the API token these equal signs _are not selected_. If any characters, even the equals signs, are missing form the token you copied, the token is invalid and triggers an invalid login error on your site.

### The token does not correspond to an active Super User account

![Joomla! 4](https://img.shields.io/badge/Joomla!-4.x-navy?logo=joomla&logoColor=black&labelColor=%23ccccdd)
![Joomla! 5](https://img.shields.io/badge/Joomla!-5.x-%236666ff?logo=joomla&logoColor=black&labelColor=%23ccccdd) ![Joomla! 6](https://img.shields.io/badge/Joomla!-6.x-%236666ff?logo=joomla&logoColor=black&labelColor=%23ccccdd)

Joomla 4 and later generate API access tokens _per user_. Due to the privileged nature of Panopticon's operation on your site, only tokens generated for Super User accounts will work. The corresponding Super User account must be activated (not Blocked). Kindly note that for reasons that have to do with Joomla's security access model, Panopticon _cannot_ possibly know if this is the problem, or if you used the wrong token. As a result, it may not give you the best advice when it detects this kind of error: in both cases the error reported by Joomla! is that you are not allowed to log into the API application with the provided token.

### A firewall / security extension on your site or server is blocking the request

![Joomla! 3](https://img.shields.io/badge/Joomla!-3.x-green?logo=joomla&logoColor=black&labelColor=%23ccccdd)
![Joomla! 4](https://img.shields.io/badge/Joomla!-4.x-navy?logo=joomla&logoColor=black&labelColor=%23ccccdd)
![Joomla! 5](https://img.shields.io/badge/Joomla!-5.x-%236666ff?logo=joomla&logoColor=black&labelColor=%23ccccdd) ![Joomla! 6](https://img.shields.io/badge/Joomla!-6.x-%236666ff?logo=joomla&logoColor=black&labelColor=%23ccccdd)

If you are using a security extension other than Admin Tools Professional it might be blocking the requests sent by Panopticon. The same applies for custom .htaccess files, security solutions applied by your host to the entire server (e.g. mod_security2, Immunify360 etc), and various CDN or security services (e.g. CloudFlare, Sucuri, etc). 

If you have trouble connecting please check that your server's firewall or any security software installed on or in front of your site is not preventing access to your site. To make it easier for you to create a whitelist record, if necessary, Panopticon prints the public hostname, and public IP address of the server you have installed Panopticon on at the bottom of the page. It also lists the `User-Agent` HTTP header sent be panopticon (it always starts with `panopticon/`). Give these three bits of information to the support personnel of the company hosting the site you are tyring to connect to, so they can check whether access is being blocked. Also note that the same thing may happen with site configuration files (e.g. `.htaccess` and `web.config`), or third party security extensions.

### Admin Tools Professional locks you out

![Joomla! 3](https://img.shields.io/badge/Joomla!-3.x-green?logo=joomla&logoColor=black&labelColor=%23ccccdd)
![Joomla! 4](https://img.shields.io/badge/Joomla!-4.x-navy?logo=joomla&logoColor=black&labelColor=%23ccccdd)
![Joomla! 5](https://img.shields.io/badge/Joomla!-5.x-%236666ff?logo=joomla&logoColor=black&labelColor=%23ccccdd) ![Joomla! 6](https://img.shields.io/badge/Joomla!-6.x-%236666ff?logo=joomla&logoColor=black&labelColor=%23ccccdd)

If you receive a message that you are getting a 403 (Access Denied) error after having tried the wrong token, and you are using Admin Tools Professional, go to your site's administrator backend, Components, Admin Tools for Joomla, Web Application Firewall, Auto Blocked IP Addresses. If you see an address which matches the IP addresses reported by Panopticon _OR_ you see a record with an IPv6 address (the ones with the `:` in them) at around the same time you tried adding your site: note down the IP address, go to Components, Admin Tools for Joomla, Web Application Firewall, Unblock an IP and post the IP address there, then click on Unblock this IP.

### The server Panopticon is on blocking or corrupting the request

![Joomla! 3](https://img.shields.io/badge/Joomla!-3.x-green?logo=joomla&logoColor=black&labelColor=%23ccccdd)
![Joomla! 4](https://img.shields.io/badge/Joomla!-4.x-navy?logo=joomla&logoColor=black&labelColor=%23ccccdd)
![Joomla! 5](https://img.shields.io/badge/Joomla!-5.x-%236666ff?logo=joomla&logoColor=black&labelColor=%23ccccdd) ![Joomla! 6](https://img.shields.io/badge/Joomla!-6.x-%236666ff?logo=joomla&logoColor=black&labelColor=%23ccccdd)

Some hosts use a transparent proxy (usually [Squid](http://www.squid-cache.org)) to cache requests made from your server to other hosts. Even though the Joomla! API and the Akeeba Panopticon Connector for Joomla! 3 send headers to indicate their contents must not be cached, some hosts misconfigure their servers in a way that causes stale data from a previous request to be delivered, or the request to flat out fail. In this case, you will need to contact your host and ask them to fix their server configuration.

### Your site is password protected

![Joomla! 3](https://img.shields.io/badge/Joomla!-3.x-green?logo=joomla&logoColor=black&labelColor=%23ccccdd)
![Joomla! 4](https://img.shields.io/badge/Joomla!-4.x-navy?logo=joomla&logoColor=black&labelColor=%23ccccdd)
![Joomla! 5](https://img.shields.io/badge/Joomla!-5.x-%236666ff?logo=joomla&logoColor=black&labelColor=%23ccccdd) ![Joomla! 6](https://img.shields.io/badge/Joomla!-6.x-%236666ff?logo=joomla&logoColor=black&labelColor=%23ccccdd)

Sometimes you may have chosen to apply password protection to your entire site while you are developing it. Nothing wrong with that, except it won't let you connect to the Joomla! API (Joomla! 4.x or later) or the Panopticon connector plugin (Joomla! 3) which is a requirement for Panopticon to work. The reason you can't directly provide the server username and password to connect to the API is explained [in this comment](https://github.com/akeeba/panopticon/discussions/348#discussioncomment-7702435). 

On Joomla! 4 you can work around the problem by explicitly allowing access to the URLs starting with `api/` and the `administrator/components/com_joomlaupdate/extract.php` file (Joomla! Update on Joomla! 4.0.4 and later versions). On an Apache web server you can do this with the following code in your `.htaccess` file:
```apache
SetEnvIf Request_URI "^/api/*" pleaseletmein
SetEnvIf Request_URI "^/administrator/components/com_joomlaupdate/extract.php" pleaseletmein
Order allow,deny 
Allow from env=pleaseletmein
Satisfy any
```

## Connection troubleshooting on WordPress sites

### Plugins breaking the WordPress JSON API application
![WordPress](https://img.shields.io/badge/WordPress-navy?logo=wordpress&logoColor=white&labelColor=navy)

Some third party plugins break the WordPress JSON API application in subtle, non-obvious ways. These plugins are inherently incompatible with Wordpress.

Start by disabling one plugin at a time. Note down each plugin you disable. After disabling each plugin, retry the connection. When the connection succeeds you will know that the problem plugin was the last one you disabled. Remember to re-enable all other plugins you had disabled during this process!

If this didn't work, remember that WordPress also has the so-called “must-use” plugins.

If you have such an extension you will have to contact its developer to get it fixed. 

### Out-of-date connector

![WordPress](https://img.shields.io/badge/WordPress-navy?logo=wordpress&logoColor=white&labelColor=navy)

We release new versions of the Connector when new PHP and Wordpress versions come out. Keep in mind that both WordPress and PHP change over time. We typically try to be proactive, releasing new versions a few weeks to a couple of months _before_ a new PHP version is officially released, and right after a new WordPress version is released. However, we can't possibly catch all unknown issues all the time.

If the connection to your site ‘suddenly’ broke start troubleshooting by checking if there's an update to the connector available, and if so install it on your site.

### Out-of-date or missing WordPress core files

![WordPress](https://img.shields.io/badge/WordPress-navy?logo=wordpress&logoColor=white&labelColor=navy)

It is possible that something you, your host, or a third party did to your site resulted in some core WordPress files getting removed, or corrupt.

Download the ZIP file for your current version of WordPress from the [WordPress Releases page](https://wordpress.org/download/releases/). Extract this file on your computer. Upload the contents of the extracted `wordpress` directory to your site's web root.

### Disabled JSON API application

![WordPress](https://img.shields.io/badge/WordPress-navy?logo=wordpress&logoColor=white&labelColor=navy)

WordPress has its own JSON API application – also known as the _REST API_ – served by the `/wp-json` URL of your site. The Akeeba Panopticon Connector for WordPress uses this JSON API application to communicate with your site.

There are several plugins and direct methods to disable it, e.g. [as described here](https://www.getastra.com/blog/cms/disable-wp-api-json-in-wp/). If you have installed such a plugin, or otherwise have disabled the REST API in WordPress you need to undo that change.

_As a sidenote on security_: The REST API application **DOES NOT** pose a security risk on your site. The names, user IDs, and avatars of your site's users should be considered _public information_ on the basis that they are meant to be used for public-facing features such as comments. The list of your _published_ content (what can be accessed through the API without authentication) is also meant to be public information; after all, that's what Google and other search engines index. Those who say there's a security concern either don't know what security means, or they are trying to sell you something that's of no use, and you do not need.

### You have recently changed your site's secrets, or reset the token

![WordPress](https://img.shields.io/badge/WordPress-navy?logo=wordpress&logoColor=white&labelColor=navy)

In all of those cases, the API token has changed. You need to copy the new token to Panopticon.

### The Panopticon plugin is disabled

![WordPress](https://img.shields.io/badge/WordPress-navy?logo=wordpress&logoColor=white&labelColor=navy)

Check that the Panopticon plugin is enabled on your site. Otherwise, Panopticon cannot contact your site. 

### You copied the token partially

![WordPress](https://img.shields.io/badge/WordPress-navy?logo=wordpress&logoColor=white&labelColor=navy)

Make sure you have copied the token in its entirety; it's long. Make sure you have not copied any spaces or newlines before or after the token.

### A firewall / security extension on your site or server is blocking the request

![WordPress](https://img.shields.io/badge/WordPress-navy?logo=wordpress&logoColor=white&labelColor=navy)

If you are using a security extension other than Admin Tools Professional it might be blocking the requests sent by Panopticon. The same applies for custom .htaccess files, security solutions applied by your host to the entire server (e.g. mod_security2, Immunify360 etc), and various CDN or security services (e.g. CloudFlare, Sucuri, etc).

If you have trouble connecting please check that your server's firewall or any security software installed on or in front of your site is not preventing access to your site. To make it easier for you to create a whitelist record, if necessary, Panopticon prints the public hostname, and public IP address of the server you have installed Panopticon on at the bottom of the page. It also lists the `User-Agent` HTTP header sent be panopticon (it always starts with `panopticon/`). Give these three bits of information to the support personnel of the company hosting the site you are tyring to connect to, so they can check whether access is being blocked. Also note that the same thing may happen with site configuration files (e.g. `.htaccess` and `web.config`), or third party security extensions.

### The server Panopticon is on blocking or corrupting the request

![WordPress](https://img.shields.io/badge/WordPress-navy?logo=wordpress&logoColor=white&labelColor=navy)

Some hosts use a transparent proxy (usually [Squid](http://www.squid-cache.org)) to cache requests made from your server to other hosts. Even though the WordPress REST API and the Akeeba Panopticon Connector for WordPress send headers to indicate their contents must not be cached, some hosts misconfigure their servers in a way that causes stale data from a previous request to be delivered, or the request to flat out fail. In this case, you will need to contact your host and ask them to fix their server configuration.

### Your site is password protected

![WordPress](https://img.shields.io/badge/WordPress-navy?logo=wordpress&logoColor=white&labelColor=navy)

Sometimes you may have chosen to apply password protection to your entire site while you are developing it. Nothing wrong with that, except it won't let you connect to the WordPress REST API which is a requirement for Panopticon to work.

The reason you can't directly provide the server username and password to connect to the API is explained [in this comment](https://github.com/akeeba/panopticon/discussions/348#discussioncomment-7702435) for Joomla!, and it's the same for WordPress: HTTP Basic Authentication is consumed by the WordPress REST API and would override the Panopticon API Token, causing authentication issues.