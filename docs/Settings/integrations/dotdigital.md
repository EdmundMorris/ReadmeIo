---
title: Dotdigital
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
# Sync Contacts

## Account Setup

There are 4 fields required to link your Dotdigital account to CRM
  * Name - an internal name for the setup (in case multiple accounts are required)
  * Endpoint URL - that is found in Dotdigital - please ensure to use the full address starting with https://
  * Username - Dotdigital username


## Linking Segments

Here is the area you chose which [Segmentation](doc:segmentation) segments to link to which Dotdigital address books.

### Setup
- Account selection - if you have multiple Dotdigital accounts you can chose which to use here
- Sync All - this will re-run the segments and re-sync the data with the Dotdigital address book
- Add Segment - here you can setup a new segment to address book
    - Segment select - select a segment to power the list
    - List name - this should be the same as the address book name in Dotdigital
    - List ID - this should be the same as the list ID in Dotdigital
    - Auto sync - this will automatically send the data to Dotdigital daily
    - Replace
        - if ticked - this will replace ALL data in the address book, wiping the old data - this is used for transnational style emails
        - if not ticked - this will add to the data in the address book, not wiping the old data - this is used for campaign style emails

### Management 
The list view in segments allows a user to
  - Sync - re-sync one segment
  - Edit - change details setup as per the above setup section
  - Delete
[block:callout]
{
  "type": "info",
  "body": "The exact time of the auto-sync is setup by Inspiretec and not configurable to the end user",
  "title": "Auto-Sync"
}
[/block]
##Synced Detail
  * Email
  * First name
  * Last name
  * Full name
  * Account holder
  * Preferred brand
  * Title


# Unsubscribes

We synchronise the overall unsubscibe list in Dotdigital to the CRM unsubscribes list.

When an unsubscribe happens in Dotdigital automatically receives them and we populate the unsubscribe list in CRM, found [here](doc:email-campaigns). We also upload CRM unsubscribes to Dotdigital unsubscribe list.

The email channel on the marketing preference tab on the [Client Record](doc:client-record) to automatically reflect the unsubscribed status.