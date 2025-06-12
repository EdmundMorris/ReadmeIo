---
title: ClientSearch Schema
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
[block:callout]
{
  "type": "info",
  "body": "Please find below the schema definition for the nested objects which make up part of this object:\n- [Client Schema](client-schema-1)",
  "title": "Nested schema"
}
[/block]

[block:code]
{
  "codes": [
    {
      "code": "{\n  \"type\" : \"object\",\n  \"properties\" : {\n    \"results\" : {\n      \"type\" : \"array\",\n      \"items\" : {\n        \"type\" : Client (see Client Schema page)\n      }\n    },\n    \"_meta\" : {\n      \"type\" : \"object\",\n      \"properties\" : {\n        \"results\" : {\n          \"type\" : \"number\"\n        },\n        \"totalPages\" : {\n          \"type\" : \"number\"\n        },\n        \"currentPage\" : {\n          \"type\" : \"number\"\n        },\n        \"pageSize\" : {\n          \"type\" : \"number\"\n        }\n      }\n    }\n  }\n}",
      "language": "json"
    }
  ]
}
[/block]