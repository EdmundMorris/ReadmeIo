---
title: BookingDetails Schema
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
> * [BookingReceipt Schema](bookingreceipt-schema)
> * [Complaint Schema](complaint-schema-1)
> * [Enquiry Schema](enquiry-schema-1)
> * [PurchaseRecord Schema](purchaserecord-schema)
> * [Quote Schema](quote-schema-1)
> * [SupplierPayment Schema](supplierpayment-schema)
> * [Task Schema](task-schema-1)
> * [Client Schema](client-schema-1)

```json
{
    "id": "urn:jsonschema:controllers:external:booking:BookingDetails",
    "properties": {
        "booking": see Booking schema,
        "bookingReceipts": {
            "items": see Booking Receipt schema,
            "type": "array"
        },
        "complaints": {
            "items": see Complaint schema,
            "type": "array"
        },
        "enquiries": {
            "items": see Enquiry schema,
            "type": "array"
        },
        "purchaseRecords": {
            "items": see PurchaseRecord schema,
            "type": "array"
        },
        "quote": see Quote schema,
        "supplierPayments": {
            "items": see SupplierPayment schema,
            "type": "array"
        },
        "tasks": {
            "items": see Task schema,
            "type": "array"
        },
        "truncated": {
            "type": "boolean"
        },
        "visitor": see Client schema
    },
    "type": "object"
}
```
