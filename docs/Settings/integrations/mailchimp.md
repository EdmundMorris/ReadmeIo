---
title: Mailchimp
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
[block:api-header]
{
  "title": "**Account Setup**"
}
[/block]
There are 4 fields required to link your Mailchimp account to CRM
  * Name - an internal name for the setup (in case multiple accounts are required)
  * Sending Domains e.g. "inspiretec.com" (Separated by commas) 
  * MailChimp Audience Name (must match exactly) 
  * Password - should be API Key (you will get this in you MailChimp account in Profile > Extras > API Keys) 
  * Unsubscriber Sync - Enable unsubscriber sync (see unsubscribe section below)


[block:api-header]
{
  "title": "**Setup**"
}
[/block]
You will need to set up MailChimp in Settings > Email Settings

* Once this is completed you can create an email or emails for MailChimp Campaigns by going to Marketing > Email Builder
* When creating the Email you will need to select the email config you set up for MailChimp in Email Settings
* You can then set up your campaigns in Marketing > Campaigns
* These will then be synched to your MailChimp account

# Unsubscribes

If Unsubscriber Sync is switched on, we will synchronise the overall unsubscibe list in MailChimp to the CRM unsubscribes list.

When an unsubscribe happens in MailChimp automatically receives them and we populate the unsubscribe list in CRM, found [here](doc:email-campaigns). We also upload CRM unsubscribes to MailChimp unsubscribe list.

The email channel on the marketing preference tab on the [Client Record](doc:client-record) to automatically reflect the unsubscribed status.

* Unsubscribe list is set to sync every 24 hours.