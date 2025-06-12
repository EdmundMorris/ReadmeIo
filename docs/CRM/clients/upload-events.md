---
title: Upload Events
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
The Client module allows you to upload events manually at once, creating an event on the client record. For example this can be used to upload events for clients included in a direct mail campaign. 

## Upload Events

Events can be manually uploaded to CRM using a CSV. The CSV is uploaded to CRM in the Clients screen using the burger menu,  located top left next to the 'create client' button. If successfully uploaded each row will appear as an event on the clients history tab.  

The CSV be formatted in the same way the table is below. 

<Table align={["left","left","left","left","left","left","left"]}>
  <thead>
    <tr>
      <th style={{ textAlign: "left" }}>
        UserId
      </th>

      <th style={{ textAlign: "left" }}>
        Type
      </th>

      <th style={{ textAlign: "left" }}>
        Brand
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

      <th style={{ textAlign: "left" }}>
        Marketing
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

      <td style={{ textAlign: "left" }}>
        True
      </td>
    </tr>
  </tbody>
</Table>

All field headers are case sensitive.

The fields are used as below

* UserId - CRM ID for the user
* Type - event type
* Brand - brand or context of the event
* Date
* Time
* Tag - Semi-colon separated key:value tags for information on that event 
* Marketing - True/False to indicate if this affects the "last marketing date" record
