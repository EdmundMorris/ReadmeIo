---
title: Branches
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
Branches can be set up within CRM or imported from Inspiretec Reservations. Branches contain an overview of any bookings, quotes or enquiries against that branch.

[block:api-header]
{
  "title": "Branch List"
}
[/block]
The branch list screen displays an overview of all branches which a user has permissions to see in the CRM. 

The list displays the following information:

  * Branch Name
  * Branch Code
  * Phone
  * Email
  * Address
  * Imported flag (in branch name)- indicate those managed external to CRM

### Search

Search functionality allows you to search tasks screen using various criteria including -
  * Branch name
  * Branch code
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
  "title": "Branch View"
}
[/block]
The branch view displays all the information about a branch. To create a new branch click ‘New Branch’ and a form will appear with the following fields.

  * Name
  * Code
  * Phone
  * Email
  * Address
[block:callout]
{
  "type": "success",
  "body": "If your instance is connected to Inspiretec Reservations you should not edit branches in CRM which are imported, as these details will be overridden by those in Inspiretec Reservations."
}
[/block]
### Booking Widget

This displays the last 3 bookings made with this branch
  * Booking Reference
  * Destination
  * Departing date  
  * Returning date
  * Price
  * Product
  * Source
  * Booked By
 
### Quotes Widget

This displays the last 3 quotes made with this branch
  * Quote Reference 
  * Destination 
  * Departing date  
  * Returning date
  * Price
  * Product
  * Booked By


### Enquiries Widget

The enquiries widget displays the most recent enquiries for this branch.

The following information is displayed most recent enquiries- 
  * Title (Click to open the complaint in the Enquiries Module) 
  * Due date 
  * Category 
  * Assignee