---
title: Schema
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
The following Schema files have been auto-generated from our models using Jackson - for more details see [https://github.com/FasterXML/jackson-module-jsonSchema](https://github.com/FasterXML/jackson-module-jsonSchema). 

## Client "create" schema

Request: See [Client Schema](doc:client-schema-1)\
Response: See [Client Schema](doc:client-schema-1) 

## Client "read" schema

Request: N/A (no request body)\
Response: See [Client Schema](doc:client-schema-1)

## Client "update" schema

Request: See [Client Schema](doc:client-schema-1)\
Response: See [Client Schema](doc:client-schema-1)

## Client "delete" schema

Request: N/A (no request body)\
Response: N/A (plain text response only)

## Client "search" endpoint

Request: N/A (no request body)\
Response: See [ClientSearch Schema](doc:clientsearch-schema-1) 

## Client "details" endpoint

Request: N/A (no request body)\
Response: See [ClientDetails Schema](doc:clientdetails-schema-1)  for top-level schema which is made up of the following:

* one Client (See [Client Schema](doc:client-schema-1))
* many Quotes (See [ClientDetails: Quote Schema](doc:quote-schema-1))
* many Bookings (See [ClientDetails: Booking Schema](doc:booking-schema-1))
* many Complaints (See [ClientDetails: Complaint Schema](doc:complaint-schema-1))
* many Enquiries (See [ClientDetails: Enquiry Schema](doc:enquiry-schema-1))
* many Tasks (See [ClientDetails: Task Schema](doc:task-schema-1))
* many Events (See [ClientDetails: Event Schema](doc:event-schema-1))
