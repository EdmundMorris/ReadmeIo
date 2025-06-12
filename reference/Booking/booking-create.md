---
title: Booking Create
excerpt: >-
  This will be used to upload a new booking, i.e. one which does not currently
  exist in CRM.
api:
  file: booking.json
  operationId: booking-create
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
Don't include \_id and association. Id is given by the code and Association is derived from the access token.

### Date Format

Date formats used for creating bookings are in Epoch Millis format. To convert your date to epoch millis for the purposes of testing the api below, visit [https://www.epochconverter.com/](https://www.epochconverter.com/). 

For example:\
18th of October 2022 12:00 A,M. corresponds to 1666051200000 in epoch millis format.
