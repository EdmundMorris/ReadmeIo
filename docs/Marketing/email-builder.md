---
title: Email Builder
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
        "https://files.readme.io/6fab2c6-Marketing_-_Email_Builder.jpg",
        "Marketing - Email Builder.jpg",
        3840,
        2160,
        "#dbc2cf"
      ],
      "caption": ""
    }
  ]
}
[/block]
Email builder allows for email content to be built and sent to your customers. The email builder is used to turn an email template into a more complete email because the subject, content blocks, etc will be populated but there will still be some variables present, such as {{name}}. 

[block:api-header]
{
  "title": "Create/ Edit/ Clone/ Delete"
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/2ea377a-Marketing_-_Email_builder_Create_Email.jpg",
        "Marketing - Email builder Create Email.jpg",
        3840,
        2160,
        "#e0c1c6"
      ],
      "caption": ""
    }
  ]
}
[/block]
To build an email, click create a new email. This displays a split-screen of the information you need to provide and a preview display of how the email will be generated. 
  * Email name - the name given to the email config, shown in the Email Builder page.
  * Email sender - the name of the sender which will appear in the recipient's email client.
  * Configure email domains - link to the email settings screen
  * Email address - gives a text field to be filled before the email domain. For the email domain, there is the ability to select which site email address, gives easy ability for users with multiple sites
  * Subject - the heading displayed within the customer's inbox when they receive the email, before opening the email.
  * Email type - there are 3 types of email that you can create, depending on the audience the email content is sent to. To choose a type click on the drop down.
      * Internal - these are emails sent internally within the company, such as staff, and will always be sent.
      * Promotional - these are emails sent to all of your customers, as one main promotion of a product or service you are selling to all, and they will not be sent to users who have unsubscribed.
      * Transactional - are emails that will send regardless of whether the intended user is subscribed or unsubscribed to the emails.
  * Template - allows you to import a template, created or uploaded in Email templates, to apply to the content of the email you are building. 
  * Email config - contains email server details including tracking details.
  * Include Recommendations - you can select this to be on or off on each email built. It should be turned on when sending emails where you want to add personalised recommendations within them.
  * Email Content Nodes - these will auto-populate by scanning for content block placeholders in the email template. There is a text field to input variables with a click, and the facility to add variables and tags yourself.
      * View available variables & tags - variables and tags are preloaded into the system and are used to add variables into the email, these consist of
          * Client fields - details from the client record
          * Quote fields - details from the client's quotes (based on those which return for the segment criteria)
          * Booking fields - details from the client's bookings (based on those which return for the segment criteria)
          * Enquiry fields - details from the client's enquiries (based on those which return for the segment criteria)
          * Unique id - clients UID
          * Unsubscribe link - link for email recipient to click, this will add them to the unsubscribe list
          * Each - used to added recommendations to emails
      * Insert image - directly insert a Content Manager image into the email node

You can edit your built email by selecting the setting facility on the email you wish to edit, and then clicking ‘Edit email’.

To delete an email, again select the setting facility on the email you wish to delete, and click ‘Delete email’. Confirm yes on the warning display message to confirm delete.

To clone an email, again select the setting facility on the email you wish to clone, and click ‘Clone email’. A copy of the email will be displayed labelled ‘name (copy 1)’. 

### Default Variables
When using a variable as content, you can add a placeholder in case there is not content to populate that variable.
For example, if you used "Dear {{clientName::Guest}}"  where the client record has no client name, the email would say "Dear Guess"
[block:api-header]
{
  "title": "Send Test"
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/119bebf-Marketing_-_Send_Email_Test.jpg",
        "Marketing - Send Email Test.jpg",
        3840,
        2160,
        "#bbc2d8"
      ],
      "caption": ""
    }
  ]
}
[/block]
There is functionality to send a test email, to ensure it is exactly how you want your customer to see the email and its content. To do this, select the setting facility on the email you wish to test and press ‘Send test’. A pop up will be displayed for you to input the email address of where you would like the test to be sent. You can choose to emulate a client, or not, by clicking the on/off slider. If emulating a client is selected on, you will then have to input an client id. When these are complete you can click send to receive a test email copy.
[block:callout]
{
  "type": "warning",
  "body": "If the test does not work, it is likely that the email queue is not started, you can start this in Email Campaigns"
}
[/block]

[block:api-header]
{
  "title": "Open Tracking"
}
[/block]
This will be injected automatically as long as you have populated the tracking server in the email server configuration, no manual action is needed for tracking “opens”. 

If you open the email in Outlook and right click on an empty part of the email, then click “inspect” you will see this tracking image at the end of the message which will record when the email is opened: 

<img src="http://localhost:8080/api/v1.9/email/ab8c72eb-9083-4f51-9151-7d7fde051f30/inspiretec.com/7062c841-4554-4e1a-909f-41c61760d7a0/pixel.jpeg"> 

[block:api-header]
{
  "title": "Click Tracking"
}
[/block]
This is a manual task, clicks are not tracked unless you automatically add the redirect link in an Email Builder content block.  

Here is the format of the redirect URL you need to embed: 

http://CRM_URL.com/api/v1.12/email/clicked/{{uniqueId}}?sendingDomain=SENDING_DOMAIN&url=ACTUAL_URL_TO_REDIRECT_TO&token=ACCESS_TOKEN 

Here is a full example wrapped in an HTML anchor tag: 
[block:html]
{
  "html": "Click <a href=”http://CRM_URL.com/api/v1.12/email/clicked/{{uniqueId}}?sendingDomain=inspiretec.com&url=https://inspiretec.com&token=7062c841-4554-4e1a-909f-41c61760d7a0”>here</a> for more info. "
}
[/block]
Click <a href=”http://localhost:8080/api/v1.12/email/clicked/{{uniqueId}}?sendingDomain=inspiretec.com&url=https://inspiretec.com&token=7062c841-4554-4e1a-909f-41c61760d7a0”>here</a> for more info.