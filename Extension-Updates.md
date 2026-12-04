You can get to this page by clicking Overview, Extension Updates in the main menu.

This page allows you to see all the updates available for all Joomla! extensions and WordPress plugins and themes across all sites you can currently manage in Panopticon. You can filter the available updates by site, CMS version, PHP version, software name, software author, and (on Joomla! sites) security level.

To schedule the installation of updates check the box to the left of each available update you want installed, then click on the Update Selected button in the toolbar.

ℹ️ You also schedule automatic, periodic extension, plugin, and theme updates report generation per site. You can find this feature in the [[Site Overview]] page of each site under Automations, Scheduled Update Summary.

## Filtering by security level

Next to the other filters there is a **Security level** drop-down. It only shows available updates whose developer has marked them as security releases of at least the selected level. The options are:

* **Any (regardless of security level)**. Do not filter by security level. This is the default.
* **Low or higher**. Security releases of level Low, Medium, High, or Critical.
* **Medium or higher**. Security releases of level Medium, High, or Critical.
* **High and Critical**.
* **Critical**.

Security levels are only reported for Joomla! extensions. When you select a WordPress version in the CMS version filter, the Security level drop-down is hidden and does not affect the results. See [Security releases](#security-releases) below for the requirements and for how the security level is determined.

## The Extensions page

The Extensions page is similar to the Extension Updates page, but it lists the software installed on all sites, including software which is up to date. It has the same filters, including the **Security level** filter described above. The security level filter only keeps software which has an available update meeting the selected level. The Version column displays the security badge next to the available version of each update which is a security release.

## Security releases

Joomla! 5.4.9 and later, and Joomla! 6.2 and later, let extension developers mark an update as a security release in their update XML file. Panopticon collects this information, displays it, can notify you about it, and can use it to install such updates automatically.

### Requirements

* The site must run Joomla! 5.4.9 or later, or Joomla! 6.2 or later.
* The site must have the Panopticon Connector for Joomla! version 1.2.2 or later installed. Version 1.2.2 is the first version which reports the security level.

Sites running older Joomla! versions, sites with an older connector, Joomla! 3 sites, and WordPress sites do not report any security information. Panopticon doesn't show any security badges for them, and the Security Update Override (see below) has no effect on them.

### Security levels

Developers can use these security levels: Low, Medium, High, and Critical. Joomla! also has a level “None” (0). However, Joomla! stores 0 for every update which is not marked as a security release, which makes it impossible to tell “None” and “not marked” apart. Therefore, Panopticon treats “None” exactly like an update which does not have a security level: it is not a security release.

Joomla! records the **highest** security level among _all_ available versions which are newer than the installed one. For example, if you have version 1.0 installed, version 1.1 is a Critical security release, and version 1.2 is a regular release, Joomla! still reports the update as having a Critical security level. Installing the latest version (1.2) includes the security fix of version 1.1.

### Where you see security releases

* On the Extension Updates page, on the Extensions page, and on the [[Site Overview]] page, a badge such as “Security: High” appears next to the available update. The badge is amber for the Low and Medium levels, and red for the High and Critical levels.
* On the [[Sites Overview]] page, the badge showing the number of extensions with available updates turns red when at least one of these updates is a security release of any level. Its tooltip tells you how many of them are security updates.
* Panopticon sends you a different email, “Joomla! Extension Update: Security Update Found”, instead of the regular “Update Found” email. See [[Mail Templates]].
* The [[Site Reports]], the [[Scheduled Update Summary]] emails, and the information returned by the [[MCP Server]] state the security level.

### Security Update Override

Normally, whether an extension update is installed automatically depends on the update preference (e.g. Do nothing, Email only, Patch, Minor, or Major version updates). The **Security Update Override** setting lets Panopticon install security releases automatically even if the update preference would not install them.

The options are:

* **None (no action based on security)**. Security releases are handled according to the update preference only. This is the default.
* **Low or higher**. Automatically install security releases of level Low, Medium, High, or Critical.
* **Medium or higher**. Automatically install security releases of level Medium, High, or Critical.
* **High and Critical**.
* **Critical**.

The override takes precedence over the update preference, **including “Do nothing”**. It can only turn an update which would not be installed into one which is installed; it can never prevent an update from being installed. The installed version must still be older than the available one.

The setting is inherited in three tiers, similar to the update preference. Panopticon uses the first one which is set:

1. The setting for the extension in the site's own configuration (see [[Managing Sites]], Extensions Update tab).
2. The setting for the extension in the System Configuration page, Extension Updates section.
3. The default **Security Update Override** option in the System Configuration page, Extension Updates section.

An empty selection (the “Use Global” option) at the first two tiers means “inherit from the next one”.

❗ Panopticon acts on each new version of an extension only once per site: it either emails you about it, or installs it. It never reconsiders that version afterwards. The Security Update Override therefore applies to versions Panopticon has not acted on yet. For example, if Panopticon emailed you about version 1.1 of an extension, and _after that_ you set the Security Update Override (or upgraded Panopticon, or the site's Panopticon Connector, to a version which supports security levels), Panopticon will not install version 1.1 automatically. Install it yourself from the Extension Updates page or the site's page. The override applies again as soon as a newer version, say 1.2, becomes available. Versions which Panopticon ignored because the update preference was “Do nothing” were never acted upon, so the override does apply to them.

ℹ️ When the update preference of an extension is to email you about new updates, and the available update is a security release, Panopticon sends you the security update email. It reminds you that you can use the Security Update Override to have such updates installed automatically.

## Why does this feature exist?

There are many cases where you don't want updates to be automatically installed without doing some testing first, to make sure nothing breaks. After you complete the testing on one site and find everything to be working fine, you may be now left with dozens or hundreds of sites which need an update to that software. It would be very inconvenient trying to remember which sites these are, go into each one of them, and click on the update button for the extension. Therefore, having a place where you can do that _en masse_ helps a lot.

Obviously, if you are auto-updating all extensions across all sites, or you simply not have all that many sites, this feature may not be of any use to you. That's okay. You can just not use this feature. Remember, Akeeba Panopticon is mass-distributed software; it's meant to cater for a multitude of use cases, not just a specific user's use case.