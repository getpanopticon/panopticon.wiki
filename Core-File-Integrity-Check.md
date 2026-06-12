The Core File Integrity Check feature verifies that the core files of your Joomla! or WordPress site have not been tampered with or accidentally modified. It compares SHA-256 checksums of your site's core files against known-good values for the exact CMS version you have installed.

This feature is available for Joomla! and WordPress sites.

- **Joomla!**: requires Panopticon Connector version 1.1.0 or later on Joomla 4/5/6 sites, or Panopticon Connector for Joomla 3 version 1.1.0 or later on Joomla 3 sites.
- **WordPress**: requires Panopticon 2.1.2 or later and Panopticon Connector for WordPress version 1.2.1 or later.

## How it works

The connector extension on your site downloads a list of known-good SHA-256 checksums for your site's exact CMS version from `https://getpanopticon.com/checksums/`. It then compares each core file's checksum against the expected value. Files that have been modified, added, or deleted are flagged as potentially tampered.

The check runs in multiple steps to avoid timeouts on servers with limited execution time. Each step processes a batch of files for up to 2 seconds before yielding control back to Panopticon's task scheduler.

To normalise whitespace differences that may arise from different line endings or whitespace formatting on different operating systems, all whitespace in files is normalised before computing the checksum. This means that a file which only differs in line endings (e.g. CRLF vs LF) will not be flagged as modified.

## Using a custom checksums source

By default, the connector downloads its reference checksums from `https://getpanopticon.com/checksums/`. In keeping with Panopticon's decentralisation philosophy, you can point it at your own mirror instead.

In **System Configuration**, on the **Automation** tab, the **Core File Integrity** section has a **Checksums source base URL** option. Leave it empty to use the default `https://getpanopticon.com/checksums`. To use your own mirror, enter its base URL. Panopticon passes this URL to the connector with each check; the connector appends `/joomla/<version>/sha256_squash.json.gz` or `/wordpress/<version>/sha256_squash.json.gz` to it, so your mirror must serve the same file layout. Do not include a trailing slash or the CMS name in the base URL.

This setting applies to all sites.

ℹ️ This feature requires newer connector versions than the basic check:

- **Joomla! 4/5/6**: Panopticon Connector version 1.1.1 or later.
- **Joomla! 3**: Panopticon Connector for Joomla 3 version 1.1.3 or later.
- **WordPress**: Panopticon Connector for WordPress version 1.2.1 or later.

Older connectors simply ignore the custom URL and continue to use `https://getpanopticon.com/checksums`.

🔒 Although a malicious mirror could in theory serve falsified checksums, this is outside Panopticon's threat model: the request that triggers a check is already authenticated with a key granting full control of the monitored site. If that key is compromised, lying checksums are the least of your concerns.

## Running a check from the Site Overview

On the Site Overview page for a Joomla! or WordPress site you will see a **Core File Integrity** panel. This panel shows you:

- Whether a check has ever been run
- The result of the last check (clean or modified files found)
- The timestamp of the last check
- The number of modified core files found, if any

There are several buttons available:

**Run Check** schedules a core file integrity check to run as soon as possible. When exactly it will start depends on how much free time your Akeeba Panopticon [[CRON Jobs]] have to run an additional task.

**View Details** (only shown when modified files were found) takes you to a page listing all modified core files.

**Schedule** takes you to the Checksum Tasks page where you can create and manage scheduled tasks to run the core file integrity check automatically.

## Scheduling automatic checks

You can schedule the core file integrity check to run automatically through the **Checksum Tasks** page, accessible from the Site Overview's Automations dropdown, or by clicking the Schedule button in the Core File Integrity panel.

The scheduling works the same way as other Panopticon scheduled tasks. You define a CRON expression (minutes, hours, day of month, month, day of week) to control when the check runs. You can also set a "Run Once" option to have the task disable itself or delete itself after a single run.

## Interpreting results

When the check completes with no modified files, the Core File Integrity panel shows a green success message with the timestamp of the check.

When modified files are found, you will see a warning with the count of modified files. Click **View Details** to see the full list of file paths that differ from the expected checksums.

Common reasons for modified core files include:

- **Core hacks**: Someone manually edited core Joomla! files. This is strongly discouraged and can cause problems during updates.
- **Failed updates**: A Joomla! update may have partially failed, leaving some files in an inconsistent state.
- **Malware**: An attacker may have modified core files to inject malicious code.
- **Server issues**: File corruption due to disk problems or incorrect file transfers.

If modified files are found, you should investigate the changes. For Joomla! sites, you can use the "Reinstall Joomla" feature (available in the Site Overview's Joomla! version panel) to restore the core files to their original state. For WordPress sites, use the "Re-install now" option in WordPress Dashboard → Updates.

## Notifications

When modified core files are detected, Panopticon can notify you through:

- **Email**: A detailed email listing all modified file paths is sent to users with appropriate permissions.
- **Web Push**: A brief notification alerting you that modified core files were detected (without listing specific files).

You can customise the email notification content through [[Mail Templates]] using the `core_checksums_found` template type.

## Activity Reports

Each core file integrity check creates an entry in the [[Site Reports]] activity log, recording whether the check was successful (no modifications) or found issues (with the count of modified files).
