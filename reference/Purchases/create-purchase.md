---
title: Create Purchase
excerpt: ''
api:
  file: client.json
  operationId: create-purchase
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
One of the other parameters should be specified along with the token, e.g. :

/api/visitorPurchaseRecord?productCode=BrandCode1&token=<token>

The processing will process the parameters with the following precedence, e.g. if 'clientId' and 'bookingRef' are supplied then 'bookingRef' will be processed first and 'clientId' will be ignored:

  * bookingRef
  * clientId
  * productCode

In the case where 'productCode' is specified then an attempt will be made to find a client with the name 'Non Resident <Product Code>'. If that client does not exist then it will be created.
[block:api-header]
{
  "title": "Purchases Logic"
}
[/block]
Purchases are designed to store secondary spend for a client, but this can be against a client, booking, both or neither - here is that logic:

Given that I am using the Purchases API 
When I create a new Purchase 
Then I expect it to be created in Inspiretec CRM 
Note – expect to be able to link clients and/or bookings to a purchase by ID 

Given that I am using the Purchases API 
When I create a purchase with a booking ID
Then I expect the purchase to be linked to the client and the booking (and visible in the UI in those areas) 
Note - product code as can be inferred from the booking

Given that I am using the Purchases API 
When I create a purchase with a client ID but no booking ID
Then I expect the purchase to be linked to the client (and visible on the client record) 

Given that I am using the Purchases API 
When I create a purchase with no client ID and no booking ID
Then I expect the purchase to be linked to a “non-resident” client  

Given that I have a “non-resident” client created from purchases 
When the month ends 
Then I expect the old “non-resident” client to be renamed (to previous month/year) and for new unknown purchases to go against a new “non-resident” client  
Note – “non-resident” client needs to be separate per Product

Given that a purchase has been created
When I am using segmentation 
Then I expect to be able to segment on purchase events with the correct results returning