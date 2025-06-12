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

[block:callout]
{
  "type": "success",
  "body": "dd-MMM-yyyy\ndd-MMM-yy\nyyyy/MM/dd\ndd/MM/yyyy\nyyyy-MM-dd\nyyyy-MM-ddThh:mm:ssZ",
  "title": "Supported Importer Date Formats"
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
    "10-1": "Text",
    "10-2": "The user's name e.g. Luke Francis",
    "10-0": "CreatedBy",
    "11-0": "Created",
    "11-1": "DateTime",
    "11-2": "The created dateTime, in ISO 8601 format\n(With optional UTC offset)\n2017-09-29T10:32:26+00:00\n2017-09-29T10:32:26Z",
    "12-0": "Client Id / VisitorUnique",
    "12-1": "Text",
    "12-2": "The client / visitor unique id used in Clients.csv",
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
    "0-2": "The Unique of 'Quotes.csv' that this flight is for",
    "1-2": "",
    "0-0": "QuoteUnique",
    "1-0": "AirlineLocatorCodes",
    "2-0": "GDSLocatorCode",
    "3-0": "TicketNumber",
    "3-1": "Text",
    "5-0": "Start Date",
    "6-0": "End Date",
    "7-0": "ID",
    "8-0": "Price",
    "10-0": "Cost",
    "11-0": "Margin",
    "13-0": "Supplier Code",
    "14-0": "Supplier Reference",
    "5-1": "Date",
    "6-1": "Date",
    "7-1": "Text",
    "8-1": "Number",
    "10-1": "Number",
    "11-1": "Number",
    "13-1": "Text",
    "14-1": "Text",
    "4-0": "BookingClass",
    "4-1": "Text",
    "12-0": "Tax",
    "12-1": "Number",
    "9-0": "Fare",
    "9-1": "Number"
  },
  "cols": 3,
  "rows": 15
}
[/block]
## QuoteFlightComponentPassengers (Optional)
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "quoteUnique",
    "1-0": "flightId",
    "2-0": "passengerId",
    "3-0": "Price",
    "4-0": "Fare",
    "5-0": "Cost",
    "6-0": "Tax",
    "7-0": "Margin",
    "8-0": "FareType",
    "9-0": "TicketNumber",
    "0-2": "The Unique of 'Quotes.csv' that this flight is for",
    "0-1": "Text",
    "1-1": "Number",
    "2-1": "Number",
    "3-1": "Number",
    "4-1": "Number",
    "5-1": "Number",
    "6-1": "Number",
    "7-1": "Number",
    "8-1": "Text",
    "9-1": "Text"
  },
  "cols": 3,
  "rows": 10
}
[/block]
## QuoteFlightLegs (Optional)
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "quoteUnique",
    "0-2": "The Unique of 'Quotes.csv' that this flight is for",
    "1-0": "flightId",
    "2-0": "legId",
    "0-1": "Text",
    "1-1": "Number",
    "2-1": "Number"
  },
  "cols": 3,
  "rows": 3
}
[/block]
## QuoteFlightSegments (Optional)
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "QuoteUnique",
    "1-0": "flightId",
    "2-0": "legId",
    "3-0": "segmentId",
    "4-0": "airline",
    "5-0": "arrivalAirportCode",
    "6-0": "arrivalAirportName",
    "7-0": "arrivalDate",
    "8-0": "arrivalTerminal",
    "9-0": "checkinDate",
    "10-0": "departureAirportCode",
    "11-0": "departureAirportName",
    "12-0": "departureDate",
    "13-0": "departureTerminal",
    "14-0": "direction",
    "15-0": "flightNumber",
    "16-0": "operatingAirline",
    "17-0": "sequenceNumber",
    "0-2": "The Unique of 'Quotes.csv' that this flight is for",
    "0-1": "Text",
    "1-1": "Number",
    "2-1": "Number",
    "3-1": "Number",
    "4-1": "Text",
    "5-1": "Text",
    "7-1": "Date",
    "6-1": "Text",
    "8-1": "Text",
    "7-2": "DD/MM/YYYY",
    "9-1": "Date",
    "10-1": "Text",
    "11-1": "Text",
    "12-1": "Date",
    "13-1": "Text",
    "14-1": "Text",
    "15-1": "Text",
    "16-1": "Text",
    "17-1": "Number"
  },
  "cols": 3,
  "rows": 18
}
[/block]
## QuoteFlightSegmentPassengers (Optional)
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "quoteUnique",
    "1-0": "flightId",
    "2-0": "legId",
    "3-0": "segmentId",
    "4-0": "passengerId",
    "5-0": "seatNumber",
    "6-0": "cabinType",
    "0-2": "The Unique of 'Quotes.csv' that this flight is for",
    "0-1": "Text",
    "1-1": "Number",
    "2-1": "Number",
    "3-1": "Number",
    "4-1": "Number",
    "5-1": "Text",
    "6-1": "Text"
  },
  "cols": 3,
  "rows": 7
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
## QuoteCruises (Optional)
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "QuoteUnique",
    "1-0": "ID",
    "2-0": "StartDate",
    "3-0": "EndDate",
    "4-0": "Price",
    "5-0": "Cost",
    "6-0": "Margin",
    "8-0": "SupplierReference",
    "7-0": "SupplierCode",
    "9-0": "CruiseLineBookingRef",
    "10-0": "CruiseLine",
    "11-0": "FlightInclusive",
    "12-0": "FlightInclusiveAirport",
    "13-0": "ShipName",
    "14-0": "StartPort",
    "15-0": "EndPort",
    "16-0": "Packaged",
    "17-0": "CruiseType",
    "18-0": "Region",
    "19-0": "FareCode",
    "20-0": "FareCodeName",
    "21-0": "ExtrasComment",
    "22-0": "Duration",
    "23-0": "itineraryName",
    "24-0": "Deposit",
    "0-2": "The Unique of 'Quotes.csv' that this note is for",
    "0-1": "Text",
    "2-2": "DD/MM/YYYY",
    "3-2": "DD/MM/YYYY",
    "1-1": "Text",
    "2-1": "Date",
    "3-1": "Date",
    "4-1": "Number",
    "5-1": "Number",
    "6-1": "Number",
    "7-1": "Text",
    "8-1": "Text",
    "9-1": "Text",
    "10-1": "Text",
    "11-1": "BooleTextan",
    "11-2": "TRUE / FALSE",
    "12-1": "Text",
    "13-1": "Text",
    "14-1": "Text",
    "15-1": "Text",
    "16-1": "Boolean",
    "16-2": "TRUE / FALSE",
    "18-1": "Text",
    "19-1": "Text",
    "20-1": "Text",
    "17-1": "Text",
    "21-1": "Text",
    "22-1": "Number",
    "23-1": "Text",
    "24-1": "Number"
  },
  "cols": 3,
  "rows": 25
}
[/block]
## QuoteCruiseCabins (Optional)
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "3-0": "Name",
    "2-0": "CabinId",
    "0-0": "Quote Unique",
    "1-0": "CruiseId",
    "11-2": "",
    "0-2": "The Unique of 'Quotes.csv' that this note is for",
    "4-0": "Type",
    "5-0": "BedConfiguration",
    "6-0": "Comments",
    "7-0": "Grade",
    "8-0": "GradeName",
    "9-0": "Sitting",
    "10-0": "TableSize",
    "11-0": "PrePaidGratuity",
    "12-0": "prePaidGratuityValue",
    "13-0": "prePaidGratuityCurrency",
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
    "13-1": "Text"
  },
  "cols": 3,
  "rows": 14
}
[/block]
## QuoteCruiseItinerary (Optional)
[block:parameters]
{
  "data": {
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description",
    "0-0": "Quote Unique",
    "0-1": "Text",
    "0-2": "The Unique of 'Quotes.csv' that this note is for",
    "1-0": "CruiseId",
    "2-0": "DayNumber",
    "3-0": "ArrivalDate/Time",
    "4-0": "DepartureDate/Time",
    "5-0": "Port",
    "3-1": "DateTime",
    "3-2": "2021-08-14T06:00",
    "4-2": "2021-08-14T20:00",
    "4-1": "DateTime",
    "1-1": "Text",
    "2-1": "Text",
    "5-1": "Text"
  },
  "cols": 3,
  "rows": 6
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
    "4-1": "Text",
    "4-2": "Username"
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
    "6-2": "Y/N | true/false | 1/0",
    "7-0": "Passport Number",
    "8-0": "Citizenship",
    "9-0": "Passport Issue Location",
    "10-0": "Passport Expiry",
    "11-0": "Passport Issue",
    "12-0": "Country Of Residence",
    "7-1": "Text",
    "8-1": "Text",
    "9-1": "Text",
    "12-1": "Text",
    "10-1": "Date",
    "10-2": "DD/MM/YYYY",
    "11-1": "Date",
    "11-2": "DD/MM/YYYY"
  },
  "cols": 3,
  "rows": 13
}
[/block]
## QuotePackages (Optional)
[block:parameters]
{
  "data": {
    "0-0": "Quote Unique",
    "1-0": "ID",
    "2-0": "Supplier Code",
    "3-0": "Supplier Reference",
    "4-0": "Holiday Number",
    "5-0": "Free Child Places",
    "6-0": "Price",
    "7-0": "Cost",
    "8-0": "Margin",
    "9-0": "Deposit",
    "10-0": "Comment",
    "11-0": "Start Date",
    "12-0": "End Date",
    "12-1": "Date",
    "11-1": "Date",
    "0-1": "Text",
    "1-1": "Text",
    "2-1": "Text",
    "3-1": "Text",
    "4-1": "Text",
    "5-1": "Text",
    "10-1": "Text",
    "6-1": "Number",
    "7-1": "Number",
    "8-1": "Number",
    "9-1": "Number",
    "0-2": "The Unique of 'Quotes.csv' that this note is for",
    "h-0": "Header",
    "h-1": "Type",
    "h-2": "Description"
  },
  "cols": 3,
  "rows": 13
}
[/block]
## QuotePackageFlights (Optional)
[block:parameters]
{
  "data": {
    "h-2": "Description",
    "h-1": "Type",
    "h-0": "Header",
    "0-0": "Quote Unique",
    "1-0": "Package Id",
    "2-0": "Flight Id",
    "3-0": "Start Date",
    "4-0": "End Date",
    "5-0": "Checkin Date",
    "6-0": "Comment",
    "7-0": "Flight Number",
    "8-0": "Arrival Airport Code",
    "9-0": "Arrival Airport Name",
    "10-0": "Arrival Terminal",
    "11-0": "Departure Airport Code",
    "12-0": "Departure Airport Name",
    "13-0": "Departure Terminal",
    "14-0": "Seat Numbers",
    "0-1": "Text",
    "1-1": "Text",
    "2-1": "Text",
    "6-1": "Text",
    "7-1": "Text",
    "8-1": "Text",
    "9-1": "Text",
    "10-1": "Text",
    "11-1": "Text",
    "12-1": "Text",
    "13-1": "Text",
    "14-1": "Text",
    "3-1": "Date",
    "4-1": "Date",
    "5-1": "Date",
    "0-2": "The Unique of 'Quotes.csv' that this note is for"
  },
  "cols": 3,
  "rows": 15
}
[/block]
## QuotePassengersAcoommodation (Optional)
[block:parameters]
{
  "data": {
    "h-2": "Description",
    "h-1": "Type",
    "h-0": "Header",
    "0-0": "Quote Unique",
    "1-0": "Package Id",
    "2-0": "Accommodation ID",
    "3-0": "Resort",
    "4-0": "Name",
    "5-0": "Board Basis",
    "6-0": "Start Date",
    "7-0": "End Date",
    "8-0": "Comment",
    "0-2": "The Unique of 'Quotes.csv' that this note is for",
    "0-1": "Text",
    "1-1": "Text",
    "2-1": "Text",
    "3-1": "Text",
    "4-1": "Text",
    "6-1": "Date",
    "7-1": "Date",
    "5-1": "Text",
    "8-1": "Text"
  },
  "cols": 3,
  "rows": 9
}
[/block]
## QuotePassengersAcoommodationRooms (Optional)
[block:parameters]
{
  "data": {
    "h-2": "Description",
    "h-1": "Type",
    "h-0": "Header",
    "0-0": "Quote Unique",
    "1-0": "Package Id",
    "2-0": "Accommodation Id",
    "3-0": "Room Id",
    "4-0": "Name",
    "5-0": "Code",
    "0-1": "Text",
    "1-1": "Text",
    "2-1": "Text",
    "3-1": "Text",
    "4-1": "Text",
    "5-1": "Text",
    "0-2": "The Unique of 'Quotes.csv' that this note is for"
  },
  "cols": 3,
  "rows": 6
}
[/block]