---
title: Booking Search
excerpt: >-
  This is the only endpoint to search for a specific booking. It will return a
  paginated list of all booking which meet the given search criteria.
api:
  file: booking.json
  operationId: booking-search
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
[block:api-header]
{
  "title": "Date Formats"
}
[/block]
For dates use the following format

2021-04-25:: - all dates after 25th
::2021-04-25 - all dates before 25th
2021-04-25::2021-04-30 - all dates between 25th and 30th