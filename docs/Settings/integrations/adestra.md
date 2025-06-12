---
title: Adestra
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
## Account Setup

There are 4 fields required to link your Adestra account to Holistic
  * Name - an internal name for the setup (in case multiple accounts are required)
  * Endpoint URL - that is found in Adestra
  * Username - Adestra username
  * Password - Adestra password

## Linking Segments

Here is the area you chose which [Segmentation](doc:segmentation) segments to link to which Adestra data lists.

### Setup
- Account selection - if you have multiple Adestra accounts you can chose which to use here
- Sync All - this will re-run the segments and re-sync the data with the Adestra data list
- Add Segment - here you can setup a new segment to datalist link
    - Segment select - select a segment to power the list
    - List name - this should be the same as the list name in Adestra
    - List ID - this should be the same as the list ID in Adestra
    - Core table ID - this should be the same as the core table ID in Adestra
    - Owner user ID - this should be the same as the owner user ID in Adestra
    - Workspace name - this should be the same as the workspace name in Adestra
    - Auto sync - this will automatically send the data to Adestra daily
    - Replace
        - if ticked - this will replace ALL data in the data list, wiping the old data - this is used for transnational style emails
        - if not ticked - this will add to the data in the data list, not wiping the old data - this is used for campaign style emails
[block:callout]
{
  "type": "danger",
  "body": "Please note the replace options carefully!"
}
[/block]
### Management 
The list view in segments allows a user to
  - Sync - re-sync one segment
  - Edit - change details setup as per the above setup section
  - Delete 
[block:callout]
{
  "type": "info",
  "title": "Auto-Sync",
  "body": "The exact time of the auto-sync is setup by Inspiretec and not configurable to the end user"
}
[/block]

[block:callout]
{
  "type": "warning",
  "title": "Unsubscribes",
  "body": "Please note the Adestra integration does not support unsubscribes"
}
[/block]

[block:callout]
{
  "type": "warning",
  "title": "IP Ranges",
  "body": "If Holistic is closed to the internet and Adestra is used, the following IPs need to be whitelisted\n185.54.72.0/22\n46.236.37.0/24\n81.29.79.128/26\n185.187.166.0/24"
}
[/block]