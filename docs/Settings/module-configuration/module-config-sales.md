---
title: Sales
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
  "title": "Enquiry Settings"
}
[/block]
### Index Settings

Control over which items appear in the list view.

Due Date Rag Status - a setting that defines when an issue moved from green to amber and amber to red RAG status. This setting is configured in hours. You can set these as a negative value to be before the due date if required.

This setting is shared between complaints, enquiries and tasks.

### Form Input Configuration

Area to define which fields are visible/hidden and mandatory on enquiries.


### Enquiry Stages

Used to manage stages on enquiries

  * Stages enabled - Yes will enable stages
  * Number of stages (between 3 - 10)  - set the number of stages
  * Stage x name  - name each stage 
[block:api-header]
{
  "title": "Quote Settings"
}
[/block]
### Quote List Configuration

Control over which items appear in the list view.

### New Quote Settings

Here you can choose options in each area of the quote manual input form. It is split into each component type and consists of up to 4 options per field.

  * Visible - choose if this field is visible or hidden
  * Mandatory - choose if this field is optional or mandatory
  * Dynamic - (only some fields) choose if this field is editable or calculated e.g. a field like Passenger Total can be editable or dynamically calculated by adding adults and children together.
  * Dropdown - (only some fields) choose if this field is freeform, or will use [Tag Manager](doc:tag-manager) or [Products](doc:products) depending on the field. Each field contains the instructions of which Group/Key to use e.g. to setup a Country dropdown, add a tag with a group of "ModuleConfigDropdown" and a key of "country", or will contain what the field name for use in [Products](doc:products) 

[block:api-header]
{
  "title": "Booking Settings"
}
[/block]
### Booking List Configuration

Control over which items appear in the list view.

### New Booking Settings

Here you can choose options in each area of the booking manual input form. It is split into each component type and consists of up to 4 options per field.

  * Visible - choose if this field is visible or hidden
  * Mandatory - choose if this field is optional or mandatory
  * Dynamic - (only some fields) choose if this field is editable or calculated e.g. a field like Passenger Total can be editable or dynamically calculated by adding adults and children together.
  * Dropdown - (only some fields) choose if this field is freeform, or will use [Tag Manager](doc:tag-manager) or [Products](doc:products) depending on the field. Each field contains the instructions of which Group/Key to use e.g. to setup a Country dropdown, add a tag with a group of "ModuleConfigDropdown" and a key of "country", or will contain what the field name for use in [Products](doc:products) 
[block:callout]
{
  "type": "success",
  "body": "It is usually best to keep your quote and booking configs largely in line, else you may find fields that are different between the same quote and booking. \n\nThe exception being with fields only available on one type, such as Receipts."
}
[/block]