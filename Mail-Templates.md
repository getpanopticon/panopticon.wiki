## Who receives email?

Email messages which have a system-wide (Panopticon installation) scope are only sent to Superusers.

Email messages concerning a site are sent to the Superusers (unless you disabled **Superusers receive site emails** in [[System Configuration]]), the members of the Viewer and Manager groups which give access to the site, if their group is set to receive emails about its sites, and the site's Self-serve owner. See [[Permissions in Panopticon 2.6.0]]. Moreover, they are sent to the users you have chosen to CC, as set up in the site's configuration.

## Common CSS

Sending HTML-formatted emails can be tricky. Inline CSS styles will be stripped away by most email clients. Using tables for everything is a pain, and very limited in what you can do.

To work around those problems, Panopticon can insert CSS styles within the `<head>` element of HTML formatted email. Since the visual editor only lets you edit the `<body>` content of HTML formatted email the CSS to be added has to be edited separately.

Go to Mail Templates and click on Common CSS in the toolbar to edit the CSS which is added to all HTML-formatted email messages.

The Common CSS is also loaded automatically into the mail template editor. Therefore, what you see is (mostly) what you get. Please keep in mind that most email clients only support a subset of the CSS syntax.

## Mail Template Types

Panopticon knows about a number of mail templates. Each one of them is sent on a different occasion.

You can manage the mail templates in the Mail Templates page.

If a mail template is missing the corresponding email is not sent.

Every mail template has a Subject, HTML Content, and Plain Text Content. The Subject is, of course, the subject line of the email message sent. The emails are sent as both HTML formatted email and as plain text email. The HTML Content of a mail template is the HTML-formatted version of the email, whereas the Plain Text Content is the plain text (not formatted text) version. They are defined separately because they are expected to differ ever so slightly in content.

All three content fields — Subject, HTML Content, and Plain Text Content — support _variables_. The variables are in the form `[SOME_THING]` (uppercase string enclosed in square brackets). They are replaced before the email is sent.

All mail types support the following variables:

* `[URL]` The URL to your Akeeba Panopticon installation

### Joomla!™ core update

These email templates are sent in response to Akeeba Panopticon detecting or attempting to install a new Joomla! version on your site.

The following variables are available for all Joomla! core update mail templates:

* `[SITE_NAME]` The name of the site related to the Joomla! core update, as defined in Akeeba Panopticon
* `[SITE_URL]` The URL to the site related to the Joomla! core update, inferred from the Endpoint URL set up in Akeeba Panopticon.
* `[NEW_VERSION]` The new version of Joomla! which was or will be installed.
* `[OLD_VERSION]` The old version of Joomla! which will be or has been replaced.

#### Joomla Core Update: Update found

Key: `joomlaupdate_found`

Sent when Akeeba Panopticon detects that there is a new Joomla! version available on a site, _but_ it is set up in a way which prevents its automatic installation.

Use this mail type to notify the user that they will need to install the new Joomla! version manually.

This is sent when the Update Director task finds a new update and the site preferences resolve into a situation where the user needs to be notified by email, but the update will not be installed automatically.

#### Joomla Core Update: Update will be installed

Key: `joomlaupdate_will_install`

> This email type is _NOT_ set up out of the box, i.e. Akeeba Panopticon will not send this email. You can set it up yourself.

Sent when Akeeba Panopticon detects that there is a new Joomla! version available on a site, and it has queued the site for automatic installation of the new version.

Use this mail type to notify the user that the site will be updated automatically.

This is sent when the Update Director task finds a new update and the site preferences resolve into a situation where the update will be installed automatically.

#### Joomla Core Update: Update installed

Key: `joomlaupdate_installed`

Sent after Akeeba Panopticon has installed a new Joomla! on a site.

Use this mail type to notify the user that the site has been updated.

This is sent when the Joomla Update task has finished installing an update.

#### Joomla Core Update: Update failed

Key: `joomlaupdate_failed`

Sent when Akeeba Panopticon attempted to install a new Joomla! version on a site, but it failed to do so.

Use this mail type to notify the user that the site upgrade has failed. They need to check if the site is functional and upgrade it manually.

This is sent when the Joomla Update task has tried installing an update, but failed.

Additional variables available:

* `[MESSAGE]` The error message received during the (failed) update attempt.

### Joomla!™ Extensions Update

These email templates are sent in response to Akeeba Panopticon detecting new versions of extensions, and after trying to install these updated new versions of extensions on your Joomla! site. 

The following variables are available for all Joomla! extensions update mail templates:

* `[SITE_NAME]` The name of the site related to the Joomla! core update, as defined in Akeeba Panopticon
* `[SITE_URL]` The URL to the site related to the Joomla! core update, inferred from the Endpoint URL set up in Akeeba Panopticon.

#### Joomla! Extension Update: Autoupdate Results

Key: `extensions_update_done`

Sent after Akeeba Panopticon has attempted to install extension updates on your site.

This email is sent after Panopticon has tried installing a batch of extension updates, not for each update individually. The status of each extension update is listed separately in the email. 

Since there can be a mix of successful and failed updates, executable logic is required to construct the email template. The results of that executable logic are available in the `[RENDERED_HTML]` and `[RENDERED_TEXT]` variables as HTML and plain text respectively.

The HTML output of `[RENDERED_HTML]` is generated by the file `ViewTemplates/Mailtemplates/mail_extensions_update_done.blade.php`. You can override this file using the [User Code](Advanced-Customisation-%28User-Code%29) overrides. You can have per-language overrides. For example, to create a Greek (`el-GR`) override, use the filename `mail_extensions_update_done.el-GR.blade.php`, i.e. put the language tag between `mail_extensions_update_done.` and the `.blade.php` extension.

The plain text output of `[RENDERED_TEXT]` is generated by the file `ViewTemplates/Mailtemplates/mail_extensions_update_done.text.blade.php`. You can override this file using the [User Code](Advanced-Customisation-%28User-Code%29) overrides. You can have per-language overrides. For example, to create a Greek (`el-GR`) override, use the filename `mail_extensions_update_done.el-GR.text.blade.php`, i.e. put the language tag between `mail_extensions_update_done.` and the `text.blade.php` extension.

##### Version information

**Since Panopticon 2.3.1**, each extension listed in `[RENDERED_HTML]` and `[RENDERED_TEXT]` also states the version it was updated from and the version it was updated to, e.g. “Updated from version 9.10.1 to version 9.10.2”. For an extension which failed to update, the email states the version whose installation was attempted, and notes that the older version is presumably still installed.

There are deliberately **no** `[OLD_VERSION]` and `[NEW_VERSION]` variables for this email template. A single email covers a batch of extensions, so one pair of version variables could not describe it; the versions are listed per extension inside the rendered output instead.

Since this information is part of the rendered output, and not part of the mail template you can edit in Panopticon's interface, you do not need to change anything to receive it. However, if you have created a [User Code](Advanced-Customisation-%28User-Code%29) override of `mail_extensions_update_done.blade.php` or `mail_extensions_update_done.text.blade.php`, your override takes precedence and will **not** show the versions. Re-create your override from the current version of the file it overrides to pick up this information.

#### Joomla! Extension Update: Update Found

Key: `extension_update_found`

Sent when Akeeba Panopticon has detected a new update is available for one of your installed extensions on your site, but it is configured to not install it automatically, just email you.

Additional variables available:

* `[OLD_VERSION]` The version of the extension currently installed on the site. 
* `[NEW_VERSION]` The new version of the extension available for installation.
* `[EXTENSION_NAME]` The name of the extension, as reported by Joomla. Due to limitations of the Joomla! API this is always in the default language, typically English.
* `[EXTENSION_DESCRIPTION]` The descriptions of the extension, as reported by Joomla. Due to limitations of the Joomla! API this is always in the default language, typically English.
* `[EXTENSION_TYPE]` The Joomla! extensions type: component, module, plugin, template, package, library, or file.
* `[EXTENSION_AUTHOR]` The author (company or individual) who made this extension, as reported by Joomla!. This is provided by the developer of the extension and may not be in a language or writing system that you can read.

#### Joomla! Extension Update: Security Update Found

Key: `extension_security_update_found`

Sent instead of “Update Found” when Akeeba Panopticon has detected a new update for one of your installed extensions, the extension's developer has marked it as a security release (level Low, Medium, High, or Critical), and the site is configured to not install it automatically, just email you. Updates with security level None are not security releases and result in the regular “Update Found” email. This requires Joomla! 5.4.9+ or 6.2+ and Panopticon Connector 1.2.2 or later; see [[Extension Updates]].

The default message states the security level and reminds you that you can use the Security Update Override setting to have security releases installed automatically.

Additional variables available:

* `[OLD_VERSION]`, `[NEW_VERSION]`, `[EXTENSION_NAME]`, `[EXTENSION_DESCRIPTION]`, `[EXTENSION_TYPE]`, and `[EXTENSION_AUTHOR]`. They work exactly like in the “Update Found” template above.
* `[SECURITY_LEVEL]` The security level of the update: Low, Medium, High, or Critical. It is translated to the language of the email.

### WordPress™ Plugins and Themes Update

These email templates are sent in response to Akeeba Panopticon detecting new versions of plugins and themes, and after trying to install these updated new versions on your WordPress site.

The following variables are available for all WordPress plugin and theme update mail templates:

* `[SITE_NAME]` The name of the site related to the update, as defined in Akeeba Panopticon
* `[SITE_URL]` The URL to the site related to the update, inferred from the Endpoint URL set up in Akeeba Panopticon.

#### WordPress Plugin and Theme Update: Autoupdate Results

Key: `plugins_update_done`

Sent after Akeeba Panopticon has attempted to install plugin and theme updates on your site.

This email is sent after Panopticon has tried installing a batch of updates, not for each update individually. It covers both plugins and themes. The status of each plugin and theme update is listed separately in the email.

Since there can be a mix of successful and failed updates, executable logic is required to construct the email template. The results of that executable logic are available in the `[RENDERED_HTML]` and `[RENDERED_TEXT]` variables as HTML and plain text respectively.

The HTML output of `[RENDERED_HTML]` is generated by the file `ViewTemplates/Mailtemplates/mail_plugins_update_done.blade.php`. You can override this file using the [User Code](Advanced-Customisation-%28User-Code%29) overrides. You can have per-language overrides. For example, to create a Greek (`el-GR`) override, use the filename `mail_plugins_update_done.el-GR.blade.php`, i.e. put the language tag between `mail_plugins_update_done.` and the `.blade.php` extension.

The plain text output of `[RENDERED_TEXT]` is generated by the file `ViewTemplates/Mailtemplates/mail_plugins_update_done.text.blade.php`. You can override this file using the [User Code](Advanced-Customisation-%28User-Code%29) overrides. You can have per-language overrides. For example, to create a Greek (`el-GR`) override, use the filename `mail_plugins_update_done.el-GR.text.blade.php`, i.e. put the language tag between `mail_plugins_update_done.` and the `text.blade.php` extension.

##### Version information

**Since Panopticon 2.3.1**, each plugin and theme listed in `[RENDERED_HTML]` and `[RENDERED_TEXT]` also states the version it was updated from and the version it was updated to, e.g. “Updated from version 5.3 to version 5.3.1”. For a plugin or theme which failed to update, the email states the version whose installation was attempted, and notes that the older version is presumably still installed.

There are deliberately **no** `[OLD_VERSION]` and `[NEW_VERSION]` variables for this email template. A single email covers a batch of plugins and themes, so one pair of version variables could not describe it; the versions are listed per plugin and theme inside the rendered output instead.

Since this information is part of the rendered output, and not part of the mail template you can edit in Panopticon's interface, you do not need to change anything to receive it. However, if you have created a [User Code](Advanced-Customisation-%28User-Code%29) override of `mail_plugins_update_done.blade.php` or `mail_plugins_update_done.text.blade.php`, your override takes precedence and will **not** show the versions. Re-create your override from the current version of the file it overrides to pick up this information.

#### WordPress Plugin and Theme Update: Update Found

Key: `plugin_update_found`

Sent when Akeeba Panopticon has detected a new update is available for one of the plugins or themes installed on your site, but it is configured to not install it automatically, just email you.

Additional variables available:

* `[OLD_VERSION]` The version of the plugin or theme currently installed on the site.
* `[NEW_VERSION]` The new version of the plugin or theme available for installation.
* `[SOFTWARE_NAME]` The name of the plugin or theme, as reported by WordPress.
* `[SOFTWARE_DESCRIPTION]` The description of the plugin or theme, as reported by WordPress.
* `[SOFTWARE_TYPE]` Either `plugin` or `theme`.
* `[SOFTWARE_AUTHOR]` The author (company or individual) who made this plugin or theme, as reported by WordPress. This is provided by the developer and may not be in a language or writing system that you can read.

The variables `[EXTENSION_NAME]`, `[EXTENSION_DESCRIPTION]`, `[EXTENSION_TYPE]`, and `[EXTENSION_AUTHOR]` are also available as aliases of their `SOFTWARE` counterparts, so that a mail template can be shared between Joomla! and WordPress sites.

### Scheduled Site Summary

This is the “Scheduled Update Summary” which sends a summary of the available updates for the core CMS and installed software (extensions in Joomla!, plugins and themes in WordPress).

The following variables are available in the mail template:

* `[SITE_NAME]` The name of the site, as defined in Panopticon/
* `[SITE_URL]` The URL to the site, inferred from the Endpoint URL set up in Akeeba Panopticon.

Since there can be any combination of update availability between core and installed software, executable logic is required to construct the email template. The results of that executable logic are available in the `[RENDERED_HTML]` and `[RENDERED_TEXT]` variables as HTML and plain text respectively.

The HTML output of `[RENDERED_HTML]` is generated by the file `ViewTemplates/Mailtemplates/mail_scheduled_update_summary.blade.php`. You can override this file using the [User Code](Advanced-Customisation-%28User-Code%29) overrides. You can have per-language overrides. For example, to create a Greek (`el-GR`) override, use the filename `mail_scheduled_update_summary.el-GR.blade.php`, i.e. put the language tag between `mail_scheduled_update_summary.` and the `.blade.php` extension.

The plain text output of `[RENDERED_TEXT]` is generated by the file `ViewTemplates/Mailtemplates/mail_scheduled_update_summary.text.blade.php`. You can override this file using the [User Code](Advanced-Customisation-%28User-Code%29) overrides. You can have per-language overrides. For example, to create a Greek (`el-GR`) override, use the filename `mail_scheduled_update_summary.el-GR.text.blade.php`, i.e. put the language tag between `mail_scheduled_update_summary.` and the `text.blade.php` extension.

### SSL/TLS Certificate Expires Soon

This email is sent when the site's SSL / TLS (HTTPS) certificate is expiring soon, or has already expired.

The following variables are available:

* `[SITE_NAME]` The name of the site, as defined in Akeeba Panopticon
* `[SITE_URL]` The URL to the site, inferred from the Endpoint URL set up in Akeeba Panopticon.
* `[DATE]` The expiration date of the certificate, localised
* `[DATE_FROM]` The validity start date of the certificate, localised
* `[CERT_VERIFIED]` Does the certificate have a valid signature? Localised Yes / No text.
* `[CERT_HASH]` The hash of the certificate
* `[CERT_SERIAL]` The serial number of the certificate
* `[CERT_TYPE]` The certificate signature type, always in English
* `[CERT_VALID_FROM]` The validity start date in YYYY-MM-DD HH:mm:ss format
* `[CERT_VALID_TO]` The expiration date in YYYY-MM-DD HH:mm:ss format
* `[CERT_CN]` The list of Common Names (domains) the certificate is valid for, as a comma-separated list
* `[CERT_ISSUER_CN]` The Certification Authority common name, e.g. `Let's Encrypt`
* `[CERT_ISSUER_ORG]` The Certification Authority organisation name, e.g. `R3`

> **Tip**: If you want to type out the Certification Authority's full name use `[CERT_ISSUER_ORG] [CERT_ISSUER_CN]`. This is how browsers present it. Example output: `Let's Encrypt R3`.

⚠️ This email is sent once per certificate serial number. If you renew the certificate keeping the same serial number – which you should **NEVER** do, as it will cause problems on your site – you will NOT receive another email when that renewed certificate reaches its expiration date. In theory, this could happen if you use a certificate from a different certification authority which happens to have the same serial number. In practice, this will never happen unless you are managing your own certification authority and mess something up.

### Akeeba Backup emails

The “Akeeba Backup: Successful backup” and “Akeeba Backup: Failed backup” emails are sent when Panopticon takes a backup of your site using Akeeba Backup Professional.

The available variables are:

* `[SITE_NAME]` The name of the site, as defined in Akeeba Panopticon
* `[SITE_URL]` The URL to the site, inferred from the Endpoint URL set up in Akeeba Panopticon.
* `[PROFILE_ID]` The (numeric) backup profile ID
* `[BACKUPID]` The internal backup ID taken
* `[BACKUP_RECORD]` The (numeric) backup record identifier, as seen in Akeeba Backup's Manage Backups page
* `[ARCHIVE_NAME]` The name of the backup archive. For multipart archives it's just the last part, with the .jpa, .jps, or .zip extension.
* `[MESSAGE]` Only for failed backups. The error message when the backup failed.

⚠️ If a backup completes but is not uploaded to remote storage _it is NOT a failed backup_ by default, therefore the successful backup email will be sent. If you would rather receive an email about an update failure, and lose access to that backup, you have to enable an option in Akeeba Backup to treat update failure as a backup error.

### Panopticon Self-update

The “Panopticon: Update found” email is sent when Panopticon detects an update to itself is available for installation.

The available variables are:

* `[NEW_VERSION]` The latest Panopticon version available for installation
* `[OLD_VERSION]` The currently installed Panopticon version

⚠️ This email is sent _once per version_ and only to Super Users.

### User Registration

These email templates are sent as part of the [[User Registration]] workflow. They are only relevant when user self-registration is enabled in the [[System Configuration]].

The following variables are available for all registration mail templates:

* `[NAME]` The full name of the registrant
* `[USERNAME]` The username of the registrant
* `[EMAIL]` The email address of the registrant
* `[SITENAME]` The name of the Panopticon installation
* `[SITEURL]` The URL of the Panopticon installation

#### Registration Pending (Admin Approval)

Key: `registration_pending_admin`

Sent to the user when they register and the registration mode is set to Admin Approval. Informs the user that their account has been created but is pending administrator review.

#### Registration: Notify Administrators

Key: `registration_notify_admin`

Sent to all Superusers when a new user registers in Admin Approval mode. Notifies them that a registration is awaiting review.

Additional variables available:

* `[ADMIN_URL]` A link to the user management area in Panopticon

#### Activation Email

Key: `registration_activate`

Sent to the user when they register and the registration mode is set to Self-Approval (Email Activation). Contains the activation link and token the user needs to activate their account.

Additional variables available:

* `[ACTIVATION_URL]` The full activation URL (with embedded token)
* `[TOKEN]` The activation token (for manual entry)
* `[EXPIRY_DAYS]` The number of days before the activation expires
* `[LOGIN_URL]` The URL to the login page

#### Registration Approved

Key: `registration_approved`

Sent to the user when their account is approved. In Admin Approval mode, this is sent when an administrator unblocks the account. In Self-Approval mode, this is sent after successful activation.

Additional variables available:

* `[LOGIN_URL]` The URL to the login page

#### Registration Expired

Key: `registration_expired`

Sent to the user when their registration has expired — either because the activation window has passed, or the maximum number of activation attempts has been exceeded. The user account is deleted after this email is sent.