---
title: Special Filter Conditions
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
<Table align={["left","left"]}>
  <thead>
    <tr>
      <th style={{ textAlign: "left" }}>
        Condition
      </th>

      <th style={{ textAlign: "left" }}>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td style={{ textAlign: "left" }}>
        destination
      </td>

      <td style={{ textAlign: "left" }}>
        Finds a destination (for event tags).

        First, the booking is checked for an address. If one is not found, the accommodation components are checked for an address containing country or county information. If this is not present, an attempt is made to get the destination airport code for the last outbound flight.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        Total Revenue
      </td>

      <td style={{ textAlign: "left" }}>
        A customers Lifetime Value (LTV) which is the sum of all confirmed booking revenue.
      </td>
    </tr>
  </tbody>
</Table>
