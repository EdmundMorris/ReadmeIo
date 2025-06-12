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
[block:callout]
{
  "type": "warning",
  "body": "Please read CSV Importer parent page for important information"
}
[/block]
## Quotes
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
    "1-2": "The reference of the quote (Used by CRM)",
    "0-2": "A unique way of identifying the quote (Will not be used by CRM)",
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
## QuoteAccommodation (Optional)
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
    "15-1": "Text",
    "0-2": "The Unique of 'Quotes.csv' that this accommodation is for",
    "15-2": "A list of strings, separated by spaces?",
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
    "15-0": "Supplements",
    "14-0": "SupplierReference",
    "14-1": "Text",
    "16-0": "Start Date",
    "17-0": "End Date",
    "18-0": "ID",
    "19-0": "Price",
    "20-0": "Cost",
    "21-0": "Margin",
    "22-0": "Board Basis",
    "16-1": "Date",
    "17-1": "Date",
    "18-1": "Text",
    "19-1": "Number",
    "20-1": "Number",
    "21-1": "Number",
    "22-1": "Text"
  },
  "cols": 3,
  "rows": 23
}
[/block]
## QuoteFlights (Optional)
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
    "7-0": "ArrivalAirportName",
    "8-0": "TicketNumber",
    "8-1": "Text",
    "9-0": "Start Date",
    "10-0": "End Date",
    "11-0": "ID",
    "12-0": "Price",
    "13-0": "Cost",
    "14-0": "Margin",
    "15-0": "Supplier Name",
    "16-0": "Supplier Code",
    "17-0": "Supplier Reference",
    "9-1": "Date",
    "10-1": "Date",
    "11-1": "Text",
    "12-1": "Number",
    "13-1": "Number",
    "14-1": "Number",
    "15-1": "Text",
    "16-1": "Text",
    "17-1": "Text"
  },
  "cols": 3,
  "rows": 18
}
[/block]
## QuoteTransfers (Optional)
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
    "3-0": "SupplierName",
    "4-0": "Start Date",
    "9-0": "Margin",
    "8-0": "Cost",
    "7-0": "Price",
    "6-0": "ID",
    "5-0": "End Date",
    "4-1": "Date",
    "5-1": "Date",
    "6-1": "Text",
    "7-1": "Number",
    "8-1": "Number",
    "9-1": "Number"
  },
  "cols": 3,
  "rows": 10
}
[/block]
## QuoteExtras (Optional)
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
    "h-2": "Description",
    "4-0": "Start Date",
    "9-0": "Margin",
    "8-0": "Cost",
    "7-0": "Price",
    "6-0": "ID",
    "5-0": "End Date",
    "4-1": "Date",
    "5-1": "Date",
    "6-1": "Text",
    "7-1": "Number",
    "8-1": "Number",
    "9-1": "Number"
  },
  "cols": 3,
  "rows": 10
}
[/block]
## QuoteTours (Optional)
[block:parameters]
{
  "data": {
    "0-0": "QuoteUnique",
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-1": "Text",
    "0-2": "The Unique of 'Quotes.csv' that this note is for",
    "1-0": "Name",
    "1-1": "Text",
    "1-2": "Name of the tour/package",
    "2-0": "SupplierReferenceNumber",
    "2-1": "Text",
    "3-0": "TourType",
    "4-0": "Duration",
    "3-1": "Text",
    "4-1": "Text",
    "5-0": "StartDate",
    "6-0": "EndDate",
    "5-1": "DateTime",
    "6-1": "DateTime",
    "5-2": "DD/MM/YYYY",
    "6-2": "DD/MM/YYYY",
    "7-0": "Price",
    "8-0": "Cost",
    "9-0": "Margin",
    "7-1": "Text",
    "8-1": "Text",
    "9-1": "Text",
    "7-2": "Without currency, e.g. 999.99",
    "8-2": "Without currency, e.g. 999.99",
    "9-2": "Without currency, e.g. 999.99",
    "2-2": "External supplier reference"
  },
  "cols": 3,
  "rows": 10
}
[/block]
## QuoteCarHire (Optional)
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "QuoteUnique",
    "0-1": "Text",
    "0-2": "The Unique of 'Quotes.csv' that this note is for",
    "2-0": "DropOff",
    "1-0": "PickUp",
    "3-0": "Comment",
    "4-0": "OperatorCode",
    "5-0": "OperatorName",
    "6-0": "VehicleDescription",
    "7-0": "SupplierCode",
    "8-0": "SupplierName",
    "9-0": "StartDate",
    "10-0": "EndDate",
    "11-0": "Price",
    "12-0": "Cost",
    "13-0": "Margin",
    "14-2": "External supplier reference",
    "14-0": "SupplierReference",
    "13-2": "Without currency, e.g. 999.99",
    "12-2": "Without currency, e.g. 999.99",
    "11-2": "Without currency, e.g. 999.99",
    "10-2": "DD/MM/YYYY",
    "9-2": "DD/MM/YYYY",
    "11-1": "Text",
    "12-1": "Text",
    "9-1": "DateTime",
    "10-1": "DateTime",
    "14-1": "Text",
    "13-1": "Text",
    "8-1": "Text",
    "7-1": "Text",
    "6-1": "Text",
    "5-1": "Text",
    "4-1": "Text",
    "3-1": "Text",
    "2-1": "Text",
    "1-1": "Text"
  },
  "cols": 3,
  "rows": 15
}
[/block]
## QuoteCoaches (Optional)
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "Quote Unique",
    "1-0": "Name",
    "2-0": "Code",
    "3-0": "Start Date",
    "4-0": "End Date",
    "5-0": "ID",
    "6-0": "Price",
    "7-0": "Cost",
    "8-0": "Margin",
    "9-0": "Supplier Code",
    "10-0": "Supplier Reference",
    "0-1": "Text",
    "1-1": "Text",
    "2-1": "Text",
    "3-1": "DateTime",
    "4-1": "DateTime",
    "5-1": "Text",
    "6-1": "Text",
    "7-1": "Text",
    "8-1": "Text",
    "9-1": "Text",
    "10-1": "Text",
    "8-2": "Without currency, e.g. 999.99",
    "7-2": "Without currency, e.g. 999.99",
    "6-2": "Without currency, e.g. 999.99",
    "0-2": "The Unique of 'Quotes.csv' that this note is for",
    "3-2": "DD/MM/YYYY",
    "4-2": "DD/MM/YYYY"
  },
  "cols": 3,
  "rows": 11
}
[/block]
## QuoteNotes (Optional)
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
    "4-0": "Author",
    "3-1": "Text",
    "4-1": "Text"
  },
  "cols": 3,
  "rows": 5
}
[/block]
## QuotePassengers (Optional)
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