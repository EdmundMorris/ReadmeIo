---
title: Enquiries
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
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/55264c7-CRM_-_Enquiries.jpg",
        "CRM - Enquiries.jpg",
        3840,
        2160,
        "#ddbfc5"
      ],
      "caption": ""
    }
  ]
}
[/block]
The Enquiries module allows you create and manage online and other enquiries. Enquiries can be raised by one user, raised automatically using web tracking, assigned to a user, assigned a category and due date.
[block:api-header]
{
  "title": "Enquiries List"
}
[/block]
This screen gives an overview of all the enquiries in the CRM, there are two tabs one titled ‘Open’ and one ‘Closed’. Both tabs display an overview including the following information 
  * Colour (user can select a colour for the enquiry)
  * "Hot" Status
   * Priority
  * Enquiry Name and Description
  * Created Date
  * Client (and ABTA code if applicable)
  * Due Date (with SLA indicator)
  * Assignee
  * Quote (with ID, Revenue and Profit)
  * Quote Conversion Score (if enabled)
  * Bookings (with ID, Revenue and Profit)
  * Stage

Below the Hot icon, you can add a quick note to an enquiry, which will flag as important to appear on this screen.

###Search
Search functionality allows you to search enquiries using various criteria including - 
* Category Search
* Brand Search
* Main Search
     * Enquiry Reference 
     * Client Name 
     * Client Postcode
     * Client Reference 
     * Client Phone  
* Assignee Search
     * Assignee (option here for unassigned)
     * Team - under assginee, a team leader can view all enquiries for all members of their team and an admin user can view a dropdown to view all enquiries allocated to anyone within a particular team
* Due Date Search
* Created Date Search


###Sort
The enquiries screen can also be sorted by the following criteria - 
* Due First 
* Due Last 
* Oldest First 
* Most Recent 
* High to low priority
* Low to high priority

###Filters
The enquiries screen can also be filtered by the following criteria - 
  * Quoted - is there a quote attached
  * Booked - is there a booking attached
  * RAG status
  * Stage

RAG status is a custom setting in Module Config [CRM](doc:module-config-crm) settings, which defines a number of hours after the due date.

###Pages
You can move from one page to the next in screen using the arrows in top right corner, you can also enter the specific page you want to view within the screen.
[block:api-header]
{
  "title": "Enquiry View"
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/a1fbed2-CRM_-_Enquiry_View.jpg",
        "CRM - Enquiry View.jpg",
        3840,
        2160,
        "#bbc3d7"
      ],
      "caption": ""
    }
  ]
}
[/block]
Enquiries consist of 3 tabs Overview, Tasks and Notes, and a further 2 if a booking/quote is attached. 
The view also includes an activity area, which shows all important activity against an enquiry.

The Overview tab holds the information around the enquiry details, handler, client. If enquiry preferences are added, they will also be on the overview. The Tasks tab allows the creation of extra tasks for the enquiry. The notes tab displays a full list of all notes on an enquiry. The booking and quote tabs display an overview of the booking or quote details.

To open a new enquiry click ‘New Enquiry’ in the enquiry screen to open a blank form with the following fields to fill in - 
  * Title 
  * Description 
  * Client 
  * Source
  * Booking
  * Quote
  * Assignee 
  * Priority
  * Category 
  * Master Country
  * Due Date 
     * This can be pre-populated to a number of hours after creation by a super-admin
  * Brands - View Restriction
  * Participants
  * Resolution Code (if closed)

These fields can be set as visible and/or mandatory in the [Module Configuration](doc:module-configuration) 

As an enquiry develops, notes can be added to an individual enquiry to keep track of the progression.

You can add attachments to the note, with or without an expiry date for those notes/attachments.

A resolution code must be added to close an enquiry. These are set up in the tag manager.

If a quote is linked to a task, then subsequently a booking is made from that quote, then the booking will automatically attach to that task.
[block:callout]
{
  "type": "info",
  "body": "If your CRM is linked to Inspiretec Reservations, then \"save enquiry and create quote\" will be an option on new enquiries"
}
[/block]
###Stages

If stages are [setup](doc:module-config-crm) the enquiry stage will be at the top of the enquiry view. These can be used to manage where an enquiry is along a sales workflow.

###Task Tab 
You can create a task on an enquiry if any extra work needs to be carried out on top of the enquiry itself.

These are then treated as a normal task but associated with the enquiry. You can quickly enter a new task in this screen then edit it for the full task dialogue. Quick tasks auto-assign to the creator. You can also tick the task to resolve it.

###Enquiry Preferences

This area is for any custom information you want to put on an enquiry, which will appear in [Custom Reports](doc:custom-reports). You can add new Enquiry Preferences in [Tag Manager](doc:tag-manager).
[block:callout]
{
  "type": "warning",
  "title": "Inspiretec Reservations behaviour one enquiry to many quotes",
  "body": "The Inspiretec Reservations behaviour when one enquiry is used to make multiple quotes not using clone quote, but using \"new quote\" from an enquiry in CRM is as follows. Once you create an enquiry and a new quote is made (and synced to CRM), the quote updates on the Enquiry. If we select new quote again off the same enquiry and create a new quote, this REPLACES the original quote."
}
[/block]

[block:api-header]
{
  "title": "Settings"
}
[/block]
A superadmin can configure the defaulted due dates to a customised number of hours