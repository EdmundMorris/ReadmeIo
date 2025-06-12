---
title: Content API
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
  "title": "Recommended Content API"
}
[/block]
Route: ```/api/v1.10/content/recommend/:userIdentifier``` (to use a known user ID)
Route: ```/api/v1.10/content/recommend``` (to use personalise cookie)

### Parameters (for GET)

```token```: Your assigned API access token (e.g. token=d173c150-7d7b-11e5-884b-16e52c9baef2)
```max```: (optional) Maximum amount of content in response (e.g. max=10). Default value for this is configurable in the Recommenders screen 
```type```: (optional) Either img_content or txt_content, depending on whether you want text or image content (e.g. type=txt_content). Default: img_content
```recommender```: (optional) Specifies the name of the recommender configuration that you want to be used for this request. The configuration name can be set in the recommender behaviour screen (e.g. recommender=primary-config). Default: selects the configuration marked as default, if available, else auto-generates a new default configuration for use.
```maxprice```: (optional) Integer value, the maximum price of returned content. The actual field may be different, but by default it is using price tag to filter out content. (e.g. maxprice=1000).
```deals```: (optional) Boolean value, will make the recommender sort output field by deal value (that field needs to be calculated independently)
```includeMandatory```: (optional) Boolean value, will make the recommender return mandatory content by first
We can also add tags in JSON body if route is used as POST request

The API will always return with the maximum amount specified (default 6) of the available content (assuming you have uploaded enough content to the content manager).

The API will try to make distinct search on images. So the default 6 will try to get 6 distinct images. Images are distinct if they have different names in the Content Manager.

The API will always return content that is tagged as mandatory over any recommended content.

If there is not enough recommended and mandatory content to make up the maximum requested, the API will look for content marked as default. If there is still not enough content then it will select random content.

The API will match content tags to a theme generated for a user. It will only match tags with the keys specified in the "Keys to Match" field on the recommender configuration used for this request.

The order in which the API prioritises types of content is:
  * Mandatory
  * Forced by inclusions
  * Recommended
  * Default
  * Any at random

### Responses

The 1.10 content recommender returns both diagnostic information and content recommendations under a 'result' envelope. Inside this envelope is a 'content' entry which is formatted in the same way as the content from the 1.9 recommender API. For example:

[block:code]
{
  "codes": [
    {
      "code": "{\n    \"result\": {\n        \"content\": [{\n            \"contentType\": \"image/jpg\",\n            \"filename\": \"exterior_at_the_Duva.jpg\",\n            \"tags\": [{\n                \"key\": \"departure\",\n                \"values\": [\"Manchester - Manchester, United Kingdom [MAN]\"]\n            }, {\n                \"key\": \"resort\",\n                \"values\": [\"Puerto Pollensa\"]\n            }, {\n                \"key\": \"boardBasis\",\n                \"values\": [\"Self Catering\"]\n            }, {\n                \"key\": \"duration\",\n                \"values\": [\"14\"]\n            }, {\n                \"key\": \"leaving\",\n                \"values\": [\"07.04.2016\"]\n            }, {\n                \"key\": \"destination\",\n                \"values\": [\"Palma - Majorca, Spain [PMI]\"]\n            }, {\n                \"key\": \"price\",\n                \"values\": [\"342.15\"]\n            }, {\n                \"key\": \"landingUrl\",\n                \"values\": [\"http://www.barrheadtravel.co.uk/HolidayMinerDetail?offerId=3792330122\"]\n            }],\n            \"personalised\": true,\n            \"mandatory\": false,\n            \"landingUrl\": \"http://www.barrheadtravel.co.uk/HolidayMinerDetail?offerId=3792330122\",\n            \"offerCode\": \"3ca49114\",\n            \"deactivated\": false,\n            \"default\": false,\n            \"_id\": \"56301e7187c7cf5a0e718e2a\",\n            \"score\": 1.0,\n            \"img_content_url\": \"http://localhost:8080/api/v1.9/content/exterior_at_the_Duva.jpg?token=barrhead\",\n            \"img_content_name\": \"exterior_at_the_Duva.jpg\"\n        } /* ... */ ],\n    }\n}\n",
      "language": "json"
    }
  ]
}
[/block]
Examples:

To query the recommender for 10 pieces of content for user 123abc
``` /api/v1.10/content/recommend/123abc?max=10&token=d173c150-7d7b-11e5-884b-16e52c9baef2 ```

To query the recommender for 10 pieces of content for the user making the request (using the personalise cookie)
``` /api/v1.10/content/recommend?max=10&token=d173c150-7d7b-11e5-884b-16e52c9baef2 ```
[block:api-header]
{
  "title": "Specific Content API"
}
[/block]
Route: ```/api/v1.10/content/query```

### Parameters
  * token: Your assigned API Access Token (e.g. token=7dc53df5-703e-49b3-8670-b1c468f47f1f)
  * type: Either img_content or txt_content, depending on whether you want text or image content (e.g. type=txt_content). Default: img_content.
  * max: Maximum results per page (e.g. max=50). Default: 10.
  * Logical operators - $AND operators are evaluated before $OR you can control the order of evaluation explicitly using brackets.
      * $AND 
      * $OR
  * Comparators
      * ==
      * !=

Example:
``` http:/localhost/api/v1.10/content/query?type=IMG_CONTENT&token=the-token&max=1&query=myKey1==myValue1$ANDmyKey2!=myValue2 ```

You must also have the Origin header set appropriately, here is an example curl request:

``` curl -i -X GET -H "Origin:<Some origin header>" "http:/localhost/api/v1.10/content/query?type=IMG_CONTENT&token=the-token&max=1&query=myKey1==myValue1$ANDmyKey2!=myValue2" ```
[block:callout]
{
  "type": "warning",
  "title": "Usage Warning",
  "body": "Very complex queries will of course take longer to complete. If performance is really beginning to suffer it may be worth considering adding extra tags to your content to make the queries to find more simple. $OR queries in particular can being to slow down when a vast amount of content is being queried."
}
[/block]