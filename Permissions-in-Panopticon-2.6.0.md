<!--
DRAFT, written before 2.6.0 was implemented. Before publishing, check every name and behaviour against the code.
Keep it in step with .claude/memory/permissions-2.6.0.md in the Panopticon repository.
-->

Panopticon 2.6.0 replaces its permission system with a much simpler one. This page explains the new system, why each of its rules is the way it is, and what happens to your users and groups when you upgrade.

## Why it changed

Up to version 2.5.0 a user could have six separate permissions: Superuser, Administration, View, Execute, Add Own and Edit Own. Three of them could also be given through groups, and whoever created a site had special rules of their own. Most combinations made little sense, Administration without View for example, and it was hard to predict what a given user could do. That was as true for us as it was for you.

## The new system

There are two levels of access to a site: **view** and **manage**. Managing a site includes viewing it.

A user gets access to a site in one of these ways:

* **Superuser**. Manages every site, and Panopticon itself: its configuration, users, groups, mail templates, log files, scheduled tasks and updates.
* **Self-serve**. May add sites, and manages the sites they added, except that they cannot publish or unpublish them.
* **Group role**. Every group has one role: **No access**, **Viewer** or **Manager**. The group's members have that access to the sites which belong to the group.
* **Applies to all sites**. Any group can be set to apply to all sites. Its members then have its role on every site, now and in the future, without being Superusers.

Access only adds up. If any of the above gives a user access to a site, they have it; nothing takes it away.

| What                                                                                                                          | Superuser | Self-serve       | Viewer            | Manager           |
|-------------------------------------------------------------------------------------------------------------------------------|-----------|------------------|-------------------|-------------------|
| Panopticon's configuration, users, groups, mail templates, log files, scheduled tasks, updates                                | ✔         |                  |                   |                   |
| See a site, its extensions and its Site Reports; reload its information                                                       | all sites | their own sites  | the group's sites | the group's sites |
| Edit a site; schedule updates; take backups; run scans; manage its scheduled tasks; install extensions; Download Keys         | all sites | their own sites  |                   | the group's sites |
| Delete a site                                                                                                                 | all sites | their own sites  |                   | the group's sites |
| Publish or unpublish a site                                                                                                   | all sites |                  |                   | the group's sites |
| Add a site                                                                                                                    | ✔         | ✔ (it is theirs) |                   |                   |
| Change a site's groups or its owner                                                                                           | ✔         |                  |                   |                   |

ℹ️ Adding a site means telling Panopticon to make requests to a URL of the user's choosing, from your server. Read the note about this in [[Users and Groups]] before giving the Self-serve permission to people you do not fully trust.

## Why each rule is the way it is

### The role belongs to the group

A group's role applies to all of its members. To give a client's staff different access to that client's sites, create two groups, for example "Acme viewers" and "Acme managers", and add the client's sites to both.

Groups worked this way before, with three switches instead of one role, so your existing groups carry over directly. A group can also have no role at all. This is useful for groups you only use to organise your sites, to choose who receives emails or may reset their password, to set API token limits and MCP tool restrictions, or as the default group of new users.

### Only Superusers change a site's groups or owner

A site's groups and its owner decide who can access it. If managers could change them, a manager could remove a site from a group, and lock other managers out of it, most likely without meaning to. This is why only Superusers can change them, including with the Batch button of the sites list.

### Self-serve users can delete their own sites, but not publish or unpublish them

Whether a site is published affects how much of your server's resources it uses. As a Superuser you may want to unpublish a site which misbehaves while you look into it with its owner, and the owner should not be able to undo that.

A Self-serve user can delete their own site, though. They may no longer look after it, for example because they handed it over to another site integrator. They should be able to remove it without having to ask you.

We expect Self-serve users mostly on installations which sell a self-managed site monitoring service to many customers, and designed this rule around that.

### Adding a site does not give you access to it on its own

Up to version 2.5.0 you could give someone the Add Own permission without Edit Own. They could then add sites which, depending on which version you used, they could or could not see. We cannot tell what you meant by that. From 2.6.0 the sites someone added are theirs only while they have the Self-serve permission.

### Groups which apply to all sites

Many installations have people who look after every site but should not configure Panopticon itself, such as a web agency's staff who are not its owner. Putting them in a Manager group which applies to all sites gives them exactly that, without making them Superusers. Likewise, a Viewer group which applies to all sites lets its members see every site.

This is an option of any group, rather than a special built-in group, because each group has a single role.

### Viewers can reload a site's information

Reloading the information of a site, or of its extensions, changes nothing on the site. People who can only view a site often know something has changed on it before Panopticon has noticed, and need to see that.

### Managers cannot add sites

Looking after sites and adding new ones are often different jobs. A web agency may let the contact person for each client manage that client's sites, but only let its supervisors add sites, so that nobody can overload the monitoring server.

### Viewers can see the Site Reports of their sites

If you are a web agency, you can put your clients in a Viewer group for their sites. They can then see in [[Site Reports]] what you are doing on their sites, live, without having to ask you.

### Who receives emails about a site

By default, emails about a site go to the Superusers, the site's Managers and, for sites added by a Self-serve user, that user. This suits the most common installation: one person, or a small agency, monitoring their own sites.

Other installations need something else. A self-service monitoring service only wants the site's owner to receive them. A web agency may want its clients, who are Viewers, to receive them too, to show it is on top of things. This is why each group has an option deciding whether its members receive emails about the group's sites.

Superusers do not belong to groups, so a separate option in the [[System Configuration]], **Superusers receive site emails**, decides for them. It is enabled by default: on most installations the Superuser is the person who looks after the sites, and needs to know what happens to them. If you run a self-service monitoring service, you are a Superuser, but you do not look after your customers' sites. Disable this option so that you do not receive every email about every customer's site.

### No role can act on a site without being able to configure it

Version 2.5.0 let you give a group Execute without Administration, or the other way round. Under any reasonable reading of the old rules this made little sense: someone who can update a site and take its backups is looking after that site. Version 2.6.0 deliberately has no role which can act on a site but cannot change its configuration. A group which had only one of the two is now a Manager group.

## What happens when you upgrade

Panopticon converts your users and groups automatically:

| Before 2.6.0                                        | From 2.6.0                                               |
|-----------------------------------------------------|----------------------------------------------------------|
| Superuser                                           | Superuser                                                |
| Add Own and Edit Own                                | Self-serve                                               |
| Add Own without Edit Own                            | Nothing; see below                                       |
| Edit Own without Add Own                            | Nothing; see below                                       |
| View, given to the user                             | Member of the "All sites – viewers" group                |
| Execute or Administration, given to the user        | Member of the "All sites – managers" group               |
| A group with View only                              | Viewer group                                             |
| A group with Execute or Administration              | Manager group                                            |
| A group with no permissions                         | Group with no role                                       |

The "All sites – viewers" and "All sites – managers" groups apply to all sites. The upgrade only creates them if someone needs to be put in them. If a user had several of the permissions above, they get everything the table gives for each of them.

After upgrading, check the following:

* **Users who had only one of Add Own and Edit Own.** They lose access to the sites they added, and those who had Add Own can no longer add sites. We cannot tell what these setups were meant to do, and making these users Self-serve would let those who only had Edit Own add sites, so we do neither. Make them Self-serve, or put them in a group for their sites.
* **Users who had Administration given to them.** They can manage every site, but can no longer add sites, change a site's groups or use the Batch button. Adding sites is a different job from managing them; make them Self-serve if they should still add sites.
* **Groups which had only Execute, or only Administration.** Their members can now both act on and configure the group's sites. If that is not what you want, make the group a Viewer group instead.
* **Viewers.** They can now see the Site Reports of their sites.

After the upgrade, Superusers see a notice on their dashboard listing every user whose access changed, with what they had before and what they have now. It stays there until you dismiss it, and it is also written to the log.

<!-- Check the notice's wording and location against the code before publishing. -->

### Custom code and command line scripts

The old permission names (`panopticon.admin`, `panopticon.view`, `panopticon.run`, `panopticon.addown` and `panopticon.editown`) no longer work from 2.6.0. If you have custom code in `user_code` which checks a permission, or command line scripts which create groups with `group:add --privilege`, change them before upgrading:

| Before 2.6.0                                     | From 2.6.0                                   |
|--------------------------------------------------|----------------------------------------------|
| `panopticon.view` on a site                      | view access to the site                      |
| `panopticon.run` or `panopticon.admin` on a site | manage access to the site                    |
| `panopticon.addown`                              | Self-serve                                   |
| `panopticon.editown`                             | Self-serve, on a site the user added         |
| `group:add --privilege view`                     | a group with the Viewer role                 |
| `group:add --privilege run` or `admin`           | a group with the Manager role                |

<!-- Fill in the actual PHP method names and CLI options once they exist. -->

`panopticon.super` keeps its name and meaning.

## Example: a web agency

Users:

* `root` is a Superuser.
* `staff` is a member of the "Agency staff" group.
* `acme-contact` is a member of the "Acme managers" group.
* `acme-client` is a member of the "Acme viewers" group.
* `customer` has the Self-serve permission.

Groups:

* "Agency staff", with the Manager role, applies to all sites.
* "Acme managers", with the Manager role.
* "Acme viewers", with the Viewer role.

Sites:

* "Acme main" and "Acme shop" belong to both Acme groups.
* "Agency site" belongs to no group.
* "Customer blog" was added by `customer`.

Then:

* `root` can do everything, on every site and in Panopticon itself.
* `staff` can manage all four sites, but cannot add sites, change their groups, or configure Panopticon.
* `acme-contact` can manage the two Acme sites, and cannot see the others.
* `acme-client` can see the two Acme sites and their Site Reports, and reload their information, but cannot change anything.
* `customer` can manage and delete "Customer blog", but cannot publish or unpublish it. They can add more sites of their own.
