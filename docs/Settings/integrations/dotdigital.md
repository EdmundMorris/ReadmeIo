---
title: Dotdigital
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
# Sync Contacts

## Account Setup

There are 4 fields required to link your Dotdigital account to CRM

* Name - an internal name for the setup (in case multiple accounts are required)
* Endpoint URL - that is found in Dotdigital - please ensure to use the full address starting with https\://
* Username - Dotdigital username
* Unsubscriber Sync - Enable unsubscriber sync (see unsubscribe section below)

## Setting up your Dotdigital intergation

Use this guide to set up your Dotdigital integration. 

[https://developer.dotdigital.com/docs/getting-started-with-the-api](https://developer.dotdigital.com/docs/getting-started-with-the-api)

[https://developer.dotdigital.com/docs/api-conventions](https://developer.dotdigital.com/docs/api-conventions)

1. Log into [https://login.dotdigital.com/login.aspx?](https://login.dotdigital.com/login.aspx?) 
2. Navigate to Settings area > Access > API Users 
3. Select New User option 
4. This will automatically populate an email address (Required for CRM) 
5. Input Description (Name appropriately) 
6. Complete and confirm password 
7. Status > Enabled 
8. Save 
9. Confirm your account appears on the API Users home page 

![](https://files.readme.io/1178709-small-Dotdigital_intergartion_page.png)

**CRM Configuration** 

1. Settings > Integration > Dotmailer > Configure 
2. Select Add Account 
3. Account Name – Populate any name (Name appropriately)
4. Endpoint - [https://r1-api.dotdigital.com](https://r1-api.dotdigital.com/) 
5. Username – this will be the email address generated from dotdigital 
6. Password – choose a password – same as the password created in dotdigital 
7. Submit 

![](https://files.readme.io/aa85f31-small-Configure_page.png)

**Segments**

1. Once you have pressed "submit" the account information will populate
2. Select Account Name from the dropdown 
3. Select ‘Add Segment’ 
4. Segment - Select Segment name from the dropdown 
5. List Name – Input an address book name 
6. Save Segment 
7. ‘Sync’ segment 

**DotDigital** 

1. Log back into dotdigital [https://login.dotdigital.com/login.aspx?](https://login.dotdigital.com/login.aspx?)
2. Select Contacts 
3. My Contacts 
4. Your address book will be displayed (this will initially show 0 contacts – issue with dotdigital) 
5. Select your Address book 
6. All of your Contact emails addresses will display (from you Segmentation results) 
7. When you navigate back to the ‘My Contacts’ page the number of Contacts will be displayed

## Linking Segments

Here is the area you chose which [Segmentation](doc:segmentation) segments to link to which Dotdigital address books.

### Setup

* Account selection - if you have multiple Dotdigital accounts you can chose which to use here
* Sync All - this will re-run the segments and re-sync the data with the Dotdigital address book
* Add Segment - here you can setup a new segment to address book
  * Segment select - select a segment to power the list
  * List name - this should be the same as the address book name in Dotdigital
  * List ID - this should be the same as the list ID in Dotdigital
  * Auto sync - this will automatically send the data to Dotdigital daily
  * Replace
    * if ticked - this will replace ALL data in the address book, wiping the old data - this is used for transnational style emails
    * if not ticked - this will add to the data in the address book, not wiping the old data - this is used for campaign style emails

### Management

The list view in segments allows a user to

* Sync - re-sync one segment
* Edit - change details setup as per the above setup section
* Delete

> 📘 Auto-Sync
>
> The exact time of the auto-sync is setup by Inspiretec and not configurable to the end user

## Synced Detail

* Email
* First name
* Last name
* Full name
* Account holder
* Preferred brand
* Title

# Unsubscribes

If Unsubscriber Sync is switched on, we will synchronise the overall unsubscibe list in Dotdigital to the CRM unsubscribes list.

When an unsubscribe happens in Dotdigital automatically receives them and we populate the unsubscribe list in CRM, found [here](doc:email-campaigns). We also upload CRM unsubscribes to Dotdigital unsubscribe list.

The email channel on the marketing preference tab on the [Client Record](doc:client-record) to automatically reflect the unsubscribed status.

> 🚧
>
> We do not advise syncing unsubscribes if you're using more than one Dotdigital account, as the unsubscribe will sync between all accounts - hitting the API limit quickly.
