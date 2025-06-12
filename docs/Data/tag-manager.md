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
  * Value - values for the tag
[block:api-header]
{
  "title": "Reserved Tags"
}
[/block]
There are a number of reserved tags/groups which are used in Holistic defined below

### Reserved Groups
  * Holiday Types - used in the client profile preferences section
  * Holiday Preferences - used in the client profile preferences section
  * Lifestyle - used in the client profile preferences section
  * Agency - used in the client profile preferences section
  * Complaints - reserved for specific types in complaints
  * Enquiries - reserved for specific types in enquiries
  * Resolution Codes - reserved for defining resolution codes
  * Enquiries - reserved for specific types in enquiries
  * Country - reserved for master country tag

### Reserved Keys
  * default - used in Personalise - shows this item of content if there are not enough items matched to a visitor
  * mandatory - used in Personalise - will override recommendations with this item of content 
  * validFrom - used in Personalise - will activate an inactive piece of content on this date
  * validTo - used in Personalise - will deactivate an active piece of content on this date
  * showAll - used in Personalise - add one of the values as described below
      * true - shows an item of content in all recommendations indefinitely
      * *number* - shows an item of content in all recommendations x number of times before deactivating it
  * altText - tag used on images or HTML to provide altText
  * taskTypes - used in the Tasks section of Holistic to define the values in the Task Type section
  * complaintCategories - used in the Complaints module to define the values in complaint category
  * enquiryCategories - used in the Enquiries module to define the values in enquiries category
  * transactionTypes - used in the Complaints module to define the values in transaction types in the   * finance tab
  * complaintCodes - used in the Complaints module to define the values in the resolution codes dropdown
  * taskCodes - used in the Tasks module to define the values in the resolution codes dropdown
  * enquiryCodes - used in the Enquiries module to define the values in the resolution codes dropdown
  * masterCountry - used to define the list of Master Countries in the client page