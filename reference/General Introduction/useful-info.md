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
## Web Enquiries

When sending web enquiries, it is usually better to use the Events endpoint rather than client or enquiries for a couple of reasons:

* Events will allow the use of Issue Triggers, which trigger tasks/enquiries/complaints off events, giving the user flexibility over settings like who gets assigned the issue
* The event endpoint contains client (visitor) and event information, including client de-duplication logic. This means only one request is needed to send enquiries (rather than doing a client lookup first) 

## Metrics

Metrics are used to power two areas of CRM, the Opportunity Report and Quote Conversion Scores.

These are populated on the client using inMarketRepeat and inMarketNew for the [Opportunity Report](doc:opportunity-report)  and opportunityScore for the Quote Conversion Scores on [Enquiries](doc:enquiries) 

```json
"metrics": {
        "inMarketRepeat": {
            "name": "In Market Repeat",
            "score": 99.0,
            "enabled": true
        },
        "inMarketNew": {
            "name": "In Market New",
            "score": 51.0,
            "enabled": true
        },
        "opportunityScore": {
            "name": "opportunityScore",
            "score": 70,
            "displayScore": "2.45",
            "enabled": true
        }
    },
```
