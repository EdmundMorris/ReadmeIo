---
title: Brands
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
        "https://files.readme.io/14cd8d3-Settings_-_Brands.jpg",
        "Settings - Brands.jpg",
        3840,
        2160,
        "#ddbec5"
      ],
      "caption": "",
      "sizing": "full"
    }
  ]
}
[/block]
Our sub-module Brands allows you to create a brand in CRM and attach one to many "products" to them. Products are fields on bookings/quotes which can either be set via those in CRM or via Inspiretec Reservation products. 

To create a brand you define the title, assign a colour to the brand using our colour picker. You can then attach products to your brand, you just click on the brand to highlight it then click on the products you want to attach.

Once you have set up your brands each client record will be outlined with the colour of their preferred brand.

This page will also display Brand IDs, these are needed when using the [CSV Importer](doc:csv-importer) 
[block:callout]
{
  "type": "info",
  "body": "To get the products to appear, a booking or quote with that product on must exist in CRM"
}
[/block]
Brands are populated on clients using the following logic:

WHEN a client has more bookings with brand X than brand Y
THEN preferred brand as X

WHEN a client has the same number of bookings with brand X as brand Y
AND the most recent booking for brand X is more recent than that of brand Y
THEN preferred brand as X

WHEN a client has no bookings
AND has more quotes or enquiries of Brand X than Brand Y
THEN preferred brand as X

WHEN a client has the same number of enquiries and quotes with brand X as brand Y
AND the most recent enquiry or quote for brand X is more recent than that of brand Y
THEN preferred brand as X

WHEN a client has bookings OR quotes OR enquiries 
THEN associated brands reflect the brands of the bookings, quotes and enquiries

Brand calculation triggers on
  * Integration booking import
  * Client/booking/quote CSV import
  * Client Merge
[block:api-header]
{
  "title": "Source Code by Brand"
}
[/block]
You have the ability to link a source code to a brand in the Brands screen. You can click the cog to edit a brand and select which source codes are applicable to it. 

This means that on a client or enquiry screen, then a brand is attached to the client/enquiry, then a user can only select from sources linked to that brand.