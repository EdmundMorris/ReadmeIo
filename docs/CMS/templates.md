---
title: Templates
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
  "title": "Templates Setup"
}
[/block]
To set up templates, Holistic requires access to the Github repository where the templates are located. This is usually setup by Eysys using the following options:
  * Username - github username
  * Password - github password
  * Repository name - name of the repo where the templates are held
  * Repository owner - name of the owner/organisation
  * Branch - branch Holistic will access
  * File path - file path to where templates are located
  * Committer name - github username or your name
  * Committer email - github email

If a website is not set up for template editing, it will appear greyed out in the template config list.
[block:api-header]
{
  "title": "Add/Upload Templates"
}
[/block]
To add a template select the config setup for the site. Click add new template and there are 2 options:
  * Template editor - ability to write a handlebars (hbs) or jade template directly in Holistic.
  * Name - name of the template used in Sites
  * Editor - area to edit the code
  * Message - commit message to accompany the template
  * Upload template - upload a handlebars (hbs) or jade template directly

*Warning - You can edit existing templates but this should be done with caution. Removal of code can result in breakages in the site and loss of content if not done correctly.*

[block:api-header]
{
  "title": "Versioning Templates"
}
[/block]
You can view a templates version history by clicking on the template and selection “View version history”.

This shows a complete history of the template including changes made by Eysys and anyone else.

You can view revisions of templates, changes to them (and who made the changes) and download older versions.

[block:api-header]
{
  "title": "Editing Templates on the Server"
}
[/block]
To apply a template to a page that has been created in the CMS, it needs to be uploaded to the server, so Holistic can locate it. Templates are uploaded in the ‘private’ folder within the assets folder. The general file structure is: 
  * Website Name (assets folder when creating a website)
  * Private
      * Partials
          * layout.jade
      * templates
          * template_1.jade
          * template_2.jade
          * Template_3.jade

Templates can also be added using the template module.

The layout.jade template is the main structure of the website that doesn’t change (usually the header, navigation and footer). The templates are the layout of the main body of the page. The templates extend from the layout (which is covered in more detail below), so it displays the header, navigation and footer as well as the main content when it is selected in the CMS for a page. 

Once you have created the template within the jade syntax and are ready to apply it to the website that you have created in Holistic’s CMS, you will need to upload it to the server via an FTP (File Transfer Protocol) application, such as Filezilla. When you upload this into the ‘templates’ folder within the ‘private’ folder, you will then be able to apply this template to the page. If you are already running Holistic before uploading the file to the server, you will need to refresh Holistic to be able to apply the newly uploaded template to the page. 

To edit a template that is already on the server, you will need to make changes to the jade file locally on your computer. Then, once you are happy with the changes you have made, you will have to re-upload the template and overwrite the current template that’s on the server. This will then apply the changes to the website. 

To stop users from being able to select a template within the CMS for a page, you will need to delete the template file from the server. This will then remove the option within the CMS.