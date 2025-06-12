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
> 📘 Nested schema
>
> Please find below the schema definition for the nested objects which make up part of this object:
>
> * [Client Schema](client-schema-1)

```json
{
  "type" : "object",
  "properties" : {
    "results" : {
      "type" : "array",
      "items" : {
        "type" : Client (see Client Schema page)
      }
    },
    "_meta" : {
      "type" : "object",
      "properties" : {
        "results" : {
          "type" : "number"
        },
        "totalPages" : {
          "type" : "number"
        },
        "currentPage" : {
          "type" : "number"
        },
        "pageSize" : {
          "type" : "number"
        }
      }
    }
  }
}
```
