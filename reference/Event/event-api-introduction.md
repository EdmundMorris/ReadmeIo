---
title: Event API Introduction
excerpt: Introduction to the Events API
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
# Introduction

The Events API is used for the creation of new Event objects.

Events form part of the Activity log of a client and are used to track notable actions performed by a client, such as signing up for a newsletter or making a purchase.

Events can also be used to automatically create Enquires, Tasks or Complaints by setting up [Issue Triggers](doc:issue-triggers).

# Endpoints overview
All requests to the Events API should use the endpoint `/api/external/events`
[block:callout]
{
  "type": "warning",
  "title": "Deprecated URLs",
  "body": "Please note that any Event API endpoints not covered by this document are deprecated. Any websites or connectors using an old endpoint should be migrated to the updated endpoint. Deprecated URLs include `/api/latest/event` and `/api/v1.18/event`"
}
[/block]
# Unique IDs

The events endpoint requires a client (visitor/user) ID or cookie ID to work.

If you set ignorecookie to true (as you should with a server-side implementation) then you will need to send an ID with the request.

Email is treated as an ID, but in the absence of email, you can send other values as the ID (such as telephone or a CMS generated unique).

[block:callout]
{
  "type": "danger",
  "body": "For most clients, you should use ignoreCookie: True - if you implement the events API from a CMS or similar, it will use the cookie ID from there and assume all API requests come from the same client"
}
[/block]
# Browser vs Server

There are two means of interfacing with the Events API:
- via a browser request (i.e. trail.js)
- via a server request
[block:callout]
{
  "type": "success",
  "title": "Server Side Implementation",
  "body": "It is preferred that server-side requests are utilised rather than via the client's browser because this is found to be more reliable. For example, there is a risk of events failing to be captured if there is an AdBlocker installed or if Javascript is turned off in the client's browser.\n\nPlease use ignorecookie:true else it may pick up on the CMS session."
}
[/block]
## Suggested values for the `type` field
[block:parameters]
{
  "data": {
    "0-0": "booked",
    "1-0": "searched",
    "2-0": "viewed",
    "3-0": "authenticated",
    "4-0": "downloaded",
    "5-0": "posted",
    "6-0": "favourited",
    "7-0": "addedtobasket",
    "8-0": "purchased",
    "9-0": "called",
    "10-0": "emailed",
    "11-0": "quoted",
    "12-0": "enquired",
    "13-0": "readreview",
    "14-0": "signedup",
    "h-0": "Types"
  },
  "cols": 1,
  "rows": 15
}
[/block]
## Phone numbers

In the visitor object, you can send through different types of phone number 

homeNumber - this will map to Home in Contact Numbers
mobileNumber - this will map to Mobile in Contact Numbers
officeNumber - this will map to Office in Contact Numbers
contactNumber - this will map to Other in Contact Numbers