---
title: Create / Edit Booking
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
For users who do not have a reservation [integration](doc:integrations), they can use CRM to input their own bookings.
[block:api-header]
{
  "title": "Create a booking"
}
[/block]
To create a new booking, go to the [Bookings](doc:bookings) page and click add new.

You will be presented with a screen with the component selection on the left and the main detail on the right.

### Component Select
In the left you can select to add new components to the booking, this includes the notes section and the passenger details, when you add new components they will appear in the main page area.

### Overview
In the main area you will always see the overview. The overview contains the main details of the booking including
* Client details - ability to link a client to the booking, also here you can link a quote or change the author
* Address details - optional area to add destination details of the booking
* Booking details - high-level details of the booking such as dates, products, source and passenger totals
* Price details - price, margin, cost details of the booking

### Booking Components
On any booking component, the user can add details of the item and can add multiple of each component. Each component has a unique set of details customised to its type.

### Passengers
Here you can add details of people travelling on the booking, including passport details.

### Notes
Here you can add notes to the booking.

### Receipts
Here you can add notes to the receipts.
[block:callout]
{
  "type": "success",
  "body": "You can also create a booking from a quote in the [quotes](doc:quotes) view"
}
[/block]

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
  "title": "Edit a booking"
}
[/block]
To edit a booking, click edit from the booking view and you will be taken to the same dialogue as described above on the create booking
[block:api-header]
{}
[/block]