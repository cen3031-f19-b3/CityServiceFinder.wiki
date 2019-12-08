In order to gain more fine-grained control over what a user can and cannot do, administrators can use the permission system.

## Permissions concepts

Each permission is divided into two parts, an **action** and a **context**. Permissions are displayed within the system as `action`@`context`.

### Actions
The **action** defines what this permission allows the user to do. Valid actions depend on the context, but most contexts include "create," "edit," and "delete" actions.

### Contexts
The **context** defines where the user can perform that action. This is given in the form of a path. Currently, the valid contexts are as follows:

* `/` - This permission applies to all users, categories, and services. This context must be used with care.
* `/cat` - This permission applies to all categories.
* `/cat/SomeCategoryId` - This permission applies to a single category, with the identifier `SomeCategoryId`.
* `/service` - This permission applies to all services.
* `/service/SomeServiceId` - This permission applies to a single service, with the identifier `SomeServiceId`.
* `/users` - This permission applies to all user entries.
* `/users/SomeUserId` - This permission applies to a single user entry, for the user with identifier `SomeUserId`.

Note that **contexts are recursive** - granting a user permission to perform the action `edit` in the context `/cat` also grants them permission to edit `/cat/5dc658e961ba1a6fab712ef3`.

### Special Permissions

The permission `administrator@/` permission - that is, action `administrator` on context `/` - allows that user to bypass all permission checks. Such a user can modify every aspect of the application. Administrators are displayed in the user menu with a "crown" icon, instead of the normal icon.

## The permissions menu
### Accessing the permissions menu

Permissions are accessed from the "User Management" menu, available at the `/users` URL and from the "manage users" button on the user pane (when logged in as a user with permissions to create or edit users).

![Manage Users page](https://i.imgur.com/n5a09l3.png)

Click on any username to open the "Manage Single User" side pane. The "edit roles" entry can be found near the bottom of this pane, right above the "Commit Changes" button.

![Edit User menu](https://i.imgur.com/ypJC8TO.png)

## Adding a permission

In order to add a permission to a user, simply type the *action* and *context* of that permission in the input boxes, then press "enter." The permission will display in the list below the boxes. Be sure to press "Commit Changes" when finished, in order to save your changes to the database.

## Removing a permission

Removing a permission is as simple as clicking its name in the user's permission list. Be sure to press "Commit Changes" when finished, in order to save your changes to the database.