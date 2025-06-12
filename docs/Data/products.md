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
![3840](https://files.readme.io/b948897-Data_-_Products.jpg "Data - Products.jpg")

Products is the module built to upload and store catalogues to use across Holistic modules.

## Upload new catalogue

Once you have navigated to the Products module, you will see a sidebar listing all existing catalogues. To upload a new catalogue click the green button ‘Import products’. This will display a modal for the user to name and choose the catalogue to import.

To modify the format of the fields that are uploaded to Holistic, check the tickbox ‘Configure the fields for import’. A list of all the fields within the catalogue will display with options to change the data type for each field. Each field has the option to set the data type to the following:

* String
* Date
* Double
* Long
* Price

If there are multiple values within a field (e.g for cruise itineraries that have multiple destinations) a user can tick a checkbox ‘Has multiple values’ next to the field name.

Individual websites may need the correct setup of the above to work correctly, this needs to be configured on a per deployment basis.

A number of CSV column names need to be present for certain modules in Holistic to use, these are as follows:

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Field Name
      </th>

      <th>
        Description
      </th>

      <th>
        Modules Used
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Name or Title
      </td>

      <td>
        Name of the product
      </td>

      <td>
        Pagesets - to form page names
      </td>
    </tr>

    <tr>
      <td>
        Type
      </td>

      <td>
        Product type
      </td>

      <td>
        Not currently used
      </td>
    </tr>

    <tr>
      <td>
        Supplier
      </td>

      <td>
        Product supplier
      </td>

      <td>
        Not currently used
      </td>
    </tr>

    <tr>
      <td>
        Reference No
      </td>

      <td>
        UID
      </td>

      <td>
        Not currently used
      </td>
    </tr>

    <tr>
      <td>
        MonetaryValue or Price
      </td>

      <td>
        Price of the product in the currencies lowest denomination e.g. pence or cents
      </td>

      <td>
        Ad Builder - as the filter when “group” is defined
      </td>
    </tr>

    <tr>
      <td>
        Make\
        Model\
        Varient\
        Colour\
        Mileage\
        Price\
        DisplayURL\
        FinalURL
      </td>

      <td>
        Car fields
      </td>

      <td>
        Auto Ad Builder
      </td>
    </tr>
  </tbody>
</Table>

## Edit/Delete Catalogue

To edit or delete an existing catalogue, click the cog icon next to the catalogue name on the Products splash screen. This will display options to edit or delete the catalogue highlighted.

## Form a Hierarchy

A hierarchy is a useful view on product catalogues but does not form any direct link between the cataloges. To form a hierarchy click on the ultimate parent (top level) catalogue and choose “New hierarchy from catalogue”.

From here click “Modify Hierarchy”.  When you want to add another level click “Add level”. Here you chose the catalogue for that level, a friendly name for the column header, and a field (which must be present in parent and child) to form the link between the levels.

* Hierarchy name - name for the overall hierarchy.
* Column 1
  * Catalogue - product catalogue to use for that level.
  * Column header - name for that level (usually good to use the catalogue name).
* Column 2 - x
  * Catalogue - product catalogue to use for that level.
  * Column header - name for that level (usually good to use the catalogue name).
  * Field on this catalogue to match to parent - this is the field which contains values which link the product to it’s parent. So if this was the “hotel” catalogue, you would choose “resort” field in the hotel catalogue to match.
  * Field on parent catalogue to match to this one - this is the corresponding field to the above in the parent catalogue. So in the example you would chose the “resort” field in the “resort” catalogue to match *N.b. you build hierarchies from top down, as opposed to pageset which are built bottom up.* 

## Edit a Product

When a hierarchy is formed a product can be added, cloned, edited or deleted.  To add a product click the add button in the level of the hierarchy you would like to add it to. To edit, clone or delete a product, click the cog icon.

*N.b. this will edit the product in the catalogue, if a catalogue is re-uploaded, this will remove any changes.*
