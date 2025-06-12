---
title: Trail.js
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
Trail.js is a small Javascript library designed to pass back data to the event logging api. There are a series of functions to call depending on what kind of event data you are sending back.

The code snippet for trail.js can be found [here](https://code.eysys.com/v1.9/trail.js)

The latest route is 1.18
POST   /api/v1.18/event
[block:code]
{
  "codes": [
    {
      "code": "var Event = (function() {\n  var module = {};\n\n  var post = function(eventType, data, token) {\n    var url = data.personalise_url + '/api/v1.9/event?token=' + token;\n\n    if(data.user != null) {\n        data.userId = data.user.profile.userId;\n    }\n\n    data.type = eventType;\n    data.context = data.eventContext;\n\n    xmlhttprequest = createRequestObject();\n    xmlhttprequest.open(\"POST\", url, true);\n    xmlhttprequest.withCredentials = true;\n    // xmlhttprequest.onreadystatechange = getData;\n    xmlhttprequest.send(JSON.stringify(data));\n\n  };\n\n  function createRequestObject() {\n    if (window.XMLHttpRequest) {\n      xmlhttprequest = new XMLHttpRequest();\n      return xmlhttprequest;\n    } else if (window.ActiveXObject) {\n      return xmlhttprequest = new ActiveXObject(\"Microsoft.XMLHTTP\");\n    }\n  }\n\n  module.view = function(eventContext, data, token) {\n    data.eventContext = eventContext;\n    post('viewed', data, token);\n  };\n\n  module.authenticate = function(eventContext, data, token) {\n    // collect user account info here\n    data.eventContext = eventContext;\n    post('authenticated', data, token);\n  };\n\n  module.download = function(eventContext, data, token) {\n    data.eventContext = eventContext;\n\n    post('downloaded', data, token);\n  };\n\n  module.post = function(eventContext, data, token) {\n    data.eventContext = eventContext;\n\n    post('posted', data, token);\n  };\n\n  module.favourite = function(eventContext, data, token) {\n    data.eventContext = eventContext;\n\n    post('favourited', data, token);\n  };\n\n  module.search = function(eventContext, data, token) {\n\n    data.eventContext = eventContext;\n\n    post('searched', data, token);\n  };\n\n  module.addToBasket = function(eventContext, data, token) {\n    data.eventContext = eventContext;\n\n    post('added to basket', data, token);\n  };\n\n  module.purchase = function(eventContext, data, token) {\n    data.eventContext = eventContext;\n\n    post('purchased', data, token);\n  };\n\n  module.watch = function(elementId, eventType, eventContext, data, token) {\n    var element = document.querySelector('#' + elementId);\n    \n    element.addEventListener('click', function(e) {\n      d = data;\n      d.eventContext = eventContext;\n      post(eventType, d, token);\n    });\n  };\n\n  return module;\n})();",
      "language": "javascript",
      "name": ""
    }
  ]
}
[/block]

### As of version 2.5 the API get simplified:

There is on route, but should be 100% compatible with the previous versions.
``` POST   /api/v1.18/event                               controllers.EventController.logEvent() ```
``` POST   /api/latest/event                              controllers.EventController.logEvent() ```
``` POST   /api/v1.10/event                               controllers.EventController.logEvent() ```
``` POST   /api/v1.9/event                                controllers.EventController.logEvent() ```

The POST request requires the token=xxx header to pass the access token.

Optional HTTP  headers are:  

*userId - identifies the visitor, good for logged in visitors*
*personalise_cookie - identifies the visitor, good for visitors that do not log in*

The JSON body structure is :
 ```boolean ignoreCookie;```   optional, defaults to true, cookie is used as secondary visitor id
 ```String context; ```   mandatory
 ``` String type; ```   mandatory
  ```String userId; ```   optional, but recommended, identifies the visitor (same as the userId header )
  ```RawVisitor visitor; ```   optional, but recommended, see below
 ``` String visitorGroup; ```   optional, sets a group on the affected visitor
  ```boolean multiply; ```   optional, adds event to every visitor in the group (creates multiple event copies)
 ``` Map<String, Object> tags; ```  optional, but recommended, event data, passing arrays as objects will create multivalued tags
  ```String customURL; ```  optional, overrides referer HTTP header
  ```Date date; ```  optional, can specify a custom date, but not in the future, otherwise current time 

The JSON schema for an optional raw visitor is:

 ``` String name; ```
 ``` String email; ```    might be used as visitor ID
 ``` String address1; ```
 ``` String address2; ```
 ``` String address3; ```
 ``` String country; ```
 ``` String countyProvince; ```
 ``` String city; ```
 ``` String zipOrPostcode; ```
 ``` String homeNumber; ```
 ``` String mobileNumber; ```
 ``` String officeNumber; ```
 ``` String contactNumber; ``` will be saved as other phone number


Here are our suggested event types
[block:parameters]
{
  "data": {
    "h-0": "Event type",
    "h-1": "Description",
    "0-0": "searched",
    "1-0": "viewed",
    "2-0": "authenticated",
    "3-0": "downloaded",
    "4-0": "posted",
    "5-0": "favourited",
    "6-0": "added to basket",
    "7-0": "purchased",
    "0-1": "User executes a search (usually /search)",
    "1-1": "User follows a hyperlink (in-page action)",
    "2-1": "User logs in or provides identity details (login page)",
    "3-1": "User downloads a file (in-page action)",
    "4-1": "User submits content (form submission)",
    "5-1": "User favourites content (in-page action)",
    "6-1": "User adds a product to his/her basket (basket page)",
    "7-1": "User commits to a purchase (booking confirmation page)"
  },
  "cols": 2,
  "rows": 8
}
[/block]
This is an example of how to structure the data object:
[block:code]
{
  "codes": [
    {
      "code": "var apiKey = \"a9a9a9a9a9a9a\"; \n \nvar data = { \n  personalise_url: \"https://example.eysys.com\", \n  tags: { \n    destination: \"Caribbean\", \n    priceRange: \"1000\", \n    starRating: 3 \n  }, \n  userId: 1234 \n}; \n \nEvent.search(\"www.example.com homepage\", data, apiKey);\n",
      "language": "json"
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "Trail.js Implementation"
}
[/block]
Let’s say we want to generate an event when a user visits the homepage for http://www.example.com/, then trail.js should ultimately generate a request like this
[block:code]
{
  "codes": [
    {
      "code": "https://example.eysys.com/ \nPOST   /api/latest/event?token=a9a9a9a9a9a9a\n{\n    \"ignoreCookie\":false,\n    \"context\": \"Example Brand\",\n    \"type\": \"viewed\"\n}\n",
      "language": "json"
    }
  ]
}
[/block]
To achieve this using the JS code, simply do:
[block:code]
{
  "codes": [
    {
      "code": "var apiKey = \"a9a9a9a9a9a9a\"; \n \nvar data = { \n  personalise_url: \"https://example.eysys.com\", \n  userId: 1234 \n}; \n \nEvent.viewed(\"www.example.com homepage\", data, apiKey);",
      "language": "json"
    }
  ]
}
[/block]
This will create a simple viewed event.

The first event posted for a visitor will start cookie tracking for that visitor, if this value is omitted cannot identify visitors or group their subsequent actions, and all of the events data will be anonymous - preventing future personalisation or tracking.

If no ```personalise_cookie``` is present in Cookie request header then a new personalise cookie is returned. The response should contain ```Set-Cookie``` header with ```personalise_cookie```. This works automatically with Sense.

When sending though any event which has visitor information (like a booking, enquiry or brochure request) it is important to include visitor details in the JSON to populate the visitor record, similar to below:
[block:code]
{
  "codes": [
    {
      "code": "    \"context\": \"Example Brand\",\n    \"ignoreCookie\": false,\n    \"tags\": {\n        \"email\": \"luke@eysys.com\",\n        \"message\": \"I can't find what I need - can you call me on 02920123456 please thanks\",\n        \"name\": \"Luke Francis\",\n        \"reference\": \"Not applicable\"\n    },\n    \"type\": \"posted\",\n    \"visitor\": {\n    \t\"name\":\"Luke Francis\",\n    \t\"email\":\"luke@eysys.com\",\n    \t\"contactNumber\":\"029200123456\"\n    }",
      "language": "json"
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "Use Cases"
}
[/block]
Ultimately we would like to track
  * Homepage views
  * Page views by category
  * Searches (with search details)
  * Bookings
  * Enquiries
  * Sign-ups (newsletter etc)


However the primary use case is to instrument the enquiries and contact us forms to begin populating Holistic with leads data for the proof of concept. Other typical use cases include:

  * UC1 - find out at which points around the website a visitor is most likely to leave the site
  * UC2 - find out what events make people most likely to purchase
  * UC3 - look at the how single person bookers differ in the way they interact with the website from other “segments” (2 person, family, etc)
  * UC4 - email a user who abandons their purchase (may need extra tracking for this)
  * UC5 - use Visitor Segmentation to find lists of people who have an interest in certain categories, a good example of this might be all people who have children in a search, who show an interest in Christmas offers - email them an exclusive package
  * UC6 - personalised banners on the website, advertising events to certain segments of people