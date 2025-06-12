---
title: CSV Importer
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
![3840](https://files.readme.io/b433424-Data_-_CSV_Importer.jpg "Data - CSV Importer.jpg")

> 📘 Bulk insert
>
> This operation is a bulk insert, if multiple changes exist for one record in the CSV this may cause unexpected behaviour.

Users, Clients, Quotes, Bookings Importer

## Users

## Users.csv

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
        UserEmail
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        fullName
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Primary
      </td>

      <td>
        Boolean
      </td>

      <td>
        True / False
      </td>
    </tr>

    <tr>
      <td>
        roles
      </td>

      <td>
        Text
      </td>

      <td>
        role1 role2 role3
      </td>
    </tr>

    <tr>
      <td>
        settings
      </td>

      <td>
        Text
      </td>

      <td>
        Used to set any further settings on the user (not roles):\
        someValue:hi someOtherValue:ho
      </td>
    </tr>

    <tr>
      <td>
        password
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>
  </tbody>
</Table>

## Clients

## Clients.csv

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
        A way of describing a client uniquely in your data.  This will be used during the data import stage only, and can be in any format, i.e. if you are importing from multiple sources:  sourcename1\_1, sourcename2\_1
      </td>
    </tr>

    <tr>
      <td>
        id
      </td>

      <td>
        Text
      </td>

      <td>
        Client Id
      </td>
    </tr>

    <tr>
      <td>
        tlClientRef
      </td>

      <td>
        Text
      </td>

      <td>
        Travelink Client Ref
      </td>
    </tr>

    <tr>
      <td>
        reference
      </td>

      <td>
        Text
      </td>

      <td>
        Friendly Ref
      </td>
    </tr>

    <tr>
      <td>
        Salutation
      </td>

      <td>
        Text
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
        Title	Text	The title: Mr, Mrs, Ms, Miss etc.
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
        If this field is populated, Name should be left blank
      </td>
    </tr>

    <tr>
      <td>
        MiddleName
      </td>

      <td>
        Text
      </td>

      <td>
        If this field is populated, Name should be left blank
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
        If this field is populated, Name should be left blank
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
        If this field is populated, FirstName, MiddleName & LastName should be left blank
      </td>
    </tr>

    <tr>
      <td>
        DateOfBirth
      </td>

      <td>
        Date
      </td>

      <td>
        Date, in ISO 8601 format, e.g. 1970-12-30
      </td>
    </tr>

    <tr>
      <td>
        Email
      </td>

      <td>
        Text
      </td>

      <td>
        If there are multiple emails, use ClientEmails.csv referring to the Unique id of this client\
        The email address of the client
      </td>
    </tr>

    <tr>
      <td>
        Gender
      </td>

      <td>
        Text
      </td>

      <td>
        Male/Female/Other
      </td>
    </tr>

    <tr>
      <td>
        Deceased
      </td>

      <td>
        Number
      </td>

      <td>
        1 if the client is deceased, 0 or blank otherwise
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
        If there are multiple addresses, use ClientAddresses.csv referring to the Unique id of this client.\
        The first line of the client's address.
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
        PhoneNumber
      </td>

      <td>
        Text
      </td>

      <td>
        If there are multiple phone numbers, use ClientPhoneNumbers.csv referring to the Unique id of this client.\
        The clients phone number, in one of the following formats:\
        UK Long Distance, e.g. 02912345678\
        E.164 Format, e.g. +442912345678
      </td>
    </tr>

    <tr>
      <td>
        DateRegistered
      </td>

      <td>
        Date
      </td>

      <td>
        Date, in ISO 8601 format, e.g. 1970-12-30
      </td>
    </tr>

    <tr>
      <td>
        LastDateActive
      </td>

      <td>
        Date
      </td>

      <td>
        Date, in ISO 8601 format, e.g. 1970-12-30
      </td>
    </tr>

    <tr>
      <td>
        LastDateModified
      </td>

      <td>
        Date
      </td>

      <td>
        Date, in ISO 8601 format, e.g. 1970-12-30
      </td>
    </tr>

    <tr>
      <td>
        LastMarketingDate
      </td>

      <td>
        Date
      </td>

      <td>
        Date, in ISO 8601 format, e.g. 1970-12-30
      </td>
    </tr>

    <tr>
      <td>
        NOKFirstName
      </td>

      <td>
        Text
      </td>

      <td>
        The first name of the next of kin
      </td>
    </tr>

    <tr>
      <td>
        NOKMiddleName
      </td>

      <td>
        Text
      </td>

      <td>
        The middle name of the next of kin
      </td>
    </tr>

    <tr>
      <td>
        NOKLastName
      </td>

      <td>
        Text
      </td>

      <td>
        The last name of the next of kin
      </td>
    </tr>

    <tr>
      <td>
        NOKRelationship
      </td>

      <td>
        Text
      </td>

      <td>
        The relationship of the next of kin
      </td>
    </tr>

    <tr>
      <td>
        NOKPhoneNumber
      </td>

      <td>
        Text
      </td>

      <td>
        The next of kin's phone number, in one of the following formats:\
        UK Long Distance, e.g. 02912345678\
        E.164 Format, e.g. +442912345678
      </td>
    </tr>

    <tr>
      <td>
        Groups
      </td>

      <td>
        Text
      </td>

      <td>
        Groups, e.g. "Direct" or "Agency".  Use spaces to separate multiple groups.
      </td>
    </tr>

    <tr>
      <td>
        CustomFields
      </td>

      <td>
        JSON
      </td>

      <td>
        Any extra information to store on the client.  Must not be a nested object\
        \{\
        "someValue": 1,\
        "someOtherValue: "test"\
        }
      </td>
    </tr>
  </tbody>
</Table>

## ClientAddresses.csv (Optional)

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
        The unique client id from (Clients.csv)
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
  </tbody>
</Table>

## ClientEmails.csv (Optional)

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
        The unique client id from (Clients.csv)
      </td>
    </tr>

    <tr>
      <td>
        Email
      </td>

      <td>
        Text
      </td>

      <td>
        The email address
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
        "Home" | "Work" | "Other".  Will default to "Other" if blank.
      </td>
    </tr>

    <tr>
      <td>
        Active
      </td>

      <td>
        Number
      </td>

      <td>
        0 if not active, 1 or omitted if active
      </td>
    </tr>

    <tr>
      <td>
        Primary
      </td>

      <td>
        Number
      </td>

      <td>
        1 if the primary email for the client.  0 or omitted otherwise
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
        Optional comment about email
      </td>
    </tr>
  </tbody>
</Table>

## ClientPhoneNumbers.csv (Optional)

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
        The unique client id from (Clients.csv)
      </td>
    </tr>

    <tr>
      <td>
        PhoneNumber
      </td>

      <td>
        Text
      </td>

      <td>
        The phone number, in one of the following formats:\
        UK Long Distance, e.g. 02912345678\
        E.164 Format, e.g. +442912345678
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
        "Home" | "Work" | "Other".  Will default to "Other" if blank.
      </td>
    </tr>

    <tr>
      <td>
        Active
      </td>

      <td>
        Number
      </td>

      <td>
        0 if not active, 1 or omitted if active
      </td>
    </tr>

    <tr>
      <td>
        Primary
      </td>

      <td>
        Number
      </td>

      <td>
        1 if the primary email for the client.  0 or omitted otherwise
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
        Optional comment about email
      </td>
    </tr>
  </tbody>
</Table>

## ClientCustomValues.csv (Optional)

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
        Value
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Format
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>
  </tbody>
</Table>

## Quotes

## Quotes.csv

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
        A unique way of identifying the quote (Will not be used by Holistic)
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
        The reference of the quote (Used by Holistic)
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
        Number | Text
      </td>

      <td>
        The user's LongID or friendly ID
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
        VisitorUnique
      </td>

      <td>
        Text
      </td>

      <td>
        The visitor's unique id used in Clients.csv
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

## QuoteAccommodation.csv (Optional)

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
        Supplements
      </td>

      <td>
        Text
      </td>

      <td>
        A list of strings, separated by spaces?
      </td>
    </tr>
  </tbody>
</Table>

## QuoteFlights.csv (Optional)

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
        Direction
      </td>

      <td>
        Text
      </td>

      <td>
        INBOUND | OUTBOUND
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
        Airline
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        DepartureAirportCode
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        DepartureAirportName
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        ArrivalAirportCode
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        ArrivalAirportName
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>
  </tbody>
</Table>

## QuoteTransfers.csv (Optional)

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
  </tbody>
</Table>

## QuoteExtras.csv (Optional)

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
  </tbody>
</Table>

## QuoteNotes.csv (Optional)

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

      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Author
      </td>

      <td>

      </td>

      <td>

      </td>
    </tr>
  </tbody>
</Table>

## QuotePassengers.csv (Optional)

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
  </tbody>
</Table>

## Bookings

## Bookings.csv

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
        A unique way of identifying the booking (Will not be used by Holistic)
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

On top of the base booking record, the following can be imported with a "Booking Unique" and the same fields as quotes

* BookingAccommodation.csv (Optional)
* BookingFlights.csv (Optional)
* BookingTransfers.csv (Optional)  
* BookingExtras.csv (Optional)
* BookingNotes.csv (Optional)
* BookingPassengers.csv (Optional)
