---
title: SupplierPayment Schema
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
    "id": "urn:jsonschema:models:SupplierPayment",
    "properties": {
        "amount": {
            "type": "number"
        },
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
        "booking": see Booking schema,
        "comment": {
            "type": "string"
        },
        "commission": {
            "type": "number"
        },
        "componentId": {
            "type": "integer"
        },
        "componentType": {
            "type": "string"
        },
        "date": {
            "type": "timestamp-millis"
        },
        "id": {
            "type": "objectId"
        },
        "supplierCode": {
            "type": "string"
        },
        "supplierReference": {
            "type": "string"
        },
        "vatCode": {
            "type": "string"
        },
        "vatValue": {
            "type": "number"
        }
    },
    "type": "object"
}
```
