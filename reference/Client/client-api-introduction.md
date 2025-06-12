---
title: Client API Introduction
excerpt: Introduction to the Client API
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
The Client API makes up part of the CRM External API and consists of six API endpoints which will be used to import and export client-centric data to and from an external source.
[block:api-header]
{
  "title": "Endpoints overview"
}
[/block]
Here you will find a quick description of each endpoint available in the API:
 
## Client "create" endpoint
This will be used to upload a new client, i.e. one which does not currently exist in CRM
 
## Client "read" endpoint
This will be used to read a client, including name, address, etc. However associated objects such as bookings and quotes are not included.
 
## Client "update" endpoint
This will be used to modify an existing client, i.e. the client must already exist in CRM to use this endpoint. Note that the request must include the entire client, not just the fields to be modified.
 
## Client "delete" endpoint
This will be used to remove a client from CRM.
 
## Client "search" endpoint
This is the only endpoint which processes multiple clients. It will return a paginated list of all clients who meet the given search criteria. Example use cases include finding all clients who have been modified in the past 24 hours.
 
## Client "details" endpoint
This endpoint will return a client, similar to the "read" endpoint, however also returns associated objects including bookings, quotes, etc.