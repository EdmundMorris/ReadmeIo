---
title: Segmentation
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
        "https://files.readme.io/99755bb-Marketing_-_Segmentation.jpg",
        "Marketing - Segmentation.jpg",
        3840,
        2160,
        "#e0cebf"
      ],
      "caption": ""
    }
  ]
}
[/block]
Segmentation is a tool that produces a report on a set of clients who have exhibited behaviour. 

Segmentation is based on "events" and client information.
  * Event -  An event can be created in a number of ways, it can be via the events API, created when bookings/quotes are made from external systems, and some internal process can create events
  * Client-  Some client data is exposed in segmentation to allow users to create more detailed client lists 
[block:callout]
{
  "type": "info",
  "title": "Visitor vs Client",
  "body": "Please note that Visitor and Client are used interchangeably in CRM so you may see references to both"
}
[/block]

[block:callout]
{
  "type": "info",
  "body": "Segmentation is a general query tool, so will not auto-include or exclude anyone. So if you want only people who have subscribed to marketing you have to add a filter for that to each."
}
[/block]

[block:api-header]
{
  "title": "Segmentation display"
}
[/block]
The page display features an overall display of the segments, including their name, segment owner, total amount of clients found and the date it was last updated (with the option to rebuild it). 

The segment will also have public/private on it, so you will be able to view your private segments and all public segments in your organisation.

You can move from one page to the next in Client screen using the arrows in top right corner, you can also enter the specific page you want to view within the client screen. You can also sort by Most Recent or Oldest.

Each segment has a display page that shows the client list of all clients in that segment when clicked.


[block:api-header]
{
  "title": "Create New Segment"
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/200d754-Marketing_-_Create_new_segment.jpg",
        "Marketing - Create new segment.jpg",
        3840,
        2160,
        "#505466"
      ],
      "caption": ""
    }
  ]
}
[/block]
Segmentation allows you to filter clients. You can create "segments" of clients that are filtered in any way you wish.
You can build and use filters to create queries that can segment your clients.
  * A query can either consist of just one filter, or an operator holding one or more filters and other operators.
  * The buttons will enable and disable to help you create valid queries.
  * You can select filters and operators to use in your query.

[block:api-header]
{
  "title": "Create Filters"
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/eea3639-Marketing_-_Create_Segment_Filters.jpg",
        "Marketing - Create Segment Filters.jpg",
        3840,
        2160,
        "#dcbec4"
      ],
      "caption": ""
    }
  ]
}
[/block]
The available filters are displayed at the bottom of the display, where you can click ‘Add New filter’. To add multiple filters, you need to ensure the first filter is saved, before adding a new one. 
  * Name - the name given to the filter type and displayed within Segment Query.
  * Type - event type such as:
      * Search
      * View
      * Offer click
      * Conversion
  * Brand - used to differentiate events across different websites/brands.
  * Key - this links to the value, and the key sets the type style that the value represents.
  * Value - this is relational to the key, so if the key was type (holidays), the value could be luxury.
  * Limit by date - this allows you to choose a date, from and to, to which the filter is applied. Selecting the relative dates radio button allows you to input a from and to in the given field. From 30 to 0 days, would be an example for the past 30 days. You can also amend this to minutes by selecting the ‘Use minutes’ radio button.
  * Limit by location - this allows you to input location restricted filters based on the clients address. You can select the drop down lists to select the country, and state, that applies. 
[block:callout]
{
  "type": "success",
  "title": "Ease of use",
  "body": "We suggest where appropriate using only one condition per filter (unless it changes the logic of the segment you are building), this allows for easier maintenance of the segment, as well as making it easier to form the AND/OR/NOT query."
}
[/block]

[block:callout]
{
  "type": "info",
  "title": "Calculated Filters",
  "body": "Most filters are provided by the data on client events, however, some are calculated by CRM and added to the filters, these include:\n  * Account Holder\n  * Bookings ID\n  * Booking Value\n  * Closed complaint\n  * Open complaints\n  * Confirmed booker\n  * Master country \n  * Booking Journey Stage"
}
[/block]
### Segment with a single filter
  * Create a filter with a minimum number of events set to 100. Call it “Clients of 100 events.”
  * Click the filter button corresponding to your new filter to set the segment query to be just the result of that filter. e.g. a segment of clients of 100 events.

That's a segment. It's a simple one, but your segment will return any clients with at least 100 events.

### Segment with two tied filters
  * Add another filter of people living in the “UK Clients in the UK”.
  * Create an AND query tying the two filters together. 
      * and( “Clients in the UK”, “Clients of 100 events”)

This will target people who are in the UK AND and have at least 100 events.

### Complex queries

Now the basics are covered it starts to get a bit more complex.
You can use the OR or NOT operators in the same way and even embed them inside each other.
  * Define a new filter “People who have booked”, using a booking event.
  * Create a query of people in the UK with more than 100 events who have not yet made a booking - a good group of clients to target with an email.
      * Firstly, we want to use all the filters, so we will tie them all together with an AND. However we want to use the people specifically NOT in the filter “People who have booked”, so we will place that inside a NOT operator.
      * and(“ Clients in the UK”, “Clients of 100 events”, not( “People who have booked” ) ) 
          * Everything inside the AND brackets are tied together with ANDs, but there can be more operators within any brackets.
  * What if we wanted to target the UK and the US?
      * and( or( “Clients in the UK”, “Clients in the US” ), “Clients of 100 events”, not( “People who have booked” ) )
      * Here we target any clients who have at least 100 events AND have NOT booked AND live in the UK OR the US.
[block:callout]
{
  "type": "warning",
  "title": "Empty Branches",
  "body": "Empty branches will cause the segment to return no results, so these are best removed"
}
[/block]

[block:api-header]
{
  "title": "Edit/Clone Delete Segment"
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/8ab8ece-Marketing_-_Edit_Segment.jpg",
        "Marketing - Edit Segment.jpg",
        3840,
        2160,
        "#dcc3d0"
      ],
      "caption": ""
    }
  ]
}
[/block]
To amend the segment, like the settings icon displayed next to the segment you wish to amend. Clicking on this will display ‘Edit segment’, ‘Clone segment’ and ‘Delete segment’, clicking the desire action will allow this to happen.
[block:api-header]
{
  "title": "Download CSV"
}
[/block]
You can download a CSV of all segments for a particular day by clicking the Download CSV button. These can then be used externally as needed.
[block:api-header]
{
  "title": "Segment Settings"
}
[/block]
When in a segment, the settings menu can be accessed by clicking 
  * Public - can be seen by other users
  * Scheduled - can be set to re-run at a time or at an interval (in minutes) 
  * Show on Dashboard - shows the segment count on the [Dashboard](doc:dashboard) if the widget is configured in [Dashboard Configuration](doc:dashboard-configuration)
  * Save email fields - this option is important when you want to include booking/quote/enquiry variables in your email in [Email Builder](doc:email-builder). See [Creating Booking/Quote/Enquiry Emails](doc:creating-bookingquoteenquiry-emails) for some more detail on this.
[block:callout]
{
  "type": "success",
  "body": "If using \"Show on Dashboard\" it is best to schedule the segment to rebuild, else the count will not update unless a user manually does it"
}
[/block]