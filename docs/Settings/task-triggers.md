---
title: Task Triggers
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
        "https://files.readme.io/45bfe66-Settings_-_Task_Triggers.jpg",
        "Settings - Task Triggers.jpg",
        3840,
        2160,
        "#dcbec5"
      ],
      "caption": ""
    }
  ]
}
[/block]
A task trigger can be setup to automatically create a task from an event. For example if a visitor has a “brochure request” event (so an event gathered using Trail.js from a website, where a visitor has submitted a web form) you can automatically create a task for a user to follow up the request.
[block:api-header]
{
  "title": "Creating a Trigger"
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/e2592b4-Settings_-_Create_a_trigger.jpg",
        "Settings - Create a trigger.jpg",
        3840,
        2160,
        "#dfcdbe"
      ],
      "caption": ""
    }
  ]
}
[/block]
You can create multiple Task Triggers each supporting different use cases. Details in the create task can be static content or contain variables.

Variables are auto-generated values which can be used to display unique content associated with the task.

Any words wrapped in double curly braces will be treated as a variable. Variables are as below (please note that casing is important here)

**Keyword - Description**
type - The event type.
context - The event context.
ip - The source IP address for the event.
useragent - The source user-agent for the event.
created - The creation date of the event.
tags - A key-value array of event tags with values.
details - A key-value array of event details with values.

  * Title - task title, supports variables
  * Channel selection 
      * Call 
      * Email 
      * Meeting 
      * Mail 
      * Occasion 
      * Other 
  * Description - task description, supports [variables](/docs/task-triggers#section-description-variables)
  * Issue Type - choose if this is a task, complaint or enquiry trigger 
  * Assignee Type 
      * Manual - chose a person or team to assign the task from the task trigger to, or leave it to assign nobody
      * Booking Agent - the person assigned to the task will be the person who made the booking, or left unassigned
  * Type
      * Defined via the Tag Manager, these are user-definable task types
  * Brand View- if set, only users with no brand restriction or users restricted to this brand can see it
  * Due date  
      * Date the task is due to be completed by, as events are created at any time, all due dates are relative, so x minutes/hours/days/weeks before/after an event tasks place
  * Trigger
      * This can either be:
          * Custom event - here you must add what event type creates this trigger
              * Context - if you want to create multiple events for one event type, you can use context to split these out
          * Booking - here you can use 1 of 4 fields on a booking to create the trigger
              * Created
              * Modified
              * Outbound - date of travel
              * Inbound - return date

* Brand Restriction
     * Setting this for a booking type trigger will only create trigger tasks for bookings with that brand. The logic for this is as below:

|                          |    Task Trigger – No Brand    |    Task Trigger – Brand A    |    Task Trigger – Brand B    |
|--------------------------|-------------------------------|------------------------------|------------------------------|
|    Booking – No Brand    | Y                             | N                            | N                            |
|    Booking – Brand A     | Y                             | Y                            | N                            |
|    Booking – Brand B     | Y                             | N                            | Y                            |
[block:api-header]
{
  "title": "Description Variables"
}
[/block]
## Events

For trail.js events, you have the entire event and the entire visitor,the more interesting values are:

  * type
  * context
  * details.&lt;anything that was put into details&gt; e.g. details.somedetails
  * tags.&lt;anything that was in tags&gt;, e.g. tags.destination, ip, userAgent, sessionId, url

### Visitors on events
  * visitor.longId
  * visitor.title
  * visitor.name
  * visitor.fullName.first
  * visitor.fullName.middle
  * visitor.fullName.last
  * visitor.envelope
  * visitor.salutation
  * visitor.dateOfBirth
  * visitor.gender
  * visitor.insuranceDetails
  * visitor.emailAddress[0].email
  * visitor.phone[0].number 
[block:callout]
{
  "type": "warning",
  "body": "The ones which aren't so nice to use are email, address and phone as they're stored in lists, so you'd have use a slightly different format. There is no guarantee that a visitor has a phone or an email address, this won't always work",
  "title": "Visitor Email and Phone"
}
[/block]

[block:callout]
{
  "type": "info",
  "body": "We have not listed everything here, we flatten every field in the event and visitor, not all of them are useful for triggers.",
  "title": "Other Variables"
}
[/block]
## Bookings

For bookings, we have the entire booking object, some of the more interesting fields are:

  * cost [number]
  * paid [number]
  * due [number]
  * margin [number]
  * price [number]
  * currency
  * status
  * source
  * rebooked
  * reference
  * abta
  * created [date]
  * modified [date]
  * outbound [date]
  * inbound [date]
  * duration
  * productCode
  * productName
  * passengerSummary.adults
  * passengerSummary.children
  * passengerSummary.infants
  * passengerSummary.total
  * visitor.anyofthevisitorfields (just like in events)

A booking also contains a reference to the quote (if available), which contains most of the above fields (but prefixed with 'quote.') e.g.:
  * quote.outbound