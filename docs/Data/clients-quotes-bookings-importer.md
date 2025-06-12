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
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/b433424-Data_-_CSV_Importer.jpg",
        "Data - CSV Importer.jpg",
        3840,
        2160,
        "#dbbdc3"
      ],
      "caption": ""
    }
  ]
}
[/block]

[block:callout]
{
  "type": "info",
  "body": "This operation is a bulk insert, if multiple changes exist for one record in the CSV this may cause unexpected behaviour.",
  "title": "Bulk insert"
}
[/block]
Users, Clients, Quotes, Bookings Importer
[block:api-header]
{
  "title": "Users"
}
[/block]
## Users.csv
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "UserEmail",
    "1-0": "fullName",
    "2-0": "Primary",
    "3-0": "roles",
    "4-0": "settings",
    "5-0": "password",
    "0-1": "Text",
    "0-2": "",
    "1-1": "Text",
    "2-1": "Boolean",
    "2-2": "True / False",
    "5-1": "Text",
    "3-1": "Text",
    "4-1": "Text",
    "3-2": "role1 role2 role3",
    "4-2": "Used to set any further settings on the user (not roles):\nsomeValue:hi someOtherValue:ho"
  },
  "cols": 3,
  "rows": 6
}
[/block]

[block:api-header]
{
  "title": "Clients"
}
[/block]
## Clients.csv
[block:parameters]
{
  "data": {
    "0-0": "Unique",
    "0-1": "Text",
    "0-2": "A way of describing a client uniquely in your data.  This will be used during the data import stage only, and can be in any format, i.e. if you are importing from multiple sources:  sourcename1_1, sourcename2_1",
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "4-1": "Text",
    "5-1": "Text",
    "6-1": "Text",
    "7-1": "Text",
    "8-1": "Text",
    "4-0": "Salutation",
    "5-0": "Title",
    "6-0": "FirstName",
    "7-0": "MiddleName",
    "8-0": "LastName",
    "5-2": "Title\tText\tThe title: Mr, Mrs, Ms, Miss etc.",
    "6-2": "If this field is populated, Name should be left blank",
    "7-2": "If this field is populated, Name should be left blank",
    "8-2": "If this field is populated, Name should be left blank",
    "9-0": "Name",
    "9-1": "Text",
    "9-2": "If this field is populated, FirstName, MiddleName & LastName should be left blank",
    "10-0": "DateOfBirth",
    "10-1": "Date",
    "10-2": "Date, in ISO 8601 format, e.g. 1970-12-30",
    "11-0": "Email",
    "11-1": "Text",
    "11-2": "If there are multiple emails, use ClientEmails.csv referring to the Unique id of this client\nThe email address of the client",
    "12-0": "Gender",
    "12-1": "Text",
    "12-2": "Male/Female/Other",
    "13-0": "Deceased",
    "13-1": "Number",
    "13-2": "1 if the client is deceased, 0 or blank otherwise",
    "14-0": "Address1",
    "15-0": "Address2",
    "16-0": "Address3",
    "14-1": "Text",
    "15-1": "Text",
    "16-1": "Text",
    "17-1": "Text",
    "18-1": "Text",
    "19-1": "Text",
    "20-1": "Text",
    "21-1": "Text",
    "22-1": "Date",
    "17-0": "City",
    "18-0": "CountyProvince",
    "14-2": "If there are multiple addresses, use ClientAddresses.csv referring to the Unique id of this client.\nThe first line of the client's address.",
    "19-0": "ZipOrPostcode",
    "20-0": "Country",
    "21-0": "PhoneNumber",
    "21-2": "If there are multiple phone numbers, use ClientPhoneNumbers.csv referring to the Unique id of this client.\nThe clients phone number, in one of the following formats:\nUK Long Distance, e.g. 02912345678\nE.164 Format, e.g. +442912345678",
    "23-0": "LastDateActive",
    "22-0": "DateRegistered",
    "23-1": "Date",
    "24-1": "Date",
    "25-1": "Date",
    "22-2": "Date, in ISO 8601 format, e.g. 1970-12-30",
    "23-2": "Date, in ISO 8601 format, e.g. 1970-12-30",
    "24-2": "Date, in ISO 8601 format, e.g. 1970-12-30",
    "25-2": "Date, in ISO 8601 format, e.g. 1970-12-30",
    "24-0": "LastDateModified",
    "25-0": "LastMarketingDate",
    "26-0": "NOKFirstName",
    "27-0": "NOKMiddleName",
    "28-0": "NOKLastName",
    "26-1": "Text",
    "27-1": "Text",
    "28-1": "Text",
    "29-1": "Text",
    "30-1": "Text",
    "31-1": "Text",
    "32-1": "JSON",
    "29-0": "NOKRelationship",
    "30-0": "NOKPhoneNumber",
    "31-0": "Groups",
    "32-0": "CustomFields",
    "26-2": "The first name of the next of kin",
    "27-2": "The middle name of the next of kin",
    "28-2": "The last name of the next of kin",
    "29-2": "The relationship of the next of kin",
    "30-2": "The next of kin's phone number, in one of the following formats:\nUK Long Distance, e.g. 02912345678\nE.164 Format, e.g. +442912345678",
    "31-2": "Groups, e.g. \"Direct\" or \"Agency\".  Use spaces to separate multiple groups.",
    "32-2": "Any extra information to store on the client.  Must not be a nested object\n{\n\"someValue\": 1,\n\"someOtherValue: \"test\"\n}",
    "2-0": "tlClientRef",
    "1-0": "id",
    "3-0": "reference",
    "3-2": "Friendly Ref",
    "2-2": "Travelink Client Ref",
    "1-1": "Text",
    "2-1": "Text",
    "3-1": "Text",
    "1-2": "Client Id"
  },
  "cols": 3,
  "rows": 33
}
[/block]
## ClientAddresses.csv (Optional)
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "Unique",
    "0-1": "Text",
    "0-2": "The unique client id from (Clients.csv)",
    "1-0": "Address1",
    "2-0": "Address2",
    "3-0": "Address3",
    "1-1": "Text",
    "2-1": "Text",
    "3-1": "Text",
    "4-1": "Text",
    "5-1": "Text",
    "6-1": "Text",
    "7-1": "Text",
    "4-0": "City",
    "5-0": "CountyProvince",
    "6-0": "ZipOrPostcode",
    "7-0": "Country"
  },
  "cols": 3,
  "rows": 8
}
[/block]
## ClientEmails.csv (Optional)
[block:parameters]
{
  "data": {
    "0-0": "Unique",
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-2": "The unique client id from (Clients.csv)",
    "0-1": "Text",
    "1-0": "Email",
    "1-1": "Text",
    "2-1": "Text",
    "3-1": "Number",
    "4-1": "Number",
    "5-1": "Text",
    "1-2": "The email address",
    "2-0": "Type",
    "3-0": "Active",
    "4-0": "Primary",
    "5-0": "Comment",
    "2-2": "\"Home\" | \"Work\" | \"Other\".  Will default to \"Other\" if blank.",
    "3-2": "0 if not active, 1 or omitted if active",
    "4-2": "1 if the primary email for the client.  0 or omitted otherwise",
    "5-2": "Optional comment about email"
  },
  "cols": 3,
  "rows": 6
}
[/block]
## ClientPhoneNumbers.csv (Optional)
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "Unique",
    "0-1": "Text",
    "0-2": "The unique client id from (Clients.csv)",
    "1-0": "PhoneNumber",
    "2-0": "Type",
    "3-0": "Active",
    "4-0": "Primary",
    "5-0": "Comment",
    "1-1": "Text",
    "2-1": "Text",
    "3-1": "Number",
    "4-1": "Number",
    "5-1": "Text",
    "1-2": "The phone number, in one of the following formats:\nUK Long Distance, e.g. 02912345678\nE.164 Format, e.g. +442912345678",
    "2-2": "\"Home\" | \"Work\" | \"Other\".  Will default to \"Other\" if blank.",
    "3-2": "0 if not active, 1 or omitted if active",
    "4-2": "1 if the primary email for the client.  0 or omitted otherwise",
    "5-2": "Optional comment about email"
  },
  "cols": 3,
  "rows": 6
}
[/block]
## ClientCustomValues.csv (Optional)
[block:parameters]
{
  "data": {
    "0-0": "Unique",
    "1-0": "Name",
    "2-0": "Value",
    "3-0": "Format",
    "0-1": "Text",
    "1-1": "Text",
    "2-1": "Text",
    "3-1": "Text",
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description"
  },
  "cols": 3,
  "rows": 4
}
[/block]

[block:api-header]
{
  "title": "Quotes"
}
[/block]
## Quotes.csv
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "Unique",
    "0-1": "Text",
    "1-1": "Text",
    "2-1": "Text",
    "3-1": "Text",
    "4-1": "Text",
    "5-1": "Text",
    "6-1": "Text",
    "7-1": "Text",
    "1-0": "Reference",
    "1-2": "The reference of the quote (Used by Holistic)",
    "0-2": "A unique way of identifying the quote (Will not be used by Holistic)",
    "2-0": "ABTA",
    "3-0": "Address1",
    "4-0": "Address2",
    "5-0": "Address3",
    "6-0": "City",
    "7-0": "CountyProvince",
    "8-0": "ZipOrPostcode",
    "8-1": "Text",
    "9-0": "Country",
    "9-1": "Text",
    "10-1": "Number | Text",
    "10-2": "The user's LongID or friendly ID",
    "10-0": "CreatedBy",
    "11-0": "Created",
    "11-1": "DateTime",
    "11-2": "The created dateTime, in ISO 8601 format\n(With optional UTC offset)\n2017-09-29T10:32:26+00:00\n2017-09-29T10:32:26Z",
    "12-0": "VisitorUnique",
    "12-1": "Text",
    "12-2": "The visitor's unique id used in Clients.csv",
    "13-1": "Text",
    "13-0": "Currency",
    "14-0": "Price",
    "15-0": "Duration",
    "16-0": "ProductCode",
    "17-0": "ProductName",
    "18-0": "PassTotal",
    "19-0": "PassAdults",
    "20-0": "PassChildren",
    "21-0": "PassInfants",
    "21-1": "Number",
    "20-1": "Number",
    "19-1": "Number",
    "18-1": "Number",
    "15-1": "Number",
    "14-1": "Number",
    "16-1": "Text",
    "17-1": "Text",
    "18-2": "Passenger",
    "19-2": "Passenger",
    "20-2": "Passenger",
    "21-2": "Passenger",
    "22-0": "depDate",
    "22-1": "Text",
    "22-2": "Departure date"
  },
  "cols": 3,
  "rows": 23
}
[/block]
## QuoteAccommodation.csv (Optional)
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "QuoteUnique",
    "0-1": "Text",
    "1-1": "Text",
    "2-1": "Text",
    "3-1": "Text",
    "4-1": "Text",
    "5-1": "Text",
    "6-1": "Text",
    "7-1": "Text",
    "8-1": "Text",
    "9-1": "Text",
    "10-1": "Text",
    "11-1": "Text",
    "12-1": "Text",
    "13-1": "Text",
    "14-1": "Text",
    "0-2": "The Unique of 'Quotes.csv' that this accommodation is for",
    "14-2": "A list of strings, separated by spaces?",
    "1-0": "Name",
    "2-0": "Resort",
    "3-0": "Type",
    "4-0": "Room",
    "5-0": "Address1",
    "6-0": "Address2",
    "7-0": "Address3",
    "8-0": "City",
    "9-0": "CountyProvince",
    "10-0": "ZipOrPostCode",
    "11-0": "Country",
    "12-0": "SupplierCode",
    "13-0": "SupplierName",
    "14-0": "Supplements"
  },
  "cols": 3,
  "rows": 15
}
[/block]
## QuoteFlights.csv (Optional)
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-1": "Text",
    "1-1": "Text",
    "2-1": "Text",
    "3-1": "Text",
    "4-1": "Text",
    "5-1": "Text",
    "6-1": "Text",
    "7-1": "Text",
    "0-2": "The Unique of 'Quotes.csv' that this flight is for",
    "1-2": "INBOUND | OUTBOUND",
    "0-0": "QuoteUnique",
    "1-0": "Direction",
    "2-0": "Reference",
    "3-0": "Airline",
    "4-0": "DepartureAirportCode",
    "5-0": "DepartureAirportName",
    "6-0": "ArrivalAirportCode",
    "7-0": "ArrivalAirportName"
  },
  "cols": 3,
  "rows": 8
}
[/block]
## QuoteTransfers.csv (Optional)
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "QuoteUnique",
    "0-1": "Text",
    "1-1": "Text",
    "2-1": "Text",
    "3-1": "Text",
    "0-2": "The Unique of 'Quotes.csv' that this transfer is for",
    "1-0": "Name",
    "2-0": "SupplierCode",
    "3-0": "SupplierName"
  },
  "cols": 3,
  "rows": 4
}
[/block]
## QuoteExtras.csv (Optional)
[block:parameters]
{
  "data": {
    "0-0": "QuoteUnique",
    "1-0": "Vehicle",
    "2-0": "SupplierCode",
    "3-0": "SupplierName",
    "0-1": "Text",
    "1-1": "Text",
    "2-1": "Text",
    "3-1": "Text",
    "0-2": "The Unique of 'Quotes.csv' that this extra is for",
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description"
  },
  "cols": 3,
  "rows": 4
}
[/block]
## QuoteNotes.csv (Optional)
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "QuoteUnique",
    "0-1": "Text",
    "0-2": "The Unique of 'Quotes.csv' that this note is for",
    "1-0": "Content",
    "1-1": "Text",
    "2-1": "DateTime",
    "2-0": "Created",
    "3-0": "Title",
    "4-0": "Author"
  },
  "cols": 3,
  "rows": 5
}
[/block]
## QuotePassengers.csv (Optional)
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "QuoteUnique",
    "0-1": "Text",
    "0-2": "The Unique of 'Quotes.csv' that this note is for",
    "1-0": "Title",
    "1-1": "Text",
    "2-0": "FirstName",
    "2-1": "Text",
    "3-0": "LastName",
    "3-1": "Text",
    "4-0": "DateOfBirth",
    "5-0": "Type",
    "6-0": "Lead",
    "6-1": "Boolean",
    "5-1": "Text",
    "4-2": "The created dateTime, in ISO 8601 format\n(With optional UTC offset)\n2017-09-29T10:32:26+00:00\n2017-09-29T10:32:26Z",
    "4-1": "DateTime",
    "5-2": "ADULT | CHILD | INFANT",
    "6-2": "Y/N | true/false | 1/0"
  },
  "cols": 3,
  "rows": 7
}
[/block]

[block:api-header]
{
  "title": "Bookings"
}
[/block]
## Bookings.csv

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
    "0-2": "A unique way of identifying the booking (Will not be used by Holistic)",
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
On top of the base booking record, the following can be imported with a "Booking Unique" and the same fields as quotes

  * BookingAccommodation.csv (Optional)
  * BookingFlights.csv (Optional)
  * BookingTransfers.csv (Optional)  
  * BookingExtras.csv (Optional)
  * BookingNotes.csv (Optional)
  * BookingPassengers.csv (Optional)