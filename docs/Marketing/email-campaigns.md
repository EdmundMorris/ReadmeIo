---
title: Email Campaigns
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
        "https://files.readme.io/03bc7f9-Marketing_-_Email_Campaigns.jpg",
        "Marketing - Email Campaigns.jpg",
        3840,
        2160,
        "#deccbd"
      ],
      "caption": ""
    }
  ]
}
[/block]
Once you have your emails within the [Email Builder](doc:email-builder) you can then use Email Campaigns to send these to your customers.
Email Campaigns allows you to create email blasts, or email campaigns, as well as to schedule emails.


To create a new email campaign you can select to create a campaign in the top right corner.

[block:api-header]
{
  "title": "Create campaign"
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/10d791c-Marketing_-_Email_Campaign_Create_Email_Campaign.jpg",
        "Marketing - Email Campaign Create Email Campaign.jpg",
        3840,
        2160,
        "#dbc2cf"
      ],
      "caption": ""
    }
  ]
}
[/block]
  * Campaign name - the name given to the campaign, which will be shown within the Email Campaigns page.
  * Campaign Schedules - to add a new schedule to a campaign, click the blue box with the white plus sign. This displays a pop up called New Schedule. The information required for this form is:
      * Schedule name - name of the config.
      * Email - select the email from [Email Builder](doc:email-builder) you wish to assign to a campaign.

### Schedule information 

Here you choose between two types of email campaign

#### Email Client Segment
This is a campaign in which you choose a [Segmentation](doc:segment) of users that will be used to construct the mailing list - this will mean each client in that segment will get an email unless they are unsubscribed or in quiet time.

You also set the frequency of the campaign, so if it's once or repeats, when it will start and when it will end.

#### Trigger emails with events
When clicked, it will display a facility to input the type of event or criteria of the event. There is a list of events that can trigger an email to be sent, such as selecting when content has been viewed. Events vary per system but some examples can be found in [event-api-introduction](doc:events).


[block:api-header]
{
  "title": "Email Campaign View"
}
[/block]
The Email campaigns display page gives data on the open rate of the email you have sent, and the click rate of the content within the email. This information is given next to the email blast or email campaign. It is shown within a progress bar as is a percentage amount displayed. 

You can filter campaigns by inputting a name and you can choose what campaign type to show; Imported or CRM sent. There are also highlighted radio buttons that show the active status of your campaigns. 

Upon clicking a campaign/blast, more detailed information can be viewed. You can visually see an overview of each campaign/blast, showing features such as:
  * Successful - the number of people who successfully received your email.
  * Failed - the number of emails that failed.
  * Unsubscribed - the number of emails that got unsubscribed.
  * Bounced - the number of emails that didn’t send to valid email addresses.
  * Blocked - the number of emails that were blocked.
  * Quiet - the number of emails that were not sent due to the recipient being in “quiet time” from a previous email blast. 

The graph displays a timeline of each overview attribute. You can click on an individual attribute to view each separately or click total to view all attributes in one display. It also displays the most popular times customers are opening emails, therefore allowing you to set a time that is more popular.
[block:callout]
{
  "type": "info",
  "body": "If an external email integration is enabled, we can also display on this graph stats from that system"
}
[/block]

[block:api-header]
{
  "title": "Email reports"
}
[/block]
Two email reports exist which can be set up on a per organisation basis.

### Recipient email
A list of active campaigns - Per campaign, a list of email recipients 


[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/83708b9-Recipient_report.png",
        "Recipient report.png",
        711,
        256,
        "#9cafb8"
      ],
      "caption": "Recipient email"
    }
  ]
}
[/block]
### Campaign status email
A daily email which lists all campaigns and the sent/opened/clicked rates
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/de0f224-Campaign_report.png",
        "Campaign report.png",
        714,
        217,
        "#96abb3"
      ],
      "caption": "Campaign status email"
    }
  ]
}
[/block]