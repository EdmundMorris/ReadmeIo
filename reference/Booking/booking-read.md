---
title: Booking Read
excerpt: >-
  This will be used to read a Booking. However associated objects such as
  clients and quotes are not included.
api:
  file: booking.json
  operationId: booking-read
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
If booking reference is not provided then a badRequest is returned with Message "Please include Booking reference"
