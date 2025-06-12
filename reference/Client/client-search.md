---
title: Client Search
excerpt: >-
  The "search" endpoint is the only endpoint which processes multiple clients.
  It will return a paginated list of all clients which meet the given search
  criteria. Example use cases include finding all clients who have been modified
  in the past 24 hours.
api:
  file: client.json
  operationId: client-search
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
  "type": "info",
  "body": "Please note that these parameters take IDs as values and not the name of the brand. You can get a list of brand IDs using the endpoint https://YOUR_HOST_HERE.com/brand. This endpoint requires you to be logged in to Holistic so you should cache these values",
  "title": "Preferred and Associated brands"
}
[/block]

[block:callout]
{
  "type": "warning",
  "title": "Name field",
  "body": "Please note the following temporary restrictions:\n\n  * The name field is currently \"anchored\" to the start of the string. For example, if you want to search for clients named \"John Doe\" then you can search using the following strings: \"Jo\", \"John\", \"John Doe\", etc. However you cannot search by \"Doe\" because this is not at the start of the string.\n  * The name field is case sensitive. For example, searching for name \"john doe\" will not return \"John Doe\" because the case is different.\nThese restrictions will be lifted during the ElasticSearch development, currently scheduled in for September"
}
[/block]
### Pagination
We have adopted the application-wide defaults for pagination. This means that if you do not specify a page size then you will get a maximum of 25 clients in your response. You can override this value with any page size up to a maximum of 200 results per page by appending `&_results=200` to the URL. Higher values are not permitted to preserve system stability, however it is acceptable to request 200 results for every request to this end point if desired.
 
You will get the first page of results if you do not specify a page number. A URL argument of the format `&_page=X` may be used to request subsequent pages.
 
Note that URL arguments related to pagination are prefixed with an underscore (`_`).
 
### Date formats and ranges

Date formats used for client searches are in ISO 8601 format. Short (`yyyy-MM-dd`) and long (`yyyy-MM-ddThh:mm:ss.SSS+hh:mm`) are supported. 

Date ranges are separated by a double colon (`::`) and are inclusive.

All times are in UTC unless specified otherwise.
[block:callout]
{
  "type": "info",
  "body": "Please note that when entering an ISO 8601 date into a URL you will need to replace the `+` sign with `%2B` to URL encode the character",
  "title": "URL Encoding"
}
[/block]

[block:callout]
{
  "type": "success",
  "body": "ISO 8601  should not be confused with ISO 1086 which specifies a method of determining the mesh-breaking force of netting for fishing."
}
[/block]
#### Date format examples
 
"2019-07-10"
This means for the whole of 10th July 2019.
 
"2019-07-10::2019-07-11"
This means between the start of 10th July 2019 until the end of 11th July 2019.
 
"::2019-07-10"
This means from the start of time until the end of 10th July 2019.
 
"2019-07-10::"
This mean from the start of 10th July 2019 onwards.
 
"2019-07-10T10:00:00.000+00:00::2019-07-10T14:00:00.000+00:00"
This means between 10am UTC and 2pm UTC on 10th July 2019.