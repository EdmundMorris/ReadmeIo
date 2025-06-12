---
title: Custom Reports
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
This module allows the user to set up custom reports in the application which cover the major data areas:

  * Clients
  * Quotes
  * Bookings
  * Tasks
  * Enquiries
  * Complaints 
  * Supplier Payments
  * Booking Receipt
  * Booking Component
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/f0159ad-custom_reports.png",
        "custom reports.png",
        1899,
        932,
        "#e7ebee"
      ],
      "caption": "Custom Reports Interface"
    }
  ]
}
[/block]

[block:callout]
{
  "type": "success",
  "title": "Report Data",
  "body": "The report fields and dimensions are formed from the data which exists in your instance. If there is no data for that field/dimension then the option will not exist in the selects."
}
[/block]

[block:api-header]
{
  "title": "Setting up a report"
}
[/block]
A report can only be set up for one data type currently, so the first thing to do is select a report type (booking, client etc).

### Report fields

Once you have selected a type, report fields will be available to select. Report fields determine what is output in the table, so if you select 4 fields here, the data for those 4 fields will appear on the output.

### Dimensions

Dimensions are the variables used to query the data. You can add a number of these which will filter the data output in the table.

These dimensions can be a number of different types:
  * String/text - this will appear as a dropdown with a multi-select of all the values available in the database. This can be data like booking status or creator
  * IDs - these will be an input box. This can be something like booking reference
  * Dates - these will appear as a to/from range. This can be something like due date, travel date etc

You can select all items in a dimension by clicking "All".
[block:callout]
{
  "type": "success",
  "body": "Dimensions all act as AND queries, so the more dimensions you put in, the less data you're likely to get back."
}
[/block]

[block:api-header]
{
  "title": "Generate and export reports"
}
[/block]
Once you have set up a report, you can click Generate Report to output the data.

The output will display the total number of results and results per page.

You can export these by selecting Export, which will output them as CSV.

For certain values, like references, you can click them to go through to the relevant CRM area.
[block:api-header]
{
  "title": "Saved and favourite reports"
}
[/block]
If you want to keep a report setup and use it again, click the save button, type in a name and click save again.

This report will now appear in the left-hand menu.

When you select a report, it will automatically re-run, and if you want to change the report you can either edit it and click save, or you can click the ... (meatball) menu on the right side of the page and save as a new report.
[block:callout]
{
  "type": "info",
  "body": "Saving a report does not save the data in the report, it saves the query and will re-run the query when you open the report again."
}
[/block]
### Report list

If you save a report it will appear in the left-hand menu. These reports are searchable by name and will open if clicked.

You can click the ... menu and here you have the option to favourite (so it will appear at the top of the list) or delete the report,
[block:callout]
{
  "type": "info",
  "body": "Reports are shared across all users currently, so any saved reports are visible by all users of the system who can access the module."
}
[/block]

[block:api-header]
{
  "title": "Special Report Dimensions"
}
[/block]
In a few different reports, we have included special dimensions which calculate certain values for the user. Here we will explain some of these dimensions

  * Client Due Amount - the amount due to pay by a client
  * Client Due Non Zero - a filter to find bookings where the due amount is above or below zero
  * Client Due Date - a date filter for when the client payment is due
  * Supplier Balance Due Non Zero - a filter to find booking components where the supplier due amount is above or below zero
  * Supplier Due Non Zero - a filter to find bookings where the supplier due amount is above or below zero
  * Supplier Due Date - a date filter for when the supplier payment is due