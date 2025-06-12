---
title: Booking Update
excerpt: >-
  This will be used to modify an existing booking, i.e. the booking must already
  exist in CRM to use this endpoint. Note that the request must include the
  entire booking, not just the fields to be modified.
api:
  file: booking.json
  operationId: booking-update
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
### Date Format

Date formats used for updating bookings are in Epoch Millis format. To convert your date to epoch millis for the purposes of testing the api below, visit [https://www.epochconverter.com/](https://www.epochconverter.com/). 

For example:\
18th of October 2022 12:00 A,M. corresponds to 1666051200000 in epoch millis format.
