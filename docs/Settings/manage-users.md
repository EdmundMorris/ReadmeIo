---
title: Manage Users
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/7ed4c7b-Settings_-_Manage_Users.jpg",
        "Settings - Manage Users.jpg",
        3840,
        2160,
        "#ddc3d0"
      ],
      "caption": "",
      "sizing": "full"
    }
  ]
}
[/block]
On the user list view you will see the user Avatar, Name, Email, Locked, Last Lock Date, Role. There are also the following action buttons:
  * Calendar - to enter user leave. This will remove a user from auto allocation when they are on leave.
  * Setting cog - to enter a users target and stretch target by periods.
  * Pen - to edit user
  * Bin - to delete a user (this should only be used if a user has been added in error) Any existing users leaving the business should be deactivated. 

A user will be locked if they enter their password incorrectly 3 times. They can request to password reset or a user with access to Manage Users including Inspiretec support can also unlock the user if they have remembered their password and would prefer not to change it.

This allows a user to add/edit/remove people from/in their organisation. There are several fields on a user:
  * Name
  * Email - will be used as their login username and password reset link.
  * Inspiretec Reservations Username - if you are linked up to Inspiretec Reservations, you can view or edit the username to link up your Inspiretec Reservations account to your CRM one
  * Roles - granting access to specific modules. Please see [Manage Roles](doc:manage-roles) on how to set these up.
  * Password - can set or reset passwords.
  * Passwords must abide by best practice - length min 8 digits, characters must contain 1 digit 1 upper 1 lower 1 special
  * Restrict Brand - here if you have [Brands](doc:brands) set up, you can choose the restrict a user to only see certain brands, based on whether or not the "Restrict Brand" permission is set in [Manage Roles](doc:manage-roles)
[block:api-header]
{
  "title": "Deactivated Users"
}
[/block]
Deactivated users will be hidden by default but you can view them clicking "View Deactivated Users"  

* When a user limit is set in the CRM, a user does not be able to add or activate users once the limit is reached 
  * A user set as “inactive” does not count towards the user limit
  * An “inactive” user is not able to log in
  * An “inactive” user does not appear in “assignee” dropdowns
  * When users are imported from Inspiretec Reservations (auto-created), user are defaulted to “inactive”
[block:callout]
{
  "type": "success",
  "title": "Tip for (not) removing users",
  "body": "We advise against deleting users else they will not be against their booking/quotes and you will lose historical reporting.\nTo help with this, some of our clients will rename users zzz-initials"
}
[/block]

[block:api-header]
{
  "title": "User Limits"
}
[/block]
In this screen, you can also see how many users you are allowed in your organisation.

This limit is set by your account manager, Inspiretec users and deactivated users do not count towards your limit.

If you reach your limit you will not be able to create or reactivate users.


[block:api-header]
{
  "title": "Inspiretec Reservations Users"
}
[/block]
If you use Inspiretec Reservations, we recommend you create a CRM user before the Inspiretec Reservations user creates their first quote, making sure to add the Inspiretec Reservations username so the bookings/quotes link to that CRM user.

If you do not do the above, a new user will be created when the first quote/booking gets imported. It will look something like 011d3c6e-1394-4cf2-ab85-2d0a43220554@inspiretec.com and will be set as deactivated. You can edit the email of this user, give it a password, roles etc then it will be linked to the Inspiretec Reservations user already.