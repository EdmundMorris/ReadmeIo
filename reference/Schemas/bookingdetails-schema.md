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
[block:callout]
{
  "type": "info",
  "body": "Please find below the schema definition for the nested objects which make up part of this object:\n- [Booking Schema](booking-schema-1)\n- [BookingReceipt Schema](bookingreceipt-schema)\n- [Complaint Schema](complaint-schema-1)\n- [Enquiry Schema](enquiry-schema-1)\n- [PurchaseRecord Schema](purchaserecord-schema)\n- [Quote Schema](quote-schema-1)\n- [SupplierPayment Schema](supplierpayment-schema)\n- [Task Schema](task-schema-1)\n- [Client Schema](client-schema-1)",
  "title": "Nested Schema"
}
[/block]

[block:code]
{
  "codes": [
    {
      "code": "{\n    \"id\": \"urn:jsonschema:controllers:external:booking:BookingDetails\",\n    \"properties\": {\n        \"booking\": see Booking schema,\n        \"bookingReceipts\": {\n            \"items\": see Booking Receipt schema,\n            \"type\": \"array\"\n        },\n        \"complaints\": {\n            \"items\": see Complaint schema,\n            \"type\": \"array\"\n        },\n        \"enquiries\": {\n            \"items\": see Enquiry schema,\n            \"type\": \"array\"\n        },\n        \"purchaseRecords\": {\n            \"items\": see PurchaseRecord schema,\n            \"type\": \"array\"\n        },\n        \"quote\": see Quote schema,\n        \"supplierPayments\": {\n            \"items\": see SupplierPayment schema,\n            \"type\": \"array\"\n        },\n        \"tasks\": {\n            \"items\": see Task schema,\n            \"type\": \"array\"\n        },\n        \"truncated\": {\n            \"type\": \"boolean\"\n        },\n        \"visitor\": see Client schema\n    },\n    \"type\": \"object\"\n}",
      "language": "json"
    }
  ]
}
[/block]