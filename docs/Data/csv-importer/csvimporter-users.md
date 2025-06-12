---
title: Users Importer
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
> 🚧 Please read CSV Importer parent page for important information

## Users

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th style={{ textAlign: "left" }}>
        Header
      </th>

      <th style={{ textAlign: "left" }}>
        Type
      </th>

      <th style={{ textAlign: "left" }}>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td style={{ textAlign: "left" }}>
        Unique
      </td>

      <td style={{ textAlign: "left" }}>
        Text
      </td>

      <td style={{ textAlign: "left" }}>
        A way of describing a user uniquely in your data.  This will be used during the data import stage only, and can be in any format, i.e. if you are importing from multiple sources:  sourcename1\_1, sourcename2\_1
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        UserEmail
      </td>

      <td style={{ textAlign: "left" }}>
        Text
      </td>

      <td style={{ textAlign: "left" }}>

      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        fullName
      </td>

      <td style={{ textAlign: "left" }}>
        Text
      </td>

      <td style={{ textAlign: "left" }}>

      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        Primary
      </td>

      <td style={{ textAlign: "left" }}>
        Boolean
      </td>

      <td style={{ textAlign: "left" }}>
        True / False
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        roles
      </td>

      <td style={{ textAlign: "left" }}>
        Text
      </td>

      <td style={{ textAlign: "left" }}>
        role1 role2 role3
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        settings
      </td>

      <td style={{ textAlign: "left" }}>
        Text
      </td>

      <td style={{ textAlign: "left" }}>
        Used to set any further settings on the user (not roles):\
        someValue:hi someOtherValue:ho
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        password
      </td>

      <td style={{ textAlign: "left" }}>
        Text
      </td>

      <td style={{ textAlign: "left" }}>

      </td>
    </tr>
  </tbody>
</Table>

## Targets

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Header
      </th>

      <th>
        Type
      </th>

      <th>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        User Email
      </td>

      <td>
        String
      </td>

      <td>
        Email the user use to login to CRM
      </td>
    </tr>

    <tr>
      <td>
        Month
      </td>

      <td>
        Number
      </td>

      <td>
        Numerical representation of the calendar months eg: 01/ 1 for January
      </td>
    </tr>

    <tr>
      <td>
        Year
      </td>

      <td>
        Number
      </td>

      <td>
        Calendar year\
        eg: 2019
      </td>
    </tr>

    <tr>
      <td>
        Revenue
      </td>

      <td>
        Decimal
      </td>

      <td>
        Expected  Revenue for the user per month\
        eg: 20.5
      </td>
    </tr>

    <tr>
      <td>
        Revenue Stretch
      </td>

      <td>
        Decimal
      </td>

      <td>
        Revenue stretch for the user per month\
        eg: 30.5
      </td>
    </tr>

    <tr>
      <td>
        Profit
      </td>

      <td>
        Decimal
      </td>

      <td>
        Expected Profit for the user per month\
        eg: 40.10
      </td>
    </tr>

    <tr>
      <td>
        Profit Stretch
      </td>

      <td>
        Decimal
      </td>

      <td>
        Expected Profit Stretch for the user per month\
        eg: 50.10
      </td>
    </tr>
  </tbody>
</Table>
