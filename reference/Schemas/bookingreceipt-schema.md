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
> 📘 Nested Schema
>
> Please find below the schema definition for the nested objects which make up part of this object:
>
> * [Booking Schema](booking-schema-1)

```json
{
    "id": "urn:jsonschema:models:BookingReceipt",
    "properties": {
        "association": {
            "id": "urn:jsonschema:models:Association",
            "properties": {
                "organisation": {
                    "type": "string"
                },
                "organisationId": {
                    "type": "objectId"
                },
                "owner": {
                    "type": "string"
                },
                "ownerId": {
                    "type": "objectId"
                }
            },
            "type": "object"
        },
        "author": {
            "type": "objectId"
        },
        "authorisationCode": {
            "type": "string"
        },
        "booking": see Booking schema,
        "comment": {
            "type": "string"
        },
        "date": {
            "type": "timestamp-millis"
        },
        "id": {
            "type": "objectId"
        },
        "passengerIds": {
            "items": {
                "type": "string"
            },
            "type": "array"
        },
        "reference": {
            "type": "string"
        },
        "type": {
            "type": "string"
        },
        "value": {
            "type": "number"
        }
    },
    "type": "object"
}
```
