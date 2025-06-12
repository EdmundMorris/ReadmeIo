---
title: Cycle Product Code
excerpt: ''
api:
  file: client.json
  operationId: cycle-product-code
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
The reason for this is endpoint is to ensure that not too many purchases get attributed to a single clients (mainly from the EPOSnow integration). When thousands of purchases get attributed to one client then the client view becomes unresponsive and in time it may also be that the mongo document size would be exceeded causing errors. So the idea is simply to change the names of these clients on a regular basis, e.g. monthly, so that new ones would be created each month.

When this endpoint is used then all clients with the name "Non Resident &lt;Product Code&gt;" are changed to "Non Resident &lt;Product Code&gt; to YYYY-MM-DD".