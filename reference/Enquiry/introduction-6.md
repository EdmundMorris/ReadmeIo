---
title: Introduction
excerpt: Introduction to the Enquiry API
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
The Enquiry API makes up part of the Holistic External API and consists of 5 API endpoints which will be used to import and export Enquiry centric data to and from an external source.

[block:api-header]
{
  "title": "Endpoints overview"
}
[/block]

Here you will find a quick description of each endpoint available in the API:

## Enquiry "create" endpoint
This will be used to upload a new enquiry, i.e. one which does not currently exist in Holistic

## Enquiry "read" endpoint
This will be used to read an enquiry. However associated objects such as clients and quotes are not included.

## Enquiry "update" endpoint
This will be used to modify an existing enquiry, i.e. the booking must already exist in Holistic to use this endpoint. Note that the request must include the entire enquiry, not just the fields to be modified.

## Enquiry "delete" endpoint
This will be used to remove enquiry from Holistic.

## Enquiry "search" endpoint
This is the only endpoint to search for a specific enquiry. It will return a paginated list of all booking which meet the given search criteria.