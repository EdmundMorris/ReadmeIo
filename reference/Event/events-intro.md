---
title: Introduction
excerpt: Introduction to the Events API
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
# Introduction

The Events API is used for the creation of new Event objects.

Events form part of the Activity log of a client and are used to track notable actions performed by a client, such as signing up for a newsletter or making a purchase.

Events can also be used to automatically create Tasks by setting up [Task Triggers](doc:task-triggers).

# Endpoints overview

All requests to the Holistic Events API should use the endpoint `/api/external/events`

> 🚧 Deprecated URLs
>
> Please note that any Holistic Event API endpoints not covered by this document are deprecated. Any websites or connectors using an old endpoint should be migrated to the updated endpoint. Deprecated URLs include `/api/latest/event` and `/api/v1.18/event`

# Browser vs Server

There are two means of interfacing with the Events API:

* via a browser request (i.e. trail.js)
* via a server request

> 👍 Server Side Implementation
>
> It is preferred that server-side requests are utilised rather than via the client's browser because this is found to be more reliable. For example, there is a risk of events failing to be captured if there is an AdBlocker installed or if Javascript is turned off in the client's browser.

## Suggested values for the `type` field

<Table align={["left"]}>
  <thead>
    <tr>
      <th>
        Types
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        booked
      </td>
    </tr>

    <tr>
      <td>
        searched
      </td>
    </tr>

    <tr>
      <td>
        viewed
      </td>
    </tr>

    <tr>
      <td>
        authenticated
      </td>
    </tr>

    <tr>
      <td>
        downloaded
      </td>
    </tr>

    <tr>
      <td>
        posted
      </td>
    </tr>

    <tr>
      <td>
        favourited
      </td>
    </tr>

    <tr>
      <td>
        addedtobasket
      </td>
    </tr>

    <tr>
      <td>
        purchased
      </td>
    </tr>

    <tr>
      <td>
        called
      </td>
    </tr>

    <tr>
      <td>
        emailed
      </td>
    </tr>

    <tr>
      <td>
        quoted
      </td>
    </tr>

    <tr>
      <td>
        enquired
      </td>
    </tr>

    <tr>
      <td>
        readreview
      </td>
    </tr>

    <tr>
      <td>
        signedup
      </td>
    </tr>
  </tbody>
</Table>
