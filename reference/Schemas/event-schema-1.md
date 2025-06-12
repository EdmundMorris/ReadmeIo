---
title: Event Schema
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
      "code": "{\n  \"type\" : \"object\",\n  \"properties\" : {\n    \"association\" : {\n      \"type\" : \"object\",\n      \"properties\" : {\n        \"owner\" : {\n          \"type\" : \"string\"\n        },\n        \"ownerId\" : {\n          \"type\" : \"objectId\"\n        },\n        \"organisation\" : {\n          \"type\" : \"string\"\n        },\n        \"organisationId\" : {\n          \"type\" : \"objectId\"\n        }\n      }\n    },\n    \"_id\" : {\n      \"type\" : \"objectId\"\n    },\n    \"type\" : {\n      \"type\" : \"string\"\n    },\n    \"created\" : {\n      \"type\" : \"timestamp-millis\"\n    },\n    \"modified\" : {\n      \"type\" : \"timestamp-millis\"\n    },\n    \"context\" : {\n      \"type\" : \"string\"\n    },\n    \"details\" : {\n      \"type\" : \"object\"\n    },\n    \"tags\" : {\n      \"type\" : \"array\",\n      \"items\" : {\n        \"type\" : \"object\",\n        \"properties\" : {\n          \"key\" : {\n            \"type\" : \"string\"\n          },\n          \"values\" : {\n            \"type\" : \"array\",\n            \"items\" : {\n              \"type\" : \"any\"\n            }\n          }\n        }\n      }\n    },\n    \"visitorId\" : {\n      \"type\" : \"number\"\n    },\n    \"ip\" : {\n      \"type\" : \"string\"\n    },\n    \"userAgent\" : {\n      \"type\" : \"string\"\n    },\n    \"sessionId\" : {\n      \"type\" : \"string\"\n    },\n    \"url\" : {\n      \"type\" : \"string\"\n    }\n  }\n}\n",
      "language": "json"
    }
  ]
}
[/block]