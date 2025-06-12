---
title: Complaint API Introduction
excerpt: Introduction to the Complaint API
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
The Complaint API makes up part of the External API and consists of 5 API endpoints which will be used to import and export Complaint centric data to and from an external source.

## Endpoints overview

Here you will find a quick description of each endpoint available in the API:

## Complaint "create" endpoint

This will be used to upload a new complaint, i.e. one which does not currently exist in CRM.

## Complaint "read" endpoint

This will be used to read a complaint. However associated objects such as clients and quotes are not included.

## Complaint "update" endpoint

This will be used to modify an existing complaint, i.e. the complaint must already exist in CRM to use this endpoint. Note that the request must include the entire complaint, not just the fields to be modified.

## Complaint "delete" endpoint

This will be used to remove complaint from CRM.

## Complaint "search" endpoint

This is the only endpoint to search for a specific complaint. It will return a paginated list of all complaint which meet the given search criteria.

## Values for state field

<Table align={["left"]}>
  <thead>
    <tr>
      <th>
        State
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        OPEN
      </td>
    </tr>

    <tr>
      <td>
        CLOSED
      </td>
    </tr>

    <tr>
      <td>
        WAITING
      </td>
    </tr>

    <tr>
      <td>
        COMPLETE
      </td>
    </tr>
  </tbody>
</Table>
