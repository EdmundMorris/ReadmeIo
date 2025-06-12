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
Visitor segmentation is a tool that produces a report on a set of users who have exhibited user-defined behaviour on the site. The first view of visitor segmentation will show a list of your current segments labeled by their names. It allows for the finding of information on individuals or visitor cohorts, and gives an ID to a visitor on a page, to help comparing similar searches to merge ID’s as a ‘returning user’.
[block:api-header]
{
  "title": "Visitor segmentation display"
}
[/block]
The page display features an overall display of the total amount of visitors found and the date it was last updated. This is displayed to the right of the ‘Visitor Segmentation’ heading within the green toolbar at the top of the page. Each segment has a display page that shows the following information;Visitor ID, Email, Name, Telephone, Last Active, Registered Date, Available Channels of communication. Available channels of communication are highlighted when form fields are filled. 

The Menu button shows the list of segments available. The segment state button in the top right displays the segment state, last updated - with a time and date, and the expected build time should you wish to click ‘Rebuild Segment’. 

Clicking on a visitor ID will take you the visitors information page, talked about in Visitor information. You can segment a group of visitors in any way by building and using filters to achieve this.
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
Visitor segmentation allows you to filter visitors. You can create "segments" of visitors that are filtered in any way you wish.
You can build and use filters to create queries that can segment your visitors.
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
  * Limit by location - this allows you to input location restricted filters based on the visitors address. You can select the drop down lists to select the country, and state, that applies. 

### Segment with a single filter
  * Create a filter with a minimum number of events set to 100. Call it “Visitors of 100 events.”
  * Click the filter button corresponding to your new filter to set the segment query to be just the result of that filter. e.g. a segment of Visitors of 100 events.

That's a segment. It's a simple one, but your segment will return any visitors with at least 100 events.

### Segment with two tied filters
  * Add another filter of people living in the “UK Visitors in the UK”.
  * Create an AND query tying the two filters together. 
      * and( “Visitors in the UK”, “Visitors of 100 events”)

This will target people who are in the UK AND and have at least 100 events.

### Complex queries

Now the basics are covered it starts to get a bit more complex.
You can use the OR or NOT operators in the same way and even embed them inside each other.
  * Define a new filter “People who have booked”, using a booking event.
  * Create a query of people in the UK with more than 100 events who have not yet made a booking - a good group of visitors to target with an email.
      * Firstly, we want to use all the filters, so we will tie them all together with an AND. However we want to use the people specifically NOT in the filter “People who have booked”, so we will place that inside a NOT operator.
      * and(“ Visitors in the UK”, “Visitors of 100 events”, not( “People who have booked” ) ) 
          * Everything inside the AND brackets are tied together with ANDs, but there can be more operators within any brackets.
  * What if we wanted to target the UK and the US?
      * and( or( “Visitors in the UK”, “Visitors in the US” ), “Visitors of 100 events”, not( “People who have booked” ) )
      * Here we target any visitors who have at least 100 events AND have NOT booked AND live in the UK OR the US.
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