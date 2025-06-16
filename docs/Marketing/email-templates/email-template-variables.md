---
title: Email Template Variables
excerpt: A list of all the variables used to create Email templates.
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
| Client Fields                        | Description |
| :----------------------------------- | :---------- |
| `{{clientName}}`                       |             |
| `{{clientTitle}}`                      |             |
| `{{clientFirstName}}`                  |             |
| `{{clientMiddleName}}`                 |             |
| `{{clientLastName}}`                   |             |
| `{{clientClientReference}}`            |             |
| `{{clientDateOfBirth}}`                |             |
| `{{clientGender}}`                     |             |
| `{{clientAddressLine1}}`               |             |
| `{{clientAddressLine2}}`               |             |
| `{{clientAddressLine3}}`               |             |
| `{{clientTownOrCity}}`                 |             |
| `{{clientCountyOrProvince}}`           |             |
| `{{clientCountry}}`                    |             |
| `{{clientZipOrPostCode}}`              |             |
| `{{clientPhone}}`                      |             |
| `{{clientEmail}}`                      |             |
| `{{clientPassportExpiry}}`             |             |
| `{{clientAccountHolderEmail}}`         |             |
| `{{clientAccountHolderName}}`          |             |
| `{{clientClientGroup}}` (agent/direct) |             |

Used on the Client email builds.

Used in the Client & Enquiry email builds.

| Enquiry Fields         | Description |
| :--------------------- | :---------- |
| `{{enquiryAssignee}}`    |             |
| `{{enquiryCategory}}`    |             |
| `{{enquiryDueDate}}`     |             |
| `{{enquiryCreatedDate}}` |             |
| `{{host}}`               |             |

Used in The Client & Quote email builds

| Quote Fields                                              | Description |
| :-------------------------------------------------------- | :---------- |
| `{{quoteAccommodationName}}`                                |             |
| `{{quoteResortName}}`                                       |             |
| `{{quoteProduct}}`                                          |             |
| `{{quoteBrand}}`                                            |             |
| `{{quoteRoomTypeName}}`                                     |             |
| `{{quotePassengerName}}` (First passenger only)             |             |
| `{{quotePassengerNames}}` (All passengers, comma separated) |             |
| `{{quoteOutboundOrCheckIn}}`                                |             |
| `{{quoteInboundOrCheckOut}}`                                |             |
| `{{quoteDuration}}`                                         |             |
| `{{quoteCreatedDate}}`                                      |             |
| `{{quoteBookerOrAuthor}}`                                   |             |
| `{{quotePrice}}`                                            |             |
| `{{quoteTourName}}`                                         |             |
| `{{quoteTourCode}}`                                         |             |
| `{{quoteBookingIdOrReference}}`                             |             |
| `{{quoteTotalPaxCount}}`                                    |             |
| `{{quoteAdults}}`                                           |             |
| `{{quoteChildren}}`                                         |             |
| `{{quoteInfants}}`                                          |             |
| `{{quotePets}}`                                             |             |
| `{{quoteExtras}}`                                           |             |
| `{{quoteLink}}`                                             |             |
| `{{host}}`                                                  |             |

Used on the Client & Booking email builds.

| Booking Fields                                              | Description |
| :---------------------------------------------------------- | :---------- |
| `{{bookingAccommodationName}}`                                |             |
| `{{bookingResortName}}`                                       |             |
| `{{bookingProduct}}`                                          |             |
| `{{bookingBrand}}`                                            |             |
| `{{bookingRoomTypeName}}`                                     |             |
| `{{bookingPassengerName}}` (First passenger only)             |             |
| `{{bookingPassengerNames}}` (All passengers, comma separated) |             |
| `{{bookingOutboundOrCheckIn}}`                                |             |
| `{{bookingInboundOrCheckOut}}`                                |             |
| `{{bookingDuration}}`                                         |             |
| `{{bookingCreatedDate}}`                                      |             |
| `{{bookingBookerOrAuthor}}`                                   |             |
| `{{bookingPaid}}`                                             |             |
| `{{bookingPaymentDueDate}}`                                   |             |
| `{{bookingPaymentDueAmount}}`                                 |             |
| `{{bookingPrice}}`                                            |             |
| `{{bookingTourName}}`                                         |             |
| `{{bookingTourCode}}`                                         |             |
| `{{bookingBookingIdOrReference}}`                             |             |
| `{{bookingTotalPaxCount}}`                                    |             |
| `{{bookingAdults}}`                                           |             |
| `{{bookingChildren}}`                                         |             |
| `{{bookingPets}}`                                             |             |
| `{{bookingExtras}}`                                           |             |
| `{{host}}`                                                    |             |

| Generated Fields                            | Description |
| :------------------------------------------ | :---------- |
| `{{uniqueId}}` (unique to 1 email for 1 user) |             |
| `{{unsubscribe link}}`                        |             |