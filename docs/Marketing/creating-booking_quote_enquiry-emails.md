---
title: Creating Booking/Quote/Enquiry Emails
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
Creating booking or quote or enquiry emails can be done in CRM but need a few extra steps than a normal email.

By normal email, we mean something like a marketing email - which will send one email per client (or per event) and include client details in the variables. 

The reason booking/quote/enquiry emails are a little more complex is that we need to account for a client having multiple of each.

For example, if you set up an email to send to a client without following these steps and include booking details in the [Email Builder](doc:email-builder), then the booking detail will which populates the variable will be from the last booking, which may not be the booking you are looking for.
[block:api-header]
{
  "title": "Step 1"
}
[/block]

[block:callout]
{
  "type": "info",
  "body": "This guide assumes your [Email Settings](doc:emails-settings) are already set up and that you're using CRM to send emails, not an integrated email system."
}
[/block]
In [Segmentation](doc:segmentation) setup the segment you wish to use. 

Go to Segment Settings, then choose "Save email fields"

Here choose the option based on what you want to send - e.g. if you want to send a booking confirmation email, then select "Client and Booking fields".
[block:api-header]
{
  "title": "Step 2"
}
[/block]
Setup an [Email Template](doc:email-templates) as normal
[block:api-header]
{
  "title": "Step 3"
}
[/block]
Setup an [Email Builder](doc:email-builder) as normal with the exception of "Field placeholders" which should line up with what you have done in step 1 (Above) - e.g. if you want to send a booking confirmation email, then select "Client and Booking fields".
[block:api-header]
{
  "title": "Step 4"
}
[/block]
Setup an [Email Campaigns](doc:email-campaigns) as normal with the exception of "Number of emails to send". This defines whether the system will send one per booking/quote/enquiry or one per client. If you want to send a booking confirmation email for each booking, then select "one per booking/quote/enquiry" in this dropdown.
[block:callout]
{
  "type": "info",
  "body": "If using \"Trigger emails with events\"  then we would expect the variables to always use the latest detail. Since they do not use segments this guide is not relevant for this style of email."
}
[/block]

[block:api-header]
{
  "title": "Step 5"
}
[/block]
Activate campaign