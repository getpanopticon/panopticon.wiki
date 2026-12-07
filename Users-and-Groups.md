Panopticon uses a simple access control system. A user gets access to a site in one of two ways: by being a Superuser, or through the groups they belong to. A third, narrow way is the **Self-serve** permission, for the sites a user added themselves.

There are two levels of access to a site: **view** and **manage**. Managing a site includes viewing it. Access only adds up; nothing takes it away. The page [[Permissions in Panopticon 2.6.0]] explains the reasoning behind each rule, and what happens to your users and groups when you upgrade from an earlier version.

Moreover, Groups serve a secondary purpose: they allow for _site organisation_. They work like tags. Wherever you see a list of sites, you can filter that list by Group (this feature was added in Panopticon 1.0.5).

## Users

Users control who can log into Panopticon and what they can do. Every user can belong to zero or more Groups.

Every user can be given zero or more of the following Permissions:

* **Superuser**. Manages every site, and gives access to application-level configuration pages: the system configuration, users, groups, mail templates, log files, all scheduled tasks and Panopticon's own updates. You need at least one User account with this permission. Try to keep the number of Superusers to a minimum and only use them for configuration and maintenance of the system, and for looking after the sites if you are the only person who does.
* **Self-serve**. Can add sites, and manages the sites they added, i.e. the sites whose Created By is this user. They can edit them, schedule updates, take backups and so on, and delete them. They **cannot** publish or unpublish them, or change their groups. Adding a site gives no access to it unless the user has this permission.

That is all. There are no other user-level permissions: all other access comes from groups, which you see below.

To create self-service users, give them the **Self-serve** permission.

ℹ️ Bear in mind that adding a site means telling Akeeba Panopticon to make a request to a URL of the user's choosing, from your server, and show them the result. If the users you grant **Self-serve** to are not people you trust — for example, if they are clients who pay you for monitoring — you should also review the **Forbidden IP Ranges** and **Connection Doctor access** options described in [[System Configuration]], so that they cannot point your server at your own internal network and read what comes back. That page also explains, under “A block list is always observable”, what such users can and cannot infer about your network whatever you configure, so that you can make an informed decision about whether this use case suits you at all.

## Groups

Every group has a name and a **Role**:

* **No access**. The group gives its members no access to any site. Use it to organise sites, to choose who receives emails or may reset their password, to set API token limits and MCP tool restrictions, or as the default group of new users.
* **Viewer**. The members can see the group's sites, their extensions and their [[Site Reports]], and can reload their information. They cannot change anything.
* **Manager**. The members can do everything a Viewer can. They can also edit the group's sites, schedule updates, take backups, run scans, manage the sites' scheduled tasks, install extensions, set Download Keys, delete the sites, and publish or unpublish them. They cannot add sites.

There are two more settings:

* **Applies to all sites**. If enabled, the group counts as being attached to every site, current and future, so its role applies on every site. This is how you give staff who are not Superusers access to everything: a Manager group which applies to all sites.
* **Members receive emails about the group's sites**. Whether the group's members are sent the emails about the sites they have access to. For a new group it follows the role: on for Manager, off for Viewer. It has no effect for the role No access. Superusers do not belong to groups; the option **Superusers receive site emails** in [[System Configuration]] decides for them.

A group's role applies to the sites which belong to that group, as long as the user also belongs in that Group.

A client's viewers and managers are two groups, both attached to that client's sites.

Since a site's Groups decide who can do what with it, only Superusers can change them, either on the site's edit page or with the Batch button of the sites list. Only Superusers can change a site's owner.

Who may do what, in summary:

| What                                                                                        | Superuser | Self-serve       | Viewer            | Manager           |
|---------------------------------------------------------------------------------------------|-----------|------------------|-------------------|-------------------|
| Configuration, users, groups, mail templates, logs, all scheduled tasks, Panopticon updates | ✔         |                  |                   |                   |
| See a site, its extensions and Site Reports; reload its information                        | all sites | their own sites  | the group's sites | the group's sites |
| Edit a site; updates, backups, scans, its scheduled tasks, install extensions               | all sites | their own sites  |                   | the group's sites |
| Delete a site                                                                               | all sites | their own sites  |                   | the group's sites |
| Publish or unpublish a site                                                                 | all sites |                  |                   | the group's sites |
| Add a site                                                                                  | ✔         | ✔                |                   |                   |
| Change a site's groups or owner                                                             | ✔         |                  |                   |                   |

## Advanced access control

It's easier to understand how to put everything together with an example.

We have four users:

* `root`, a Superuser. Does not belong to any Group.
* `secretary`, with no permission. Belongs to the Secretarial group.
* `operator`, with no permission. Belongs to the Operators group.
* `manager`, with no permission. Belongs to the Secretarial and Admins groups.

We have three groups:

* `Secretarial`, with the Viewer role.
* `Operators`, with the Manager role.
* `Admins`, with the Manager role.

We have two sites:

* `Main Site`, belongs to the Secretarial, Operators, and Admins group.
* `Super Secret Site`, does not belong to any group.

The `root` user can see and manage both sites.

The `manager` user can only see the `Main Site`. They can edit its configuration and execute updates on it, because they are in the Admins group, which is a Manager group.

The `operator` user can only see the `Main Site`. They are in a Manager group, so they can do everything the `manager` user can on it.

The `secretary` user can only see the `Main Site`. They can see its information and its Site Reports, but cannot change anything.

If we now enable **Applies to all sites** for the Admins group, `manager` can see and manage the `Super Secret Site` as well.

**Your takeaway**: By creating appropriate groups and assigning them to your users and sites, you can give your clients' staff access to the Panopticon pages for their sites. You are not exposing your other clients' sites to them - Panopticon remains mum about these other sites to these users. By choosing between the Viewer and the Manager role you can prevent your clients from carrying out potentially problematic operations on their sites in Panopticon.

## User Registration

Panopticon supports optional self-registration, allowing new users to create their own accounts from the login page. Two registration modes are available: **Admin Approval** (administrator must review and approve each account) and **Self-Approval** (users activate via email). Registration includes CAPTCHA protection, forbidden username blocking, email domain restrictions, and password complexity enforcement.

For full details see the [[User Registration]] page. Registration is configured in the **Registration** section of [[System Configuration]].