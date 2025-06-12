---
title: Typical Setup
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
When you first get the CRM, it will usually come as a blank instance, sometimes with data populated from integrations. Typically you need to setup a number of items to get the system up and running. These include the following areas:

* [Manage Users](doc:manage-users) and [CSV Importer](doc:clients-quotes-bookings-importer) for user uploads
    * Including external accounts, targets, passwords, roles
* [Manage Roles](doc:manage-roles) 
* [Manage Teams](doc:manage-teams) 
* [Brands](doc:brands) 
* [Module Configuration](doc:module-configuration) 
* [Tag Manager](doc:tag-manager) - no tags are compulsory, but many functions in CRM rely on these being set up, we usually advise most/all CRM based tags to be setup
* [Issue Triggers](doc:issue-triggers)
* [Integrations](doc:integrations) - if you are integrating an external system which requires setup

[block:callout]
{
  "type": "success",
  "body": "Any settings in [Super Admin](doc:super-admin) will be controlled by Inspiretec"
}
[/block]

[block:api-header]
{
  "title": "With Inspiretec Reservations"
}
[/block]
  * If using Source/Sub-source or Mastercountry in both CRM and Reservations, these lists should be set up consistently in both
  * Users should come over in the Reservations import, so its best to change these users to correct details, rather than creating new. You can upload these using the [CSV Importer](doc:clients-quotes-bookings-importer)