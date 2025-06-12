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

```javascript
trail = (function(w, h, i) {
  if (!i) {
    return;
  }

  var module = {},
      _xmlhttprequest = new w.XMLHttpRequest() || new w.ActiveXObject('Microsoft.XMLHTTP'),
      _config = {
        holistic_url: h + '/api/external/events',
        token: i
      };

  _xmlhttprequest.withCredentials = true;

  module.send = function(t, c, d) {
    var url = _config.holistic_url + '?token=' + _config.token;
    
    d = d ? d : {};
    d.type = t;
    d.context = c;

    _xmlhttprequest.open('POST', url, true);
    _xmlhttprequest.send(JSON.stringify(d));
  };

  w.trail = w.trail || module;

  return module;
})(window, 'HOLISTIC_URL', 'ACCESS_TOKEN');
```

### Using trail.js script to send events

```javascript
trail.send(type, context, data);
```

### Examples

#### 1. Record that a client has clicked the 'about us' button

```html
<a href="/about-us" onclick="trail.send('viewed', 'www.example.com/about-us');">About us</a>
```

#### 2. Record that a client has searched for a three star hotel in the Caribbean

```javascript
var data = {
  tags: { 
    destination: "Caribbean", 
    starRating: 3
  }, 
};

trail.send('searched', 'accommodation', data);
```

## Sending server-side requests

The above trail.js examples can be implemented on the server-side and will be treated the same by CRM.

The specifics of building event requests for server-side transmission is outside of the scope of this document because this will be specific to your platform and workflow. However, here is an example of one possible server-side implementation using Java:

> 👍 When sending server-side requests, we recommend setting ignoreCookietrue in the request body. This avoids any issues which can arise from CRM using the CMS (or other systems) session cookies.

### Examples

#### Create an event using values from a search form submitted by client

```java
// Read submitted form data from inbound request body
    Map<String, String> formBody = request().body().asSimpleFormUrlEncoded();
    
    // Put form values in the new event which we will send to the Events API
    Map<String, Object> tags = new HashMap<>();
    tags.put("destination", formBody.get("destination"));
    tags.put("starRating", formBody.get("starRating"));
    
    Map<String, Object> body = new HashMap<>();
    body.put("type", "searched");
    body.put("context", "accomodation");
    body.put("tags", tags);
    
    String json = JsonHelper.toJson(body);
    
    // Submit request to CRM
    HttpPost hp = new HttpPost(HOLISTIC_URL + "/api/external/events");
    hp.setEntity(new StringEntity(json, ContentType.APPLICATION_JSON));
    HttpClient hc = HttpClientBuilder.create().build();
    HttpResponse httpResponse = hc.execute(request);
    
    // Continue with existing logic
    ...
```

## Sample Web Enquiry

```json
{
  "context": "Web",
  "type": "enquired",
  "ignoreCookie": true,  
  "tags": {
    "contactTime": "11:00",
    "returningCustomer": "Yes",
    "pax": "4",
    "destination": "Miami",
    "travel_month": "June",
    "travel_year": "2020",
    "comments": "Travelling with family"
  },
  "visitor": {
    "fullName": {
      "title": "Ms",
      "first": "Sarah",
      "last": "Smith"
    },
    "mobileNumber": "02920000033",
    "email": "sarah@smith.com",
    "memberships": [
        { 
            "membershipType": "Club Pass",
            "membershipValue": "Gold",
            "expiryDate": "2050-09-18"
        }
    ],
    "marketingPreference": [
      {
        "defaultChannelsToAdd": [
          "Email",
          "SMS"
        ],
        "defaultChannelsToRemove": [
          "Phone",
          "Social"
        ]
      }
    ]
  },
  "enquiryDetails": {
    "masterCountry": "Gabon",
    "assignee": "Joy",
    "source": "Email",
    "subSource": "Organic",
	  "preferences": {
   	 "utm_source": ["Google"],
   	 "utm_medium": [ "cpc"],
   	 "utm_campaign": ["spring_sale"],
   	 "utm_term": ["running+shoes"]
		}
  }
}
```
