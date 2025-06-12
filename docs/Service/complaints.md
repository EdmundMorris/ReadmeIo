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
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/ef8bcea-CRM_-_Complaints.jpg",
        "CRM - Complaints.jpg",
        3840,
        2160,
        "#decdbe"
      ],
      "caption": ""
    }
  ]
}
[/block]
The Complaints module allows you create and manage complaints effectively. Complaints can be raised by one user and assigned to the other, linked to a booking, assigned a category and due date.  
[block:api-header]
{
  "title": "Complaints List"
}
[/block]

[block:callout]
{
  "type": "info",
  "body": "The complaints list has a toggle to view known problems, the guide to that area is in [Known Problems](doc:known-problems)"
}
[/block]
This screen gives an overview of all the complaints in the CRM, there are two tabs one titled ‘Open’ and one ‘Closed’. Both tabs display an overview including the following information 

  * Status (Icon) 
  * Complaint (Title & Reference) 
  * Created
  * Client 
  * Due date (with SLA status)
  * Assignee 
  * Notes
  * Stage
  
###Search
Search functionality allows you to search complaints screen using various criteria including - 

  * Categories
  * Main Search
     * Complaint Reference
     * Client Name 
     * Client Postcode 
     * Client Reference 
     * Client Phone 
  * Assignee Search
  * Due Date Search

###Filters 
Within the complaints screen there are two tabs entitled open and closed. The open tab displaying open complaints and the closed tab displaying closed complaints. 

The complaints list can be filtered by RAG status.

###Sort

The Complaints screen can be sorted by the following criteria - 
* Due First 
* Due Last 
* Oldest First 
* Most Recent 
* High to low priority
* Low to high priority

###Pages
You can move from one page to the next in the screen using the arrows in the top right corner, you can also enter the specific page you want to view within the screen.
[block:api-header]
{
  "title": "Complaint View"
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/b9dff2c-CRM_-_Complaint_View.jpg",
        "CRM - Complaint View.jpg",
        3840,
        2160,
        "#dcc3cf"
      ],
      "caption": ""
    }
  ]
}
[/block]
Complaints consists of 6 tabs
 * Overview
 * Components
 * Compensation
 * Tasks
 * Booking - overview of the booking if one is attached to a complaint
 * Notes

To open a new Complaint click ‘New Complaint’ in the Complaint screen to open a blank complaint form with the following fields to fill in - 
  * Title 
  * Description 
  * Client 
  * Booking
  * Assignee 
  * Category 
  * Master country
  * Due Date
     * This can be pre-populated to a number of hours after creation by a super-admin
  * Brands
  * Supplier
  * Priority
  * Participants 
  * Resolution code

###Overview

An overview of the complaint detail with the ability to edit or close a complaint, as well as manage the complaint stage.

The activity contains a history of the complaint, this enables the Sales Consultant or the Sales Manager to see who made changes and when. For example, the first item in the history will be who created the complaint with the date and time.

In the activity area, you can add a note (which can be marked as important), as well as an attachment.

A resolution code must be added to close a complaint. These are set up in the tag manager.

###Components

The Components area allows a user to specify which parts of a booking the complaint is about.

The list view will show all components added to a complaint.

When adding a new component there are 2 possible actions

**Select an existing component**
This will appear if the complaint is liked to a booking record, it allows the user to select a component of that booking, for example, the outbound flight or the accommodation.

**Create a new component**
This appears regardless of whether a booking is attached, and will allow the user to key in a component.

Depending on the type selected, the field inputs will change. For example, a flight has different inputs to an accommodation. 
[block:callout]
{
  "type": "info",
  "title": "[Known Problems](doc:known-problems)",
  "body": "It is in the components screen where you can link a component to a known problem. You can do this when adding a component manually, or to add it to an existing component, edit the component from the list."
}
[/block]
###Compensation

This tab allows the user to input any compensation transition relevant to the booking.

Here you can log:
  * Receipt type
  * Reason - setup in tag manager see [Base Tag Set](doc:base-tag-set) 
  * Amount
  * Service affected - if the complaint is linked to a booking, this shows the component the compensation is raised against
  * Summary
  * Approver - user typeahead

The table will then show raised transactions, with the ability to sort by different criteria.

###Tasks 

You can create a task on a complaint if any extra work needs to be carried on the complaint.

These are then treated as a normal task but associated with the complaint. You can quickly enter a new task in this screen then edit it for the full task dialogue. Quick tasks auto-assign to the creator. You can also tick the task to resolve it.

###Booking

An overview of the booking attached to a complaint. If the complaint does not have a booking attached, this tab will not appear.

###Notes

An area to view and manage notes opened on a complaint.

###Complaint Preferences

This area is for any custom information you want to put on a complaint, which will appear in [Custom Reports](doc:custom-reports). You can add new Complaint Preferences in [Tag Manager](doc:tag-manager).

[block:api-header]
{
  "title": "Adding a new complaint"
}
[/block]
To open a new Complaint click ‘New Complaint’ in the Complaint screen to open a blank complaint form with the following fields to fill in - 
  * Title 
  * Description 
  * Client 
  * Booking
  * Assignee 
  * Category 
  * Master country
  * Due Date
     * This can be pre-populated to a number of hours after creation by a super-admin
  * Brands
  * Supplier
  * Priority
  * Participants 
  * Resolution code