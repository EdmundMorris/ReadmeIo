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

The latest route is 1.18\
POST   /api/v1.18/event

```javascript
var Event = (function() {
  var module = {};

  var post = function(eventType, data, token) {
    var url = data.personalise_url + '/api/v1.9/event?token=' + token;

    if(data.user != null) {
        data.userId = data.user.profile.userId;
    }

    data.type = eventType;
    data.context = data.eventContext;

    xmlhttprequest = createRequestObject();
    xmlhttprequest.open("POST", url, true);
    xmlhttprequest.withCredentials = true;
    // xmlhttprequest.onreadystatechange = getData;
    xmlhttprequest.send(JSON.stringify(data));

  };

  function createRequestObject() {
    if (window.XMLHttpRequest) {
      xmlhttprequest = new XMLHttpRequest();
      return xmlhttprequest;
    } else if (window.ActiveXObject) {
      return xmlhttprequest = new ActiveXObject("Microsoft.XMLHTTP");
    }
  }

  module.view = function(eventContext, data, token) {
    data.eventContext = eventContext;
    post('viewed', data, token);
  };

  module.authenticate = function(eventContext, data, token) {
    // collect user account info here
    data.eventContext = eventContext;
    post('authenticated', data, token);
  };

  module.download = function(eventContext, data, token) {
    data.eventContext = eventContext;

    post('downloaded', data, token);
  };

  module.post = function(eventContext, data, token) {
    data.eventContext = eventContext;

    post('posted', data, token);
  };

  module.favourite = function(eventContext, data, token) {
    data.eventContext = eventContext;

    post('favourited', data, token);
  };

  module.search = function(eventContext, data, token) {

    data.eventContext = eventContext;

    post('searched', data, token);
  };

  module.addToBasket = function(eventContext, data, token) {
    data.eventContext = eventContext;

    post('added to basket', data, token);
  };

  module.purchase = function(eventContext, data, token) {
    data.eventContext = eventContext;

    post('purchased', data, token);
  };

  module.watch = function(elementId, eventType, eventContext, data, token) {
    var element = document.querySelector('#' + elementId);
    
    element.addEventListener('click', function(e) {
      d = data;
      d.eventContext = eventContext;
      post(eventType, d, token);
    });
  };

  return module;
})();
```

### As of version 2.5 the API get simplified:

There is on route, but should be 100% compatible with the previous versions.\
`POST   /api/v1.18/event                               controllers.EventController.logEvent()`\
`POST   /api/latest/event                              controllers.EventController.logEvent()`\
`POST   /api/v1.10/event                               controllers.EventController.logEvent()`\
`POST   /api/v1.9/event                                controllers.EventController.logEvent()`

The POST request requires the token=xxx header to pass the access token.

Optional HTTP  headers are:  

*userId - identifies the visitor, good for logged in visitors*\
*personalise\_cookie - identifies the visitor, good for visitors that do not log in*

The JSON body structure is :\
 `boolean ignoreCookie;`   optional, defaults to true, cookie is used as secondary visitor id\
 `String context; `   mandatory\
 `String type;`   mandatory\
  `String userId; `   optional, but recommended, identifies the visitor (same as the userId header )\
  `RawVisitor visitor; `   optional, but recommended, see below\
 `String visitorGroup;`   optional, sets a group on the affected visitor\
  `boolean multiply; `   optional, adds event to every visitor in the group (creates multiple event copies)\
 `Map<String, Object> tags;`  optional, but recommended, event data, passing arrays as objects will create multivalued tags\
  `String customURL; `  optional, overrides referer HTTP header\
  `Date date; `  optional, can specify a custom date, but not in the future, otherwise current time 

The JSON schema for an optional raw visitor is:

 `String name;`\
 `String email;`    might be used as visitor ID\
 `String address1;`\
 `String address2;`\
 `String address3;`\
 `String country;`\
 `String countyProvince;`\
 `String city;`\
 `String zipOrPostcode;`\
 `String homeNumber;`\
 `String mobileNumber;`\
 `String officeNumber;`\
 `String contactNumber;` will be saved as other phone number

Here are our suggested event types

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th>
        Event type
      </th>

      <th>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        searched
      </td>

      <td>
        User executes a search (usually /search)
      </td>
    </tr>

    <tr>
      <td>
        viewed
      </td>

      <td>
        User follows a hyperlink (in-page action)
      </td>
    </tr>

    <tr>
      <td>
        authenticated
      </td>

      <td>
        User logs in or provides identity details (login page)
      </td>
    </tr>

    <tr>
      <td>
        downloaded
      </td>

      <td>
        User downloads a file (in-page action)
      </td>
    </tr>

    <tr>
      <td>
        posted
      </td>

      <td>
        User submits content (form submission)
      </td>
    </tr>

    <tr>
      <td>
        favourited
      </td>

      <td>
        User favourites content (in-page action)
      </td>
    </tr>

    <tr>
      <td>
        added to basket
      </td>

      <td>
        User adds a product to his/her basket (basket page)
      </td>
    </tr>

    <tr>
      <td>
        purchased
      </td>

      <td>
        User commits to a purchase (booking confirmation page)
      </td>
    </tr>
  </tbody>
</Table>

This is an example of how to structure the data object:

```json
var apiKey = "a9a9a9a9a9a9a"; 
 
var data = { 
  personalise_url: "https://example.eysys.com", 
  tags: { 
    destination: "Caribbean", 
    priceRange: "1000", 
    starRating: 3 
  }, 
  userId: 1234 
}; 
 
Event.search("www.example.com homepage", data, apiKey);
```

## Trail.js Implementation

Let’s say we want to generate an event when a user visits the homepage for [http://www.example.com/](http://www.example.com/), then trail.js should ultimately generate a request like this

```json
https://example.eysys.com/ 
POST   /api/latest/event?token=a9a9a9a9a9a9a
{
    "ignoreCookie":false,
    "context": "Example Brand",
    "type": "viewed"
}
```

To achieve this using the JS code, simply do:

```json
var apiKey = "a9a9a9a9a9a9a"; 
 
var data = { 
  personalise_url: "https://example.eysys.com", 
  userId: 1234 
}; 
 
Event.viewed("www.example.com homepage", data, apiKey);
```

This will create a simple viewed event.

The first event posted for a visitor will start cookie tracking for that visitor, if this value is omitted cannot identify visitors or group their subsequent actions, and all of the events data will be anonymous - preventing future personalisation or tracking.

If no `personalise_cookie` is present in Cookie request header then a new personalise cookie is returned. The response should contain `Set-Cookie` header with `personalise_cookie`. This works automatically with Sense.

When sending though any event which has visitor information (like a booking, enquiry or brochure request) it is important to include visitor details in the JSON to populate the visitor record, similar to below:

```json
"context": "Example Brand",
    "ignoreCookie": false,
    "tags": {
        "email": "luke@eysys.com",
        "message": "I can't find what I need - can you call me on 02920123456 please thanks",
        "name": "Luke Francis",
        "reference": "Not applicable"
    },
    "type": "posted",
    "visitor": {
    	"name":"Luke Francis",
    	"email":"luke@eysys.com",
    	"contactNumber":"029200123456"
    }
```

## Use Cases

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
