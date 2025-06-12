---
title: Duplicate Clients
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
The Duplicate Clients module allows you to manage the content of your clients. It gives you possible merger suggestions, such as if the same user had searched through your site on desktop and mobile, and then gives you the similarity score of merging these entities as the same client. You can also view previous merges.

Filters are available to search by suggested merges and previous merges by clicking on the ‘Possible merges’ button in the top right corner of the white toolbar. There is also the facility to display 10,25,50 or 100 per page.

Custom merge allows you to input two ID’s from clients you want to compare. It then produces a new page called Conflicts. Here a similarity score is displayed from analysing the user’s events where 0 shows no similarity and 100 shows a perfect match. You can then click on the clients to display a clear list of events. There is also the option to hide perfect matches which can be done by clicking on the radio button. Merge similarity scores are based on on recorded data of client events.

## Similarity Score

This is how the similarity score works in the duplication screens.

For each property on the client, there is a row with a left column (the value only on client A), a common column (values shared by both client A and B) and a right column (values only on client B). For example, two clients each with a unique and a shared email address would end up as:
[block:parameters]
{
  "data": {
    "h-0": "Left",
    "h-1": "Common",
    "h-2": "Right",
    "0-0": "a@example.com",
    "0-1": "shared@example.com",
    "0-2": "b@example.com"
  },
  "cols": 3,
  "rows": 1
}
[/block]
Each of these rows also has a 'similarity' score, which is simply 1 if both the left and right columns are empty, or 0 if they are not. For example:
[block:parameters]
{
  "data": {
    "h-0": "Field",
    "h-1": "Left",
    "h-2": "Common",
    "h-3": "Right",
    "h-4": "Score",
    "0-0": "Email address",
    "0-1": "a@example.com",
    "0-2": "shared@example.com",
    "0-3": "b@example.com",
    "0-4": "0",
    "1-0": "Telephone",
    "1-2": "03300432731",
    "1-4": "1",
    "2-0": "Address",
    "2-1": "123 Fakestreet",
    "2-3": "123 Fakestreet",
    "2-4": "0"
  },
  "cols": 5,
  "rows": 3
}
[/block]

The overall similarity score is then the mean average of each row's score.

We add a row for each of the following properties on the client:
- name
- title
- dateOfBirth
- gender
- envelope
- salutation
- postal addresses
- email addresses
- phone numbers
- fax numbers
- assignees
- custom fields (tl client ref., crm ref., etc.)
- group (agent vs direct)

## What happens during a merge

  * UI passes:
    * Merged client as JSON
       * Client A ID
       * Client B ID
  * A new Client is created
  * For Client A and the Client B the following is the done:
    * The following from the 'old' client are moved to the 'new' client
       * Quotes
       * Bookings
       * Tasks
       * Complaints
       * Enquiries
       * Notes
    * The following client details are merged from the 'old' client to the 'new' one:
       * Client Marketing Preferences
       * Client Membership Types 
    * For each event on the 'old' client a new one is created in the 'new' client
       * The event has an additional 'previous client id' field on it.
       * The old event is deleted 
       * NB:  This is a bit odd, but I think it is done this way as the client Id on an event is immutable (in the code at least, at a DB level it may be different)
  * A 'merge' event is created in the 'new' client, detailing the old clients.
  * The 'old' clients are deleted
  * A record of the merger is kept detailing:
    * New client 
    * Old clients (in full so they can be restored)
    * Merged Date
    * Reverted Date
    * Previously Merged date
 
[block:callout]
{
  "type": "warning",
  "body": "If a field exists on one client, but doesn't or is empty on the other client. These fields will be carried over. \nIf you are merging a Direct to an Agent (or vice versa) then some fields will be present on the new client but not visible (e.g. if an agent has an ABTA, this will carry over to the Direct client).\nTo prevent issues please make sure the data on both clients is clean as best as possible."
}
[/block]

[block:callout]
{
  "type": "danger",
  "body": "Rollback can only be one level deep. So if you merge A -> B -> C then you can't get back to having the correct Quotes/Bookings/Tasks/Complaints/Enquiries/Notes on A"
}
[/block]
## Sanitise Function
Clicking Sanitise will remove any potential merges from the list which are no longer applicable. E.g. if one of the clients has been deleted or edited so it's no longer a match.

The sanitiser status button can be clicked to check if the sanitiser is still running.