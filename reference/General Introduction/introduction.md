---
title: Introduction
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
[block:api-header]
{
  "title": "Authentication"
}
[/block]
The endpoints will be stateless therefore every request will need to include an access token as a URL parameter to authenticate the transaction.

You can find your access token(s) by opening CRM, clicking the settings cog and clicking "System Information".

A valid access token should be appended to the URL of every API request in this format:

&token=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx

If you do not yet have an access token, you can use the following temporarily:
79adb6d1-2734-4f06-8896-2d6e615d0123
[block:api-header]
{
  "title": "RESTful API"
}
[/block]
The API accepts the following HTTP request methods:
- `GET` - for read-only operations
- `DELETE` - for delete operations
- `POST` - for all other operations
 
The following HTTP response status codes will be returned by the API:
- `200 OK` - if successful
- `401 - NOT AUTHORISED` - if the access token is invalid
- `400 - BAD_REQUEST` - if validation has failed
- `500 - INTERNAL_SERVER_ERROR` - if a server error such as excessive load