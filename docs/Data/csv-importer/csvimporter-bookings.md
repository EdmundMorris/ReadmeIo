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

| Header      | Type   | Description                                                       |
| :---------- | :----- | :---------------------------------------------------------------- |
| Unique      | Text   | A unique way of identifying the booking (Will not be used by CRM) |
| QuoteUnique | Text   | The quote that this booking is for                                |
| Cost        | Number |                                                                   |
| Paid        | Number |                                                                   |
| Due         | Number |                                                                   |
| Margin      | Number |                                                                   |
| Status      | Text   | CANCELLED \| CONFIRMED \| OPTIONED \| UNKNOWN                     |
| Source      | Text   |                                                                   |
| Rebooked    | Number |                                                                   |

## BookingReceipts (Optional)

| Header            | Type     | Description                                          |
| :---------------- | :------- | :--------------------------------------------------- |
| BookingReference  | ID       | Booking reference to link the receipt to the booking |
| AuthorEmail       | Text     | Email of a user in the system                        |
| Date              | DateTime | DD/MM/YYYY                                           |
| Type              | Text     |                                                      |
| Value             | Number   |                                                      |
| Comment           | Text     |                                                      |
| Reference         | Text     |                                                      |
| AuthorisationCode | Text     |                                                      |

## BookingPayments (Optional)

| Header            | Type     | Description                                          |
| :---------------- | :------- | :--------------------------------------------------- |
| BookingReference  | ID       | Booking reference to link the receipt to the booking |
| ComponentType     | Text     |                                                      |
| SupplierReference | Text     |                                                      |
| SupplierCode      | Text     |                                                      |
| Amount            | Number   |                                                      |
| Commission        | Number   |                                                      |
| VATValue          | Number   |                                                      |
| VATCode           | Text     |                                                      |
| Date              | DateTime | DD/MM/YYYY                                           |
| Comment           | Text     |                                                      |

On top of the base booking record, the following can be imported with a "Booking Unique" and the same fields as quotes

- BookingAccommodation (Optional)
- BookingFlights (Optional)
- BookingTransfers (Optional)  
- BookingExtras (Optional)
- BookingTours (Optional)
- BookingCarHire (Optional)
- BookingCruise (Optional)
- BookingPackage (Optional)
- BookingNotes (Optional)
- BookingPassengers (Optional)