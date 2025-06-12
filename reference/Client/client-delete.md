---
title: Client Delete
excerpt: This will be used to remove a client from CRM.
api:
  file: client.json
  operationId: client-delete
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
  "body": "We do not support deletion using any fields other than _id. If you want to delete using another field such as e-mail address then please use the client search endpoint to find the corresponding _id field.",
  "title": "Delete requests require the _id field"
}
[/block]