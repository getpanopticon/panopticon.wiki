## Listing your sites

From the main page of Panopticon click on the Manage button above the list of sites.

Alternatively, click on the Administration, Sites item on the top menu.

You will see a list of the sites you are allowed to view and/or manage with your user account.

The **Site** column shows you the name you have given the site and below it its URL.

The **Enabled** column shows you if the site is active. A green circle with a checkmark means it's active, whereas a red circle with an X means it's disabled. If you have Administrator or Edit Own access on the site you can click on the icon to toggle the status.

The last column marked as **#** is the internal numeric ID of the site. This is how the site is identified in log files and tasks.

## Editing and creating sites

To edit a site, click on its title. To add a new site click on the New button in the toolbar. These features may not be available depending on your user's access.

The add / edit page has the **Site Name** field at the top. This is so you can give a name to your site which will be displayed in Panopticon's interface. It does not have to be the same as the site name in your CMS.

Below that there are four tabs.

### Connection

Controls the connection to the site.

#### Panopticon Connector

> ❗️ Every site you add to Panopticon needs to have the correct connector software installed on it. You can find the information about where to download this software at the top of the tab.

After installing the connector software to your site, you will need to get the Endpoint URL and API Token from it, depending on the CMS and version of it you are using.

* Joomla 4 and 5: Go to your site's administrator backend, Components, Akeeba Panopticon Connector. You will see the Endpoint URL and API Token there. If there is a problem, you will be told what to do to rectify it.
* Joomla 3: Go to your site's administrator backend, Extensions, Plugins. Find the “System - Panopticon Connector for Joomla 3” plugin and edit it. Make sure its Status is Enabled and its Access is Public.

Copy the Endpoint and API Token from your site's administrator backend to Panopticon's fields.

Panopticon will try to connect to your site using this information after you click Save or Save & Close.

##### Troubleshooting the connection

It should be pretty obvious that Panopticon and its connectors are tested against an assortment of sites, server, and execution environments. As a general principle, they are not shipped broken. If you have a problem connecting your site to Panopticon the problem usually lies elsewhere.

**You get an error in the process step "Unauthenticated access (can I even access the API at all?)"**. As noted in this documentation, Panopticon uses the Joomla! API application to talk to your site. The error you get means that the API application is completely inaccessible. There are a few things which may be going on:
* If you see an error message in the HTTP Body referencing a plugin (connector versions 1.0.6 and later): contact the plugin's developer. The problem is that a third party plugin is written incorrectly, breaking the Joomla! API application, therefore it's incompatible with Joomla! itself.
* You may have missing / damaged core Joomla! files. Go to System, Update, Joomla! and click on "Reinstall Joomla! core files". Follow the instructions to refresh Joomla's core files.
* Check your site's api folder. Does it have a .htaccess file? If it does, delete it.
* Have you added any custom code in your .htaccess file to disable the `api` folder? If so, remove it.
* Are you using Admin Tools' .htaccess Maker? Make sure to update Admin Tools, then go to Components, Admin Tools for Joomla!, .htaccess Maker. If you have any code to disable the api folder, remove it now. Then click on Save & Create .htaccess button in the toolbar to refresh the .htaccess file.
* Check your menu items. Do you have any menu items, even deleted, which have the slug api? If so, delete it, and clear the menu item trash.
* If none of that helped, you have a SEF / SEO extension which intercepts the `/api` path in Joomla!. This is inherently incompatible with Joomla! 4.0 and later. Talk to its developer to find out why this happens, and how to fix it.

**Have you updated your connector?** We release new versions of the Connector when new PHP and Joomla! versions come out. We cannot make a connector which will be compatible with new PHP and Joomla! versions which _will_ be released six months, or a year later for the obvious reason that we cannot possibly guess what changes will be implemented in code which has not yet been written based on decisions not yet made by the maintainers of PHP and Joomla. We typically try to be proactive, releasing new versions a few weeks to a couple of months _before_ a new PHP or Joomla! version is officially released. However, we can't possibly catch all unknown issues all the time. If the connection to your site ‘suddenly’ broke start troubleshooting by checking if there's an update to the connector available, and if so install it on your site.

**Did you recently restore a backup, transferred your site, or changed its secret key in the `configuration.php` file?** In all of those cases, the secret key is changed. Whenever this happens, the API token changes as well. This is an integral security feature in Joomla! itself (we know this with absolute certainty as the authors of that part of the Joomla! core code). If you suddenly experience connection issues remember to check if the Token has changed, or has been disabled. If so, make sure the token is enabled, and copy the new token to Panopticon.

**Is the token still enabled?** Do keep in mind that the Super User has the option to regenerate or disable the token linked with their user account at any time. Do not assume it's unchanged and enabled; check, and double check. The simplest issues are always the most frequent ones. 

**Make sure you copied the entire token**. The token is pretty long and will overflow the textbox it's displayed in, making it tricky to check if you have copied it in its entirety. Moreover, do note that the API Token may end with one or more equal signs (`=`); when you double-click on the API token these equal signs _are not selected_. If any characters, even the equals signs, are missing form the token you copied, the token is invalid and triggers an invalid login error on your site.

**Make sure the token you copied corresponds to a currently active Super User account on your site (Joomla 4 or later)**. Joomla 4 and later generate API access tokens _per user_. Due to the privileged nature of Panopticon's operation on your site, only tokens generated for Super User accounts will work. The corresponding Super User account must be activated (not Blocked). Kindly note that for reasons that have to do with Joomla's security access model, Panopticon _cannot_ possibly know if this is the problem, or if you used the wrong token. As a result, it may not give you the best advice when it detects this kind of error: in both cases the error reported by Joomla! is that you are not allowed to log into the API application with the provided token.

**If you are on Joomla! 4 or later, check access to the API application**. Akeeba Panopticon Connector uses the Joomla! API application (the `/api` folder on your site). Around February 2023 there was a lot of unnecessary panic, leading some people to disable access to this folder through their `.htaccess` file. If you did that, you need to undo that change to re-enable access to the `/api` folder.

**If you are on Joomla! 4 or later, check all necessary plugins are published and their Access set to Public**. When Akeeba Panopticon connects to Joomla! 4 or later sites it makes use of code provided not only by its own connector, but also core Joomla! plugins in the `webservices` and `api-authentication` folders. Please make sure that the following plugins are enabled on your site:

* `Web Services - Panopticon` (provided by Panopticon's connector).
* `Web Services - Installer` (provided by Joomla!).
* `API Authentication - Web Services Joomla Token` (provided by Joomla!, required for secure, token-based authentication to the Joomla! API).
* `User - Joomla API Token` (provided by Joomla!, lets you see and manage the API token).

If any of these plugins is disabled, _or if its Access is set to anything other than Public_, you will run into connection problems with your site. The connector itself will try to detect and report these issues, but there are cases it might fail to identify the problem.

**Firewalls on your site's server or the site itself can block the request**. If you have trouble connecting please check that your server's firewall or any security software installed on or in front of your site is not preventing access to your site. To make it easier for you to create a whitelist record, if necessary, Panopticon prints the public hostname, and public IP address of the server you have installed Panopticon on at the bottom of the page. It also lists the `User-Agent` HTTP header sent be panopticon (it always starts with `panopticon/`). Give these three bits of information to the support personnel of the company hosting the site you are tyring to connect to, so they can check whether access is being blocked. Also note that the same thing may happen with site configuration files (e.g. `.htaccess` and `web.config`), or third party security extensions. 

**Is the server Panopticon is on blocking or corrupting the request?** Some hosts use a transparent proxy (usually [Squid](http://www.squid-cache.org)) to cache requests made from your server to other hosts. Even though the Joomla! API and the Akeeba Panopticon Connector for Joomla! 3 send headers to indicate their contents must not be cached, some hosts misconfigure their servers in a way that causes stale data from a previous request to be delivered, or the request to flat out fail. In this case, you will need to contact your host and ask them to fix their server configuration.

**Did Admin Tools Professional block your access?** If you receive a message that you are getting a 403 (Access Denied) error after having tried the wrong token, and you are using Admin Tools Professional, go to your site's administrator backend, Components, Admin Tools for Joomla, Web Application Firewall, Auto Blocked IP Addresses. If you see an address which matches the IP addresses reported by Panopticon _OR_ you see a record with an IPv6 address (the ones with the `:` in them) at around the same time you tried adding your site: note down the IP address, go to Components, Admin Tools for Joomla, Web Application Firewall, Unblock an IP and post the IP address there, then click on Unblock this IP.

**Do you have a password protection on your site?** Sometimes you may have chosen to apply password protection to your entire site while you are developing it. Nothing wrong with that, except it won't really let you connect to the Joomla! API which is a requirement for Panopticon to work. The reason you can't directly provide the server username and password to connect to the API is explained [in this comment](https://github.com/akeeba/panopticon/discussions/348#discussioncomment-7702435). You can, however, work around the problem by explicitly allowing access to the URLs starting with `api/` and the `administrator/components/com_joomlaupdate/extract.php` file (Joomla! Update on Joomla! 4.0.4 and later versions). On an Apache web server you can do this with the following code in your `.htaccess` file:
```apache
SetEnvIf Request_URI "^/api/*" pleaseletmein
SetEnvIf Request_URI "^/administrator/components/com_joomlaupdate/extract.php" pleaseletmein
Order allow,deny 
Allow from env=pleaseletmein
Satisfy any
```

**Third party plugins MAY break the API application**. Some third party plugins —especially those in the `system`, `content`, `actionlog`, and `behaviour` folders which are loaded by Joomla! on every request— may have been written incorrectly, causing PHP error when you try to access the API application of your site. If this is the case, you need to contact the developer of the plugin and let them know that they need to fix it. 

#### Administrator Directory Password Protection

Joomla!™ update may fail if you have password-protected your site's `administrator` folder. This will have happened if you did any of the following:
* You used a third party extension, e.g. Admin Tools' “Password-protect Administrator” feature.
* You used your hosting control panel's directory password protection feature, if one is available.
* You have manually set this up, e.g. using a .htaccess and .htpasswd file with the Apache web server.

If this is the case, please provide the `administrator` directory password protection's username and password in the “Administrator Directory Username” and “Administrator Directory Password” fields respectively.

### Properties

The **Enabled** field controls whether a site is active or not. Active sites are displayed in the Overview (main page) of Panopticon, their information is automatically refreshed, and it participates in scheduled (automatic) actions such as Joomla!™ and extension updates, backups, etc.

#### Site Ownership

You only need to concern yourself with this section if you are using [[Advanced Permissions]] to control access to your sites.

The **Groups** fields lets you select one or more user groups the site belongs to. Any user who also belongs to the same group will get the permissions granted by the group, regardless of their global (user-level) permissions.

The **Created By** field lists the _owner_ of the site. If the user has the Edit Own user-level permission they will be able to edit the site's configuration and take actions on it such as scheduling Joomla!™ and extension updates, backups etc.

The other fields are self-explanatory and there just for informational purposes.

### Joomla!™ Update

Controls how Joomla!™ updates will be taking place.

> ❗️ **IMPORTANT** Updates are discovered by the core Joomla!™ code running on your site. The availability of updates is **NOT** determined by Panopticon.

**What To Do On CMS Update Found** tells Panopticon to do when an update for Joomla!™ is found:
* **Do nothing**. Panopticon will take no action. When you visit Panopticon you will be shown the information that an update is available.
* **Send email**. Panopticon will email you about the availability of the update, but it will not install it for you.
* **Install patch versions only**. Panopticon will install only patch updates, i.e. updates where only the _third_ number of a version changes e.g. 1.2.**3** to 1.2.**4**. This also installs versions where all three version numbers remain the same but the stability indicator has changed, e.g. 1.2.3-**Beta1** to 1.2.3-**Beta2** and 1.2.3-**RC2** to 1.2.3 (unstable to stable). For any other detected version it acts as “Do nothing”.
* **Install minor versions only**. Panopticon will install only patch updates (as above) and minor updates, i.e. stable updates where the _second_ number of the version changes, but the _first_ remains the same, e.g. 1.**2**.3 to 1.**3**.2 but NOT 1.2.3 to 2.0.0.
* **Install any version**. Panopticon will install any new version, even major releases.

We strongly recommend against using “Install any version”. Major versions of Joomla! _always_ have compatibility issues, despite Joomla chronically lying about that being unlikely.

**When Should Updates Be Installed** tells Panopticon when to schedule the installation of updates.
* **Immediately** tries to install the updated version as soon as possible. This may really be immediate, or it may be after several hours, depending on how many sites you have that need to be updated at the same time.
* **Time of Day** schedules the update to take place sometime _after_ the time of the day described in “Time of the day to install updates on”. Remember that the time _is always expressed in the GMT timezone_.

**CC the Following Email Addresses** tells Panopticon to email not only the owner user of the site, but also the email addresses listed here.

> ℹ Panopticon will email you after every attempt at installing an update. It will also email you when an update is foind when you use the Send Email option.

Finally, please note that Panopticon — unlike the Joomla Update component shipped with Joomla — will try to download the update package on your site using _chunked downloads_. That is to say, it will try to download anywhere from 56KiB to 10MiB at a time, trying to ensure that the download will not time out. This lets you update sites which would otherwise fail to update with Joomla Update itself. The rest of the update process is handled by your site's Joomla Update code. Therefore, if the update fails it's Joomla!™ which messed up, not Panopticon.

### Extensions Update

Controls how extension updates work.

When you are creating a new site this will be empty. Saving the site will retrieve the list of extensions and populate this tab.

Panopticon lists every _top level_ extension reported by Joomla. That is, extensions which do not indicate they belong to another extension of the `package` type.

The installation options are similar to Joomla!™ Update.

You cannot change the preference for Akeeba Panopticon's connector software. It is set to always install an available update.

Updates are always scheduled to run as soon as possible.

Extension updates is performed by the Joomla!™ core code running on your site. Panopticon simply tells it which extensions to update. If the update fails it's because Joomla!™ messed up, not because Panopticon did something wrong.

## Invalid login logs / messages on your site

After clicking on Save or Save & Close when adding a site which is not already connected with Panopticon, or when the endpoint or token changed, you may notice that your site logs an invalid login. If you have Admin Tools Professional installed on your site you will receive an email about it. This is normal and expected.

When adding a site we check if the Joomla! API application is available, and that it responds with the expected error message when we do not provide an authentication token. This is a deliberate check. It allows Panopticon to determine whether the Joomla! API application throws an error regardless of the existence of authentication information which would indicate something is wrong with the server, or the site configuration. If that happens, Panopticon will let you know.

Moreover, by not using an authentication token during this check we make sure that any observed problem is not the result of the server itself (e.g. Apache mod_security2), or any similar protection on or in front of the server, getting triggered by the long gibberish that's the authentication token.

Therefore, you should ignore a log message, or an email, about an invalid login attempt to the API application.
