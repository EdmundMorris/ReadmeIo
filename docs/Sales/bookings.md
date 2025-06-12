---
title: Bookings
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
Similarly to Quotes the Bookings report displays an overview of all Booking in CRM pulled from the reservation system. Within the Bookings report you can sort, search and filter Bookings, you can view bookings in more details in CRM without having to go into the reservation system. 
[block:api-header]
{
  "title": "Booking List"
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/1f50ef2-Reports_-_Booking.jpg",
        "Reports - Booking.jpg",
        3840,
        2160,
        "#ddc4d0"
      ],
      "caption": ""
    }
  ]
}
[/block]
The Bookings Report screen displays and overview of all Bookings in CRM displaying the following information -

  * Booking Reference
  * External Ref (TL ref)
  * Client Name
  * Created date
  * Departure date
  * PAX
  * Accommodation
  * Created By
  * Status

### Search 

Search functionality allows you to search clients screen using various criteria including - 
* Booking Reference 
* Product Name 
* Client Name 
* Client Postcode
* Client Reference 
* Client Phone 
* Supplier code

This search supports exact match and wildcard searches. Wildcard searches can be performed by putting an ‘*’ at the start or the end of the text entered. When searching in Reports you can also add a min and max date range to limit the results brought back. 

On top of these, you can add extra criteria including:
 * Min/max dates
 * Created by - the name of the quote author

### Sort

Bookings can be sorted by using both booking date and departure date outlined below - 
  * Booking date descending
  * Booking date ascending 
  * Departure date descending
  * Departure date ascending 
  * Highest Pax
  * Lowest Pax 
  * Status

### Pages

You can move from one page to the next in Client screen using the arrows in top right corner, you can also enter the specific page you want to view within the client screen.
[block:api-header]
{
  "title": "Booking View"
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/5f758a6-Reports_-_Booking_View.jpg",
        "Reports - Booking View.jpg",
        3840,
        2160,
        "#ddbfc5"
      ],
      "caption": ""
    }
  ]
}
[/block]
Full details off each booking can be viewed in the Bookings view. The information displayed on each individual booking will vary depending on what the client booked.

The view will show all components booked, the overview, passenger details, supplier payment and customer receipts.

In this view you can also see linked enquiries, tasks and complaints. In the task view you can open a new quick task which will assign to the user.

[block:callout]
{
  "type": "success",
  "body": "If you have a reservation system linked to the CRM, you can click ‘Open Booking’ to view the booking in that system.",
  "title": "Reservation System"
}
[/block]
### Purchases
The booking displays the client's purchases if related to a booking including the following information:
  * Date
  * Time
  * Product
  * Category
  * Qty
  * Price
  * Cost
  * Margin
  * Discount
  * Discount Reason
  * Notes

### Email a Booking
If your system has email setup, you can email a client directly from the system.
[block:callout]
{
  "type": "success",
  "body": "Make sure you have an [Email Builder](doc:email-builder) build setup as this will create the content of the email."
}
[/block]
Click Email Client, and a modal will appear. Here the client's email will default but you can change the email if needed.

Choose your build, preview your email, and click send to send the email to the client. If you have booking variables in your email build, these will populate with the detail from this booking.