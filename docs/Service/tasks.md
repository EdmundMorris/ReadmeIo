---
title: Tasks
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
        "https://files.readme.io/5876136-CRM_-_Tasks.jpg",
        "CRM - Tasks.jpg",
        3840,
        2160,
        "#ddbfc5"
      ],
      "caption": ""
    }
  ]
}
[/block]
Task can be set up within CRM and assigned to a user. A task can be set up to send a welcome home email to a client who has returned home from their holiday or to send a brochure to a client who is interested in summer holidays to Europe next year.

Tasks can be set up manually in the Task module or Tasks can be automatic and set up using task triggers. See [Task Trigger](doc:task-triggers) section in setting to set up automated Tasks. 
[block:api-header]
{
  "title": "Task List"
}
[/block]
The task screen displays an overview of all tasks which a user has permissions to see in the CRM. There are due date based tabs at the top of the task list, as well as open/closed tabs. The Today tab will display all tasks due today, as well as all overdue tasks.

All tabs display the following information:

  * Priority
  * Title 
  * Task channel 
  * Opened date 
  * Client 
  * Due date & time (plus SLA indicator)
  * Assignee 
  * Quote
  * Booking
  * Note Quantity

### Search 
Search functionality allows you to search tasks screen using various criteria including - 
  * Category Search
  * Type Search
  * Main Search
     * Client Name 
     * Client Postcode 
     * Client Reference 
     * Client Phone 
  * Assignee Search
     * Assignee (option here for unassigned)
     * Team - under assignee, a team leader can view all enquiries for all members of their team and an admin user can view a dropdown to view all enquiries allocated to anyone within a particular team
* Due Date Search

### Filters 
Within the task screen, there are a series of tabs which split the task list by due date. There is also an open and closed tab toggle on the right.

You can filter tasks by RAG status in the navbar too.

RAG status is a custom setting in Module Config [CRM](doc:module-config-crm) settings, which defines a number of hours after the due date.

### Sort
The task screen can also be sorted by the following criteria - 
* Due First 
* Due Last 
* Oldest First 
* Most Recent 
* High to low priority
* Low to high priority

### Pages
You can enter the specific page you want to view within the client screen. Top right corner displays the current page number, in this box you can enter the page number you wish to view. 

You can also select next or previous either side of page number display to flick through the client pages. 
[block:api-header]
{
  "title": "Task View"
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/190e5f5-CRM_-_Task_view.jpg",
        "CRM - Task view.jpg",
        3840,
        2160,
        "#bcc3d8"
      ],
      "caption": ""
    }
  ]
}
[/block]
Tasks display all the information required to complete that task. To create a new task click ‘New Task’ and a task form will appear with the following fields. 

  * Title 
  * Channel selection - Call, Email, Meeting, Mail, Occasion, Other
  * Description 
  * Client 
  * Booking
  * Quote
  * Assignee - Assignee can be searched by name, ID and ABTA ref
  * Team
  * Type - Defined via the Tag Manager, these are user-definable task types
  * Priority
  * Due date 
     * This can be pre-populated to a number of hours after creation by a super-admin
  * Brand
  * Resolution Code

These fields can be set as visible and/or mandatory in the [Module Configuration](doc:module-configuration) 

### View

The task view consists of 2 tabs Overview and Notes, and a further 2 if a booking/quote is attached. 
The view also includes an activity area, which shows all important activity against an enquiry.

The Overview tab holds the information around the task details, handler, client. The notes tab displays a full list of all notes on an enquiry. The booking and quote tabs display an overview of the booking or quote details.

A booking or a quote can also be added to a task. When added, booking information will be pulled through to a tab.

Once a task has been created you can edit, add notes, change assignee and close a task. 

A resolution code can be added to close a task. These are set up in the tag manager.

All closed tasks will appear on the closed tab and can be reopened if required.

You can add attachments to the note, with or without an expiry date for those notes/attachments.

Task notes can also be marked as important, similarly to notes a flag will appear on the Task List screen displaying the Task title to stand out to users as important.

If a quote is linked to a task, then subsequently a booking is made from that quote, then the booking will automatically attach to that task.
[block:callout]
{
  "type": "success",
  "body": "If enabled you can view actions from Reservations in the CRM tasks list.",
  "title": "Inspiretec Reservations actions"
}
[/block]

[block:api-header]
{
  "title": "Settings"
}
[/block]
A superadmin can configure the defaulted due dates to a customised number of hours