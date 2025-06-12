---
title: EposNow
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
Our EposNow connector collects data from the EposNow and stores these as purchases.

Purchases live below bookings and are linked to a client.

EposNow connector was built to support the following functionality:

Client name is "Non resident" or "Spa Non resident" then they are imported against one "Non resident"  or "Spa Non resident" client record in CRM

  * Client name is "blank" the data is ignored. (Skip data not saved)
  * Client name is  "Lodge Number" client surname NOT "Owner", and there is a booking then these will be imported against the correct client booking.
  * Client name is  "Lodge Number" client surname is "Owner", and there is a booking then these will be imported against the correct client booking.
  * Client name is  "Lodge Number" client surname is "Owner", and there is NO booking then these will be imported against the client based on a Membership type of Key = "Park Code" Value = "Lodge Number"
  * Client name is not known and no booking in CRM, these are imported against an Unknown client with no booking attached