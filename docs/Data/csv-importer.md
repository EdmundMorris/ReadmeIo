---
title: CSV Importer
excerpt: A CSV importer use to bulk add or update records.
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
  "type": "warning",
  "body": "This operation is a bulk insert, if multiple changes exist for one record in the CSV this may cause unexpected behaviour.",
  "title": ""
}
[/block]

[block:callout]
{
  "type": "warning",
  "body": "If a format is expected (e.g. date) and the data is not in this format, the import will continue but ignore that field."
}
[/block]

[block:callout]
{
  "type": "success",
  "body": "Import files should be in UTF-8, this will ensure the importer manages special characters correctly."
}
[/block]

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
    "0-0": "Unique",
    "2-0": "fullName",
    "3-0": "Primary",
    "4-0": "roles",
    "5-0": "settings",
    "6-0": "password",
    "0-1": "Text",
    "0-2": "A way of describing a user uniquely in your data.  This will be used during the data import stage only, and can be in any format, i.e. if you are importing from multiple sources:  sourcename1_1, sourcename2_1",
    "2-1": "Text",
    "3-1": "Boolean",
    "3-2": "True / False",
    "6-1": "Text",
    "4-1": "Text",
    "5-1": "Text",
    "4-2": "role1 role2 role3",
    "5-2": "Used to set any further settings on the user (not roles):\nsomeValue:hi someOtherValue:ho",
    "1-0": "UserEmail",
    "1-1": "Text"
  },
  "cols": 3,
  "rows": 7
}
[/block]
## Targets.csv

[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "User Email",
    "0-1": "String",
    "0-2": "Email the user use to login to Holisitc",
    "1-0": "Month",
    "1-1": "Number",
    "1-2": "Numerical representation of the calendar months eg: 01/ 1 for January",
    "2-0": "Year",
    "2-1": "Number",
    "2-2": "Calendar year \neg: 2019",
    "3-0": "Revenue",
    "3-1": "Decimal",
    "3-2": "Expected  Revenue for the user per month\neg: 20.5",
    "4-0": "Revenue Stretch",
    "4-1": "Decimal",
    "4-2": "Revenue stretch for the user per month\neg: 30.5",
    "5-0": "Profit",
    "5-1": "Decimal",
    "5-2": "Expected Profit for the user per month\neg: 40.10",
    "6-0": "Profit Stretch",
    "6-1": "Decimal",
    "6-2": "Expected Profit Stretch for the user per month\neg: 50.10"
  },
  "cols": 3,
  "rows": 7
}
[/block]

[block:api-header]
{
  "title": "Clients"
}
[/block]
## Clients.csv
[block:callout]
{
  "type": "warning",
  "body": "You will not be able to import Agents and Directs in the same file, you will need to select the client type once the CSV is imported"
}
[/block]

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
    "33-1": "JSON",
    "29-0": "NOKRelationship",
    "30-0": "NOKPhoneNumber",
    "31-0": "**(deprecated)**\nGroups",
    "33-0": "CustomFields",
    "26-2": "The first name of the next of kin",
    "27-2": "The middle name of the next of kin",
    "28-2": "The last name of the next of kin",
    "29-2": "The relationship of the next of kin",
    "30-2": "The next of kin's phone number, in one of the following formats:\nUK Long Distance, e.g. 02912345678\nE.164 Format, e.g. +442912345678",
    "31-2": "**(deprecated)**\nGroups, e.g. \"Direct\" or \"Agency\".  Use spaces to separate multiple groups.",
    "33-2": "Any extra information to store on the client.  Must not be a nested object\n{\n\"someValue\": 1,\n\"someOtherValue: \"test\"\n}",
    "2-0": "tlClientRef",
    "1-0": "id",
    "3-0": "reference",
    "3-2": "Friendly Ref",
    "2-2": "Inspiretec Reservations Client Ref",
    "1-1": "Text",
    "2-1": "Text",
    "3-1": "Text",
    "1-2": "Client Id",
    "32-0": "Account Holder Email Address",
    "32-1": "Text",
    "32-2": "Email address of the user you wish to be the account holder"
  },
  "cols": 3,
  "rows": 34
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
    "2-2": "\"Home\" | \"Mobile\" | \"Office\" | \"Other\".  Will default to \"Other\" if blank.",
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
    "h-2": "Description",
    "0-2": ""
  },
  "cols": 3,
  "rows": 4
}
[/block]

[block:callout]
{
  "type": "info",
  "title": "Key Custom Values",
  "body": "Custom values are used for various purposes throughout the client record, but the key ones which are more likely to be used in the importer are\n  * preferredBrandId\n  * associatedBrands (requires brand IDs not name)\n  * lastConfirmedBooker\n  * bookingAnniversary\n  * originalSource\n  * originalSubSource\n  * latestSubSource\n  * latestSource\n\nNote: when importing associatedBrands the brand Ids are separated with space, eg.\n\nClient Id,Name,Value,Format\n12, associatedBrands, Id1 Id2 Id3, ALPHA_NUMERIC_ARRAY"
}
[/block]
## ClientMembership.csv (Optional)
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "Unique",
    "0-1": "Text",
    "0-2": "Client Unique",
    "1-0": "Type",
    "1-1": "Text",
    "2-0": "Identifier",
    "3-0": "expiryDate",
    "3-1": "Date",
    "3-2": "Date, in ISO 8601 format, e.g. 1970-12-30"
  },
  "cols": 3,
  "rows": 4
}
[/block]

[block:callout]
{
  "type": "info",
  "body": "clientId, type & identifier are mandatory fields\nA client must exist for this importer to save any information onto Holistic"
}
[/block]
## Client Delete
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "Email",
    "0-1": "Text",
    "1-0": "TLClientRef",
    "2-0": "Client ID",
    "3-0": "ABTA",
    "1-1": "Text",
    "2-1": "Text",
    "3-1": "Text"
  },
  "cols": 3,
  "rows": 4
}
[/block]

[block:callout]
{
  "type": "success",
  "body": "User must provide two IDs and one must be email"
}
[/block]

[block:callout]
{
  "type": "danger",
  "body": "Deletes are irreversible!"
}
[/block]
## Notes.csv
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "Client Id",
    "0-1": "text",
    "0-2": "Long Id of the client",
    "1-0": "Notes",
    "1-1": "Text",
    "1-2": "Notes adding to the Visitor",
    "2-0": "Important",
    "2-1": "boolean",
    "2-2": "A Boolean flag to say if the note is important or not",
    "3-0": "Expiry Date",
    "3-1": "DateTime",
    "3-2": "The expiry dateTime, in ISO 8601 format\n(With optional UTC offset)\n2017-09-29T10:32:26+00:00\n2017-09-29T10:32:26Z"
  },
  "cols": 3,
  "rows": 4
}
[/block]
## MarketingPreference.csv
[block:parameters]
{
  "data": {
    "0-0": "Client Id",
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-1": "Text",
    "0-2": "Long Id of the client",
    "1-0": "Brand",
    "1-1": "Text",
    "1-2": "(Make sure the name is typed exactly as it is displayed in Holistic)\nFor Default Marketing Preferences provide \"DEFAULT\",\nfor brand Marketing preference provide full Brand Name",
    "2-0": "preference",
    "3-0": "OptInOut",
    "2-1": "Text",
    "2-2": "The type of marketing preferences eg: email, post\n(Make sure the name is given exactly as it's in Holistic)",
    "3-1": "Text",
    "3-2": "An option to OptIn or OptOut of the preference\nProvide \"IN\" for opting In\nor \"OUT\" for opting out"
  },
  "cols": 3,
  "rows": 4
}
[/block]
## APIS.csv
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "Client Id",
    "0-1": "Text",
    "0-2": "Long Id of the client",
    "1-0": "First Name",
    "1-1": "Text",
    "1-2": "Passenger First Name",
    "2-0": "Middle Name",
    "2-1": "Text",
    "2-2": "Passenger Middle Name",
    "3-0": "Last Name",
    "3-1": "Text",
    "3-2": "Passenger Last Name",
    "4-0": "Date Of Birth",
    "4-1": "Date",
    "4-2": "Date, in ISO 8601 format, e.g. 1970-12-30",
    "5-0": "Citizenship",
    "5-1": "Text",
    "5-2": "",
    "6-0": "Country of Residence",
    "6-1": "Text",
    "7-0": "Passport Number",
    "7-1": "Text",
    "8-0": "Passport Issue Location",
    "8-1": "Text",
    "9-0": "Destination Address",
    "9-1": "Text",
    "10-0": "Passport Issue Date",
    "11-0": "Passport Expiry Date",
    "10-1": "Date",
    "11-1": "Date",
    "10-2": "Date, in ISO 8601 format, e.g. 1970-12-30",
    "11-2": "Date, in ISO 8601 format, e.g. 1970-12-30"
  },
  "cols": 3,
  "rows": 12
}
[/block]
## Preference.csv
Please make sure values providing for group, Key and value in the CSV file matches the exact name in Holistic
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "0-0": "Client Id",
    "h-2": "Description",
    "0-1": "Text",
    "0-2": "Long Id of the client",
    "1-0": "Group",
    "1-1": "Text",
    "2-0": "Key",
    "2-1": "Text",
    "3-0": "Value",
    "1-2": "Group Name given in User Defined Tags in Tag Manager",
    "2-2": "Key given in User Defined Tag  in Tag Manager",
    "3-2": "Values given in User Defined Tags  in Tag Manager"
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