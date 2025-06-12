---
title: Create Event
excerpt: ''
api:
  file: event.json
  operationId: create-events
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
## Optional HTTP Headers

In addition to the above, the following standard HTTP headers are recorded on the event: `remoteAddress`, `userAgent` and `referer`.

## Sending browser requests using trail.js

Trail.js is a small Javascript library designed to create new events using the CRM Events API.

### Adding trail.js script to your site

Embed the following script to your website, replacing `HOLISTIC_URL` and `ACCESS_TOKEN` with your unique values:
[block:code]
{
  "codes": [
    {
      "code": "trail = (function(w, h, i) {\n  if (!i) {\n    return;\n  }\n\n  var module = {},\n      _xmlhttprequest = new w.XMLHttpRequest() || new w.ActiveXObject('Microsoft.XMLHTTP'),\n      _config = {\n        holistic_url: h + '/api/external/events',\n        token: i\n      };\n\n  _xmlhttprequest.withCredentials = true;\n\n  module.send = function(t, c, d) {\n    var url = _config.holistic_url + '?token=' + _config.token;\n    \n    d = d ? d : {};\n    d.type = t;\n    d.context = c;\n\n    _xmlhttprequest.open('POST', url, true);\n    _xmlhttprequest.send(JSON.stringify(d));\n  };\n\n  w.trail = w.trail || module;\n\n  return module;\n})(window, 'HOLISTIC_URL', 'ACCESS_TOKEN');",
      "language": "javascript"
    }
  ]
}
[/block]
### Using trail.js script to send events

```javascript
trail.send(type, context, data);
```

### Examples
#### 1. Record that a client has clicked the 'about us' button
[block:code]
{
  "codes": [
    {
      "code": "<a href=\"/about-us\" onclick=\"trail.send('viewed', 'www.example.com/about-us');\">About us</a>",
      "language": "html"
    }
  ]
}
[/block]
#### 2. Record that a client has searched for a three star hotel in the Caribbean
[block:code]
{
  "codes": [
    {
      "code": "var data = {\n  tags: { \n    destination: \"Caribbean\", \n    starRating: 3\n  }, \n};\n\ntrail.send('searched', 'accommodation', data);",
      "language": "javascript"
    }
  ]
}
[/block]
## Sending server-side requests
The above trail.js examples can be implemented on the server-side and will be treated the same by CRM.

The specifics of building event requests for server-side transmission is outside of the scope of this document because this will be specific to your platform and workflow. However, here is an example of one possible server-side implementation using Java:
[block:callout]
{
  "type": "success",
  "body": "When sending server-side requests, we recommend setting ignoreCookietrue in the request body. This avoids any issues which can arise from CRM using the CMS (or other systems) session cookies."
}
[/block]
### Examples
#### Create an event using values from a search form submitted by client
[block:code]
{
  "codes": [
    {
      "code": "    // Read submitted form data from inbound request body\n    Map<String, String> formBody = request().body().asSimpleFormUrlEncoded();\n    \n    // Put form values in the new event which we will send to the Events API\n    Map<String, Object> tags = new HashMap<>();\n    tags.put(\"destination\", formBody.get(\"destination\"));\n    tags.put(\"starRating\", formBody.get(\"starRating\"));\n    \n    Map<String, Object> body = new HashMap<>();\n    body.put(\"type\", \"searched\");\n    body.put(\"context\", \"accomodation\");\n    body.put(\"tags\", tags);\n    \n    String json = JsonHelper.toJson(body);\n    \n    // Submit request to CRM\n    HttpPost hp = new HttpPost(HOLISTIC_URL + \"/api/external/events\");\n    hp.setEntity(new StringEntity(json, ContentType.APPLICATION_JSON));\n    HttpClient hc = HttpClientBuilder.create().build();\n    HttpResponse httpResponse = hc.execute(request);\n    \n    // Continue with existing logic\n    ...",
      "language": "java"
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "Sample Web Enquiry"
}
[/block]

[block:code]
{
  "codes": [
    {
      "code": "{\n  \"context\": \"Web\",\n  \"type\": \"enquired\",\n  \"ignoreCookie\": true,  \n  \"tags\": {\n    \"contactTime\": \"11:00\",\n    \"returningCustomer\": \"Yes\",\n    \"pax\": \"4\",\n    \"destination\": \"Miami\",\n    \"travel_month\": \"June\",\n    \"travel_year\": \"2020\",\n    \"comments\": \"Travelling with family\"\n  },\n  \"visitor\": {\n    \"fullName\": {\n      \"title\": \"Ms\",\n      \"first\": \"Sarah\",\n      \"last\": \"Smith\"\n    },\n    \"mobileNumber\": \"02920000033\",\n    \"email\": \"sarah@smith.com\",\n    \"memberships\": [\n        { \n            \"membershipType\": \"Club Pass\",\n            \"membershipValue\": \"Gold\",\n            \"expiryDate\": \"2050-09-18\"\n        }\n    ],\n    \"marketingPreference\": [\n      {\n        \"defaultChannelsToAdd\": [\n          \"Email\",\n          \"SMS\"\n        ],\n        \"defaultChannelsToRemove\": [\n          \"Phone\",\n          \"Social\"\n        ]\n      }\n    ]\n  },\n  \"enquiryDetails\": {\n    \"masterCountry\": \"Gabon\",\n    \"assignee\": \"Joy\",\n    \"source\": \"Email\",\n    \"subSource\": \"Organic\",\n\t  \"preferences\": {\n   \t \"utm_source\": [\"Google\"],\n   \t \"utm_medium\": [ \"cpc\"],\n   \t \"utm_campaign\": [\"spring_sale\"],\n   \t \"utm_term\": [\"running+shoes\"]\n\t\t}\n  }\n}",
      "language": "json"
    }
  ]
}
[/block]