---
title: Booking Schema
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
> 📘 Nested schema
>
> Please find below the schema definition for the nested objects which make up part of this object:
>
> * [Client Schema](client-schema-1)
> * [Quote Schema](quote-schema-1)

```json
{
    "id": "urn:jsonschema:models:booking:Booking",
    "properties": {
        "abta": {
            "type": "string"
        },
        "accommodation": {
            "items": {
                "id": "urn:jsonschema:models:booking:Accommodation",
                "properties": {
                    "address": {
                        "$ref": "urn:jsonschema:tracking:models:Address",
                        "type": "object"
                    },
                    "boardBasis": {
                        "type": "string"
                    },
                    "cost": {
                        "type": "number"
                    },
                    "deposit": {
                        "type": "number"
                    },
                    "endDate": {
                        "type": "timestamp-millis"
                    },
                    "fare": {
                        "type": "number"
                    },
                    "guaranteeCode": {
                        "type": "string"
                    },
                    "id": {
                        "type": "integer"
                    },
                    "margin": {
                        "type": "number"
                    },
                    "marketCode": {
                        "type": "string"
                    },
                    "name": {
                        "type": "string"
                    },
                    "passengers": {
                        "items": {
                            "type": "string"
                        },
                        "type": "array"
                    },
                    "price": {
                        "type": "number"
                    },
                    "rateCode": {
                        "type": "string"
                    },
                    "rateCodeFlags": {
                        "items": {
                            "type": "string"
                        },
                        "type": "array"
                    },
                    "resort": {
                        "type": "string"
                    },
                    "room": {
                        "type": "string"
                    },
                    "rooms": {
                        "items": {
                            "id": "urn:jsonschema:models:Rooms",
                            "properties": {
                                "code": {
                                    "type": "string"
                                },
                                "name": {
                                    "type": "string"
                                }
                            },
                            "type": "object"
                        },
                        "type": "array"
                    },
                    "startDate": {
                        "type": "timestamp-millis"
                    },
                    "supplements": {
                        "items": {
                            "type": "string"
                        },
                        "type": "array"
                    },
                    "supplier": {
                        "id": "urn:jsonschema:models:Supplier",
                        "properties": {
                            "addresses": {
                                "items": {
                                    "$ref": "urn:jsonschema:tracking:models:TypedAddress",
                                    "type": "object"
                                },
                                "type": "array"
                            },
                            "association": {
                                "$ref": "urn:jsonschema:models:Association",
                                "type": "object"
                            },
                            "code": {
                                "type": "string"
                            },
                            "comments": {
                                "type": "string"
                            },
                            "dateRegistered": {
                                "type": "timestamp-millis"
                            },
                            "emailAddress": {
                                "items": {
                                    "$ref": "urn:jsonschema:tracking:models:EmailAddress",
                                    "type": "object"
                                },
                                "type": "array"
                            },
                            "groups": {
                                "items": {
                                    "type": "string"
                                },
                                "type": "array"
                            },
                            "id": {
                                "type": "objectId"
                            },
                            "imported": {
                                "type": "boolean"
                            },
                            "name": {
                                "type": "string"
                            },
                            "phone": {
                                "items": {
                                    "$ref": "urn:jsonschema:tracking:models:TelephoneNumber",
                                    "type": "object"
                                },
                                "type": "array"
                            },
                            "pointOfContact": {
                                "type": "string"
                            }
                        },
                        "type": "object"
                    },
                    "supplierCode": {
                        "type": "string"
                    },
                    "supplierReference": {
                        "type": "string"
                    },
                    "tax": {
                        "type": "number"
                    },
                    "type": {
                        "type": "string"
                    }
                },
                "type": "object"
            },
            "type": "array"
        },
        "address": {
            "id": "urn:jsonschema:tracking:models:Address",
            "properties": {
                "address1": {
                    "type": "string"
                },
                "address2": {
                    "type": "string"
                },
                "address3": {
                    "type": "string"
                },
                "city": {
                    "type": "string"
                },
                "country": {
                    "type": "string"
                },
                "countyProvince": {
                    "type": "string"
                },
                "point": {
                    "id": "urn:jsonschema:tracking:models:Address:Point",
                    "properties": {
                        "latitude": {
                            "type": "number"
                        },
                        "longitude": {
                            "type": "number"
                        }
                    },
                    "type": "object"
                },
                "zipOrPostcode": {
                    "type": "string"
                }
            },
            "type": "object"
        },
        "association": {
            "id": "urn:jsonschema:models:Association",
            "properties": {
                "organisation": {
                    "type": "string"
                },
                "organisationId": {
                    "type": "objectId"
                },
                "owner": {
                    "type": "string"
                },
                "ownerId": {
                    "type": "objectId"
                }
            },
            "type": "object"
        },
        "author": {
            "type": "objectId"
        },
        "balanceDueDate": {
            "type": "timestamp-millis"
        },
        "batchIds": {
            "items": {
                "type": "string"
            },
            "type": "array"
        },
        "cancelled": {
            "type": "timestamp-millis"
        },
        "carHires": {
            "items": {
                "id": "urn:jsonschema:models:booking:CarHire",
                "properties": {
                    "carGroup": {
                        "type": "string"
                    },
                    "comment": {
                        "type": "string"
                    },
                    "cost": {
                        "type": "number"
                    },
                    "deposit": {
                        "type": "number"
                    },
                    "dropOff": {
                        "type": "string"
                    },
                    "endDate": {
                        "type": "timestamp-millis"
                    },
                    "fare": {
                        "type": "number"
                    },
                    "id": {
                        "type": "integer"
                    },
                    "leadDriverPassengerID": {
                        "type": "string"
                    },
                    "margin": {
                        "type": "number"
                    },
                    "operatorCode": {
                        "type": "string"
                    },
                    "operatorName": {
                        "type": "string"
                    },
                    "passengers": {
                        "items": {
                            "type": "string"
                        },
                        "type": "array"
                    },
                    "pickUp": {
                        "type": "string"
                    },
                    "price": {
                        "type": "number"
                    },
                    "startDate": {
                        "type": "timestamp-millis"
                    },
                    "supplier": {
                        "$ref": "urn:jsonschema:models:Supplier",
                        "type": "object"
                    },
                    "supplierCode": {
                        "type": "string"
                    },
                    "supplierReference": {
                        "type": "string"
                    },
                    "tax": {
                        "type": "number"
                    },
                    "vehicleDescription": {
                        "type": "string"
                    }
                },
                "type": "object"
            },
            "type": "array"
        },
        "childQuoteReferences": {
            "items": {
                "type": "string"
            },
            "type": "array"
        },
        "coaches": {
            "items": {
                "id": "urn:jsonschema:models:booking:Coach",
                "properties": {
                    "allocation": {
                        "additionalProperties": {
                            "type": "string"
                        },
                        "type": "object"
                    },
                    "code": {
                        "type": "string"
                    },
                    "cost": {
                        "type": "number"
                    },
                    "deposit": {
                        "type": "number"
                    },
                    "endDate": {
                        "type": "timestamp-millis"
                    },
                    "fare": {
                        "type": "number"
                    },
                    "id": {
                        "type": "integer"
                    },
                    "joiningOptions": {
                        "items": {
                            "id": "urn:jsonschema:models:booking:JoiningOption",
                            "properties": {
                                "direction": {
                                    "enum": [
                                        "OUTBOUND",
                                        "INBOUND"
                                    ],
                                    "type": "string"
                                },
                                "fromCode": {
                                    "type": "string"
                                },
                                "fromName": {
                                    "type": "string"
                                },
                                "passengers": {
                                    "items": {
                                        "type": "string"
                                    },
                                    "type": "array"
                                },
                                "pickUpDropOffTime": {
                                    "type": "string"
                                },
                                "toCode": {
                                    "type": "string"
                                },
                                "toName": {
                                    "type": "string"
                                }
                            },
                            "type": "object"
                        },
                        "type": "array"
                    },
                    "margin": {
                        "type": "number"
                    },
                    "name": {
                        "type": "string"
                    },
                    "passengers": {
                        "items": {
                            "type": "string"
                        },
                        "type": "array"
                    },
                    "price": {
                        "type": "number"
                    },
                    "startDate": {
                        "type": "timestamp-millis"
                    },
                    "supplier": {
                        "$ref": "urn:jsonschema:models:Supplier",
                        "type": "object"
                    },
                    "supplierCode": {
                        "type": "string"
                    },
                    "supplierReference": {
                        "type": "string"
                    },
                    "tax": {
                        "type": "number"
                    }
                },
                "type": "object"
            },
            "type": "array"
        },
        "confirmed": {
            "type": "timestamp-millis"
        },
        "cost": {
            "type": "number"
        },
        "created": {
            "type": "timestamp-millis"
        },
        "cruises": {
            "items": {
                "id": "urn:jsonschema:models:booking:Cruise",
                "properties": {
                    "cabins": {
                        "items": {
                            "id": "urn:jsonschema:models:booking:CruiseCabin",
                            "properties": {
                                "bedConfiguration": {
                                    "type": "string"
                                },
                                "comments": {
                                    "type": "string"
                                },
                                "grade": {
                                    "type": "string"
                                },
                                "gradeName": {
                                    "type": "string"
                                },
                                "id": {
                                    "type": "string"
                                },
                                "name": {
                                    "type": "string"
                                },
                                "passengersIds": {
                                    "items": {
                                        "type": "string"
                                    },
                                    "type": "array"
                                },
                                "prePaidGratuity": {
                                    "type": "boolean"
                                },
                                "prePaidGratuityCurrency": {
                                    "type": "string"
                                },
                                "prePaidGratuityValue": {
                                    "type": "number"
                                },
                                "sitting": {
                                    "type": "string"
                                },
                                "tableSize": {
                                    "type": "integer"
                                },
                                "type": {
                                    "type": "string"
                                }
                            },
                            "type": "object"
                        },
                        "type": "array"
                    },
                    "cost": {
                        "type": "number"
                    },
                    "cruiseCode": {
                        "type": "string"
                    },
                    "cruiseLine": {
                        "type": "string"
                    },
                    "cruiseLineBookingRef": {
                        "type": "string"
                    },
                    "cruiseType": {
                        "type": "string"
                    },
                    "deposit": {
                        "type": "number"
                    },
                    "duration": {
                        "type": "integer"
                    },
                    "endDate": {
                        "type": "timestamp-millis"
                    },
                    "endPort": {
                        "type": "string"
                    },
                    "extrasComment": {
                        "type": "string"
                    },
                    "fare": {
                        "type": "number"
                    },
                    "fareCode": {
                        "type": "string"
                    },
                    "fareCodeName": {
                        "type": "string"
                    },
                    "flightInclusive": {
                        "type": "boolean"
                    },
                    "flightInclusiveAirport": {
                        "type": "string"
                    },
                    "id": {
                        "type": "integer"
                    },
                    "itinerary": {
                        "items": {
                            "id": "urn:jsonschema:models:booking:CruiseItineraryItem",
                            "properties": {
                                "arrivalDateTime": {
                                    "type": "timestamp-millis"
                                },
                                "dayNumber": {
                                    "type": "integer"
                                },
                                "departureDateTime": {
                                    "type": "timestamp-millis"
                                },
                                "port": {
                                    "type": "string"
                                }
                            },
                            "type": "object"
                        },
                        "type": "array"
                    },
                    "itineraryName": {
                        "type": "string"
                    },
                    "margin": {
                        "type": "number"
                    },
                    "packaged": {
                        "type": "boolean"
                    },
                    "passengers": {
                        "items": {
                            "type": "string"
                        },
                        "type": "array"
                    },
                    "price": {
                        "type": "number"
                    },
                    "region": {
                        "type": "string"
                    },
                    "shipName": {
                        "type": "string"
                    },
                    "startDate": {
                        "type": "timestamp-millis"
                    },
                    "startPort": {
                        "type": "string"
                    },
                    "supplier": {
                        "$ref": "urn:jsonschema:models:Supplier",
                        "type": "object"
                    },
                    "supplierCode": {
                        "type": "string"
                    },
                    "supplierReference": {
                        "type": "string"
                    },
                    "tax": {
                        "type": "number"
                    }
                },
                "type": "object"
            },
            "type": "array"
        },
        "currency": {
            "type": "string"
        },
        "currentCost": {
            "type": "number"
        },
        "currentMargin": {
            "type": "number"
        },
        "currentPrice": {
            "type": "number"
        },
        "customFields": {
            "additionalProperties": {
                "$ref": "urn:jsonschema:tracking:models:CustomValue",
                "type": "object"
            },
            "type": "object"
        },
        "due": {
            "type": "number"
        },
        "duration": {
            "type": "integer"
        },
        "enquiryId": {
            "type": "objectId"
        },
        "extras": {
            "items": {
                "id": "urn:jsonschema:models:booking:Extra",
                "properties": {
                    "cost": {
                        "type": "number"
                    },
                    "deposit": {
                        "type": "number"
                    },
                    "endDate": {
                        "type": "timestamp-millis"
                    },
                    "fare": {
                        "type": "number"
                    },
                    "id": {
                        "type": "integer"
                    },
                    "margin": {
                        "type": "number"
                    },
                    "name": {
                        "type": "string"
                    },
                    "passengers": {
                        "items": {
                            "type": "string"
                        },
                        "type": "array"
                    },
                    "price": {
                        "type": "number"
                    },
                    "startDate": {
                        "type": "timestamp-millis"
                    },
                    "supplier": {
                        "$ref": "urn:jsonschema:models:Supplier",
                        "type": "object"
                    },
                    "supplierCode": {
                        "type": "string"
                    },
                    "supplierReference": {
                        "type": "string"
                    },
                    "tax": {
                        "type": "number"
                    },
                    "type": {
                        "type": "string"
                    }
                },
                "type": "object"
            },
            "type": "array"
        },
        "flights": {
            "items": {
                "id": "urn:jsonschema:models:booking:Flight",
                "properties": {
                    "airlineLocatorCodes": {
                        "type": "string"
                    },
                    "bookingClass": {
                        "type": "string"
                    },
                    "componentPassengers": {
                        "items": {
                            "id": "urn:jsonschema:models:booking:ComponentPassenger",
                            "properties": {
                                "cost": {
                                    "type": "number"
                                },
                                "fare": {
                                    "type": "number"
                                },
                                "fareType": {
                                    "type": "string"
                                },
                                "id": {
                                    "type": "string"
                                },
                                "margin": {
                                    "type": "number"
                                },
                                "price": {
                                    "type": "number"
                                },
                                "tax": {
                                    "type": "number"
                                },
                                "ticketNumber": {
                                    "type": "string"
                                }
                            },
                            "type": "object"
                        },
                        "type": "array"
                    },
                    "cost": {
                        "type": "number"
                    },
                    "deposit": {
                        "type": "number"
                    },
                    "endDate": {
                        "type": "timestamp-millis"
                    },
                    "fare": {
                        "type": "number"
                    },
                    "gdsLocatorCode": {
                        "type": "string"
                    },
                    "id": {
                        "type": "integer"
                    },
                    "legs": {
                        "items": {
                            "id": "urn:jsonschema:models:booking:FlightLeg",
                            "properties": {
                                "id": {
                                    "type": "string"
                                },
                                "segments": {
                                    "items": {
                                        "id": "urn:jsonschema:models:booking:FlightSegment",
                                        "properties": {
                                            "airline": {
                                                "type": "string"
                                            },
                                            "arrivalAirport": {
                                                "$ref": "urn:jsonschema:models:booking:Company",
                                                "type": "object"
                                            },
                                            "arrivalDate": {
                                                "type": "timestamp-millis"
                                            },
                                            "arrivalTerminal": {
                                                "type": "string"
                                            },
                                            "checkinDate": {
                                                "type": "timestamp-millis"
                                            },
                                            "departureAirport": {
                                                "id": "urn:jsonschema:models:booking:Company",
                                                "properties": {
                                                    "code": {
                                                        "type": "string"
                                                    },
                                                    "name": {
                                                        "type": "string"
                                                    }
                                                },
                                                "type": "object"
                                            },
                                            "departureDate": {
                                                "type": "timestamp-millis"
                                            },
                                            "departureTerminal": {
                                                "type": "string"
                                            },
                                            "direction": {
                                                "enum": [
                                                    "OUTBOUND",
                                                    "INBOUND"
                                                ],
                                                "type": "string"
                                            },
                                            "flightNumber": {
                                                "type": "string"
                                            },
                                            "id": {
                                                "type": "string"
                                            },
                                            "operatingAirline": {
                                                "type": "string"
                                            },
                                            "segmentPassengers": {
                                                "items": {
                                                    "id": "urn:jsonschema:models:booking:SegmentPassenger",
                                                    "properties": {
                                                        "cabinType": {
                                                            "type": "string"
                                                        },
                                                        "id": {
                                                            "type": "string"
                                                        },
                                                        "seatNumber": {
                                                            "type": "string"
                                                        }
                                                    },
                                                    "type": "object"
                                                },
                                                "type": "array"
                                            },
                                            "sequenceNumber": {
                                                "type": "integer"
                                            }
                                        },
                                        "type": "object"
                                    },
                                    "type": "array"
                                }
                            },
                            "type": "object"
                        },
                        "type": "array"
                    },
                    "margin": {
                        "type": "number"
                    },
                    "passengers": {
                        "items": {
                            "type": "string"
                        },
                        "type": "array"
                    },
                    "price": {
                        "type": "number"
                    },
                    "startDate": {
                        "type": "timestamp-millis"
                    },
                    "supplier": {
                        "$ref": "urn:jsonschema:models:Supplier",
                        "type": "object"
                    },
                    "supplierCode": {
                        "type": "string"
                    },
                    "supplierReference": {
                        "type": "string"
                    },
                    "tax": {
                        "type": "number"
                    },
                    "ticketNumber": {
                        "type": "string"
                    }
                },
                "type": "object"
            },
            "type": "array"
        },
        "held": {
            "type": "boolean"
        },
        "id": {
            "type": "objectId"
        },
        "identifiers": {
            "items": {
                "id": "urn:jsonschema:models:Identifier",
                "properties": {
                    "type": {
                        "type": "string"
                    },
                    "value": {
                        "type": "string"
                    }
                },
                "type": "object"
            },
            "type": "array"
        },
        "imported": {
            "type": "timestamp-millis"
        },
        "importerUnique": {
            "type": "string"
        },
        "inbound": {
            "type": "timestamp-millis"
        },
        "margin": {
            "type": "number"
        },
        "masterCountry": {
            "type": "string"
        },
        "modified": {
            "type": "timestamp-millis"
        },
        "notes": {
            "items": {
                "id": "urn:jsonschema:models:Note",
                "properties": {
                    "attachmentDescription": {
                        "type": "string"
                    },
                    "author": {
                        "type": "objectId"
                    },
                    "content": {
                        "type": "string"
                    },
                    "created": {
                        "type": "timestamp-millis"
                    },
                    "expires": {
                        "type": "timestamp-millis"
                    },
                    "id": {
                        "type": "string"
                    },
                    "important": {
                        "type": "boolean"
                    },
                    "previousVersions": {
                        "items": {
                            "id": "urn:jsonschema:models:BaseNote",
                            "properties": {
                                "author": {
                                    "type": "objectId"
                                },
                                "content": {
                                    "type": "string"
                                },
                                "created": {
                                    "type": "timestamp-millis"
                                },
                                "expires": {
                                    "type": "timestamp-millis"
                                },
                                "important": {
                                    "type": "boolean"
                                },
                                "previousVersions": {
                                    "items": {
                                        "$ref": "urn:jsonschema:models:BaseNote",
                                        "type": "object"
                                    },
                                    "type": "array"
                                },
                                "title": {
                                    "type": "string"
                                }
                            },
                            "type": "object"
                        },
                        "type": "array"
                    },
                    "title": {
                        "type": "string"
                    }
                },
                "type": "object"
            },
            "type": "array"
        },
        "outbound": {
            "type": "timestamp-millis"
        },
        "paid": {
            "type": "number"
        },
        "paidOff": {
            "type": "boolean"
        },
        "passengerSummary": {
            "id": "urn:jsonschema:models:booking:PassengerSummary",
            "properties": {
                "adults": {
                    "type": "integer"
                },
                "children": {
                    "type": "integer"
                },
                "infants": {
                    "type": "integer"
                },
                "total": {
                    "type": "integer"
                }
            },
            "type": "object"
        },
        "passengers": {
            "items": {
                "id": "urn:jsonschema:models:booking:Passenger",
                "properties": {
                    "citizenship": {
                        "type": "string"
                    },
                    "countryOfResidence": {
                        "type": "string"
                    },
                    "dateOfBirth": {
                        "type": "timestamp-millis"
                    },
                    "firstName": {
                        "type": "string"
                    },
                    "id": {
                        "type": "string"
                    },
                    "lastName": {
                        "type": "string"
                    },
                    "lead": {
                        "type": "boolean"
                    },
                    "middleName": {
                        "type": "string"
                    },
                    "passportExpiry": {
                        "type": "timestamp-millis"
                    },
                    "passportIssue": {
                        "type": "timestamp-millis"
                    },
                    "passportIssueLocation": {
                        "type": "string"
                    },
                    "passportNumber": {
                        "type": "string"
                    },
                    "title": {
                        "type": "string"
                    },
                    "type": {
                        "enum": [
                            "ADULT",
                            "CHILD",
                            "INFANT"
                        ],
                        "type": "string"
                    }
                },
                "type": "object"
            },
            "type": "array"
        },
        "previousVisitor": {
            "type": "objectId"
        },
        "price": {
            "type": "number"
        },
        "productCode": {
            "type": "string"
        },
        "productName": {
            "type": "string"
        },
        "quote": see Quote schema,
        "rebooked": {
            "type": "boolean"
        },
        "reference": {
            "type": "string"
        },
        "retailBranch": {
            "id": "urn:jsonschema:models:access:RetailBranch",
            "properties": {
                "addresses": {
                    "items": {
                        "$ref": "urn:jsonschema:tracking:models:TypedAddress",
                        "type": "object"
                    },
                    "type": "array"
                },
                "association": {
                    "$ref": "urn:jsonschema:models:Association",
                    "type": "object"
                },
                "code": {
                    "type": "string"
                },
                "emailAddress": {
                    "items": {
                        "$ref": "urn:jsonschema:tracking:models:EmailAddress",
                        "type": "object"
                    },
                    "type": "array"
                },
                "id": {
                    "type": "objectId"
                },
                "imported": {
                    "type": "boolean"
                },
                "name": {
                    "type": "string"
                },
                "phone": {
                    "items": {
                        "$ref": "urn:jsonschema:tracking:models:TelephoneNumber",
                        "type": "object"
                    },
                    "type": "array"
                }
            },
            "type": "object"
        },
        "source": {
            "type": "string"
        },
        "status": {
            "enum": [
                "CANCELLED",
                "CONFIRMED",
                "OPTIONED",
                "UNKNOWN",
                "RESERVED",
                "REVISED",
                "CHECKED_IN",
                "CHECKED_OUT",
                "ARRIVED"
            ],
            "type": "string"
        },
        "statusHistory": {
            "id": "urn:jsonschema:models:booking:StatusHistory",
            "properties": {
                "history": {
                    "items": {
                        "id": "urn:jsonschema:models:booking:HistoricStatus",
                        "properties": {
                            "date": {
                                "type": "timestamp-millis"
                            },
                            "status": {
                                "enum": [
                                    "CANCELLED",
                                    "CONFIRMED",
                                    "OPTIONED",
                                    "UNKNOWN",
                                    "RESERVED",
                                    "REVISED",
                                    "CHECKED_IN",
                                    "CHECKED_OUT",
                                    "ARRIVED"
                                ],
                                "type": "string"
                            },
                            "user": {
                                "type": "objectId"
                            }
                        },
                        "type": "object"
                    },
                    "type": "array"
                }
            },
            "type": "object"
        },
        "tours": {
            "items": {
                "id": "urn:jsonschema:models:booking:Tour",
                "properties": {
                    "cost": {
                        "type": "number"
                    },
                    "deposit": {
                        "type": "number"
                    },
                    "duration": {
                        "type": "integer"
                    },
                    "endDate": {
                        "type": "timestamp-millis"
                    },
                    "fare": {
                        "type": "number"
                    },
                    "id": {
                        "type": "integer"
                    },
                    "margin": {
                        "type": "number"
                    },
                    "passengers": {
                        "items": {
                            "type": "string"
                        },
                        "type": "array"
                    },
                    "price": {
                        "type": "number"
                    },
                    "pricingType": {
                        "type": "string"
                    },
                    "startDate": {
                        "type": "timestamp-millis"
                    },
                    "supplier": {
                        "$ref": "urn:jsonschema:models:Supplier",
                        "type": "object"
                    },
                    "supplierCode": {
                        "type": "string"
                    },
                    "supplierRefNo": {
                        "type": "string"
                    },
                    "supplierReference": {
                        "type": "string"
                    },
                    "tax": {
                        "type": "number"
                    },
                    "tmCode": {
                        "type": "integer"
                    },
                    "tourCode": {
                        "type": "string"
                    },
                    "tourName": {
                        "type": "string"
                    },
                    "tourTags": {
                        "items": {
                            "id": "urn:jsonschema:models:booking:TourTag",
                            "properties": {
                                "category": {
                                    "type": "string"
                                },
                                "value": {
                                    "type": "string"
                                }
                            },
                            "type": "object"
                        },
                        "type": "array"
                    },
                    "tourType": {
                        "type": "string"
                    },
                    "toursIndId": {
                        "type": "integer"
                    }
                },
                "type": "object"
            },
            "type": "array"
        },
        "transactions": {
            "items": {
                "id": "urn:jsonschema:models:loyalty:Transaction",
                "properties": {
                    "association": {
                        "$ref": "urn:jsonschema:models:Association",
                        "type": "object"
                    },
                    "author": {
                        "type": "objectId"
                    },
                    "booking": {
                        "$ref": "urn:jsonschema:models:booking:Booking",
                        "type": "object"
                    },
                    "created": {
                        "type": "timestamp-millis"
                    },
                    "description": {
                        "type": "string"
                    },
                    "id": {
                        "type": "objectId"
                    },
                    "rewardConfiguration": {
                        "id": "urn:jsonschema:models:loyalty:LoyaltyRewardConfiguration",
                        "properties": {
                            "amount": {
                                "type": "number"
                            },
                            "association": {
                                "$ref": "urn:jsonschema:models:Association",
                                "type": "object"
                            },
                            "dateFrom": {
                                "type": "timestamp-millis"
                            },
                            "dateTo": {
                                "type": "timestamp-millis"
                            },
                            "id": {
                                "type": "objectId"
                            },
                            "maximum": {
                                "type": "number"
                            },
                            "multiplier": {
                                "enum": [
                                    "FIXED",
                                    "PRICE",
                                    "MARGIN"
                                ],
                                "type": "string"
                            }
                        },
                        "type": "object"
                    },
                    "value": {
                        "type": "number"
                    },
                    "visitor": {
                        "$ref": "urn:jsonschema:tracking:models:Visitor",
                        "type": "object"
                    }
                },
                "type": "object"
            },
            "type": "array"
        },
        "transfers": {
            "items": {
                "id": "urn:jsonschema:models:booking:Transfer",
                "properties": {
                    "cost": {
                        "type": "number"
                    },
                    "deposit": {
                        "type": "number"
                    },
                    "endDate": {
                        "type": "timestamp-millis"
                    },
                    "fare": {
                        "type": "number"
                    },
                    "id": {
                        "type": "integer"
                    },
                    "margin": {
                        "type": "number"
                    },
                    "passengers": {
                        "items": {
                            "type": "string"
                        },
                        "type": "array"
                    },
                    "price": {
                        "type": "number"
                    },
                    "startDate": {
                        "type": "timestamp-millis"
                    },
                    "supplier": {
                        "$ref": "urn:jsonschema:models:Supplier",
                        "type": "object"
                    },
                    "supplierCode": {
                        "type": "string"
                    },
                    "supplierReference": {
                        "type": "string"
                    },
                    "tax": {
                        "type": "number"
                    },
                    "vehicle": {
                        "type": "string"
                    }
                },
                "type": "object"
            },
            "type": "array"
        },
        "userEditable": {
            "type": "boolean"
        },
        "visitor": see Client schema
    },
    "type": "object"
}
```
