---
title: Inspiretec Reservations
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
Inspiretec CRM and Inspiretec Reservations are integrated in a near real-time fashion.

## Inspiretec Reservations -> Inspiretec CRM

When each of the following happens, the ID of that item is added to a queue in Inspiretec CRM, then Inspiretec CRM will pull this detail through the Inspiretec Reservations API.

- Client is create/updated
- Quote is created/updated
- Booking is created/updated

## Inspiretec CRM -> Inspiretec Reservations

### via Enquiry screen clicking New Quote

When New Quote is clicked from the enquiry screen, then we use the Inspiretec Reservations API to either create clients with no Inspiretec Reservations ID in Inspiretec CRM, or update them with latest details.

We can also carry over other items in the New Quote URL such as

- ExtAbta={{reference}} - Inspiretec Reservations ID
- EnquiryID={{enquiry}} - CRM Enquiry ID
- MembershipNumber={{friendlyId}} - passes CRM client ID to populated MembershipNumber field in Inspiretec Reservations 
- MasterCountry={{masterCountry}} - passes CRM enquiry Master Country to the same field on a Inspiretec Reservations Quote
- BookingSource={{latestSource}} - passes CRM client latest source to the source field on an Inspiretec Reservations Quote
- SubSource={{latestSubSource}} - passes CRM client latest sub-source to the sub-source field on a Inspiretec Reservations Quote
- Prod={{productCode}} - if using a function which pre-selects Inspiretec Reservations product **not currently usable**
- BypassType={{bypassType}} - Y/N to bypass product screen **not currently usable**

### via Client create/update

When save is clicked from the client screen, then we use the Inspiretec Reservations API to either create clients with no Inspiretec Reservations ID in CRM, or update them with latest details.

## Data used between systems

### Clients

#### Client data from Inspiretec Reservations

| Name                      | Description                                                                |
| ------------------------- | -------------------------------------------------------------------------- |
| ID                        | The ABTA reference of the agency                                           |
| Status                    | The status of client (direct or agent)                                     |
| FirstName                 | The first name of the agent                                                |
| LastName                  | The last name of the agent, also used for agency name                      |
| Title                     | The title of the agent                                                     |
| ConcatenatdName           | The concatenated name of the agent                                         |
| Add1                      | Address line 1 of the agent                                                |
| Add2                      | Address line 2 of the agent                                                |
| Add3                      | Address line 3 of the agent                                                |
| TownCity                  | Town or City of the agent                                                  |
| County                    | County of the agent                                                        |
| Country                   | Country of the agent                                                       |
| PostCode                  | Post code of the agent                                                     |
| Commission1               | Commission 1 value                                                         |
| Commission2               | Commission 2 value                                                         |
| CommType                  | Allowed values:0 / 1                                                       |
| DateCreated               | The date the agency record was created                                     |
| Salutation                |                                                                            |
| BillingType               | Billing Type; e.g. Self Billing, Non Self Billing                          |
| Password                  | The password for this agency                                               |
| ADDHOUSENAME              |                                                                            |
| AGENCYABTA                |                                                                            |
| Envelope                  |                                                                            |
| AgencyGroupName           |                                                                            |
| AgencyPaymentGroupName    |                                                                            |
| Gender                    | Gender of the agent, m or f                                                |
| MiddleName                |                                                                            |
| NoMiddleName              |                                                                            |
| LastUpdated               | The date and time of the last update to the client record                  |
| Blacklisted               | Flag to denote whether the client is blacklisted                           |
| Deceased                  | Flag to denote whether the client is deceased                              |
| ContactDetailsLastUpdated | The date when the client contact details were last updated                 |
| ContactId                 | The ID of the contact element                                              |
| FormalDescription         | Pre-defined description of the contact element                             |
| TelephoneNumber           | The data for the contact element                                           |
| Default                   | true if the contact is the default contact for this agent, otherwise false |

#### Client data sent to Inspiretec Reservations

- Status
- Gender
- Date Created
- Abta (if agent)
- Last updated
- Contact details last updated
- Name
- Address
  - The address detail sent is the primary, if no primary otherwise it gets the first active one
- Contact details
  - All active phone numbers are sent
  - All active email addresses are sent
- Inspiretec Reservations client ref (used to create new or update existing only)
- blacklisted
- deceased
- Commission (on agent)
- CRM Client ID - this is a config item and not set by default as it will send to the Reservations ExternalClientId field

### Quotes

Quote data is imported from Reservations once a quote is made or edited. We bring over most key detail and most components, but some of the more specific detail may not be brought over.

> 👍 From v7.2.1
> 
> When a new quote is being imported from Reservations, and the quote has an Enquiry Id reference and no client, then add the client from the Quote to the Enquiry

### Bookings

Booking data is imported from Reservations once a bookingis made or edited. We bring over most key detail and most components, but some of the more specific detail may not be brought over.

### Receipts

Receipt data is imported from Reservations once the receipt is added to a booking.

### Passengers

We import passenger and passport details onto bookings.

### Suppliers

CRM will create a supplier record when a booking is imported from Reservations. The supplier record will contain basic supplier detail from Reservations.

### Branches

CRM will create a branch record if branches are used in Reservations.

## Setup

To setup the integration, Inspiretec need to enable the queue, and an Inspiretec user needs to setup

- Reservations URL 
- Reservations New Quote URL 
- Reservations View Quote URL 
- Reservations View Booking URL 
- Reservations Database 
- Reservations IP

We have two additional options available during set up.

1. The option to create client from lead passenger in Reservations. This would be set if you use CRM and bring bookings in from an Agencies Reservations. This will create your client on the booking or quote record instead of the agency.
2. Use direct quote creation. This option allows CRM to pass through more information from the enquiry to the quote in Reservations. It is available for any customers who have a relatively small number of products that are all in the same currency. 

### Setup Considerations

- We support either net or gross margin as the profit figure, which needs to be decided before we bring in data from Inspiretec Reservations.
- If using Source/Sub-source or Mastercountry in both CRM and Reservations, these lists should be set up consistently in both
- Users should come over in the Reservations import, so its best to change these users to correct details, rather than creating new. You can upload these using the [CSV Importer](doc:clients-quotes-bookings-importer)

## Mass Export of Data from CRM to Inspiretec Reservations

This function allows you to mass export data from CRM to Reservations.

The data exported follows the same logic as the main integration as documented in the sections above.

In this screen you can select:

- Batch type - the data type to export - currently only Clients
- Dimension - the data range to export - currently only Last Modified Date
- Start date - inclusive of the start date
- End date 

Once you sync the process will start with stats shown in the table at the bottom of the page. The table only shows the last data ran, so if you re-sync it will show only the report from that data sync.

> 🚧 
> 
> Data syncs are not reversable

## Inspiretec Reservations Exclusions

### Deleting clients

If you receive a request to delete a clients data from your systems, and use Inspiretec Reservations in conjunction with CRM, you will need to delete your client in both Inspiretec Reservations and CRM. 

Please log a request with the support desk who will be able to delete the client from both systems for you.

### Creating agents in CRM

Currently, Agents must be created in Inspiretec Reservations first, if you create them in CRM first, CRM will assume they are direct clients.

This is due to the extent of information usually setup on agents such as commission groups, consortia, credit limits etc.

### Household names

Inspiretec Reservations includes a House Name in the ClientManagement API (ADDHOUSENAME).  Currently CRM does not support this.  

We will take the house name from Inspiretec Reservations and based on some rules, add this to the current address fields in CRM.  We will then send the address back to Inspiretec Reservations when we back the call to update the client with the newly formatted address and with the house name as a blank field so it is cleared in Inspiretec Reservations.

### Database copies and multiple databases

CRM and Reservations are two independent databases which are synced using API.

CRM does not support multiple Reservations databases.

If the data in the Reservations database is changed significantly, for example, if a Live database is copied back to override a UAT datatase, then CRM data will be out of sync and errors will likely happen. For instance, Reservations generates booking IDs when a booking is made, but that ID may have existed before in overridden data, and CRM will keep the information from the old data.

## Actions

If enabled in [Super Admin](doc:super-admin) you can view Reservations actions in CRM. 

This will use the Reservations API to consume all actions on a booking, and create a read only version of that Action in CRM. 

From the [Tasks](doc:tasks) view you will be able navigate to the Action in Reservations. If you complete the action in Reservations then that will close the task in CRM.

When an action in Reservations is assigned to a department and that action is then imported to CRM:

- An action is created against a booking and assigned to a department e.g. Reservations 
- The action is imported to CRM and a task is created 
- A single deactivated user will be created for the department called the department name, e.g. Reservations 
- The single user created is assigned to the task created from the action as the assignee
- The task created from the action is attached to the booking 
- If you click on the assignee, e.g. Reservations this will take you to the task list showing all the tasks for that assignee 
- If you wish to be able to search the task module by the user-created for the department – e.g. Reservations you will need to activate the user