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
[block:callout]
{
  "type": "info",
  "body": "Please find below the schema definition for the nested objects which make up part of this object:\n- [Client Schema](client-schema-1)\n- [Booking Schema](booking-schema-1)\n- [Quote Schema](quote-schema-1)\n- [Complaint Schema](complaint-schema-1)\n- [Enquiry Schema](enquiry-schema-1)\n- [Task Schema](task-schema-1)\n- [Event Schema](event-schema-1)",
  "title": "Nested schema"
}
[/block]

[block:callout]
{
  "type": "info",
  "body": "Please note that Visitor and Client are used interchangeably in Holistic so you may see references to both",
  "title": "Visitor vs Client"
}
[/block]

[block:code]
{
  "codes": [
    {
      "code": "{\n  \"type\" : \"object\",\n  \"properties\" : {\n    \"visitor\" : see Client schema\n    },\n    \"bookings\" : {\n      \"type\" : \"array\",\n      \"items\" : {\n        \"type\" : see Booking schema\n      }\n    },\n    \"quotes\" : {\n      \"type\" : \"array\",\n      \"items\" : {\n        \"type\" : see Quotes schema\n      }\n    },\n    \"complaints\" : {\n      \"type\" : \"array\",\n      \"items\" : {\n        \"type\" : see Complaints schema\n      }\n    },\n    \"enquiries\" : {\n      \"type\" : \"array\",\n      \"items\" : {\n        \"type\" : see Enquiries schema\n      }\n    },\n    \"tasks\" : {\n      \"type\" : \"array\",\n      \"items\" : {\n        \"type\" : see Tasks schema\n      }\n    },\n    \"events\" : {\n      \"type\" : \"array\",\n      \"items\" : {\n        \"type\" : see Events schema\n      }\n    }\n  }\n}\n",
      "language": "json"
    }
  ]
}
[/block]