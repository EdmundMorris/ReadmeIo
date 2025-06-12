---
title: PurchaseRecord schema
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
[block:code]
{
  "codes": [
    {
      "code": "{\n    \"id\": \"urn:jsonschema:models:PurchaseRecord\",\n    \"properties\": {\n        \"category\": {\n            \"type\": \"string\"\n        },\n        \"cost\": {\n            \"type\": \"number\"\n        },\n        \"dateTime\": {\n            \"type\": \"timestamp-millis\"\n        },\n        \"discountReason\": {\n            \"type\": \"string\"\n        },\n        \"discountValue\": {\n            \"type\": \"number\"\n        },\n        \"margin\": {\n            \"type\": \"number\"\n        },\n        \"nominalCode\": {\n            \"type\": \"string\"\n        },\n        \"notes\": {\n            \"type\": \"string\"\n        },\n        \"price\": {\n            \"type\": \"number\"\n        },\n        \"productName\": {\n            \"type\": \"string\"\n        },\n        \"quantity\": {\n            \"type\": \"integer\"\n        }\n    },\n    \"type\": \"object\"\n}",
      "language": "json"
    }
  ]
}
[/block]