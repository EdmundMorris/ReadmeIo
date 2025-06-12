---
title: Recommended Content API
excerpt: Introduction to the Recommended Content API.
api:
  file: recommended-content.json
  operationId: get_
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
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