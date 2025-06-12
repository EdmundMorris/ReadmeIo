---
title: Content Manager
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
        "https://files.readme.io/72c931f-Data_-_Content_Manager.jpg",
        "Data - Content Manager.jpg",
        3840,
        2160,
        "#94a3b7"
      ],
      "caption": ""
    }
  ]
}
[/block]
Content Manager is the module to upload text or image content to be used across other modules. 
[block:api-header]
{
  "title": "Add New Content"
}
[/block]
### Upload Files 
You can upload files by clicking “Add new content” and “Upload content”. You can click to add or drag any number of files into the area shown.

###Upload Content from CSV
A place where a single csv can be uploaded which will automatically get all the content from content stores, add it to the content manager and tag it. This can be done with either image or HTML files.

Go to Content Manager, click "Upload CSV", select a CSV to upload.

CSV consists of 4 fields
  * Name - the name of the content item.
  * URL - if populated, the location the image will be found.
  * HTML - if populated, the HTML will just be added as a file.
  * Key/Values - Key/Values will consist of a comma separated string of key values e.g. "key:value,key2:value2,key3:value3".

Example image: 
Some Cruise Ship, http://www.cruiseweb.co.uk/some-cruise-ship.jpg,, "region:arctic,class:high"

Example text snippet:
Another Cruise Ship,"<html>Info about a cruise ship</html>" , "region:america,class:medium""

### Create New Text Content
This can be used to add new HTML or text content to the Content Manager. This is mostly used for recommendations.

  * To add click “Create Text Content” and input using the modal.
  * Text Type - whether the file will be .txt or .html.
  * Filename - name of the file.
  * HTML - where you enter the content needed.
  * Preview - for display only.
[block:api-header]
{
  "title": "Search/Filter/Sort Content"
}
[/block]
You can search content manager by:
  * Name
  * File type
  * Tags

You can also filter on the left hand menu by:
  * Active/Inactive
  * Mandatory/Non-Mandatory
  * Default/Non-Default

You can also sort by name or upload date

[block:api-header]
{
  "title": "Copy Content Links"
}
[/block]
You can copy a content link by clicking the copy button. This link can then be pasted into a node in the CMS.
[block:api-header]
{
  "title": "Tags"
}
[/block]
Tags added to the content can:
  * Affect how/where they are used in Personalise.
  * Affect which CMS pages they are pulled out on.
  * Be used to change positioning of content on the website.
  * Be used as simple key:values to search by.

To add a tag click the cog on the item of content (or multi-select them) then add key:value in the free-form text box. This text box is also a typeahead pulling predefined tags from the Tag Manager.

### Operational Tags

Operational tags are tags which affect the way the content is used around the system, these are the following:

  * default - content displayed when personalise does not match content to a user (before random content is used). Quick link available in cog on content.
  * mandatory - content that must show in every recommendation.
  * validFrom - content will not be shown before this date.
  * validTo - content will not be shown after this date.
  * showAll - used for the recommender. If set to 0 show it to every user forever or until expiry. If set to a number, will show certain number of times.
  * altText - description for advert as alternative for mobile browsers or for SEO use.

###Attribute/Other Tags
Free-form tags or tags from the Tag Manager which help CRM understand what the content is. An example of this is tagging a picture of Greece using key:value as “destination:Greece” . If a CMS template or recommender is setup to use the “destination” tag, it will then use this to pull out the image where relevant.

Additional Tags 
* Logo - You can now personalise your environment with your organisations logo on the navigation bar, you will need to tag the image in the content manage as following: Key= Type, Value= logo
* Login Logo - You can now personalise your environment with your organisations logo on the login screen, you will need to tag the image in the content manage as following: Key= Type, Value= login_logo 

[block:api-header]
{
  "title": "Compress images"
}
[/block]
Images can be quickly and easily compressed within the content manager. Firstly, set the compression quality you wish to apply. 

  * Using the compression tool set the compression quality
  * Percentages can be selected from dropdowns within the tool 
  * Option to turn on/off replace image if you would rather replace the image than duplicate it 

Then click the cog on the image you wish to compress and click ‘compress item’.

To compress multiple images, select the images you wish to compress within the content manager. Click ‘modify items’ then click ‘compress images’ 

[block:api-header]
{
  "title": "Resize images"
}
[/block]
Images can be resized at ease within the content manager.

Firstly, click the cog on the image you wish to resize and click ‘resize image’. A pop-up will appear with the following fields Name, Width, Height. There is also an option to force ratio. 

Now you can enter the values you wish to resize image to and edit the name of the image. Once complete click ‘confirm changes’. 

To resize multiple images select the images within content manager. Click ‘modify items’ then click ‘resize images’.  The same pop-up will appear containing all the images you have selected. 

[block:api-header]
{
  "title": "Content Summary"
}
[/block]
Clicking on a content item will show the Content Summary screen which shows the users:
  * Content Preview - preview of the content
  * Thumbnail - thumbnail of the content if an image
  * Content Information - information on the content including:
      * Filename 
      * Upload date - the date the content data was uploaded.
      * Content type - the type of the content, text/image.
      * Activated? - whether the content has been activated.
      * Default - nothing is known on the user.
      * Mandatory - allows show all data, when wanting every user to see.
      * Impressions
      * URL
      * Thumbnail URL
  * Content Tags - key/value tags on the content item.