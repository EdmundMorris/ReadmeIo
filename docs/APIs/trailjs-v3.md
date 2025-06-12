---
title: Trail.js v3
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
# Setup

> 👍 Server Side Implementation
>
> Where possible, it is preferred that trail.js is implemented server side or via the CMS. This is mainly to:
>
> 1. Reduce the risk of events not tracking when Javascript is turned off in the visitors browser
> 2. To prevent access from to the application from the internet (as we do restrict this access where possible)

## Adding TrailJS

Copy the following script and paste it as close to the opening `<head>` tag as possible on every page of your website, replacing HOLISTIC\_URL and UID\_XXXX with your unique values:

```html
<!-- TrailJS -->
<script>trail=(function(w,h,i){if(!i){return;}var module={},_xhr=new w.XMLHttpRequest()||new w.ActiveXObject('Microsoft.XMLHTTP'),_c={holistic_url:h+'/api/v1.9/event',token:i};_xhr.withCredentials=true;module.send=function(t,c,d){var url=_c.holistic_url+'?token='+_c.token;d.type=t;d.context=c;_xhr.open('POST',url,true);_xhr.send(JSON.stringify(d));};w.trail=w.trail||module;return module;})(window,'HOLISTIC_URL','UID_XXXX');</script>
```

## Adding Events

Events are used to send information to TrailJS.

### Send

```javascript
trail.send(type, context, data);
```

#### Required Arguments

| Property | Type   | Description                                                                      |
| -------- | ------ | -------------------------------------------------------------------------------- |
| type     | string | The **type** argument specifies the type of action performed *(eg. 'searched')*. |
| context  | string | The **context** argument specifies the context of the type *(eg. 'flights')*.    |

#### Optional Parameters

| Property | Type   | Description                                                    |
| -------- | ------ | -------------------------------------------------------------- |
| data     | object | The **data** argument assigns additional data to the activity. |

#### HTML Example

```html
<a href="/about-us" onclick="trail.send('viewed', 'www.example.com/about-us');">About us</a>
```

#### JS Example

```javascript
var data = {
  tags: { 
    destination: "Caribbean", 
    priceRange: "1000", 
    starRating: 3
  }, 
};

trail.send('searched', 'accommodation', data);
```

## Structuring Data

```
POST /api/v1.18/event controllers.EventController.logEvent()
POST /api/latest/event controllers.EventController.logEvent()
POST /api/v1.10/event controllers.EventController.logEvent()
POST /api/v1.9/event controllers.EventController.logEvent()
```

The `POST` request requires the `token=xxx` header to pass the access token.

Optional HTTP headers are:

* userId - identifies the visitor, good for logged in visitors
* personalise\_cookie - identifies the visitor, good for visitors that do not log in

The JSON body structure is:

```
boolean ignoreCookie; optional, defaults to true, cookie is used as secondary visitor id
String context; mandatory
String type; mandatory
String userId; optional, but recommended, identifies the visitor (same as the userId header )
RawVisitor visitor; optional, but recommended, see below
String visitorGroup; optional, sets a group on the affected visitor
boolean multiply; optional, adds event to every visitor in the group (creates multiple event copies)
Map<String, Object> tags; optional, but recommended, event data, passing arrays as objects will create multivalued tags
String customURL; optional, overrides referer HTTP header
Date date; optional, can specify a custom date, but not in the future, otherwise current time
```

The JSON schema for an optional raw visitor is:

```
String name;
String email; might be used as visitor ID
String address1;
String address2;
String address3;
String country;
String countyProvince;
String city;
String zipOrPostcode;
String homeNumber;
String mobileNumber;
String officeNumber;
String contactNumber; will be saved as other phone number
String source : will be saved in CustomField for the visitor
String subSource : will be saved in customField for the visitor
```

There is a separate object for splitting the name by competent in Holistic, you will need to send:

````javascript
fullName: {
                title : "mr",
                first : "William",
                middle : "John",
                last : "Davies"
        },```

There is a separate object for sending APIS into Holistic, you will need to send:
```javascript
apis: {
              passportNumber: "12345678",
              countryOfResidence: "United Kingdom"
              
         },```

The JSON schema for APIS is:
```String dateOfBirth;
String citizenship;
String passportNumber;
String passportIssueLocation;
String passportIssue;
String passportExpiry;
String countryOfResidence;
String destinationAddress;```

Here are our suggested event types

| Event type | Description |
| --- | --- |
| searched | User executes a search (usually /search) |
| viewed | User follows a hyperlink (in-page action) |
| authenticated | User logs in or provides identity details (login page) |
| downloaded | User downloads a file (in-page action) |
| posted | User submits content (form submission) |
| favourited | User favourites content (in-page action) |
| added to basket | User adds a product to his/her basket (basket page) |
| purchased | User commits to a purchase (booking confirmation page) |

This is an example of how to structure the data object:

```javascript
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
````

# Prettified

Don't use this, it's just here for people who are interested in how it works.

```javascript
trail = (function(w, h, i) {
  if (!i) {
    return;
  }

  var module = {},
      _xmlhttprequest = new w.XMLHttpRequest() || new w.ActiveXObject('Microsoft.XMLHTTP'),
      _config = {
        holistic_url: h + '/api/v1.9/event',
        token: i
      };

  _xmlhttprequest.withCredentials = true;

  module.send = function(t, c, d) {
    var url = _config.holistic_url + '?token=' + _config.token;

    d.type = t;
    d.context = c;

    _xmlhttprequest.open('POST', url, true);
    _xmlhttprequest.send(JSON.stringify(d));
  };

  w.trail = w.trail || module;

  return module;
})(window, 'www.holisticurl.com', 'UID-XXXX');
```

# Use Cases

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
