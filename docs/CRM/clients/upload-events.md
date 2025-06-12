---
title: Upload Events
excerpt: >-
  The Client module allows you to upload events manually at once, creating an
  event on the client record
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
The Client module allows you to upload events manually at once, creating an event on the client record. For example this can be used to upload events for clients included in a direct mail campaign. 

## Upload Events

Events can be manually uploaded to CRM using a CSV. The CSV is uploaded to CRM in the Clients screen using the menu,  located top left next to the 'create client' button. If successfully uploaded each row will appear as an event on the clients history tab.  

The CSV be formatted in the same way the table is below. 

<Table align={["left","left","left","left","left","left"]}>
  <thead>
    <tr>
      <th style={{ textAlign: "left" }}>
        Userid
      </th>

      <th style={{ textAlign: "left" }}>
        Type
      </th>

      <th style={{ textAlign: "left" }}>
        Context (Brand)
      </th>

      <th style={{ textAlign: "left" }}>
        Date
      </th>

      <th style={{ textAlign: "left" }}>
        Time
      </th>

      <th style={{ textAlign: "left" }}>
        Tag
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td style={{ textAlign: "left" }}>
        2322121
      </td>

      <td style={{ textAlign: "left" }}>
        directmail
      </td>

      <td style={{ textAlign: "left" }}>
        Europe
      </td>

      <td style={{ textAlign: "left" }}>
        2017-02-28
      </td>

      <td style={{ textAlign: "left" }}>
        23:11
      </td>

      <td style={{ textAlign: "left" }}>
        brocure:Mexico;brochureid:121;sender:DPD
      </td>
    </tr>
  </tbody>
</Table>

The Userid supports both the long ID and friendly ID of a user

Type can be any value but we recommend using these values [Event API Introduction](ref:event-api-introduction#suggested-values-for-the-type-field)
