---
title: Email Templates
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
        "https://files.readme.io/808d5bd-Marketing_-_Email_Templates.jpg",
        "Marketing - Email Templates.jpg",
        3840,
        2160,
        "#deccbd"
      ],
      "caption": "",
      "sizing": "full"
    }
  ]
}
[/block]
Email Templates allows for uploading new templates, as well as editing, cloning and deleting existing templates that have been uploaded.

Email Templates main page, there is the facility to filter templates with a word search function, a sort by for name or date created, and the ability to view templates as tiles with a display, or within a list.

An email template is like having a blank letter with the header and footer pre-populated but before you start writing the content. As such, an email template can be used for multiple different types of emails by populating the content differently for each, e.g. a “Summer Offers” email and a “Winter Offers” email may be similar so could share the same template. 

It is written in HTML and has placeholders for content blocks are in double curly braces, e.g. {{I_AM_A_PLACEHOLDER}}.

Upload in a template in a similar way as you would upload content in Content Manager or click “new text template” to type the HTML directly. 
[block:callout]
{
  "type": "success",
  "body": "Please note, nodes in templates should not contain spaces"
}
[/block]

[block:api-header]
{
  "title": "Email Content"
}
[/block]
You can host images on an external server or in the CRM [Content Manager](doc:content-manager) . 

If using CRM content manager then you must create an access token with read permission if there are none in the system. Find this page in [System Information](doc:system-information) . 

After uploading content in the [Content Manager](doc:content-manager) grab the URL by clicking on the clipboard button. When you have the URL make sure that the correct token is appended to it.

The URL should look something like this:  

http://localhost:8080/api/v1.10/content/aeroplane.jpg?token= 

and after manually adding the token it becomes 

http://localhost:8080/api/v1.10/content/aeroplane.jpg?token=7062c841-4554-4e1a-909f-41c61760d7a0