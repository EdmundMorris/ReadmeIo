---
title: Quote Importer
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
> 🚧 Please read CSV Importer parent page for important information

> 👍 Supported Importer Date Formats
>
> dd-MMM-yyyy\
> dd-MMM-yy\
> yyyy/MM/dd\
> dd/MM/yyyy\
> yyyy-MM-dd\
> yyyy-MM-ddThh:mm:ssZ

## Quotes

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
        A unique way of identifying the quote (Will not be used by CRM)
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
        The reference of the quote (Used by CRM)
      </td>
    </tr>

    <tr>
      <td>
        ABTA
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Address1
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Address2
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Address3
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        City
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        CountyProvince
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        ZipOrPostcode
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Country
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        CreatedBy
      </td>

      <td>
        Text
      </td>

      <td>
        The user's name e.g. Luke Francis
      </td>
    </tr>

    <tr>
      <td>
        Created
      </td>

      <td>
        DateTime
      </td>

      <td>
        The created dateTime, in ISO 8601 format\
        (With optional UTC offset)\
        2017-09-29T10:32:26+00:00\
        2017-09-29T10:32:26Z
      </td>
    </tr>

    <tr>
      <td>
        Client Id / VisitorUnique
      </td>

      <td>
        Text
      </td>

      <td>
        The client / visitor unique id used in Clients.csv
      </td>
    </tr>

    <tr>
      <td>
        Currency
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Price
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Duration
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        ProductCode
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        ProductName
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        PassTotal
      </td>

      <td>
        Number
      </td>

      <td>
        Passenger
      </td>
    </tr>

    <tr>
      <td>
        PassAdults
      </td>

      <td>
        Number
      </td>

      <td>
        Passenger
      </td>
    </tr>

    <tr>
      <td>
        PassChildren
      </td>

      <td>
        Number
      </td>

      <td>
        Passenger
      </td>
    </tr>

    <tr>
      <td>
        PassInfants
      </td>

      <td>
        Number
      </td>

      <td>
        Passenger
      </td>
    </tr>

    <tr>
      <td>
        depDate
      </td>

      <td>
        Text
      </td>

      <td>
        Departure date
      </td>
    </tr>
  </tbody>
</Table>

## QuoteAccommodation (Optional)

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
        QuoteUnique
      </td>

      <td>
        Text
      </td>

      <td>
        The Unique of 'Quotes.csv' that this accommodation is for
      </td>
    </tr>

    <tr>
      <td>
        Name
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Resort
      </td>

      <td>
        Text
      </td>

      <td>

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
        Room
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Address1
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Address2
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Address3
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        City
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        CountyProvince
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        ZipOrPostCode
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Country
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
        SupplierName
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
        Supplements
      </td>

      <td>
        Text
      </td>

      <td>
        A list of strings, separated by spaces?
      </td>
    </tr>

    <tr>
      <td>
        Start Date
      </td>

      <td>
        Date
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        End Date
      </td>

      <td>
        Date
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        ID
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Price
      </td>

      <td>
        Number
      </td>

      <td>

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
        Board Basis
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>
  </tbody>
</Table>

## QuoteFlights (Optional)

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
        QuoteUnique
      </td>

      <td>
        Text
      </td>

      <td>
        The Unique of 'Quotes.csv' that this flight is for
      </td>
    </tr>

    <tr>
      <td>
        AirlineLocatorCodes
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        GDSLocatorCode
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        TicketNumber
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        BookingClass
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Start Date
      </td>

      <td>
        Date
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        End Date
      </td>

      <td>
        Date
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        ID
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Price
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Fare
      </td>

      <td>
        Number
      </td>

      <td>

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
        Tax
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Supplier Code
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Supplier Reference
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>
  </tbody>
</Table>

## QuoteFlightComponentPassengers (Optional)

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
        quoteUnique
      </td>

      <td>
        Text
      </td>

      <td>
        The Unique of 'Quotes.csv' that this flight is for
      </td>
    </tr>

    <tr>
      <td>
        flightId
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        passengerId
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Price
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Fare
      </td>

      <td>
        Number
      </td>

      <td>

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
        Tax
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
        FareType
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        TicketNumber
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>
  </tbody>
</Table>

## QuoteFlightLegs (Optional)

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
        quoteUnique
      </td>

      <td>
        Text
      </td>

      <td>
        The Unique of 'Quotes.csv' that this flight is for
      </td>
    </tr>

    <tr>
      <td>
        flightId
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        legId
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>
  </tbody>
</Table>

## QuoteFlightSegments (Optional)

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
        QuoteUnique
      </td>

      <td>
        Text
      </td>

      <td>
        The Unique of 'Quotes.csv' that this flight is for
      </td>
    </tr>

    <tr>
      <td>
        flightId
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        legId
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        segmentId
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        airline
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        arrivalAirportCode
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        arrivalAirportName
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        arrivalDate
      </td>

      <td>
        Date
      </td>

      <td>
        DD/MM/YYYY
      </td>
    </tr>

    <tr>
      <td>
        arrivalTerminal
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        checkinDate
      </td>

      <td>
        Date
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        departureAirportCode
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        departureAirportName
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        departureDate
      </td>

      <td>
        Date
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        departureTerminal
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        direction
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        flightNumber
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        operatingAirline
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        sequenceNumber
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>
  </tbody>
</Table>

## QuoteFlightSegmentPassengers (Optional)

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
        quoteUnique
      </td>

      <td>
        Text
      </td>

      <td>
        The Unique of 'Quotes.csv' that this flight is for
      </td>
    </tr>

    <tr>
      <td>
        flightId
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        legId
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        segmentId
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        passengerId
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        seatNumber
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        cabinType
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>
  </tbody>
</Table>

## QuoteTransfers (Optional)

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
        QuoteUnique
      </td>

      <td>
        Text
      </td>

      <td>
        The Unique of 'Quotes.csv' that this transfer is for
      </td>
    </tr>

    <tr>
      <td>
        Name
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
        SupplierName
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Start Date
      </td>

      <td>
        Date
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        End Date
      </td>

      <td>
        Date
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        ID
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Price
      </td>

      <td>
        Number
      </td>

      <td>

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
        Margin
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>
  </tbody>
</Table>

## QuoteExtras (Optional)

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
        QuoteUnique
      </td>

      <td>
        Text
      </td>

      <td>
        The Unique of 'Quotes.csv' that this extra is for
      </td>
    </tr>

    <tr>
      <td>
        Vehicle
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
        SupplierName
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Start Date
      </td>

      <td>
        Date
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        End Date
      </td>

      <td>
        Date
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        ID
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Price
      </td>

      <td>
        Number
      </td>

      <td>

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
        Margin
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>
  </tbody>
</Table>

## QuoteTours (Optional)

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
        QuoteUnique
      </td>

      <td>
        Text
      </td>

      <td>
        The Unique of 'Quotes.csv' that this note is for
      </td>
    </tr>

    <tr>
      <td>
        Name
      </td>

      <td>
        Text
      </td>

      <td>
        Name of the tour/package
      </td>
    </tr>

    <tr>
      <td>
        SupplierReferenceNumber
      </td>

      <td>
        Text
      </td>

      <td>
        External supplier reference
      </td>
    </tr>

    <tr>
      <td>
        TourType
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Duration
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        StartDate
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
        EndDate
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
        Price
      </td>

      <td>
        Text
      </td>

      <td>
        Without currency, e.g. 999.99
      </td>
    </tr>

    <tr>
      <td>
        Cost
      </td>

      <td>
        Text
      </td>

      <td>
        Without currency, e.g. 999.99
      </td>
    </tr>

    <tr>
      <td>
        Margin
      </td>

      <td>
        Text
      </td>

      <td>
        Without currency, e.g. 999.99
      </td>
    </tr>
  </tbody>
</Table>

## QuoteCarHire (Optional)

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
        QuoteUnique
      </td>

      <td>
        Text
      </td>

      <td>
        The Unique of 'Quotes.csv' that this note is for
      </td>
    </tr>

    <tr>
      <td>
        PickUp
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        DropOff
      </td>

      <td>
        Text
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
        OperatorCode
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        OperatorName
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        VehicleDescription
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
        SupplierName
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        StartDate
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
        EndDate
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
        Price
      </td>

      <td>
        Text
      </td>

      <td>
        Without currency, e.g. 999.99
      </td>
    </tr>

    <tr>
      <td>
        Cost
      </td>

      <td>
        Text
      </td>

      <td>
        Without currency, e.g. 999.99
      </td>
    </tr>

    <tr>
      <td>
        Margin
      </td>

      <td>
        Text
      </td>

      <td>
        Without currency, e.g. 999.99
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
        External supplier reference
      </td>
    </tr>
  </tbody>
</Table>

## QuoteCruises (Optional)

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
        QuoteUnique
      </td>

      <td>
        Text
      </td>

      <td>
        The Unique of 'Quotes.csv' that this note is for
      </td>
    </tr>

    <tr>
      <td>
        ID
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        StartDate
      </td>

      <td>
        Date
      </td>

      <td>
        DD/MM/YYYY
      </td>
    </tr>

    <tr>
      <td>
        EndDate
      </td>

      <td>
        Date
      </td>

      <td>
        DD/MM/YYYY
      </td>
    </tr>

    <tr>
      <td>
        Price
      </td>

      <td>
        Number
      </td>

      <td>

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
        CruiseLineBookingRef
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        CruiseLine
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        FlightInclusive
      </td>

      <td>
        BooleTextan
      </td>

      <td>
        TRUE / FALSE
      </td>
    </tr>

    <tr>
      <td>
        FlightInclusiveAirport
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        ShipName
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        StartPort
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        EndPort
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Packaged
      </td>

      <td>
        Boolean
      </td>

      <td>
        TRUE / FALSE
      </td>
    </tr>

    <tr>
      <td>
        CruiseType
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Region
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        FareCode
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        FareCodeName
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        ExtrasComment
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Duration
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        itineraryName
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Deposit
      </td>

      <td>
        Number
      </td>

      <td>

      </td>
    </tr>
  </tbody>
</Table>

## QuoteCruiseCabins (Optional)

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
        Quote Unique
      </td>

      <td>
        Text
      </td>

      <td>
        The Unique of 'Quotes.csv' that this note is for
      </td>
    </tr>

    <tr>
      <td>
        CruiseId
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        CabinId
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Name
      </td>

      <td>
        Text
      </td>

      <td>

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
        BedConfiguration
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Comments
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Grade
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        GradeName
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Sitting
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        TableSize
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        PrePaidGratuity
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        prePaidGratuityValue
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        prePaidGratuityCurrency
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>
  </tbody>
</Table>

## QuoteCruiseItinerary (Optional)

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
        Quote Unique
      </td>

      <td>
        Text
      </td>

      <td>
        The Unique of 'Quotes.csv' that this note is for
      </td>
    </tr>

    <tr>
      <td>
        CruiseId
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        DayNumber
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        ArrivalDate/Time
      </td>

      <td>
        DateTime
      </td>

      <td>
        2021-08-14T06:00
      </td>
    </tr>

    <tr>
      <td>
        DepartureDate/Time
      </td>

      <td>
        DateTime
      </td>

      <td>
        2021-08-14T20:00
      </td>
    </tr>

    <tr>
      <td>
        Port
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>
  </tbody>
</Table>

## QuoteCoaches (Optional)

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
        Quote Unique
      </td>

      <td>
        Text
      </td>

      <td>
        The Unique of 'Quotes.csv' that this note is for
      </td>
    </tr>

    <tr>
      <td>
        Name
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Code
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Start Date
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
        End Date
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
        ID
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Price
      </td>

      <td>
        Text
      </td>

      <td>
        Without currency, e.g. 999.99
      </td>
    </tr>

    <tr>
      <td>
        Cost
      </td>

      <td>
        Text
      </td>

      <td>
        Without currency, e.g. 999.99
      </td>
    </tr>

    <tr>
      <td>
        Margin
      </td>

      <td>
        Text
      </td>

      <td>
        Without currency, e.g. 999.99
      </td>
    </tr>

    <tr>
      <td>
        Supplier Code
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Supplier Reference
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>
  </tbody>
</Table>

## QuoteNotes (Optional)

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
        QuoteUnique
      </td>

      <td>
        Text
      </td>

      <td>
        The Unique of 'Quotes.csv' that this note is for
      </td>
    </tr>

    <tr>
      <td>
        Content
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Created
      </td>

      <td>
        DateTime
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Title
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Author
      </td>

      <td>
        Text
      </td>

      <td>
        Username
      </td>
    </tr>
  </tbody>
</Table>

## QuotePassengers (Optional)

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
        QuoteUnique
      </td>

      <td>
        Text
      </td>

      <td>
        The Unique of 'Quotes.csv' that this note is for
      </td>
    </tr>

    <tr>
      <td>
        Title
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        FirstName
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        LastName
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        DateOfBirth
      </td>

      <td>
        DateTime
      </td>

      <td>
        The created dateTime, in ISO 8601 format\
        (With optional UTC offset)\
        2017-09-29T10:32:26+00:00\
        2017-09-29T10:32:26Z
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
        ADULT | CHILD | INFANT
      </td>
    </tr>

    <tr>
      <td>
        Lead
      </td>

      <td>
        Boolean
      </td>

      <td>
        Y/N | true/false | 1/0
      </td>
    </tr>

    <tr>
      <td>
        Passport Number
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Citizenship
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Passport Issue Location
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Passport Expiry
      </td>

      <td>
        Date
      </td>

      <td>
        DD/MM/YYYY
      </td>
    </tr>

    <tr>
      <td>
        Passport Issue
      </td>

      <td>
        Date
      </td>

      <td>
        DD/MM/YYYY
      </td>
    </tr>

    <tr>
      <td>
        Country Of Residence
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>
  </tbody>
</Table>

## QuotePackages (Optional)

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
        Quote Unique
      </td>

      <td>
        Text
      </td>

      <td>
        The Unique of 'Quotes.csv' that this note is for
      </td>
    </tr>

    <tr>
      <td>
        ID
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Supplier Code
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Supplier Reference
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Holiday Number
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Free Child Places
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Price
      </td>

      <td>
        Number
      </td>

      <td>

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
        Deposit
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
        Start Date
      </td>

      <td>
        Date
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        End Date
      </td>

      <td>
        Date
      </td>

      <td>

      </td>
    </tr>
  </tbody>
</Table>

## QuotePackageFlights (Optional)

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
        Quote Unique
      </td>

      <td>
        Text
      </td>

      <td>
        The Unique of 'Quotes.csv' that this note is for
      </td>
    </tr>

    <tr>
      <td>
        Package Id
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Flight Id
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Start Date
      </td>

      <td>
        Date
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        End Date
      </td>

      <td>
        Date
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Checkin Date
      </td>

      <td>
        Date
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
        Flight Number
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Arrival Airport Code
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Arrival Airport Name
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Arrival Terminal
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Departure Airport Code
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Departure Airport Name
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Departure Terminal
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Seat Numbers
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>
  </tbody>
</Table>

## QuotePassengersAcoommodation (Optional)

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
        Quote Unique
      </td>

      <td>
        Text
      </td>

      <td>
        The Unique of 'Quotes.csv' that this note is for
      </td>
    </tr>

    <tr>
      <td>
        Package Id
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Accommodation ID
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Resort
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Name
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Board Basis
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Start Date
      </td>

      <td>
        Date
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        End Date
      </td>

      <td>
        Date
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
  </tbody>
</Table>

## QuotePassengersAcoommodationRooms (Optional)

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
        Quote Unique
      </td>

      <td>
        Text
      </td>

      <td>
        The Unique of 'Quotes.csv' that this note is for
      </td>
    </tr>

    <tr>
      <td>
        Package Id
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Accommodation Id
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Room Id
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Name
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Code
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>
  </tbody>
</Table>
