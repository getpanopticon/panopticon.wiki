Akeeba Panopticon has a number of system-level configuration parameters which allow it to be adapted to different server environments and use cases. You can change these parameters from the Administration, System Configuration page.

The page consists of a number of tabs, each one with different sections.

**IF SAVING THIS PAGE FAILS** with an HTTP 403, HTTP 404, HTTP 500 error, or a blank page, it most likely means that your PHP configuration does not allow you to save a form with so many different controls. Ask your host how you can set `max_input_vars` to 1000. In most cases its one of the following:
* a `.user.ini` file in your installation root (next to `index.php`) with the line `max_input_vars=1000`
* a `php.ini` file in your installation root (next to `index.php`) with the line `max_input_vars=1000`
* a line at the bottom of the `.htaccess` file in your installation root (next to `index.php`) with the contents `php_value max_input_vars=1000`
If you have hundreds of sites with a very large number of extensions, plugins, and themes you may have to increase this value even higher.

## System

General settings modifying the bahaviour of the application.

### System Preferences

**Panopticon URL**. The full URL to your Akeeba Panopticon installation. This is something like `https://www.example.com`. You must set it up, as it's used for generating links in emails sent from unattended tasks (which are processed by CRON jobs which may be running under CLI, i.e. they don't have any other way of determining the URL to your site).

**System Configuration**. The default language for displaying the user interface and sending emails.

**Time Zone**. The timezone used to display dates and times by default.

**Error Reporting**. How verbose do you want PHP to be when reporting errors. The available options are:
* Default. Use whatever error verbosity is defined on your server. A bad idea, unless it's your own server you manage yourself, and you know exactly what you're doing.
* None. No PHP errors are displayed. Recommended for live deployments.
* Simple. Only PHP fatal errors are displayed. 
* Maximum. Everything will be displayed: PHP deprecation notices, notices, warnings, and errors. Only use this if you are helping develop Akeeba Panopticon.

⚠️ PHP error messages may include the full path to your site which can be a minor security concern.

**Debug system**. Enabling this will result in more detailed error messages. Only use this if you are going to ask for help troubleshooting an issue, or if you are helping develop Akeeba Panopticon.

⚠️ Error messages with “Debug system” enabled may contain privileged information. Do not use this for a live deployment.

**Anonymous Usagfeg Statistics Collection**. When enabled, Panopticon will report the version of PHP, MySQL, and itself at most once a week. No personally identifiable information is collected. Please keep this enabled; it helps us gather aggregate data about which PHP and database technologies y'all are using which we then use to decide when to stop supporting older PHP, MySQL, and MariaDB versions.

### Session Storage

Options which control the session storage. It is used to keep you logged in, and to store information between the Panopticon pages you are visiting.

**Session timeout** in minutes. How long you want to remain logged into Akeeba Panopticon. The default is 1440 (one day). Recommended values: 15 to 1440. Lower settings are more secure, in that someone getting surreptitious or unauthorised access to your computer / browser storage will be unable to impersonate you in Panopticon.

**Anti-CSRF Token Algorithm**. Akeeba Panopticon prevents [cross-site request forgery attacks](https://en.wikipedia.org/wiki/Cross-site_request_forgery) by using a _session token_. This is a long, randomly generated string which needs to be present when certain actions are being taken. Since it's practically impossible to guess, it means that any external links to your Panopticon installation which would take actions will not work. The length of this random string is determined by the algorithm set up here. The longest and most secure is SHA-512, the shortest and least secure is MD5. You only need to use a shorter, less secure algorithm if your server throws an error when it encounters the longer, more secure anti-CSRF tokens (usually because of a misconfiguration of the security setup of the web server).

**Use Default PHP Session Save Path**. When enabled, Akeeba Panopticon will use the PHP session save path (`session.save_path`) configured in PHP itself, unless it's not writeable; in the latter case, it will use `tmp/session` under your web root. When disabled, Akeeba Panopticon will always use `tmp/session` under your web root.

ℹ️ It is recommended that you enable this feature for the reasons explained in the [[Fixing your session save path]] documentation page. Namely, on most shared hosts the session save path is shared across all sites on the server. This can be a security concern, and it will also result in your session randomly expiring (you get logged out) before the configured Session Timeout is reached. That's due to how PHP works. Setting this option here to No allows Akeeba Panopticon to use a private session save path which addresses both issues.

**Session Path Levels**. The session data files can be stored either all in a single directory (default, when this is set to 0), or in a number of subdirectories. The latter only makes sense if you have thousands of concurrent visitors to your Panopticon installation. Remember, there is a small performance penalty incurred by using subdirectory levels, but it's much smaller than the performance penalty of storing more than about 3000 to 5000 session data files in a single directory. That's the point where setting this to a non-zero value makes sense.

**Encrypt session data**. The session data files may include privileged information such as passwords and API tokens. When this option is enabled, and your server has the PHP OpenSSL extension installed and activated, the session data files' contents will be encrypted with AES-128 and a secret key which is unique to your Akeeba Panopticon installation. This way, even if someone managed to get their hands on the session data files, they wouldn't be able to do anything with it.

### Caching

Several features of Akeeba Panopticon use a [cache](https://en.wikipedia.org/wiki/Cache_(computing)) for performance reasons.

**Default cache time** in minutes. How long do you want data to be cached by default. This is mostly unused, as each feature applies its own, more appropriate cache time.

**Storage**. Where and how do you want cache data to be stored. The options are:
* Files. Cached data is stored in files under the `cache` folder. This is compatible with all Operating Systems. If unsure, use this.
* **Files and Symlinks (Linux and macOS only)**. Cached data is stored in files _and [symbolic links](https://en.wikipedia.org/wiki/Symbolic_link)_ under the `cache` folder. This is compatible with Linux, macOS, and other UNIX-based Operating Systems (e.g. FreeBSD).
* Database. The cached data is stored in the database. ⚠️ This can cause severe performance degradation. We DO NOT recommend this option.
* **Memcached**. The cached data is stored in a memcached server. You will need to provide the “Memcached Data Source Name (DSN)” to connect to the server as per [Symfony Cache's documentation](https://symfony.com/doc/current/components/cache/adapters/redis_adapter.html#configure-the-connection).
* **Redis**. The cached data is stored in a Redis server. You will need to provide the “Redis Data Source Name (DSN)” to connect to the server as per [Symfony Cache's documentation](https://symfony.com/doc/current/components/cache/adapters/redis_adapter.html#configure-the-connection).

### Log Files

Akeeba Panopticon keeps [log files](https://en.wikipedia.org/wiki/Logging_(computing) of the actions it takes. Log files are also rotated every day. This means that every day the existing log file is renamed and a new log file is started. The old (rotated) log files will be automatically removed after a certain amount of time to save on disk space.

**Log Level**. The detail level of log files. It can be one of:
* Error. Only stop errors are recorded in the logs.
* Warning. Only stop errors and warnings are recorded in the logs.
* Notice. Only stop errors, warnings, and notices are recorded in the logs.
* Information. Only stop errors, warnings, and informational messages are recorded in the logs.
* Debugging. Everything is recorded, including debugging information.

You should set this to at least Warning to have a useful log. Set to Debugging if you are troubleshooting and issue, or need help to troubleshoot an issue.

**Number of Rotated Logs**. How many rotated files do you want to keep. Recommended values: 1 to 7.

**Log File Retention**. How many days do you want to keep the rotated files for. Recommended values: 1 to 7.

**Compress Rotated Logs**. Should the old (rotated) log files be stored compressed to save disk space?

### Proxy Server

On most servers it is possible for PHP applications to connect directly to the Internet to access external sites – something which is of paramouont importance for a site monitoring system like Akeeba Panopticon. A minority of servers need to use a [proxy server](https://en.wikipedia.org/wiki/Proxy_server) to route their connections through it. If unsure, ask your host.

**Use a Proxy Server for Outgoing Connections**. Should a proxy server be used for connections to external sites?

**Proxy hostname or IP Address**. The host name (domain name), or IP address, of the proxy server.

**Proxy Port**. The TCP/IP port of the proxy server. Usually this is 3128. Ask your host.

**Proxy Username (optional)**. Some proxy servers require a username and password to allow connections. This field is for the username.

**Proxy Password (optional)**. As above, but this field is for the password.

**Do Not Proxy These Domains**. It is possible that your server is configured in such a way that some domain names can be accessed directly, without using a proxy server. Enter a comma separated list of full or partial domain names, or [TLD](https://en.wikipedia.org/wiki/Top-level_domain)s. Examples:
* `www.example.com` only allows non-proxied connections to `www.example.com`. Trying to access `foobar.example.com`, `example.com`, or `akeeba.com` will use the proxy.
* `.example.com` (note the dot in front) allows non-proxied connections to all subdomains of `example.com`. Trying to access `www.example.com` or `foobar.example.com` will NOT use the proxy. Trying to access `example.com`, or `akeeba.com` will use the proxy.
* `.dev` allows all sites in the `.dev` TLD to bypass the proxy. Trying to access `example.dev`, `www.example.dev`, or `foobar.example.dev` will NOT use the proxy. Trying to access `example.com`, or `akeeba.com` will use the proxy.

### Database Backup

Akeeba Panopticon's configuration for each site, as well as all configuration for these sites, is stored in the database. You can set up Akeeba Panopticon to make automatic backups copies of its database.

**Automatic Database Backups**. Should Panopticon take daily, automatic backups of the important database tables? The backups are SQL files which can be restored in a new, blank Panopticon installation with the same database table name prefix.

**Compress Database Backups**. Should Panopticon compress the database backups with Gzip to save disk space?

**Maximum Number Of Database Backups**. How many database backup files should Panopticon keep? Only applies to backups taken automatically, backups taken manually from the Database Backups page, and backups taken from the CLI to the default directory.

### Database Connection

This controls how Akeeba Panopticon connects to its database.

⚠️ Changing this information can _break_ your installation. Always make a copy of your `config.php` file, e.g. by copying it as `config.bak.php` before changing anything here. Always prepare the new database, database user, and/or database tables before making changes here. Remember that Akeeba Panopticon will not move or rename database tables for you. If things break, restore your old copy of your `config.php` file.

**Database Driver**. The PHP database driver to use. MySQLi is the older driver. PDO MySQL is the more modern one. Please note that even though both drivers have “MySQL” in their name, they will work just fine with any database server which is compatible with MySQL such as MariaDB, Percona, Amazon RDS for MySQL, etc.

**Database Hostname**. The hostname (domain name), or IP address, of the database server. Caveats:
* `localhost` and `127.0.0.1` mean _different things_ in PHP. `localhost` uses a UNIX socket file (Linux, macOS, *BSD, ...) or shared memory (Windows) to communicate with the database server. `127.0.0.1` uses TCP/IP networking.
* If you need to provide a custom path for the UNIX socket file use the format `localhost:/path/to/socket` where `/path/to/socket` is the path to the UNIX socket file provided by your host.
* If you need to provide a custom TCP/IP port (other than 3306) use the format `127.0.0.1:1234` or `mysql.example.com:1234` i.e. the IP address or domain name of your database server, followed by a colon, followed by the TCP/IP port number provided by your host. 

**Database Username**. The username for the database user you use to connect to the database. Make sure the database user has full privileges on the database you will be using. Remember that many hosts add a prefix automatically. If this is the case, the prefix MUST be included in what you type here.

**Database Password**. The password for the database user you use to connect to the database.

**Database Name**. The name of the database. Remember that many hosts add a prefix automatically. If this is the case, the prefix MUST be included in what you type here.

**Database Prefix**. The common prefix for all of Akeeba Panopticon's database tables. By default, this is `pnptc_`.

**Connection Character Set**. The character set used to communicate with the database server. This should always be `utf8mb4`. The utf8 option will prevent you from using some characters, such as Emoji, some extended Chinese characters, etc. It may also break some features in Akeeba Panopticon, or even cause data loss.

**Database Encryption**. Only enable if your database driver requires authentication with an SSL/TLS certificate. Most users can and should leave this disabled.

⚠️ This feature is extremely rarely used. It is something you will mostly have to do if you are hosting with an Infrastructure as a Service (IaaS) public cloud provider such as Amazon AWS, Microsoft Azure etc when you are using a database server managed by the IaaS provider. The vast majority of Panopticon's users won't have to trouble themselves with any of this.

**Path to SSL/TLS CA Certificate**. Absolute filesystem path to the TLS Certificate Authority (CA) certificate file used to validate the connection to your database server. Example `/home/myuser/certificates/ca.crt`. 

**Path to SSL/TLS Key File**. Absolute filesystem path to the TLS private key file used to authenticate you to the database server. Example `/home/myuser/certificates/myuser.key`.

**Path to SSL/TLS Certificate File**. Absolute filesystem path to the TLS public key (certificate) file used to authenticate you to the database server. Example `/home/myuser/certificates/myuser.crt`.

**Verify SSL/TLS Server Certificates**. Should the database server's certificate be validated against the CA Certificate provided above?

## Security

Options which affect the security of your Akeeba Panopticon installation.

ℹ️ Remember, security of Akeeba Panopticon logins is critical! Someone who can access Akeeba Panopticon can manage all sites that user account has access to. In other words, **access to Akeeba Panopticon should be treated as Super User / Manager access to the sites you are monitoring with it**.

### Password Security

Options which control which passwords can be used by the users of your site. We strongly recommend using these options to improve the security of user accounts in Akeeba Panopticon. 

❗ These options are only applied when you are creating a new user account, or when you are changing your password. Your passwords are stored in the database [hashed](https://en.wikipedia.org/wiki/Hash_function),i.e. they cannot be read verbatim which is a requirement for these options. The only time a password is available verbatim is during login, on account creation, and on changing the password when editing a user account. Logins are timing sensitive; the time it would take to evaluate the security of a password can be measured to deduce information about your password, which is why the check is NOT taking place at that time.

**Forbid using leaked passwords**. Prevent users from using passwords which are found in online password leaks. Powered by the third party service [Have I Been Pwned](https://haveibeenpwned.com/). This is a very secure feature. Your password is NOT transmitted to the third party service. Its SHA-1 sum is calculated, and only the first 5 digits of it are sent to the service. The service responds with a list of SHA-1 sums corresponding to leaked passwords. We then check these returned SHA-1 sums with your password's SHA-1 sum to determine if it's a leaked password. Someone observing the network traffic cannot figure out what your password is; they are still left with billions of quintillions of possibilities.

### Multi-factor authentication, passkeys and password reset

Three groups of options let you force multi-factor authentication (MFA) or passkey login, and restrict who may reset their password on their own. Each has an option for Superusers, one for **Managers**, and a list of groups.

**Force MFA for Managers**, **Force passkey login for Managers** and **Password reset allowed for Managers** apply to Managers: the members of any group whose role is Manager, including the groups which apply to all sites. Before version 2.6.0 they applied to “Administrators”, those with the Administration permission. The options keep their names in `config.php` and in the `.env` file, so nothing needs changing there. Users who had Administration on all sites became members of the “All sites – managers” group when you upgraded, so they are still covered. See [[Permissions in Panopticon 2.6.0]].

### User Registration

These options control whether and how new users can register themselves on your Panopticon installation. For a full overview of the registration feature see the [[User Registration]] page.

**User Registration**. Controls the self-registration mode:
* Disabled. No self-registration is allowed (default).
* Admin Approval. Users can register, but a Super User must approve (unblock) each account before the user can log in.
* Self-Approval (Email Activation). Users register and receive an activation email. They must activate their account within the configured time window.

The following options only appear when registration is set to Admin Approval or Self-Approval:

**Allowed email domains**. A comma-separated list of email domains that are allowed for registration. Leave empty to allow all domains. Example: `example.com, mycompany.org`.

**Disallowed email domains**. A comma-separated list of email domains that are rejected during registration. Example: `mailinator.com, throwaway.email`.

**Default group for new registrations**. The user group that new registrations are automatically assigned to. Set to "No group" to not assign new users to any group.

**Block forbidden usernames**. When enabled, a built-in list of common forbidden usernames (admin, root, administrator, etc.) is checked during registration. Enabled by default.

**Custom blocked usernames**. A comma-separated list of additional usernames to block during registration.

The following options only appear when registration is set to Self-Approval:

**Activation period**. How many days a user has to activate their account. Default: 7 days. Range: 1 to 90 days.

**Maximum activation attempts**. How many times a user can attempt to activate their account before it is automatically deleted. Default: 3.

#### CAPTCHA Provider

**CAPTCHA provider**. The CAPTCHA challenge displayed on the registration form to prevent automated registrations:
* ALTCHA (self-hosted proof-of-work). The default. A cryptographic proof-of-work challenge that runs entirely on your server. No third-party API keys required.
* reCAPTCHA Invisible (Google). Uses Google's reCAPTCHA v2 Invisible widget. Requires API keys from the [Google reCAPTCHA admin console](https://www.google.com/recaptcha/admin). You must select the "Invisible reCAPTCHA v2" type when creating your keys.
* hCaptcha. Uses hCaptcha's invisible mode. Requires API keys from the [hCaptcha dashboard](https://dashboard.hcaptcha.com/).
* None. No CAPTCHA. Not recommended for public-facing installations.

The following fields appear based on the selected CAPTCHA provider:

**reCAPTCHA Site Key** / **reCAPTCHA Secret Key**. The site key and secret key from the Google reCAPTCHA admin console. Only shown when reCAPTCHA Invisible is selected.

**hCaptcha Site Key** / **hCaptcha Secret Key**. The site key and secret key from the hCaptcha dashboard. Only shown when hCaptcha is selected.

### Automatic IP blocking

Akeeba Panopticon can automatically, temporarily block access to it for an IP address if it detects a lot of failed login attempts taking place. Please note that if you or any other user mess up entering your username and/or password you may be locked out of Akeeba Panopticon. 

**Automatic IP block on failed login attempts**. Should this feature be enabled? We strongly recommend enabling it, as it helps fight [brute force attacks](https://en.wikipedia.org/wiki/Brute-force_attack) and [credential stuffing](https://en.wikipedia.org/wiki/Credential_stuffing) attacks against your installation.

**Maximum login failures**. How many login failures are allowed before the IP address is locked? 

**Login failure window**. In how many seconds does this number of failed logins has to take place before the IP address is locked?

Example: If you set the two options above to 5 failures in 60 seconds, an IP address will only be blocked if it causes 5 login failures in the span of one minute. If it reaches 5 failures in a longer period of time, e.g. two minutes, it won't be blocked. The total number of login failures may grow higher than that, e.g. they may have 20 failed logins in ten minutes, but not 5 failed logins within any 60 second period; the IP address will not be blocked in this case.

**IP block time**. How long (in seconds) should a blocked IP address be disallowed from accessing your Akeeba Panopticon installation?

**Extend IP lockout time**. When enabled, every time a blocked IP address tries to access Akeeba Panopticon it will have its lockout time reset, i.e. the IP address will be disallowed from accessing the site for another “IP lockout time” seconds. This penalises some bots, but it comes at the expense of slowing down legitimate access to Akeeba Panopticon.

ℹ️ When under heavy attack from a bot sending dozens or hundreds of concurrent requests you may find that it takes a bit more than the “Maximum login failures” to block the IP address it's coming from. This has to do with the way the database server itself works. Writing data to a MySQL-compatible server from one thread does NOT guarantee that all other threads connecting to the database server will see the just-written changes right away. We do implement all the guidelines explained in the MySQL manual to get as close to consistency as possible, but MySQL cannot guarantee it. If you have dozens or hundreds of threads processing requests it is possible that some of them get stale data from the database which is why the number of login failures it takes before an IP address is blocked may be higher than the configured value.

### Site and Tools Limits

These options let you restrict where the sites added to your Akeeba Panopticon installation are allowed to live, and who is allowed to use the diagnostic tools which read those sites.

They are meant for installations where people you do not fully trust can add their own sites — typically when you offer monitoring as a paid service, and your clients add and manage their own sites through the **Self-serve** permission described in [[Users and Groups]]. If you are the only person adding sites to your installation you do not need any of this, and the default of “no limits at all” is the right choice for you.

The reason these options exist is that adding a site tells Akeeba Panopticon to make a request to a URL of the user's choosing, from the server Akeeba Panopticon runs on, and shows them the result. That is exactly what the application is for. However, if the person entering the URL is not you, it also means they get to point your server at anything your server can reach, including machines on your internal network which are not reachable from the public Internet, and read back what comes out. The [[Connection Doctor]] is designed to show you the raw response, which is what makes it useful for diagnosing broken sites — and which is why you may not want a stranger aiming it at your infrastructure.

**Forbidden IP Ranges**. A list of IP address ranges which monitored sites are not allowed to live in. If a site definition URL's domain part is an IP address, or resolves to an IP address, in any of these ranges the site will not be accepted; the user gets a validation error instead. This should include the IP addresses of your internal network where monitored sites cannot possibly live.

Use the **Add IP range** button to add as many rows as you need, and the dustbin button next to a row to remove it. Leave the list empty — the default — to allow sites at any address.

Each row accepts one of the following:

* A single IP address. Example: `192.168.1.1`
* An inclusive range of IP addresses. Example: `192.168.1.1-192.168.1.255`
* An IP address with a netmask. Example: `192.168.1.1/255.255.255.0`
* A [CIDR block](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing). Example: `192.168.1.1/24`

Both IPv4 and IPv6 addresses are supported. An IPv6 range is written the same way, e.g. `fd00::/8`.

If you are hosting on a cloud platform you will most likely want to include its instance metadata address. This is a special address which returns configuration information about the machine itself — often including access credentials — to anything which asks for it from that machine. Amazon Web Services, Google Cloud, Microsoft Azure, and DigitalOcean all use `169.254.169.254`. Amazon Web Services additionally exposes it over IPv6 as `fd00:ec2::254`.

A reasonable starting point for a machine which has no legitimate internal sites to monitor is:

```
127.0.0.0/8
10.0.0.0/8
172.16.0.0/12
192.168.0.0/16
169.254.0.0/16
::1
fd00::/8
```

⚠️ Do not copy that list blindly. If the machines you monitor live on your local network — which is perfectly normal, and the usual case for a self-hosted installation — then adding `192.168.0.0/16` or `10.0.0.0/8` will stop you monitoring your own sites. Only list the ranges where a monitored site genuinely cannot exist. Only you know which those are; Akeeba Panopticon cannot work it out for you, which is precisely why this option is a list you fill in rather than something switched on by default.

ℹ️ “Internal” and “private IP address” are not the same thing. If you host on a cloud platform your internal machines may well have perfectly ordinary, world-routable IP addresses which merely happen to be firewalled. Those addresses belong in this list too, even though they look public.

The list is enforced in two places. It is checked when a site is added or edited, so the person entering the URL gets an immediate validation error. It is also checked every time Akeeba Panopticon actually makes a request to a site, including on every redirect it follows. The second check is the one which really matters: without it, someone could enter a URL which is allowed at the time they save it, and change where it points afterwards, or point it at a host which is allowed but which immediately redirects into your internal network.

ℹ️ The validation error shown to the user is deliberately vague; it does not say which address was rejected or which of your ranges matched it. If you need to know what was rejected, look in your [log files](Working-with-log-files). Please read “A block list is always observable”, below, before relying on that vagueness for anything.

**Connection Doctor access**. Who is allowed to run the [[Connection Doctor]]?

The Connection Doctor shows you the raw response received from the site. That is exactly what makes it useful: when a third party plugin breaks a site's API application, the only way to see what went wrong is to look at the response body and notice it contains a PHP error or HTML instead of the expected JSON. It also means that whoever runs it can read the response from any URL they are able to enter.

* Superusers only. Only Super Users.
* Superusers and Managers. Super Users, and Managers of the site, i.e. members of a group whose role is Manager and which the site belongs to (or which applies to all sites). This is the default from version 2.6.0.
* Superusers, Managers and Self-serve users. Also the Self-serve user who added the site. Up to version 2.5 this was the default, with everybody who could add or edit a site able to run the Connection Doctor.

If you had set this option before 2.6.0, the old values keep working even if they are stored in `config.php` or in the `.env` file (`PANOPTICON_CONNECTION_DOCTOR_ACCESS`). The value `admin` means “Superusers and Managers”, and the value `own` means “Superusers, Managers and Self-serve users”. Saving the System Configuration page stores the new values `super`, `manager` or `selfserve`.

If you are the only person adding sites — the overwhelmingly common case — this option makes no difference to you whatsoever, and you can leave it alone. If you give people read-only access (the Viewer role) it also makes no difference; they could never run the Connection Doctor in the first place.

It matters when you let people you do not fully trust add and edit their own sites. In that case the Forbidden IP Ranges list above is your first line of defence, but it can only ever be as good as your own list. Anything internal which you forgot to list stays readable through the Connection Doctor. Restricting who may run it is what limits the damage when your list turns out to be incomplete — and a hand-maintained list eventually will be.

⚠️ The cost is real, so decide deliberately. If you set this to Superusers only or to Superusers and Managers, your self-service users can no longer diagnose their own connection problems, and supporting them becomes your job. That is the trade: either you trust them with a tool that reads raw responses, or you keep the tool and take on the support burden.

### A block list is always observable

This section exists so that you can make an informed decision, and so that nobody has to rediscover the reasoning from scratch.

If you use the Forbidden IP Ranges option, the users you are restricting can work out what is on your list. They do not need any special access or any clever technique. They add a site, see whether it is accepted or refused, and note the answer. Repeat with a different address. It is slow and tedious, but nothing stops it, and no amount of vagueness in the error message prevents it — the acceptance or refusal *is* the answer, whatever words accompany it.

This is not a flaw in Akeeba Panopticon, and it is not fixable in Akeeba Panopticon. It is a property of every block list ever made. Consider the equivalent at the operating system level: if you block access to your internal network with a firewall such as `iptables`, someone behind that firewall can still test individual addresses one at a time and infer from what succeeds and what fails which addresses you decided to block. You cannot enforce a boundary against somebody without that somebody being able to detect where the boundary is. The only way to hide the block list completely is to not have a block list, which does not help.

The only complete “fix” is to not let untrusted users create or edit their own sites at all. That is already available to you — simply do not grant the **Self-serve** permission described in [[Users and Groups]] — but it removes the entire multi-tenant, self-service use case. That use case is optional and switched off by default; Akeeba Panopticon does not grant that permission to anybody unless you deliberately do so.

So the question to ask yourself is not “can this be prevented”, because it cannot. The question is what the knowledge is actually worth to an adversary, and that is a judgement only you can make about your own installation:

* What a user can learn is **which addresses you chose to put on your list**. That is a fact about your configuration. It correlates with your internal network layout, but it is not the same thing, and it reveals nothing about what is actually running at those addresses.
* What matters far more is what they can **do** with that knowledge. On its own, knowing an address is blocked achieves nothing — it is blocked. The knowledge is only useful as reconnaissance for reading something you did not block. That is why the **Connection Doctor access** option above is the more consequential of the two settings: with the Connection Doctor restricted, finding an address you forgot to list buys an adversary very little, because they have no way to read what is there.

⚠️ For completeness, two things remain visible regardless of how you configure any of this, because they are inherent to monitoring a URL somebody else chose. A user can cause your server to make a request to their URL through the normal background tasks, though they do not get to see the response. And [[Uptime Monitoring]] reports whether a site is up or down, which reveals whether something is listening at that address. If your risk assessment cannot tolerate that, then the multi-tenant use case is not for you, and you should not grant **Self-serve** to people you do not trust.

## Email

Akeeba Panopticon is a site monitoring solution. Its main way to communicate with its users about its actions, and what is going on with monitored sites is by sending emails. These options tell it how to send those emails. If you are looking for a way to change the content and / or look and feel of the emails you need to head to the [Mail templates](Mail-Templates) page.

⚠️ **You cannot use Gmail / G Suite and Hotmail / Outlook / Microsoft 365**. These third party services only support sending emails using the XOAUTH2 authentication scheme. Instead of using a username and password they use access and refresh tokens. However, getting and renewing these tokens requires a ton of complicated setup on Google Cloud Console and the Microsoft Azure Portal respectively. We know how to do it (we've done it for Akeeba Ticket System) but we reckon this is way too complicated for the target audience of Akeeba Panopticon. Therefore, we recommend that you use your host's mail servers to send out emails instead. 

**Mail Sending**. Should Akeeba Panopticon send emails at all? Only disable if you feel something is going really wrong and want to work on it before re-enabling emails.

**Immediate Email Sending**. Normally, Akeeba Panopticon enqueues the emails to be sent and sends them out in batches once every minute (approximately; depends on how much work other automatic tasks have to do, and how many CRON jobs you've set up). In most cases this is fine, and makes Akeeba Panopticon's autoamted tasks very responsive. Some users, however, have been confused to see in the interface that an action has already finished but the email appearing to be sent a few seconds to a few minutes later. If you have more impatience than you have sense you can enable this option to skip the queue completely and send all emails as soon as they are meant to be sent. Performance will suck. Your capacity for running scheduled tasks will be reduced. BUT you will have your emails delivered as close to immediately as possible. It is very safe to say that this is NOT a recommended option.

**Inline Images in Email**. Normally, Akeeba Panopticon leaves links to images in emails as-is, i.e. as links to external images. Most email clients will not render them at all by default. If you want, you can tell Akeeba Panopticon to embed these images as inline attachments. The images will always be displayed in your emails BUT your emails will be bigger, and slower to send and receive. We do not recommend enabling this feature.

**Emails with several recipients** (since version 2.6.0). How to send an email which goes to more than one person. Either way, recipients never see each other's email address. The available options are:
* One email to undisclosed recipients (default). Everyone is a blind carbon copy (BCC) recipient, and the message is addressed to `undisclosed-recipients:;`.
* One email per recipient. Use this if your mail server rejects the above. With SMTP, the emails of each language are sent over a single connection. Your mail server may still limit how many emails you can send.

> ⚠️ With one email per recipient, sending to dozens of recipients might cause a PHP (or web server) timeout. The recipients not reached by then never get the email; it is not retried. This is more likely with Immediate Email Sending enabled, or when your CRON jobs run over the web. If you have that many recipients, use the default option, or disable Immediate Email Sending and run your CRON jobs from the command line.

**Superusers receive site emails** (since version 2.6.0). Enabled by default. Should Superusers receive every email about a site, in addition to the people who look after that site (the members of the site's Viewer and Manager groups whose group option says they receive site emails, and the site's Self-serve owner)? Leave it enabled on most installations: the Superuser is the person who looks after the sites. Disable it if you run a self-service monitoring service. There the Superuser runs the service, not the customers' sites, and would otherwise receive every email about every customer's site. Emails about Panopticon itself (a new version, a registration awaiting approval) always go to all Superusers. The environment variable is `PANOPTICON_SUPERUSER_SITE_EMAILS`.

**Mail Handler**. How do you want emails to be sent? The avaialble options are:
* PHP Mail. Uses the email configuration in PHP itself. _Strongly not recommended_. This will cause emails to end up in junk / spam with most commercial hosting server configurations. Only use it if you are managing your own server and know exactly what you're doing.
* Sendmail. Uses the system's `sendmail` command to send email. Only use if your server explicitly told you to use this.
* SMTP. Uses a connection to an SMTP server to send emails. This is what most people need to use.

**Sender Address**. The From email address for your mail. Make sure that it matches the mail handler and its configuration, or your emails will end up in junk / spam as they will appear to be “spoofing” the sender address.

**Sender Name**. The human-readable name of the sender of all emails originating from Panopticon. You could use something like “My Business Name Site Monitoring”.

**SMTP Host**. The hostname (domain name) or IP address of the SMTP server used to send emails.

**SMTP Port**. The TCP/IP port used to connect to your SMTP server. Ask your host.

**SMTP Security**. Should the connection to the SMTP server be encrypted? Usually it's either None (no encryption) or TLS (also known as StartTLS). The SSL option is largely a historic artefact with no use since the early 2000s.

**SMTP Authentication**. Does your SMTP server need a username and password to connect to? Most modern SMTP servers do. If unsure, ask your host.

**SMTP Username**. The username to connect to the SMTP server. Usually, this is the same as the email address. If unsure, ask your host.

**SMTP Password**. The password to connect to the SMTP server. If unsure, ask your host.

**Send Test Email Message**. Click this button to send a test message to your email address. ⚠️ This will only work _AFTER_ saving any changes on this page. In other words, it does not use the email configuration on the page; it uses the email configuration _already saved in the application's configuration_. There are several technical reasons for this, so please don't argue it.

## Display

These options change how the Akeeba Panopticon web interface looks.

### Display Preferences

**Template**. The template to use. Only a default template is provided with Akeeba Panopticon. You can create your own template and save it in a folder under the `templates` folder if you wish. 

⚠️ Do note that if you are not using the same version of Bootstrap as Panopticon (or use a completely different CSS framework) you will have to override all view templates. This is a monumental task which is strongly contra-indicated. Most custmisation can be achieved using CSS overrides as explained in the [[Custom CSS]] page.

**CSS Theme File**. Akeeba Panopticon comes with several CSS files which change the colours of the interface. You can even create your own, see the [[Custom CSS]] page. Select which CSS file you want Panopticon to use. 

**Dark Mode**. Akeeba Panopticon can adapt its colour scheme from dark text on a bright background (Light mode) to bright text on a dark background (Dark mode). This is useful in low-light conditions and, for some people, [may even be an accessibility feature](https://www.dionysopoulos.me/dark-mode-is-the-new-black.html). This option controls when to switch between the two display modes:
* Browser preference. The display mode follows the user preference as communicated by their browser. Most browsers will, by default, use the preference set by the user in the Operating System itself.
* Always light. Always use Light mode, i.e. dark text on a bright background.
* Always dark. Always use Dark mode, i.e. bright text on a dark background (Dark mode)

**Font size**. The base font size for the interface. The default is 12 pt (points), the recommended setting in most cases. Individual users can always change the zoom level of their browser; the interface is responsive and will adapt accordingly.

**PHP Version Messages in Main Page**. Do you want to see notifications in the main (Sites Overview) page when Akeeba Panopticon detects that the PHP version you are running it on is out of date? 

**Show avatars for users**. Display avatars for users. This feature is powered by the third party service [Gravatar](https://gravatar.com/). Avatars are shown in the main menu (next to the username), and the user profile page. 

### Dashboard Preferences

The Sites Overview page has two different layouts. The classic layout is the Table format which lists all monitored sites in a table, with a lot of details which can be overwhelming. The newer layout is called Dashboard and shows one small card per site, with just the most vital information of the site displayed in it. The Table layout is static, the Dashboard layout is dynamic; its information is automatically refreshed. The options in this section control the Dashboard layout.

**Dashboard Reload Timer**. The Dashboard will reload the site information every this many seconds, unless it's paused. The default is 90 seconds.

**Maximum Displayed Items**. Akeeba Panopticon makes AJAX calls to load the sites for the Dashboard layout. Each AJAX call (HTTP request) loads up to 50 sites; this number is hard-coded and cannot be changed. The total number of sites displayed is controlled by this setting here. The default is 1000. The bigger the number the longer it takes to load the sites, and the more CPU and memory will be used by the browser. If you overdo it you may end up with an unresponsive browser window.

## Automatic Tasks

The core of Akeeba Panopticon is, of course, taking actions on sites automatically and monitoring the sites by periodically reloading their information. These features are controlled by the options in here.

### Automatic Execution of Tasks

These options control how the CRON jobs which process automatic tasks will run.

**Web CRON Key**. If you are using web-based CRON jobs you will need to provide a secret key in the URL to prevent abuse of the scheduling URL by third parties. This is the Web CRON Key here. A key is generated randomly when you install Panopticon. Here you can find out what it is, or change it.

⚠️ If you want to change the key we strongly recommend using a 32 to 50 character randomly generated password which only consists of the characters a-z, A-Z, underscore, and dash. DO NOT use accented letters, letters with diacritics, non-latin alphabets, other punctuation, or special characters. All these other characters will have to be [URL-encoded](https://en.wikipedia.org/wiki/Percent-encoding) to work, and they might be rejected by some web servers.

**Stuck Task Threshold**. A task will be considered “stuck” if it has not updated its execution status after this many minutes. Stuck tasks are considered failed. The default is 5 minutes.

⚠️ You should not need to change this setting. A lower value may catch tasks still executing correctly as “stuck”. Values which are very high may result in actually stuck task not being recognised as such. In both cases you will have problems using Akeeba Panopticon.   

**Maximum Execution Time**. The maximum number of seconds a CLI-based CRON job can execute. Please consult  the [[CRON Jobs]] documentation page for a deeper dive.

**Execution Time Bias**. After a CRON job has executed for this percentage of its Maximum Execution Time it will be stopped, even though it has not yet reached the configured Maximum Execution Time. This creates a small “buffer” to prevent timeout issues. You should not need to change this, unless you have an extremely restrictive server. But, you know what? A very restrictive server is not a good place to set up your site monitoring. You can get a much better server with no such restrictions for under US$10 a month. If you're monitoring dozens of sites it's more than worth it. Do remember that it's not just the hosting that costs money. Your time solving problems costs you money, too.

### Uptime Monitoring

Controls Akeeba Panopticon's [[Uptime Monitoring]] feature.

ℹ️ This feature can be extended with [plugins](Plugins).

**Uptime Monitoring Provider**. Choose which service will be used to report your sites' uptime. Please note that the integrated “Panopticon” provider is very basic and has some gotchas. Please read [the documentation](Uptime-Monitoring.md).

### Collecting Site Information

Akeeba Panopticon monitors your sites by periodically collecting information about your sites. 

**Frequency of Site Information Collection**. Akeeba Panopticon runs its site information update task once every 15 minutes. Any site whose information was last updated “Frequency of Site Information Collection” minutes ago or longer will have its information reloaded.

⚠️ Setting this to a very low value (15 minutes or less) may result in a perpetual loop of updating site information, especially if you have hundreds of sites. You may even end up with some sites not getting refreshed at all because it's never their turn to go through the refresh. You will definitely end up with reduced availability of the CRON jobs to perform any other tasks. Your sites will also suffer as the information collection is a pretty heavy task on sites with many extensions / plugins. Conversely, if you set this too high you will keep seeing stale information on your sites, and updates will take longer to install. Values between 30 and 90 minutes work best.

### CMS Updates

Controls the default behaviour for installing Joomla!® and WordPress core updates.

ℹ️ Using this feature requires a basic understanding of how version numbers are supposed to be read. Please consult the “[How do version numbers work?](https://www.akeeba.com/how-do-version-numbers-work.html)” page on our business site.

**When An Update Is Found**. What to do when a Joomla!® or WordPress core updates is found:
* Do Nothing. No action is taken.
* Send Email. Email users who can see the site, notifying them that an update is available.
* Install Patch Versions Only. Only install patch versions, i.e. when the _third_ number of the version has changed. For example, 1.2.**3** to 1.2.**4**. In all other cases behave like Send Email was selected. 
* Install Minor Versions Only. Only install patch and minor versions. A minor version is when the _second_ number of the version has changed. For example, 1.**2**.3 to 1.**3**.0. In all other cases behave like Send Email was selected.
* Install Any Version. Install any patch, minor, or major version. A major version is when the _first_ number of the version has changed. For example, **1**.2.3 to **2**.0.0.

ℹ️ This preference can be changed per site.

### Core File Integrity

Controls the [[Core File Integrity Check]], which verifies that your site's core CMS files have not been tampered with.

**Checksums source base URL**. The base URL the connector uses to download the reference checksums. Leave it empty to use the default `https://getpanopticon.com/checksums`. To use your own mirror, enter its base URL — without a trailing slash and without the CMS name. The connector appends `/joomla/<version>/sha256_squash.json.gz` or `/wordpress/<version>/sha256_squash.json.gz` to it, so your mirror must serve the same file layout.

ℹ️ Using a custom checksums source requires newer connector versions: Joomla! 4/5/6 connector 1.1.1+, Joomla! 3 connector 1.1.3+, or WordPress connector 1.2.1+. Older connectors ignore the setting and use the default source.

### Extension Updates

Controls the default behaviour for installing updates to Joomla!® extensions and WordPress plugins and themes.

ℹ️ Using this feature requires a basic understanding of how version numbers are supposed to be read. Please consult the “[How do version numbers work?](https://www.akeeba.com/how-do-version-numbers-work.html)” page on our business site.

**When An Extension Update Is Found**. What to do when a Joomla!® extensiono or a WordPress plugin or theme update is found. This works exactly like the “When An Update Is Found” option under CMS Updates.

Below that, you will see a table with all Joomla!® extensions and WordPress plugins and themes which have been detected across all of your sites. Each one has an “Update preference” drop-down next to it. This works the same as the **When An Extension Update Is Found** option above, but only applies to the specific extension, plugin, or theme. Use the “– Use Global –” setting to use the **When An Extension Update Is Found** option, or its per-site override.

**Security Update Override**. Applies to Joomla!® extensions only, on sites running Joomla! 5.4.9+ or 6.2+ with Panopticon Connector 1.2.2 or later. Installs an extension update automatically when its developer has marked it as a security release at or above the selected level: **None (no action based on security)** (the default), **Low or higher**, **Medium or higher**, **High and Critical**, or **Critical**. This overrides the update preference above, even when it is set to Do nothing. The Joomla!® extensions in the table below have a **Security Override** column, which lets you set a different level for each extension. Use the “Use Global” option there to use this setting. The same column is available per extension on each site, which takes precedence over the global per-extension setting. See [[Extension Updates]] for details.

The update preference for extensions, plugins, and themes can be changed per site. Both the default preference (applying to all software with an updated preference of “– Use Global –”), and the per-software setting can be changed on each site in Akeeba Panopticon.
