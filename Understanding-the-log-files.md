When debugging core or custom code you want to keep an eye on the log files. They help you understand what is going on.

## Enabling full logging

Make sure that your `config.php` file contains the following two lines:

```php
public $debug = '1';
public $log_level = 'debug';
```

The first line turns on debug mode which, among other things, displays an informative exception page (using [Symfony ErrorHandler](https://symfony.com/components/ErrorHandler)) and creates a `debug.log` file with very detailed debugging information.

The second line changes the default log level from `warning` (warnings and errors) to `debug` (debug, information, notices, warnings, and errors). This gives you a better picture of what is happening.

## Reading the logs

All log files except the `debug.log` have the following format:
```
timestamp | level | message | context | extra
```
The `debug.log` has the following format:
```
timestamp | level | category | message | context | extra
```

The timestamp is the date and time of the log message in the format `Year-Month-Date Hour:Minute:Second.Millisecon Timezone`. The timezone of the log file is whatever your PHP installation is configured to use by default, see [`date.timezone`](https://www.php.net/manual/en/datetime.configuration.php#ini.date.timezone) in your `php.ini` file.

The level is one of the log message severity levels: debug, info, notice, warning, error, critical, alert, emergency. Panopticon uses the first six levels. 

The category is the log file category. Remember, the `debug.log` file is a combination of _all_ log sources, that's why it needs that. As far as the other log files are concerned, they're filename _is_ the category.

The message is, of course, the message being written to the log.

The context and extra fields contain additional variables passed by the code to provide better context on the message. The extra field is not used by default, but can be used by custom (user) code.

## Log categories

The following log categories exist in Panopticon:

* `extensionsupdate` Updating Joomla! extensions. This is the main log file for all updates. Each site generates its own log file, e.g. `extensionsupdate.2` for site with an ID of 2.
* `extensionupdatesdirector`
* `joomlaupdate`
* `joomlaupdatedirector`
* `maxexec`
* `refreshinstalledextensions`
* `refreshsiteinfo`
* `sendmail`

(TODO)