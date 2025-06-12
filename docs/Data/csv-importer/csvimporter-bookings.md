---
title: Booking Importer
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
## Bookings

Bookings extends Quotes, so all fields of quote, and list CSVs are available – replacing QuoteUnique with BookingUnique etc.

In addition, the following fields are available:

[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "Unique",
    "0-1": "Text",
    "1-1": "Text",
    "6-1": "Text",
    "7-1": "Text",
    "8-1": "Number",
    "2-1": "Number",
    "3-1": "Number",
    "4-1": "Number",
    "5-1": "Number",
    "0-2": "A unique way of identifying the booking (Will not be used by CRM)",
    "1-2": "The quote that this booking is for",
    "6-2": "CANCELLED | CONFIRMED | OPTIONED | UNKNOWN",
    "1-0": "QuoteUnique",
    "2-0": "Cost",
    "3-0": "Paid",
    "4-0": "Due",
    "5-0": "Margin",
    "6-0": "Status",
    "7-0": "Source",
    "8-0": "Rebooked"
  },
  "cols": 3,
  "rows": 9
}
[/block]
## BookingReceipts (Optional)
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "BookingReference",
    "1-0": "AuthorEmail",
    "2-0": "Date",
    "3-0": "Type",
    "4-0": "Value",
    "5-0": "Comment",
    "6-0": "Reference",
    "7-0": "AuthorisationCode",
    "3-1": "Text",
    "4-1": "Number",
    "5-1": "Text",
    "6-1": "Text",
    "7-1": "Text",
    "4-2": "",
    "2-2": "DD/MM/YYYY",
    "2-1": "DateTime",
    "1-1": "Text",
    "1-2": "Email of a user in the system",
    "0-2": "Booking reference to link the receipt to the booking",
    "0-1": "ID"
  },
  "cols": 3,
  "rows": 8
}
[/block]
## BookingPayments (Optional)
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-2": "Booking reference to link the receipt to the booking",
    "0-1": "ID",
    "0-0": "BookingReference",
    "1-0": "ComponentType",
    "2-0": "SupplierReference",
    "3-0": "SupplierCode",
    "4-0": "Amount",
    "5-0": "Commission",
    "6-0": "VATValue",
    "7-0": "VATCode",
    "8-0": "Date",
    "9-0": "Comment",
    "1-1": "Text",
    "2-1": "Text",
    "3-1": "Text",
    "4-1": "Number",
    "7-1": "Text",
    "5-1": "Number",
    "6-1": "Number",
    "8-1": "DateTime",
    "8-2": "DD/MM/YYYY",
    "9-1": "Text"
  },
  "cols": 3,
  "rows": 10
}
[/block]
On top of the base booking record, the following can be imported with a "Booking Unique" and the same fields as quotes

  * BookingAccommodation (Optional)
  * BookingFlights (Optional)
  * BookingTransfers (Optional)  
  * BookingExtras (Optional)
  * BookingTours (Optional)
  * BookingCarHire (Optional)
  * BookingNotes (Optional)
  * BookingPassengers (Optional)