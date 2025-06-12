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
```json
{
  "type" : "object",
  "properties" : {
    "association" : {
      "type" : "object",
      "properties" : {
        "owner" : {
          "type" : "string"
        },
        "ownerId" : {
          "type" : "objectId"
        },
        "organisation" : {
          "type" : "string"
        },
        "organisationId" : {
          "type" : "objectId"
        }
      }
    },
    "_id" : {
      "type" : "objectId"
    },
    "type" : {
      "type" : "string"
    },
    "created" : {
      "type" : "timestamp-millis"
    },
    "modified" : {
      "type" : "timestamp-millis"
    },
    "context" : {
      "type" : "string"
    },
    "details" : {
      "type" : "object"
    },
    "tags" : {
      "type" : "array",
      "items" : {
        "type" : "object",
        "properties" : {
          "key" : {
            "type" : "string"
          },
          "values" : {
            "type" : "array",
            "items" : {
              "type" : "any"
            }
          }
        }
      }
    },
    "visitorId" : {
      "type" : "number"
    },
    "ip" : {
      "type" : "string"
    },
    "userAgent" : {
      "type" : "string"
    },
    "sessionId" : {
      "type" : "string"
    },
    "url" : {
      "type" : "string"
    }
  }
}
```
