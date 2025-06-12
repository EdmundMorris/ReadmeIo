---
title: Useful Info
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
  "title": "Web Enquiries"
}
[/block]
When sending web enquiries, it is usually better to use the Events endpoint rather than client or enquiries for a couple of reasons:
  * Events will allow the use of Issue Triggers, which trigger tasks/enquiries/complaints off events, giving the user flexibility over settings like who gets assigned the issue
  * The event endpoint contains client (visitor) and event information, including client de-duplication logic. This means only one request is needed to send enquiries (rather than doing a client lookup first) 
[block:api-header]
{
  "title": "Metrics"
}
[/block]
Metrics are used to power two areas of CRM, the Opportunity Report and Quote Conversion Scores.
 
These are populated on the client using inMarketRepeat and inMarketNew for the [Opportunity Report](doc:opportunity-report)  and opportunityScore for the Quote Conversion Scores on [Enquiries](doc:enquiries) 


[block:code]
{
  "codes": [
    {
      "code": "\"metrics\": {\n        \"inMarketRepeat\": {\n            \"name\": \"In Market Repeat\",\n            \"score\": 99.0,\n            \"enabled\": true\n        },\n        \"inMarketNew\": {\n            \"name\": \"In Market New\",\n            \"score\": 51.0,\n            \"enabled\": true\n        },\n        \"opportunityScore\": {\n            \"name\": \"opportunityScore\",\n            \"score\": 70,\n            \"displayScore\": \"2.45\",\n            \"enabled\": true\n        }\n    },\n ",
      "language": "json"
    }
  ]
}
[/block]