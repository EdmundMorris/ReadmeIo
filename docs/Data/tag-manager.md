---
title: Tag Manager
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
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/59074fe-Data_-_Tag_Manager.jpg",
        "Data - Tag Manager.jpg",
        3840,
        2160,
        "#d8c1ce"
      ],
      "caption": ""
    }
  ]
}
[/block]
The Tag Manager can be used to define tag key:values for use in the the Preferences section on a client record. There are a number of reserved tags/groups which are used in Holistic but other than that, the tags are free-form.

To define a tag click “Create new tags” and here you can add:
  * Group - optional field for grouping key:value tags together
  * Key - the tag name
  * Format - date/alphanumeric/number
  * Value - values for the tag, if you leave the values blank then a freetext field will be presented
[block:callout]
{
  "type": "success",
  "body": "When adding values, add one then press comma to add. Once all are added press save"
}
[/block]

[block:api-header]
{
  "title": "Reserved Tags"
}
[/block]
There are a number of reserved tags/groups which are used in Holistic defined 

### For CRM

[See here](doc:base-tag-set)

### For Content Manager

  * default - used in Personalise - shows this item of content if there are not enough items matched to a visitor
  * mandatory - used in Personalise - will override recommendations with this item of content 
  * validFrom - used in Personalise - will activate an inactive piece of content on this date
  * validTo - used in Personalise - will deactivate an active piece of content on this date
  * showAll - used in Personalise - add one of the values as described below
      * true - shows an item of content in all recommendations indefinitely
      * *number* - shows an item of content in all recommendations x number of times before deactivating it
  * altText - tag used on images or HTML to provide altText