---
title: Suppliers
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
Suppliers can be set up within CRM or imported from Inspiretec Reservations. Suppliers contain an overview of any bookings, quotes or complaints against that supplier.

[block:api-header]
{
  "title": "Supplier List"
}
[/block]
The supplier list screen displays an overview of all suppliers which a user has permissions to see in the CRM. 

The list displays the following information:

  * Supplier Name
  * Group
  * Supplier Code
  * Point of Contact
  * Phone
  * Email
  * Address
  * Imported flag - indicate those managed external to CRM

### Search

Search functionality allows you to search tasks screen using various criteria including -
  * Supplier name
  * Supplier code
[block:callout]
{
  "type": "success",
  "body": "Please note that this search is a typeahead, so there is no search button"
}
[/block]
### Pages

You can enter the specific page you want to view within the client screen. Top right corner displays the current page number, in this box you can enter the page number you wish to view.

You can also select next or previous either side of page number display to flick through the client pages.
[block:api-header]
{
  "title": "Supplier View"
}
[/block]
The supplier view displays all the information about a supplier. To create a new supplier click ‘New Supplier’ and a form will appear with the following fields.

  * Supplier Name
  * Group
  * Supplier Code
  * Point of Contact
  * Phone
  * Email
  * Address
  * Imported flag - indicate those managed external to CRM
[block:callout]
{
  "type": "success",
  "body": "If your instance is connected to Inspiretec Reservations you should not edit suppliers in CRM which are imported, as these details will be overridden by those in Inspiretec Reservations."
}
[/block]
### Booking Widget

This displays the last 5 bookings made with this supplier 
  * Booking Reference
  * Destination
  * Departing date  
  * Returning date
  * Price
  * Product
  * Source
  * Booked By
 
### Quotes Widget

This displays the last 5 quotes made with this supplier 
  * Quote Reference 
  * Destination 
  * Departing date  
  * Returning date
  * Price
  * Product
  * Booked By


### Complaints Widget

The complaint widget displays the most recent complaints which have a component on them related to this supplier. 

The following information is displayed most recent complaints - 
  * Due date 
  * Title (Click to open the complaint in the Complaints Module) 
  * Category 
  * Assignee

The complaint widget allows you to open a complaint specific to that supplier from their record.