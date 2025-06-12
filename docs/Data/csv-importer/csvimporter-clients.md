---
title: Clients Importer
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

## Clients

> 🚧 You will not be able to import Agents and Directs in the same file, you will need to select the client type once the CSV is imported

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
        Inspiretec Reservations Client Ref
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
        If there are multiple emails, use ClientEmails referring to the Unique id of this client\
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
        If there are multiple addresses, use ClientAddresses referring to the Unique id of this client.\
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
        If there are multiple phone numbers, use ClientPhoneNumbers referring to the Unique id of this client.\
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
        **(deprecated)**\
        Groups
      </td>

      <td>
        Text
      </td>

      <td>
        **(deprecated)**\
        Groups, e.g. "Direct" or "Agency".  Use spaces to separate multiple groups.
      </td>
    </tr>

    <tr>
      <td>
        Account Holder Email Address
      </td>

      <td>
        Text
      </td>

      <td>
        Email address of the user you wish to be the account holder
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

## ClientAddresses (Optional)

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
        The unique client id from (Clients)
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

## ClientEmails (Optional)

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
        The unique client id from (Clients)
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

## ClientPhoneNumbers (Optional)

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
        The unique client id from (Clients)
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
        "Home" | "Mobile" | "Office" | "Other".  Will default to "Other" if blank.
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

## ClientCustomValues (Optional)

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

> 📘 Key Custom Values
>
> Custom values are used for various purposes throughout the client record, but the key ones which are more likely to be used in the importer are
>
> * preferredBrandId
> * associatedBrands (requires brand IDs not name)
> * lastConfirmedBooker
> * bookingAnniversary
> * originalSource
> * originalSubSource
> * latestSubSource
> * latestSource
>
> Note: when importing associatedBrands the brand Ids are separated with space, eg.
>
> Client Id,Name,Value,Format\
> 12, associatedBrands, Id1 Id2 Id3, ALPHA\_NUMERIC\_ARRAY

## ClientMembership (Optional)

| Header     | Type | Description                               |
| :--------- | :--- | :---------------------------------------- |
| Unique     | Text | Client Unique                             |
| Type       | Text |                                           |
| Identifier |      |                                           |
| expiryDate | Date | Date, in ISO 8601 format, e.g. 1970-12-30 |

> 📘 clientId, type & identifier are mandatory fields\
> A client must exist for this importer to save any information onto CRM

## Client Delete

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
        Email
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        TLClientRef
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Client ID
      </td>

      <td>
        Text
      </td>

      <td>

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
  </tbody>
</Table>

> 👍 User must provide two IDs and one must be email

> ❗️ Deletes are irreversible!

## Notes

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
        Client Id
      </td>

      <td>
        text
      </td>

      <td>
        Long Id of the client
      </td>
    </tr>

    <tr>
      <td>
        Notes
      </td>

      <td>
        Text
      </td>

      <td>
        Notes adding to the Visitor
      </td>
    </tr>

    <tr>
      <td>
        Important
      </td>

      <td>
        boolean
      </td>

      <td>
        A Boolean flag to say if the note is important or not
      </td>
    </tr>

    <tr>
      <td>
        Expiry Date
      </td>

      <td>
        DateTime
      </td>

      <td>
        The expiry dateTime, in ISO 8601 format\
        (With optional UTC offset)\
        2017-09-29T10:32:26+00:00\
        2017-09-29T10:32:26Z
      </td>
    </tr>
  </tbody>
</Table>

## MarketingPreference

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
        Client Id
      </td>

      <td>
        Text
      </td>

      <td>
        Long Id of the client
      </td>
    </tr>

    <tr>
      <td>
        Brand
      </td>

      <td>
        Text
      </td>

      <td>
        (Make sure the name is typed exactly as it is displayed in CRM)\
        For Default Marketing Preferences provide "DEFAULT",\
        for brand Marketing preference provide full Brand Name
      </td>
    </tr>

    <tr>
      <td>
        preference
      </td>

      <td>
        Text
      </td>

      <td>
        The type of marketing preferences eg: email, post\
        (Make sure the name is given exactly as it's in CRM)
      </td>
    </tr>

    <tr>
      <td>
        OptInOut
      </td>

      <td>
        Text
      </td>

      <td>
        An option to OptIn or OptOut of the preference\
        Provide "IN" for opting In\
        or "OUT" for opting out
      </td>
    </tr>
  </tbody>
</Table>

## APIS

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
        Client Id
      </td>

      <td>
        Text
      </td>

      <td>
        Long Id of the client
      </td>
    </tr>

    <tr>
      <td>
        First Name
      </td>

      <td>
        Text
      </td>

      <td>
        Passenger First Name
      </td>
    </tr>

    <tr>
      <td>
        Middle Name
      </td>

      <td>
        Text
      </td>

      <td>
        Passenger Middle Name
      </td>
    </tr>

    <tr>
      <td>
        Last Name
      </td>

      <td>
        Text
      </td>

      <td>
        Passenger Last Name
      </td>
    </tr>

    <tr>
      <td>
        Date Of Birth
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
        Country of Residence
      </td>

      <td>
        Text
      </td>

      <td>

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
        Destination Address
      </td>

      <td>
        Text
      </td>

      <td>

      </td>
    </tr>

    <tr>
      <td>
        Passport Issue Date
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
        Passport Expiry Date
      </td>

      <td>
        Date
      </td>

      <td>
        Date, in ISO 8601 format, e.g. 1970-12-30
      </td>
    </tr>
  </tbody>
</Table>

## Preference

Please make sure values providing for group, Key and value in the CSV file matches the exact name in CRM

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
        Client Id
      </td>

      <td>
        Text
      </td>

      <td>
        Long Id of the client
      </td>
    </tr>

    <tr>
      <td>
        Group
      </td>

      <td>
        Text
      </td>

      <td>
        Group Name given in User Defined Tags in Tag Manager
      </td>
    </tr>

    <tr>
      <td>
        Key
      </td>

      <td>
        Text
      </td>

      <td>
        Key given in User Defined Tag  in Tag Manager
      </td>
    </tr>

    <tr>
      <td>
        Value
      </td>

      <td>

      </td>

      <td>
        Values given in User Defined Tags  in Tag Manager
      </td>
    </tr>
  </tbody>
</Table>
