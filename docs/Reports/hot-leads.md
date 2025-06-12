---
title: Hot Leads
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
Reports on visitors nearing the end of the booking cycle, within the buying stage of ‘Buying’. Hot leads can help your company with power direct marketing, allowing call teams to gain information on intelligent leads and recommendations. Our engine works by analysing booked customers from training, and looking into visitors interaction behaviour. It aims to show those visitors who are within 48 hours of booking/buying your product or service.
[block:api-header]
{
  "title": "Filtering Hot Leads"
}
[/block]
You can filter hot leads by many different filters. You can filter by date by clicking the date field in the top left of the white toolbar within the hot leads display. You can then click and select a date for which you want to view hot leads on. You can also filter the hot leads by labelled or unlabelled, or all. This can be done by clicking on the ‘Show all Hot Leads’ drop down list, and then clicking on the filter you wish to view. 

You can also filter the amount of results shown within a page by clicking the drop down and selecting; 10,25, or 50. Also, you can choose whether or not you see recommendations by clicking on the ‘See recommendations’ to toggle this being on or off.
[block:api-header]
{
  "title": "Download CSV"
}
[/block]
You can download a CSV of all hotleads for a particular day by clicking the Download CSV button. These can then be used externally as needed.
[block:api-header]
{
  "title": "Edit Configs"
}
[/block]
To edit the configurations, click the settings icon displayed in the top right corner.

### Types present on visitors
Filling in one or more Types and Contexts here will do the following:
  * When an event of Type x and Context x appear on a visitor during the day, Holistic will automatically categorise that person as a Hot Lead
  * Adding multiple Types and Contexts will use OR

### Types specifically not present on visitors
Filling in one or more Types and Contexts here will do the following:
  * When an event of Type x and Context x are present on a Visitor, Holistic will never categorise that person as a Hot Lead
  * Adding multiple Types and Contexts will use OR

### Positive label
This specifies which event type will be used as the positive training example for the Hot Leads engine. This is usually a Booking or Conversion event.

### Require tags
This specifies whether the Hot Leads engine will take into account events without tags, or not.