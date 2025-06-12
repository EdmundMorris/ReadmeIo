---
title: Known Problems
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
Known Problems is an extension of complaints, allowing a user to log a problem which has been raised by a number of complaints.

[block:api-header]
{
  "title": "Known Problem List"
}
[/block]
This screen gives an overview of all the known problems in the CRM, there are two tabs one titled ‘Open’ and one ‘Closed’. Both tabs display an overview including the following information 

  * Priority
  * Reference
  * Title
  * Category
  * Supplier
  * Number of complaints
  * Logged by
  
###Search
Search functionality allows you to search known problems using various criteria including - 

  * Categories
  * Brand
  * Main Search
     * Complaint Reference
     * Client Name 
     * Client Postcode 
     * Client Reference 
     * Client Phone 
  * Assignee Search
  * Due Date Search

###Filters 
Within the known problems screen there are two tabs entitled open and closed. The open tab displaying open known problems and the closed tab displaying closed known problems.

The known problems list can be filtered by RAG status.

###Sort

The known problems screen can be sorted by the following criteria - 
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
  "title": "Known Problem View"
}
[/block]
The known problems view consists of 3 areas
 * Overview
 * Linked complaints
 * Activity

The main view includes an overview of the known problem detail, with the ability to edit or close a known problem.

The activity contains a history of the known problem, this enables the user to see who made changes and when. 

In the activity area, you can add a note (which can be marked as important), as well as an attachment.

A resolution code must be added to close a known problem. These are set up in the tag manager and extra info can be found in [Base Tag Set](doc:base-tag-set).

###Linked complaints

Here you can view all of the complaints with a component liked to the known problem. To link a complaint, edit a complaint component and add the known problem reference to the component.
[block:api-header]
{
  "title": "Adding a new known problem"
}
[/block]
To open a new known problem click ‘Create New Problem’ in the screen to open a blank record form with the following fields - 
  * Title 
  * Description 
  * Complaint or Known Problem select box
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