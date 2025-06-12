---
title: Introduction
excerpt: Introduction to the Task API
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
The Task API makes up part of the Holistic External API and consists of 5 API endpoints which will be used to import and export task centric data to and from an external source.

[block:api-header]
{
  "title": "Endpoints overview"
}
[/block]
Here you will find a quick description of each endpoint available in the API:

## Task "create" endpoint
This will be used to upload a new task, i.e. one which does not currently exist in Holistic

## Task "read" endpoint
This will be used to read a task. However associated objects such as clients and quotes are not included.

## Task "update" endpoint
This will be used to modify an existing task, i.e. the task must already exist in Holistic to use this endpoint. Note that the request must include the entire task, not just the fields to be modified.

## Task "delete" endpoint
This will be used to remove task from Holistic.

## Task "search" endpoint
This is the only endpoint to search for a specific task. It will return a paginated list of all task which meet the given search criteria.