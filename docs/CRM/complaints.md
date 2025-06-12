---
title: Complaints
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
The Complaints module allows you create and manage complaints effectively. Complaints can be raised by one user and assigned to the other, linked to a booking, assigned a category and due date.  
[block:api-header]
{
  "title": "Complaints List"
}
[/block]
This screen gives an overview of all the complaints in the CRM, there are two tabs one titled ‘Open’ and one ‘Closed’. Both tabs display an overview including the following information 
  * Status 
  * Case ID
  * Days Open 
  * Client Owner 
  * Client 
  * Date Opened 
  * Due Date 
  * Complaint Type 
  * Supplier 

###Search
Search functionality allows you to search Complaints  screen using various criteria including - 
*Complaint Reference 
*Client Name 
*Client Postcode
*Client Reference 
*Client Phone  

This search supports exact match and wildcard searches.  

###Filters 
Within the Complaints screen there are two tabs entitled open and closed. The open tab displaying open tasks and the closed tab displaying closed tasks.

The Complaints screen can also be filtered by the following criteria - 
*Due First 
*Due Last 
*Oldest First 
*Most Recent 

###Pages
You can move from one page to the next in Client screen using the arrows in top right corner, you can also enter the specific page you want to view within the client screen.
[block:api-header]
{
  "title": "Complaint View"
}
[/block]
Complaints consists of 3 tabs Details, Finance and History. The Details tab holds the information around the complaint details, handler, client. The Finance tab is only present when a booking is associated with a complaint displaying Booking Revenue and Net Profit. Finally the History tab displays an audit trial of changes made to the complaint from when the complaint was opened to when it was closed. 

To open a new Complaint click ‘New Complaint’ in the Complaint screen to open a blank complaint form with the following fields to fill in - 
  * Title 
  * Description 
  * Client 
  * Booking
  * Assignee 
  * Category 
  * Due Date 

As a complaint develops, notes can be added to a individual complaint to keep tack of the complaint progression. A note must also be added to close a complaint you must add a note to a compliant. However rather than clicking ‘Add note’ click ‘Add note and save’. 

When a booking is associated with complaint a Booking details will be pulled through and visible on the complaint. These details include Date of Travel, Destination, Supplier, Booked by, Agent/Direct, Rebooked. These details are automatically populated from the Booking.

###Finance Tab 
When a Booking is associated with a Complaint the Finance tab becomes visible. This tab displays Booking Revenue and Net Profit and allows you to add in any financial compensation given to the client in relation to the complaint or received from a supplier. 

The following details will need to be added to add a receipt to a complaint - 
*Transaction Type
*Value
*Comments
*Authoriser

###History Tab 
The History tab contains a history of the complaint, this enables the Sales Consultant or the Sales Manager to see who made changes and when. For example the first item in the history will be who created the complaint with the date and time.

When a client has an open complaint a warning flag will appear on their record. The flag will be coloured Red, Amber, Green reflecting how long the complaint has been open for.