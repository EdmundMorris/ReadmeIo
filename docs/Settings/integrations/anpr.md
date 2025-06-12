---
title: ANPR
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
Our ANPR service allows ANPR system to integrate to Holistic to check if 
  * The vehicle registration in the system against a client
  * The client has a valid booking on the date of entry through the barrier
  * The client has a valid booking for the location of the barrier (gate)

For it to work, the client needs to setup the following URLs in onex agent.

**Endpoint**
``` https://<hostname>/Inspiretec/checkanpr.asp?reg=AA999AA&gate=TB-MAIN ```