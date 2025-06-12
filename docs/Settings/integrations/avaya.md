---
title: Avaya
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
[block:callout]
{
  "type": "success",
  "body": "Our Avaya integration works by invoking a URL in a specific format. This means that it is not specific to Avaya and can be used with other telephony systems which can invoke a URL in a similar way."
}
[/block]

[block:callout]
{
  "type": "warning",
  "body": "Please note the URLs here have changed between v7.4 and v7.5 of CRM"
}
[/block]
Our integration with Avaya uses a simple URL invocation method. To use Avaya you will need to have Avaya OneX agent installed.

For it to work, the client needs to setup the following URLs in onex agent.

**Inbound**
``` https://<hostname>/#/clients?avaya=true&calltype=Inbound&dialedNr=Null&tel=%m ```

**Outbound**
``` https://<hostname>/#/clients?avaya=true&calltype=Outbound&dialedNr=Null&tel=%m ```

# Scenarios

## Inbound Single Match
The client view for this client is opened in a new tab
An inbound call event is added against the client history, complete with:
  * Call Destination
  * Date and Time
  * Consultant Name

## Inbound Multiple Match
Multiple clients are presented in the list client view
The user selects the correct client or creates a new client
Then an inbound call event is added against the client history, complete with:
  * Call Destination
  * Date and Time
  * Consultant Name

## Inbound No Match
User is presented with a tabbed view
  * Find client allows you to search for a client by ABTA or Name and add the phone number to their record
  * The new client creation dialogue allows creation of a new client, and either click 'create a client' or 'create a client record and enquiry'

Then an inbound call event is added against the client history, complete with:
  * Call Destination
  * Date and Time
  * Consultant Name

## Outbound Single Match
The client view for this client is opened in a new tab
An outbound call event is added against the client history, complete with:
  * Call Destination
  * Date and Time
  * Consultant Name

## Outbound Call Multiple Match
User is presented with the new client creation dialogue, and either clicks 'create a client' or 'create a client record and enquiry'
Then an outbound call event is added against the client history, complete with:
  * Call Destination
  * Date and Time
  * Consultant Name

## Outbound No Match
User is presented with a tabbed view
  * Find client allows you to search for a client by ABTA or Name and add the phone number to their record
  * The new client creation dialogue allows creation of a new client, and either click 'create a client' or 'create a client record and enquiry'

Then an outbound call event is added against the client history, complete with:
  * Call Destination
  * Date and Time
  * Consultant Name
[block:callout]
{
  "type": "info",
  "title": "Brand Restriction",
  "body": "If a client calls in, and they exist in CRM, but brand restrictions mean you cannot access them, the create new client dialogue would appear."
}
[/block]

[block:callout]
{
  "type": "warning",
  "title": "Number Adjustments",
  "body": "For Avaya to work, CRM does 2 processes on the number\n  * For all calls, CRM will strip anything after and including an @ character from the phone number\n  * For outbound calls, CRM will strip the 9 prefix number"
}
[/block]