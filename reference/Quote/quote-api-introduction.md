---
title: Quote API Introduction
excerpt: Introduction to the Quote API
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
The Quote API makes up part of the External API and consists of 5 API endpoints which will be used to import and export quote centric data to and from an external source.
[block:api-header]
{
  "title": "Endpoints overview"
}
[/block]
Here you will find a quick description of each endpoint available in the API:

## Quote "create" endpoint
This will be used to upload a new quote, i.e. one which does not currently exist in Holistic

## Quote "read" endpoint
This will be used to read a quote. However associated objects such as clients and booking are not included.

## Quote "update" endpoint
This will be used to modify an existing quote, i.e. the quote must already exist in Holistic to use this endpoint. Note that the request must include the entire quote, not just the fields to be modified.

## Quote "delete" endpoint
This will be used to remove a quote from Holistic. Any link this quote has with other objects such as Booking, Complaints, Task, Enquiry will be removed.

## Quote "search" endpoint
This is the only endpoint to search for a specific quote. It will return a paginated list of all quote which meet the given search criteria.