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

## Endpoints overview

Here you will find a quick description of each endpoint available in the API:

## Booking "create" endpoint

This will be used to upload a new booking, i.e. one which does not currently exist in CRM.

## Booking "read" endpoint

This will be used to read a Booking. However associated objects such as clients and quotes are not included.

## Booking "update" endpoint

This will be used to modify an existing booking, i.e. the booking must already exist in CRM to use this endpoint. Note that the request must include the entire booking, not just the fields to be modified.

## Booking "delete" endpoint

This will be used to remove booking from CRM. Any link this booking has with other objects such as Booking adjustments, Complaints, Task, Enquiry will be removed.

## Booking "search" endpoint

This is the only endpoint to search for a specific booking. It will return a paginated list of all booking which meet the given search criteria.

## Booking "details" endpoint

This will return a booking similar to the "read" endpoint, however, also returns associated objects such as clients and quotes.

# Values for status field

<Table align={["left"]}>
  <thead>
    <tr>
      <th>
        Status
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        CANCELLED
      </td>
    </tr>

    <tr>
      <td>
        CONFIRMED
      </td>
    </tr>

    <tr>
      <td>
        OPTIONED
      </td>
    </tr>

    <tr>
      <td>
        UNKNOWN
      </td>
    </tr>

    <tr>
      <td>
        RESERVED
      </td>
    </tr>

    <tr>
      <td>
        REVISED
      </td>
    </tr>

    <tr>
      <td>
        CHECKED\_IN
      </td>
    </tr>

    <tr>
      <td>
        CHECKED\_OUT
      </td>
    </tr>

    <tr>
      <td>
        ARRIVED
      </td>
    </tr>
  </tbody>
</Table>
