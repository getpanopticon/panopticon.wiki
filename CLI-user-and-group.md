# CLI: User and Group Management

The `user:*` and `group:*` CLI commands let you manage accounts and access control entirely from the command line — no web interface required. This is invaluable for scripted deployments, headless installations, CI/CD pipelines, and bulk onboarding of client users.

## user namespace

### user:create

Creates a Super User account with full administrative access. This is the command to run first when setting up Panopticon in a headless or automated environment — it creates the initial administrator account regardless of whether a web interface is available. The `panopticon.super` permission is always granted; you cannot create a non-super user with this command (see `user:add` instead).

Run without options for an interactive prompt that validates password strength and email format as you type.

```bash
# Non-interactive — suitable for setup scripts and CI pipelines
php cli/panopticon.php user:create \
    --username admin \
    --password "MyStr0ngP@ss!" \
    --email admin@example.com \
    --name "Site Administrator"

# Overwrite an existing account — useful for resetting a forgotten admin password
php cli/panopticon.php user:create \
    --username admin \
    --password "NewP@ss2025!" \
    --email admin@example.com \
    --overwrite
```

| Option | Description |
|---|---|
| `--username` | The login username |
| `--password` | The account password (must pass strength check) |
| `--email` | The email address |
| `--name` | Display name (defaults to the username if omitted) |
| `--overwrite` | Update the account if it already exists instead of erroring |

> **Tip:** Use `--overwrite` in idempotent provisioning scripts so the command succeeds whether or not the account already exists.

---

### user:add

Creates a user with a specific, controlled set of permissions. Unlike `user:create`, this command does **not** automatically grant Superuser access. A user can have two permissions: `panopticon.super` and `panopticon.selfserve`. A user who has neither gets all their access from the groups they belong to, so create them without `--permission` and put them in a group (users are added to groups in the web interface; there is no CLI command for it yet).

```bash
# A user with no permissions of their own. Their access comes from their groups.
php cli/panopticon.php user:add \
    --username monitor \
    --password "V1ewOnly#Pass" \
    --email monitor@agency.com

# A self-service user: can add sites, and manages the sites they added
php cli/panopticon.php user:add \
    --username customer \
    --password "Cust0mer#Pass" \
    --email customer@example.com \
    --permission panopticon.selfserve
```

**Available permissions**

| Permission | What it grants |
|---|---|
| `panopticon.super` | Superuser: manages every site and Panopticon itself (equivalent to `user:create`) |
| `panopticon.selfserve` | Self-serve: can add sites, and manages the sites they added, except publishing or unpublishing them |

Pass `--permission` multiple times to combine permissions. If you omit `--permission` entirely, the account is created with no permissions at all.

The permission names `panopticon.view`, `panopticon.run`, `panopticon.admin`, `panopticon.addown` and `panopticon.editown` were removed in version 2.6.0. The command refuses them with an error which tells you what to use instead. See [[Permissions in Panopticon 2.6.0]].

---

### user:list

Lists all user accounts with their numeric IDs, usernames, display names, and email addresses. Run this first when you need the numeric ID for `user:set`, `user:delete`, or `user:config:*`.

```bash
# List all users
php cli/panopticon.php user:list

# Filter to accounts matching a search term
php cli/panopticon.php user:list --search alice

# Machine-readable JSON output for scripting
php cli/panopticon.php user:list --format json
```

---

### user:set

Updates one or more properties of an existing user account. You must provide the numeric user ID (use `user:list` to find it). At least one update option is required; you can combine several in a single call.

```bash
# Change a user's email address
php cli/panopticon.php user:set 3 --email new@example.com

# Reset a user's password
php cli/panopticon.php user:set 3 --password "Br@ndNew2025!"

# Rename the account and update the display name at the same time
php cli/panopticon.php user:set 3 --username newname --name "New Display Name"
```

| Option | Description |
|---|---|
| `--username` | New login username |
| `--password` | New password |
| `--email` | New email address |
| `--name` | New display name |

---

### user:delete

Permanently deletes a user account by its numeric ID. There is no confirmation prompt, so take care when using this in scripts. Find the ID with `user:list` first.

```bash
php cli/panopticon.php user:delete 42
```

> **Warning:** Deletion is immediate and irreversible. If you are scripting bulk user removal, double-check your ID list before running.

---

### user:config:list

Lists all configuration parameters stored for a specific user — UI preferences, display settings, web push subscriptions, and so on. Useful for auditing user preferences or debugging unexpected UI behaviour for a specific account.

```bash
php cli/panopticon.php user:config:list 3
php cli/panopticon.php user:config:list 3 --format json
```

---

### user:config:get

Retrieves the current value of a single user configuration parameter.

```bash
php cli/panopticon.php user:config:get 3 display.darkmode
php cli/panopticon.php user:config:get 3 display.base_font_size
```

---

### user:config:set

Sets a user configuration parameter directly, without that user needing to log in. Handy for provisioning consistent UI defaults across accounts in a scripted setup, or for correcting a broken preference that is preventing a user from using the interface normally.

```bash
# Enable dark mode for user ID 3
php cli/panopticon.php user:config:set 3 display.darkmode 1

# Set a specific font size
php cli/panopticon.php user:config:set 3 display.base_font_size 14
```

---

## group namespace

Groups let you control which users can see and operate which sites. Every group has a **role**: `none`, `viewer` or `manager`. A user who belongs to a group has the group's role on the sites associated with it, or on every site if the group applies to all sites. Managing groups from the CLI is particularly useful when scripting multi-tenant deployments where each client organisation gets its own group.

---

### group:add

Creates a new group or updates an existing one. Run without options for an interactive prompt. In a non-interactive run `--title` and `--role` are required. When used with `--overwrite`, the existing group's settings are replaced entirely with the ones specified in the current command.

```bash
# Create a client group whose members can only see the group's sites
php cli/panopticon.php group:add \
    --title "Acme Corp" \
    --role viewer

# Create a group of the agency's staff, who manage every site
php cli/panopticon.php group:add \
    --title "Agency staff" \
    --role manager \
    --all-sites

# Update an existing group (replaces its current settings)
php cli/panopticon.php group:add \
    --title "Acme Corp" \
    --role manager \
    --overwrite
```

| Option | Description |
|---|---|
| `--title` (`-t`) | The group's title |
| `--role` (`-r`) | `none`, `viewer` or `manager`. See below |
| `--all-sites` | The group applies to all sites, current and future. Off by default; `--no-all-sites` turns it off |
| `--site-emails` | The group's members receive the emails about its sites. When omitted it follows the role: on for `manager`, off for `viewer` and `none`. `--no-site-emails` turns it off. It has no effect for the role `none` |
| `--overwrite` (`-o`) | Update the group if it already exists instead of erroring |

**Roles**

| Role | What it grants on the group's sites |
|---|---|
| `none` | Nothing. The group only organises sites, chooses email recipients, sets API token limits and MCP tool restrictions |
| `viewer` | See the sites, their extensions and Site Reports; reload their information |
| `manager` | Everything a viewer can do, and edit, update, back up, scan, schedule tasks, install extensions, delete, publish and unpublish the sites |

The `--privilege` option was removed in version 2.6.0. Use `--role viewer` instead of `--privilege panopticon.view` alone, and `--role manager` instead of any group with `panopticon.run` or `panopticon.admin`. See [[Permissions in Panopticon 2.6.0]].

---

### group:list

Lists all groups with their numeric IDs, titles, roles, whether they apply to all sites, and whether their members receive emails about the sites. Use this to find the numeric ID you need when assigning a group to a site via `site:add --groups`, or when you need to reference a group in other commands.

```bash
php cli/panopticon.php group:list
php cli/panopticon.php group:list --search acme
php cli/panopticon.php group:list --format json
```

---

### group:delete

Deletes a group by its numeric ID. Find the ID with `group:list` first. Deleting a group removes the access-control association between its member users and the sites assigned to that group — it does not delete users or sites.

```bash
php cli/panopticon.php group:delete 5
```

---

## Common workflows

### Scripted initial setup

When provisioning a fresh Panopticon installation non-interactively (e.g. in a Docker entrypoint or Ansible playbook), the typical sequence is:

```bash
# Create the initial super admin
php cli/panopticon.php user:create \
    --username admin \
    --password "${ADMIN_PASSWORD}" \
    --email "${ADMIN_EMAIL}" \
    --name "Administrator"

# Create a client group
php cli/panopticon.php group:add \
    --title "Acme Corp" \
    --role manager

# Create a user for that client; add them to the group in the web interface
php cli/panopticon.php user:add \
    --username acme_ops \
    --password "${CLIENT_PASSWORD}" \
    --email "ops@acmecorp.example"
```

### Auditing access

To review what accounts and groups exist:

```bash
php cli/panopticon.php user:list --format json > users.json
php cli/panopticon.php group:list --format json > groups.json
```

### Resetting a locked-out admin password

If an admin has lost access and you have shell access to the server:

```bash
# Find the username
php cli/panopticon.php user:list --search admin

# Reset the password by overwriting the account
php cli/panopticon.php user:create \
    --username admin \
    --password "Temp#Pass9999!" \
    --email admin@example.com \
    --overwrite
```
