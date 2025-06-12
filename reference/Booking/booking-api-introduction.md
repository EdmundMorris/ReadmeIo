---
title: Booking API Introduction
excerpt: Introduction to the Booking API
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
The Booking API makes up part of the External API and consists of 6 API endpoints that will be used to import and export booking centric data to and from an external source.
[block:api-header]
{
  "title": "Endpoints overview"
}
[/block]
Here you will find a quick description of each endpoint available in the API:

## Booking "create" endpoint
This will be used to upload a new booking, i.e. one which does not currently exist in Holistic

## Booking "read" endpoint
This will be used to read a Booking. However associated objects such as clients and quotes are not included.

## Booking "update" endpoint
This will be used to modify an existing booking, i.e. the booking must already exist in Holistic to use this endpoint. Note that the request must include the entire booking, not just the fields to be modified.

## Booking "delete" endpoint
This will be used to remove booking from Holistic. Any link this booking has with other objects such as Booking adjustments, Complaints, Task, Enquiry will be removed.

## Booking "search" endpoint
This is the only endpoint to search for a specific booking. It will return a paginated list of all booking which meet the given search criteria.