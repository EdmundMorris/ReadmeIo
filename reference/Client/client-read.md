---
title: Client Read
excerpt: >-
  This "read" endpoint will be used to read a client, including name, address,
  etc. However associated objects such as bookings and quotes are not included.
api:
  file: client.json
  operationId: client-read
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
[block:callout]
{
  "type": "info",
  "body": "Please note that if there are multiple matching clients then only the first match will be returned using this endpoint, however you may choose to use the search endpoint which will return all matching clients. If searching via the _id field then there will only ever be one matching client.",
  "title": "Single client only"
}
[/block]