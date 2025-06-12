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
    "1-1": "Text",
    "2-1": "Text",
    "3-1": "Text",
    "4-1": "Text",
    "5-1": "Text",
    "1-0": "Salutation",
    "2-0": "Title",
    "3-0": "FirstName",
    "4-0": "MiddleName",
    "5-0": "LastName",
    "2-2": "Title\tText\tThe title: Mr, Mrs, Ms, Miss etc.",
    "3-2": "If this field is populated, Name should be left blank",
    "4-2": "If this field is populated, Name should be left blank",
    "5-2": "If this field is populated, Name should be left blank",
    "6-0": "Name",
    "6-1": "Text",
    "6-2": "If this field is populated, FirstName, MiddleName & LastName should be left blank",
    "7-0": "DateOfBirth",
    "7-1": "Date",
    "7-2": "Date, in ISO 8601 format, e.g. 1970-12-30",
    "8-0": "Email",
    "8-1": "Text",
    "8-2": "If there are multiple emails, use ClientEmails.csv referring to the Unique id of this client\nThe email address of the client",
    "9-0": "Gender",
    "9-1": "Text",
    "9-2": "Male/Female/Other",
    "10-0": "Deceased",
    "10-1": "Number",
    "10-2": "1 if the client is deceased, 0 or blank otherwise",
    "11-0": "Address1",
    "12-0": "Address2",
    "13-0": "Address3",
    "11-1": "Text",
    "12-1": "Text",
    "13-1": "Text",
    "14-1": "Text",
    "15-1": "Text",
    "16-1": "Text",
    "17-1": "Text",
    "18-1": "Text",
    "19-1": "Date",
    "14-0": "City",
    "15-0": "CountyProvince",
    "11-2": "If there are multiple addresses, use ClientAddresses.csv referring to the Unique id of this client.\nThe first line of the client's address.",
    "16-0": "ZipOrPostcode",
    "17-0": "Country",
    "18-0": "PhoneNumber",
    "18-2": "If there are multiple phone numbers, use ClientPhoneNumbers.csv referring to the Unique id of this client.\nThe clients phone number, in one of the following formats:\nUK Long Distance, e.g. 02912345678\nE.164 Format, e.g. +442912345678",
    "20-0": "LastDateActive",
    "19-0": "DateRegistered",
    "20-1": "Date",
    "21-1": "Date",
    "22-1": "Date",
    "19-2": "Date, in ISO 8601 format, e.g. 1970-12-30",
    "20-2": "Date, in ISO 8601 format, e.g. 1970-12-30",
    "21-2": "Date, in ISO 8601 format, e.g. 1970-12-30",
    "22-2": "Date, in ISO 8601 format, e.g. 1970-12-30",
    "21-0": "LastDateModified",
    "22-0": "LastMarketingDate"
  },
  "cols": 3,
  "rows": 23
}
[/block]
### Next of Kin (Optional)
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "NOKFirstName",
    "0-1": "Text",
    "0-2": "The first name of the next of kin",
    "1-1": "Text",
    "2-1": "Text",
    "3-1": "Text",
    "4-1": "Text",
    "5-1": "Text",
    "6-1": "JSON",
    "6-0": "CustomFields",
    "5-0": "Groups",
    "4-0": "NOKPhoneNumber",
    "3-0": "NOKRelationship",
    "2-0": "NOKLastName",
    "1-0": "NOKMiddleName",
    "1-2": "The middle name of the next of kin",
    "2-2": "The last name of the next of kin",
    "3-2": "The relationship of the next of kin",
    "4-2": "The next of kin's phone number, in one of the following formats:\nUK Long Distance, e.g. 02912345678\nE.164 Format, e.g. +442912345678",
    "5-2": "Groups, e.g. \"Direct\" or \"Agency\".  Use spaces to separate multiple groups.",
    "6-2": "Any extra information to store on the client.  Must not be a nested object\n{\n\"someValue\": 1,\n\"someOtherValue: \"test\"\n}"
  },
  "cols": 3,
  "rows": 7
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
    "17-1": "Text"
  },
  "cols": 3,
  "rows": 22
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
    "1-0": "Content"
  },
  "cols": 3,
  "rows": 2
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
    "6-0": "LeadPax",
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