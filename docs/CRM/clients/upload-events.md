---
title: Upload Events
excerpt: >-
  The Client module allows you to upload events manually at once, creating an
  event on the client record
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
The Client module allows you to upload events manually at once, creating an event on the client record. For example this can be used to upload events for clients included in a direct mail campaign. 
[block:api-header]
{
  "type": "basic",
  "title": "Upload Events"
}
[/block]
Events can be manually uploaded to CRM using a CSV. The CSV is uploaded to CRM in the Clients screen using the menu,  located top left next to the 'create client' button. If successfully uploaded each row will appear as an event on the clients history tab.  

The CSV be formatted in the same way the table is below. 
[block:parameters]
{
  "data": {
    "h-0": "Userid",
    "h-1": "Type",
    "h-2": "Context (Brand)",
    "h-3": "Date",
    "h-4": "Time",
    "h-5": "Tag",
    "0-5": "brocure:Mexico;brochureid:121;sender:DPD",
    "0-4": "23:11",
    "0-3": "2017-02-28",
    "0-2": "Europe",
    "0-1": "directmail",
    "0-0": "2322121"
  },
  "cols": 6,
  "rows": 1
}
[/block]
The Userid supports both the long ID and friendly ID of a user

Type can be any value but we recommend using these values [Event API Introduction](ref:event-api-introduction#suggested-values-for-the-type-field)