---
title: Products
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
        "https://files.readme.io/b948897-Data_-_Products.jpg",
        "Data - Products.jpg",
        3840,
        2160,
        "#c1a9b6"
      ],
      "caption": ""
    }
  ]
}
[/block]
Products is the module built to upload and store catalogues to use across CRM modules.
[block:api-header]
{
  "title": "Using Product Catalogues"
}
[/block]
In CRM, Products are used to define fields in [Create / Edit Quote](doc:create-edit-quote) and [Create / Edit Booking](doc:create-edit-booking). This performs a similar function to [Tag Manager](doc:tag-manager)  but is used where there are either too many values to manage as a Tag or if the field has two linked values - for example, airport name and airport code or room name and room code.

In [Module Configuration](doc:module-configuration), certain fields can be set up dropdowns. Next to the item, it will say if it is set up in [Tag Manager](doc:tag-manager) or as product catalogues as below:
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/a9fa22f-Screenshot_2021-07-28_114705.png",
        "Screenshot 2021-07-28 114705.png",
        1202,
        173,
        "#f9f9f9"
      ],
      "caption": "Module Config Product Note"
    }
  ]
}
[/block]
The name of the column in the CSV must exactly match the word shown in the description eg. productName
[block:api-header]
{
  "title": "Import Products"
}
[/block]
Once you have navigated to the Products module, you will see a sidebar listing all existing catalogues. To upload a new catalogue click the green button ‘Import Products’. This will display a modal for the user to name and choose the catalogue to import.

To modify the format of the fields that are uploaded to CRM, check the tickbox ‘Configure the fields for import’. A list of all the fields within the catalogue will display with options to change the data type for each field. Each field has the option to set the data type to the following:

  * String
  * Date
  * Double
  * Long
  * Price

If there are multiple values within a field a user can tick a checkbox ‘Has multiple values’ next to the field name.


[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/e54d5a9-Data_File_Settings.jpg",
        "Data File Settings.jpg",
        588,
        636,
        "#faf8f8"
      ]
    }
  ]
}
[/block]
Individual websites may need the correct setup of the above to work correctly, this needs to be configured on a per deployment basis.

[block:api-header]
{
  "title": "Edit/Delete Catalogue"
}
[/block]
To edit or delete an existing catalogue, click the cog icon next to the catalogue name on the Products splash screen. This will display options to edit or delete the catalogue highlighted.