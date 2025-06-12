---
title: Email Settings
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
        "https://files.readme.io/ac7c229-Settings_-_Email_Settings.jpg",
        "Settings - Email Settings.jpg",
        3840,
        2160,
        "#c2aab7"
      ],
      "caption": "",
      "sizing": "full"
    }
  ]
}
[/block]
Here you can add/edit/delete configs used to send emails from. This is used in the emails module.
Here you can configure:
  * Name - name of the email config.
  * Quiet days - limit how often a visitor will receive emails, so if set to 3, the user will not receive any emails for 3 days after one is sent. Use 0 for no limit. 
  * Tracking server - leave blank to disable tracking, but this is usually the CRM domain like https://live-crm-cutomer.inspiretec.com (no trailing slash)
  * Sending domains - domains to send emails from (e.g. eysys.com).
  * Transport type - sending service to send emails. Transport type then affects which of the following options can be configured.

Account settings for SMTP:
  * SMTP host
  * SMTP port
  * SMTP username
  * SMTP password
  * Encryption

Account settings for Mandrill:
  * Host
  * Port
  * Mandrill username
  * Mandrill password

Account settings for Mailchimp:
  * API key
  * List name
  * Permission reminder text
  * Allow subscribers to choose the format of emails that they receive (html/plain text)
  * Company name
  * Company address
  * Telephone number (optional)
  * From name
  * From address
  * Subject
  * Language