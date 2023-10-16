When you click on a site from Panopticon's main page you get to its Overview page. This gives you a bird's eye view of what is going on with your site and lets you take a number of administrative actions.

## Basic information

![Basic information](images/overview.01.png)

At the top of the page you will see the basic information for your site. 

At the very top it's the numeric site ID and the site's name, as set up in Panopticon. All the way to the other end is an edit button (pencil icon) which allows you to edit the site's configuration.

Below that, you will see the information about Panopticon's connector: the version, and its reported API level.

On the other side of the page you see the site's public URL and its administrator login URL.

**ℹ️ Tip**: If you are using [Admin Tools Professional](https://extensions.joomla.org/extension/admin-tools-professional/) and have set up an Administrator Secret URL Parameter, the site's administrator URL will have that parameter in it.

## Joomla! and PHP version information

![Joomla! and PHP version information](images/overview.02.png)

Panopticon displays the version information for Joomla! and PHP.

You can renew this information manually by clicking the renew button on either of the two panes; Joomla! and PHP information is refreshed at the same time. Don't overdo it with the manual refresh, though! Panopticon automatically refreshes this information, approximately once every hour.

The Joomla! update information —including the latest available version— is reported by Joomla! itself running on your site. 

> **❓Why not have this detected by Panopticon itself?** Because there's no such thing as a single “latest” Joomla! version. There can be several supported branches of Joomla! at once, there are different update sources available as well, and each major version has different system requirements. To make this easier to understand consider a singular point in time: October 20th, 2023 at 10:00am GMT. Which is the “latest” Joomla! version? If you have a Joomla! 3.10 site on the “current” update source it's 3.10.12 (End of Support). If you've subscribed to Joomla! 3 eLTS it may be a different version — I don't know, they don't make this information public. If you're on the Joomla! Next update channel, then it's 4.4.0 — unless you're on PHP 7.1 or lower which is not supported by Joomla! 4. If you are on Joomla! 4.4.0 you are either up-to-date (“current” update source), or you have an update available to Joomla! 5.0.0 — unless, of course, you are on PHP 8.0 or earlier, in which case you cannot update to 5.0.0 even though it's available. So, which one of these four versions is the “latest”? All of them, and none of them, depending on a lot of factors which can only be taken into account by Joomla! Update running on your site.

If your Joomla! version is out of date you will see a message about it, as well as information about whether and when the new version will be automatically installed, along with a button to install it manually. If the automatic update has failed, you will see the information about why it's failed and a button to clear the error, so you can tell Panopticon to retry the update.

If your site is up-to-date but there are template overrides in core Joomla! and/or third party extensions which have changed, you will see a message, so you can review the template overrides. This information is provided by Joomla! itself.

At the very bottom of that box, there's an option to re-install the version of Joomla! you currently have installed. This might be necessary if you believe you've accidentally modified core Joomla! files (don't do that; it's called a “core hack” and is strongly frowned upon!), or you believe something else happened which messed up your Joomla! core files.

The PHP version you see is reported by your site. Please note that most servers have multiple PHP versions available at the same time. The PHP version you see in your hosting control panel is not necessarily the same PHP version your site is running under; it's merely the PHP version _the hosting control panel itself_ running under. Also remember that the front-end of your site, the API application, and the backend application may each be set up to run under a different PHP version — even though this kind of setup is highly problematic and must be avoided. If you disagree with the reported PHP version it's 100% certain that Panopticon is _right_ and your assumptions about what your server is doing is _wrong_. This is not a matter of arrogance, it's _a matter of fact_ for Panopticon's connector merely reports [the PHP_VERSION constant](https://www.php.net/manual/en/reserved.constants.php) which is hard-coded into PHP itself.

Moreover, Panopticon pulls a list of the latest published PHP version and the two milestone dates of each PHP version (end of active support, and end of life). Panopticon will let you know if your PHP version is out of date, or if you are using a PHP version branch which is about to become unsupported, is already only receiving security updates, or has become End of Life. If your PHP version is out of date keep in mind that it usually takes a few days for hosts to install the new version since it requires a few seconds to a few minutes of downtime, therefore most of them perform this kind of maintenance over weekends and bank holidays. If your PHP version branch is only receiving security updates you need to plan the upgrade to a fully supported version branch as soon as possible; security-only maintenance lasts for just one year, after which the PHP version you are using is generally not suitable for use on a live site (even if your host's Linux distributions provides backported security fixes; they only backport a selection of high priority security fixes, and they do not backport regular bug fixes at all!).

# Extensions

![Extensions overeview](images/overview.03.png)

Panopticon provides a list of installed extensions, as provided by Joomla! itself.

You can renew this information manually by clicking the renew button. Don't overdo it with the manual refresh, though! Panopticon automatically refreshes this information, approximately once every hour. Also remember that clicking this button tells Joomla! to forcibly reload the update information for all extensions; this is slow and resource intensive. As a result, you should use manual updates sparingly.

Only “top level” extensions which are not part of Joomla! itself are reported. If you see sub-extensions which normally belong to a package, or core Joomla! extensions, being listed that's because there is a problem with your `#__extensions` table contents, namely the contents of the `package_id` field, for that extension. Fixing that is beyond the scope of Panopticon.

The filters let you display only a portion of the installed extensions, e.g. only extensions with missing Download Keys, or only extensions with updates. Filters cannot be combined.

If there are automatic updates enqueued, running, or failed you will see the relevant information above the filters.

Each extension tells you its name (e.g. “Admin Tools package”), the Joomla! extension identifier (e.g. `pkg_admintools`), and the Download Key if the extension says it requires one. If there is a Download Key, it appears blurred. Hover over the blurred Download Key to see it. If the Download Key is missing you will see a red icon with a tooltip saying that the Download Key is missing. Either way, there's an Edit button which lets you view and change the Download Key.

If automatic updates are enabled, or already enqueued for installation, you will see a magic wand icon next to the extension's name. 

You will see the author information next to each extension. If there is an author site provided, the author's name will be a link to that site. If there is an author email provided, it will be displayed underneath the author's name.

The last column shows you the installed version. If there is an update available you will see the new version number available. If automatic updates are disabled for this extension, or automatic updates have failed, you will see a button to enqueue an update for this extension.

## Backup and Security

The final panels you see are integrations with [Akeeba Backup Professional](https://extensions.joomla.org/extension/access-a-security/site-security/akeeba-backup/) and [Admin Tools Professional](https://extensions.joomla.org/extension/admin-tools-professional/).

They are documented separately under [Backup Management](Backup-Management.md) and [Security](Security.md).