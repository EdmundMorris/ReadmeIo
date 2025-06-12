---
title: Create / Edit Quote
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
For users who do not have a reservation [integration](doc:integrations), they can use CRM to input their own quotes.
[block:api-header]
{
  "title": "Create a quotes"
}
[/block]
To create a new quote, go to the Sales > Quotes page and click add new. You can also select to add a quote from in a client record (if turned on in Module Configuration) or by converting an enquiry to a quote.

You will be presented with a screen with the component selection on the left and the main detail on the right.

### Component Select
In the left you can select to add new components to the quotes, this includes the notes section and the passenger details, when you add new components they will appear in the main page area.

### Overview
In the main area you will always see the overview. The overview contains the main details of the quote including
* Client details - ability to link a client to the quotes, also here you can link a quote or change the author
* Address details - optional area to add destination details of the quotes
* Quote details - high-level details of the quote such as dates, products, source and passenger totals
* Price details - price, margin, cost details of the quote

### Quote Components
On any quote component, the user can add details of the item and can add multiple of each component. Each component has a unique set of details customised to its type.

### Notes
Here you can add notes to the quote.

### View Quote
Once a quote is created, if you go into view the quote you have options to clone the quote. This will duplicate the quote and you can amend any details you wish to and save another quote.
There is also the option to go to Documentation, here you can select emails or print to PDF from Email Templates that have been created in CRM > Marketing.  

Our new enhanced quote documentation (available from v8.1+) Are stylised email templates with a quick link for clients to view their quote itinerary. From here they can send a message to the agent, this will create a task in CRM.


[block:callout]
{
  "type": "success",
  "body": "You can set up which fields are mandatory/visible in [Module Config](doc:module-config-sales)"
}
[/block]

[block:callout]
{
  "type": "success",
  "body": "You can set up many fields as dropdowns or dynamic fields instead of freeform in [Module Config](doc:module-config-sales)"
}
[/block]

[block:api-header]
{
  "title": "Edit a quote"
}
[/block]
To edit a quote, click edit from the quote view and you will be taken to the same dialogue as described above on the create quote.
[block:api-header]
{
  "title": "Creating a booking from a quote"
}
[/block]
In the quote view you can create a booking from a quote. This process will copy the quote detail and generate a new booking record.