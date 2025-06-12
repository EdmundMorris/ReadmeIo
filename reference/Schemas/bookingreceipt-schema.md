---
title: BookingReceipt schema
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
  "body": "Please find below the schema definition for the nested objects which make up part of this object:\n- [Booking Schema](booking-schema-1)",
  "title": "Nested Schema"
}
[/block]

[block:code]
{
  "codes": [
    {
      "code": "{\n    \"id\": \"urn:jsonschema:models:BookingReceipt\",\n    \"properties\": {\n        \"association\": {\n            \"id\": \"urn:jsonschema:models:Association\",\n            \"properties\": {\n                \"organisation\": {\n                    \"type\": \"string\"\n                },\n                \"organisationId\": {\n                    \"type\": \"objectId\"\n                },\n                \"owner\": {\n                    \"type\": \"string\"\n                },\n                \"ownerId\": {\n                    \"type\": \"objectId\"\n                }\n            },\n            \"type\": \"object\"\n        },\n        \"author\": {\n            \"type\": \"objectId\"\n        },\n        \"authorisationCode\": {\n            \"type\": \"string\"\n        },\n        \"booking\": see Booking schema,\n        \"comment\": {\n            \"type\": \"string\"\n        },\n        \"date\": {\n            \"type\": \"timestamp-millis\"\n        },\n        \"id\": {\n            \"type\": \"objectId\"\n        },\n        \"passengerIds\": {\n            \"items\": {\n                \"type\": \"string\"\n            },\n            \"type\": \"array\"\n        },\n        \"reference\": {\n            \"type\": \"string\"\n        },\n        \"type\": {\n            \"type\": \"string\"\n        },\n        \"value\": {\n            \"type\": \"number\"\n        }\n    },\n    \"type\": \"object\"\n}",
      "language": "json"
    }
  ]
}
[/block]