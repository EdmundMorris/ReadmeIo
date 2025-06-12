---
title: ClientDetails Schema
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
> * [Booking Schema](booking-schema-1)
> * [Quote Schema](quote-schema-1)
> * [Complaint Schema](complaint-schema-1)
> * [Enquiry Schema](enquiry-schema-1)
> * [Task Schema](task-schema-1)
> * [Event Schema](event-schema-1)

> 📘 Visitor vs Client
>
> Please note that Visitor and Client are used interchangeably in Holistic so you may see references to both

```json
{
  "type" : "object",
  "properties" : {
    "visitor" : see Client schema
    },
    "bookings" : {
      "type" : "array",
      "items" : {
        "type" : see Booking schema
      }
    },
    "quotes" : {
      "type" : "array",
      "items" : {
        "type" : see Quotes schema
      }
    },
    "complaints" : {
      "type" : "array",
      "items" : {
        "type" : see Complaints schema
      }
    },
    "enquiries" : {
      "type" : "array",
      "items" : {
        "type" : see Enquiries schema
      }
    },
    "tasks" : {
      "type" : "array",
      "items" : {
        "type" : see Tasks schema
      }
    },
    "events" : {
      "type" : "array",
      "items" : {
        "type" : see Events schema
      }
    }
  }
}
```
