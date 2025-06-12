---
title: Issue Triggers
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
An issue trigger can be set up to automatically create a task/enquiry/complaint from an event. For example, if a visitor has a “brochure request” event (so an event gathered using [Create Event](ref:create-events)  from a website, where a visitor has submitted a web form) you can automatically create an enquiry for a user to follow up the request.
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

[block:callout]
{
  "type": "danger",
  "body": "Issues are triggered when the event happens, they don't generate on the due date.\nThis means if you setup an issue trigger it will create issues in the future. \nPlease be certain that you want this to happen before setting."
}
[/block]
You can create multiple Issue Triggers each supporting different use cases. 

  * Title - title, supports variables
  * Channel selection **(disused)**
  * Description  - description, supports [variables](/docs/issue-triggers#section-description-variables)
  * Issue Type - choose if this is a task, complaint or enquiry trigger 
  * Assignee Type 
      * Manual - chose a person or team to assign the issue from the issue trigger to, or leave it to assign nobody
        * Team Auto Allocate - if Team is selected then you can choose to auto-allocate which will assign the enquiry from this trigger to each team member in turn
      * Booking Agent - the person assigned to the issue will be the person who made the booking, or left unassigned
  * Type / Category
      * Defined via the [Tag Manager](doc:tag-manager), these are user-definable issue types / categories
  * Brand View- if set, only users with no brand restriction or users restricted to this brand can see it
  * Priority - sets priority level on triggered issues
   * Trigger
      * This can either be:
          * Custom event - here you must add what event type creates this trigger. This will also open the setting for Type and Context.
              * Type- choose the type of event to trigger (this needs to match character for character the type in the event).
              * Context - if you want to create multiple events for one event type, you can use context to split these out (this needs to match character for character the type in the event).
          * Booking - here you can set criteria relating to a booking to create the trigger. This will also open the setting for Status and On Hold
              * Status - status of a booking (confirmed, optioned, cancelled, amended)
              * On Hold - will only trigger if booking is On Hold (an [Inspiretec Reservations](doc:inspiretec_reservations) status) 
 * Due date  
      * Date the issue is due to be completed by, as events are created at any time, all due dates are relative, so x minutes/hours/days/weeks before/after an event takes place
      * If booking is selected as the Trigger, then you also have options for Inbound Date, Outbound Date and Balance Due Date
* Brand Trigger Restriction
     * Setting this for a booking type trigger will only create trigger an issue for bookings with that brand. The logic for this is as below:

|                          |    Issue Trigger – No Brand    |    Issue Trigger – Brand A    |    Issue Trigger – Brand B    |
|--------------------------|-------------------------------|------------------------------|------------------------------|
|    Booking – No Brand    | Y                             | N                            | N                            |
|    Booking – Brand A     | Y                             | Y                            | N                            |
|    Booking – Brand B     | Y                             | N                            | Y                            |
[block:callout]
{
  "type": "info",
  "title": "Booking Triggers",
  "body": "If an issue is created from a booking trigger, the booking will automatically be attached to that issue"
}
[/block]

[block:callout]
{
  "type": "success",
  "title": "Enquiry detail",
  "body": "Some extra fields can also be added to the enquiry triggered by and issue trigger when using the [Create Event](ref:create-events) endpoint. See the enquiry details section of that guide to find out how to do this."
}
[/block]

[block:api-header]
{
  "title": "Description Variables"
}
[/block]
## Events

Variables are auto-generated values which can be used to display unique content associated with the issue.

Any words wrapped in double curly braces will be treated as a variable. Variables are as below (please note that casing is important here)

e.g. {{tags.yourMessage}}

For trail.js events, you have the entire event and the entire visitor, the more interesting values are:

  * type
  * context
  * details.<anything that was put into details> e.g. details.somedetails
  * tags.<anything that was in tags>, e.g. tags.destination, ip, userAgent, sessionId, url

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
  * visitor.address.address1
  * visitor.address.address2
  * visitor.address.city
  * visitor.address.zipOrPostcode
  * visitor.address.countyProvince 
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