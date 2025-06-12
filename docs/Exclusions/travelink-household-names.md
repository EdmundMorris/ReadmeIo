---
title: Travelink - Household names
excerpt: ''
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
Travelink includes a House Name in the ClientManagement API (ADDHOUSENAME).  Currently Holistic does not support this.  

We will take the house name from Travelink and based on some rules, add this to the current address fields in Holistic.  We will then send the address back to Travelink when we back the call to update the client with the newly formatted address and with the house name as a blank field so it is cleared in Travelink.
