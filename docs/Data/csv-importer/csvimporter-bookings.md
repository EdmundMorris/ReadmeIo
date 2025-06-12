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

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Header
      </th>

      <th>
        Type
      </th>

      <th>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Unique
      </td>

      <td>
        Text
      </td>

      <td>
        A unique way of identifying the booking (Will not be used by CRM)
      </td>
    </tr>

    <tr>
      <td>
        QuoteUnique
      </td>

      <td>
        Text
      </td>

      <td>
        The quote that this booking is for
      </td>
    </tr>

    <tr>
      <td>
        Cost
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Paid
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Due
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Margin
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Status
      </td>

      <td>
        Text
      </td>

      <td>
        CANCELLED | CONFIRMED | OPTIONED | UNKNOWN
      </td>
    </tr>

    <tr>
      <td>
        Source
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Rebooked
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>
  </tbody>
</Table>

## BookingReceipts (Optional)

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Header
      </th>

      <th>
        Type
      </th>

      <th>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        BookingReference
      </td>

      <td>
        ID
      </td>

      <td>
        Booking reference to link the receipt to the booking
      </td>
    </tr>

    <tr>
      <td>
        AuthorEmail
      </td>

      <td>
        Text
      </td>

      <td>
        Email of a user in the system
      </td>
    </tr>

    <tr>
      <td>
        Date
      </td>

      <td>
        DateTime
      </td>

      <td>
        DD/MM/YYYY
      </td>
    </tr>

    <tr>
      <td>
        Type
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Value
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Comment
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Reference
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        AuthorisationCode
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>
  </tbody>
</Table>

## BookingPayments (Optional)

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Header
      </th>

      <th>
        Type
      </th>

      <th>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        BookingReference
      </td>

      <td>
        ID
      </td>

      <td>
        Booking reference to link the receipt to the booking
      </td>
    </tr>

    <tr>
      <td>
        ComponentType
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        SupplierReference
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        SupplierCode
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Amount
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Commission
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        VATValue
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        VATCode
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Date
      </td>

      <td>
        DateTime
      </td>

      <td>
        DD/MM/YYYY
      </td>
    </tr>

    <tr>
      <td>
        Comment
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>
  </tbody>
</Table>

On top of the base booking record, the following can be imported with a "Booking Unique" and the same fields as quotes

* BookingAccommodation (Optional)
* BookingFlights (Optional)
* BookingTransfers (Optional)  
* BookingExtras (Optional)
* BookingTours (Optional)
* BookingCarHire (Optional)
* BookingNotes (Optional)
* BookingPassengers (Optional)
