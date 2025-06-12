---
title: Client View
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
        "https://files.readme.io/b8b89e4-CRM_-_Client_Record.jpg",
        "CRM - Client Record.jpg",
        3840,
        2160,
        "#dbc3cf"
      ],
      "caption": ""
    }
  ]
}
[/block]
A Client Record provides a singular view of the client including all their details, preferences, quotes, bookings, online events and more. 

There are 2 types of records in the Client module, Agent Records and Direct Records. 
 
**Agents **
Agents are those who buy your products in a B2B environment, they purchase your products and resell them to their clients.  The Agencies screen will display basic information on your agencies similarly to the clients screen. 

**Directs **
Directs are those who buy products in a B2C environment 


[block:api-header]
{
  "title": "Overview Tab"
}
[/block]
### Floating Bar

The floating bar on the left-hand side of the screen gives an overview of key details about the client/agent including
  * Name
  * Contact details
  * Agent only - password and ABTA
  * Stage - looks at the last action of the client and defines them as a lead, enquirer, quoter or booker
  * Creation date
  * Preferred brand
  * Latest booking
  * Latest quote
[block:callout]
{
  "type": "success",
  "body": "If the last event was an enquiry - then the client is an Enquirer\nIf the last event was a quote - then the client is a Quoter\nIf the last event was a booking - then the client is a Booker\nIf the client has none of these, they are a Lead",
  "title": "How we calculate \"stage\""
}
[/block]
The floating bar also have quick action buttons:
  * Phone - callto launch
  * Email - mailto launch
  * Enquiry launch
  * Task launch
  * Complaint launch
[block:callout]
{
  "type": "info",
  "body": "If an item of information is not on the client record, it will not appear in the bar"
}
[/block]
### Booking Widget

On each client record an overall summary of their last three bookings.

There are figures are displayed on this widget relating to directly to the client, which you can toggle between showing Total (all time) and Past Year (total for last 365 days).
  * Average revenue 
  * Total Revenue 
  * Total Bookings
  * Percentage Quotes to Bookings 

**Bookings**
This displays the last 3 bookings the client received including the following information
  * Booking Reference
  * Destination
  * Departing date  
  * Returning date
  * Price
  * Product
  * Booked By
 
If set in [Module Configuration](doc:module-configuration) and you do not have [Inspiretec Reservations](doc:inspiretec_reservations) added, you can create a booking directly from this widget.

### Quotes Widget

On each client record an overall summary of their last three quotes. 

At the top it will show average price, total (quote) price and total quotes, which you can toggle between showing Total (all time) and Past Year (total for last 365 days).

**Quotes**
This displays the last 3 quotes the client received including the following information 
  * Quote Reference 
  * Destination 
  * Departing date  
  * Returning date
  * Price
  * Product
  * Booked By

You can create a new quote directly from CRM by clicking 'New Quote' this will take you to the new quotes screen in [Inspiretec Reservations](doc:inspiretec_reservations)  populated with the client's details - this button can be toggled off by a super-admin

If set in [Module Configuration](doc:module-configuration) and you do not have [Inspiretec Reservations](doc:inspiretec_reservations) added, you can create a quote directly from this widget.
[block:callout]
{
  "type": "info",
  "title": "New Agents in Inspiretec Reservations",
  "body": "For Agents who are created in CRM but do not exist in Inspiretec Reservations, the \"New Quote\" button will not appear. These will need to be created in Inspiretec Reservations first, then their ID added to the Inspiretec Reservations ID field in CRM for the function to work."
}
[/block]
### Purchases Widget

On each client record an overall summary of their last purchases.

There are figures are displayed on this widget relating to directly to the client, there is a summary at the top of total spend by category

**Purchases**
This displays the client's purchases (with a view all) including the following information:
  * Date
  * Time
  * Product
  * Category
  * Qty
  * Price
  * Cost
  * Margin
  * Discount
  * Discount Reason
  * Notes
 

### Enquiries Widget

The enquiries widget displays the most recent enquiries made by a client.

The following information is displayed most recent enquiries - 
  * Due date 
  * Title (Click to open the Enquiries module) 
  * Category 
  * Assignee

You can also toggle between open/closed in the top right of the widget.

The enquiries widget allows you to open a new enquiry for a client from their record.

### Tasks Widget

The Tasks Widget displays a summary of the most recent tasks opened against the client including - 
  * Due date
  * Title (Click to open the task in the Tasks module) 
  * Type 
  * Assignee 

You can also toggle between open/closed in the top right of the widget.

You can open a task on a particular client from their record using the task widget. 

### Complaints Widget

The complaint widget displays the most recent complaints made by a client, this makes it quick and easy to identify when a client is a repeat complainer from their record. 

The following information is displayed most recent complaints - 
  * Due date 
  * Title (Click to open the complaint in the Complaints Module) 
  * Category 
  * Assignee

You can also toggle between open/closed in the top right of the widget.

The complaint widget allows you to open a complaint specific to that client from their record.

[block:api-header]
{
  "title": "Details"
}
[/block]
The Details tab captures all the current key information on clients. This is the first tab you will be presented with when you open a client record. 
[block:callout]
{
  "type": "info",
  "title": "With Inspiretec Reservations",
  "body": "If Inspiretec Reservations is integrated, then clicking save on a client will send these details to Inspiretec Reservations."
}
[/block]
Below list out all the information present on the Details tab. 

### Personal

**Name** 
The Client's name. This can be full name, or split into Title, First, Middle, Surname. There is also a Preferred Name field that will display on the sidebar when on a client record.

**DoB**
This will only be present on a direct client's record

**Gender**
This will only be present on a direct client's record

**Address**
The client’s address appears to the right of the above fields laid-out in UK format. There are two options when adding an address you can either add one manually or use our postcode lookup.

**Contact Numbers**
Multiple contact numbers can be held within a record and a preferred number can be set to primary. When adding a number you can add a type Home, Mobile, Office or Other and you can add a notes. For example 'Only call between 9am and 7pm'. 

**Contact Emails**
Multiple email addresses can be held in a client’s record with the ability to remove, edit and set as primary. Similarly to Contact Numbers you select a type Home, Office or Other and have the option to add a note. 

**Contact Fax Number**
Agent Records have a field for fax numbers as with other contact details multiple fax numbers can be held with the ability to edit, remove and set as primary. 

When contact details including address, phone number, email address and fax number are no longer being used by the client you can remove these. When these details are removed they are archived to the Previous client information section.  

### Other Information

**Managed by Business Manager**
A flag on the record to indicate this client is managed externally to the company.

**Dedicated / VIP Client**
A flag on the record to indicate a preferred/VIP/managed client/agent, this creates a banner at the top of the client record so users can see this is a different client type.

**Preferred Brand**
An agent's Preferred Brand is the brand which the client has made the most bookings with. This is calculated by the CRM. 

**Account Holder**
User assign to the client as their Account Holder.

**Reference**
The reference field will be populated with unique reference number which is generated by the CRM. 

**Record Created**
The date the record was created

**Passport Expiry**
This will also only be present on a direct client's record and will be populated from the 1st APIS form added to the record. Alternatively if there is no APIS form then DoB can be manually entered. 

**Last marketing contact**
The last time this client had an event which was related to marketing - such as email sent.

**Booking Anniversary**
Date 1 year from the most recent booking

**Inspiretec Reservations Reference**
This is the client reference in Inspiretec Reservations. This automatically populated and pulled from the API with Inspiretec Reservations.

**Vehicle Registration**
Vehicle Registrations belonging to that client

### Client Source

**Latest Client Source**
This is where you can add to the latest client source and sub-source, latest source in incremental so adds to the client sources. Usually this is powered by other parts of the system like web events or enquiries.

**Original Client Source**
This is where you can edit the original client source and sub-source, original source is the first source on the client in CRM, again usually this is powered by other parts of the system like web events or enquiries, but can be edited here.

### Client Status

**Deceased and Blacklist**
Markers for the client record, for the purpose of excluding in segmentation.

### Next of Kin

Fields to record next of kin details as below:
First Name 
Middle Name 
Last Name 
Relationship 
Phone Number

### Insurance Details 

Free form box for these details

### Previous client information

**Previous Email Address**
Here any email address removed from the details tabs will displayed. 

**Previous Phone Numbers**
Any Phone Numbers archived from the details tab will display here. 

**Previous Fax Numbers**
On an Agent Record here archived fax numbers will be displayed. 

**Previous Addresses**
When an address is removed from the details tab it automatically populates ‘Previous Address’ in the Further Info Tab
[block:callout]
{
  "type": "info",
  "body": "When any 'Previous' contact details are removed from the further info tab these will be removed permanently from the record."
}
[/block]
### Associated Brands
An Associated Brand is any brand which the client has booked with, this is calculated by the CRM. Online Preferred Brand a client may have multiple Associated Brands on their record. 

### Associated Clients
An associated client is any other client in the CRM who has a relationship with that client which you wish to link the their profiles
On an Agency record the following info is displayed on their associated clients - 
  * Name 
  * Primary Phone 
  * Primary Email 
  * Type 

On a Direct Record the following info will be displayed on their associated clients - 
  * Name 
  * Primary Phone 
  * Primary Email 
  * DoB
[block:api-header]
{
  "title": "Agent Specific Fields"
}
[/block]
**Group**
This field is the Agency group the client is part of in Inspiretec Reservations

**Payment Group**
This is the Payment Group the agent is associated with in Inspiretec Reservations. 

**Billing Type**
This field reflects what Billing Type the agency is associated with Inspiretec Reservations. 

**Commission**
This will display the Commission attached to the Agency in Inspiretec Reservations. 

**ABTA Number**
The agents ABTA number

**Consortia**
Agent records have a field to hold Consortia associated with that agency. 

**Agency Membership**
Agency Memberships consists of all the agencies memberships offered by the organisation which a client may belong to. 

[block:api-header]
{
  "title": "Preferences Tab"
}
[/block]
The Preferences tab is powered by the Tag Manager allowing the user to manage and set up their desired preferences. This tab allows you to add any preferences associated with that client including holidays types preferences and lifestyle preferences. 

If desired you can add multiple preferences by click the plus icon. You can also remove any tags that are no longer relevant by clicking the minus icon. 

Please see the Tag Manager section in Data for more information on setting up tags. 
[block:api-header]
{
  "title": "Marketing Tab"
}
[/block]
**Marketing Preferences**
In this section you can select the channels and brands the client wishes to receive marketing from.

This section can include brand level preferences or you can limit to overall organisation level preferences, a superadmin can change this setting.

The values for the channels on are configurable in the CRM 
[block:callout]
{
  "type": "success",
  "body": "An Inspiretec user can switch on/off organisation vs brand level preferences. You can choose to have one or the other or both."
}
[/block]
**Last Marketing Contact**
This date indicates the date any marketing material was last received. 
[block:api-header]
{
  "title": "Membership Tab"
}
[/block]
The Membership tab, similar to the Preferences tab, is powered by the Tag Manager allowing the user to manage and set up their desired membership. This tab allows you to add any membership details like frequent flyer numbers, loyalty levels etc

If desired you can add multiple preferences by click the plus icon. You can also remove any tags that are no longer relevant by clicking the minus icon. 

Please see the [Tag Manager](doc:tag-manager)  section in Data for more information on setting up tags. 
[block:api-header]
{
  "title": "Notes Tab"
}
[/block]
The Notes tab enables you to add notes against a client record with the ability to add attachments, make edits and delete notes. The following information is displayed in the Notes screen. 

  * Eye icon this indicates whether or not a note is marked as important 
  * Title 
  * Description 
  * Attachments to the note
  * Agent who logged the note
  * Logged at - Date and time the note was logged 
  * Valid until - Date entered that the note is valid until 

When you create a note there is an option to 'mark as important', when selected the title of the note will appear as a flag on the client record. 
[block:api-header]
{
  "title": "APIS Tab"
}
[/block]
The APIS tab holds all APIS forms you wish to add to the record. The 1st APIS form acts as a master record the client who's record your adding the APIS forms to should hold the information of the client whose record it is. 

APIS forms holds the following info 
  * First Name
  * Middle Names 
  * Last Name
  * DOB
  * Gender
  * Citezinship
  * Passport Number 
  * Passport Issue Location 
  * Passport Issue Date 
  * Passport Expiry Date 
  * Country of Residence
  * Destination Address US Only 

Details from the Master APIS form will populate the DoB and Passport Expiry fields on CRM record. 
[block:api-header]
{
  "title": "History Tab"
}
[/block]
The History tab displays an audit trail of changes made to a record and events on that client  in reverse chronological order. Initially a summary of key events will be shown, to view full history click ‘View All History’. This will display a history of both Record changes and events in chronological order 

**Record changes**

* Name 
* Gender
* Dob
* Deceased 
* Phone 
* Email
* Address 
* Next of kin 
* Preferences 

**Events**

* Bookings 
* Quotes 
* Online events 
* Automated emails 
* Dotmailer campaigns 
* Inbound / Outbound Calls - Including Date, Time, weather the call was Inbound or Outbound  
* Outlook emails - Including Date, Time, Sender, Recipient and Subject

[block:api-header]
{
  "title": "Actions Bar"
}
[/block]
The interactions dropdown to client view, with quick links to new quote, enquiry task and complaint

Client interactions dropdown also supports callto and emailto, using browser default functionality. This will trigger a callto or mailto to the clients primary phone number or email respectively.