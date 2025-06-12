---
title: Outlook 365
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
## Setting up Outlook 365 in CRM

> 📘 Inspiretec will setup the CRM to be accessible on these IP ranges [https://docs.microsoft.com/en-us/office365/enterprise/urls-and-ip-address-ranges](https://docs.microsoft.com/en-us/office365/enterprise/urls-and-ip-address-ranges)

> 📘 Inspiretec will need to setup Outlook in [Super Admin](doc:super-admin)

To setup Outlook 365, go to Integrations and setup your credentials.

Once set up each time a user logs in, it will ask them to link their credentials if they are not linked currently.

To link your account click the Outlook link which will take you an Office 365 page, you will log in here with your Microsoft credentials.

## Setting up Outlook 365 in Outlook

Use this guide to set up an application in Office. Once set up Inspiretec will need the application "id" and "secret" to configure our side.

[https://docs.microsoft.com/en-us/office/office-365-management-api/get-started-with-office-365-management-apis](https://docs.microsoft.com/en-us/office/office-365-management-api/get-started-with-office-365-management-apis) 

## What does the Integration do?

If a client/agent which exists in the system (with their email set in client details) emails a user, which has linked their Microsoft account to their CRM account, then the email will be logged as an event on the client profile.

If a user, which has linked their Microsoft account to their CRM account, emails a client/agent which exists in the system (with their email set in client details), then the email will be logged as an event on the client profile.

The events include:

* Subject
* Direction
* Date/time 

> ❗️ This will log **ALL** emails which fall into the above criteria.
>
> This means that if [jim@travel.co.uk](mailto:jim@travel.co.uk) is a CRM user, and puts his email as the client's email. All emails Jim receives will be logged.
