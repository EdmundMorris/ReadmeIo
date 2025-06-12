---
title: Client Schema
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
> 📘 Visitor vs Client
>
> Please note that Visitor and Client are used interchangeably in CRM so you may see references to both

> 🚧 Auto-generated fields
>
> Please be aware that the schema below has been generated with "JSON Schema for Jackson". As such, there are fields such as "properties" and "items" which have been auto-generated but these are not real data fields; you should look at the fields nested within these fields instead. See [https://github.com/FasterXML/jackson-module-jsonSchema](https://github.com/FasterXML/jackson-module-jsonSchema) for more information

```json
{
    "id": "urn:jsonschema:tracking:models:Visitor",
    "properties": {
        "_id": {
            "type": "objectId"
        },
        "address": {
            "id": "urn:jsonschema:tracking:models:TypedAddress",
            "properties": {
                "active": {
                    "type": "boolean"
                },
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
                "comment": {
                    "type": "string"
                },
                "country": {
                    "type": "string"
                },
                "countyProvince": {
                    "type": "string"
                },
                "dateCreated": {
                    "type": "timestamp-millis"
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
                "primary": {
                    "type": "boolean"
                },
                "type": {
                    "type": "string"
                },
                "zipOrPostcode": {
                    "type": "string"
                }
            },
            "type": "object"
        },
        "addresses": {
            "items": {
                "$ref": "urn:jsonschema:tracking:models:TypedAddress",
                "type": "object"
            },
            "type": "array"
        },
        "age": {
            "type": "integer"
        },
        "assignedUsers": {
            "items": {
                "type": "objectId"
            },
            "type": "array"
        },
        "assignees": {
            "items": {
                "type": "objectId"
            },
            "type": "array"
        },
        "associatedVisitors": {
            "items": {
                "type": "integer"
            },
            "type": "array"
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
        "contactNumber": {
            "type": "string"
        },
        "contentViewedCount": {
            "type": "integer"
        },
        "customFields": {
            "additionalProperties": {
                "id": "urn:jsonschema:tracking:models:CustomValue",
                "properties": {
                    "format": {
                        "enum": [
                            "ALPHA_NUMERIC",
                            "ALPHA_NUMERIC_ARRAY",
                            "NUMERIC",
                            "DATE"
                        ],
                        "type": "string"
                    },
                    "value": {
                        "type": "any"
                    }
                },
                "type": "object"
            },
            "type": "object"
        },
        "dateOfBirth": {
            "type": "timestamp-millis"
        },
        "dateRegistered": {
            "type": "timestamp-millis"
        },
        "deceased": {
            "type": "boolean"
        },
        "email": {
            "type": "string"
        },
        "emailAddress": {
            "items": {
                "id": "urn:jsonschema:tracking:models:EmailAddress",
                "properties": {
                    "active": {
                        "type": "boolean"
                    },
                    "comment": {
                        "type": "string"
                    },
                    "contactId": {
                        "type": "integer"
                    },
                    "dateCreated": {
                        "type": "timestamp-millis"
                    },
                    "email": {
                        "type": "string"
                    },
                    "primary": {
                        "type": "boolean"
                    },
                    "type": {
                        "type": "string"
                    }
                },
                "type": "object"
            },
            "type": "array"
        },
        "envelope": {
            "type": "string"
        },
        "fax": {
            "items": {
                "$ref": "urn:jsonschema:tracking:models:TelephoneNumber",
                "type": "object"
            },
            "type": "array"
        },
        "fullName": {
            "$ref": "urn:jsonschema:tracking:models:FullName",
            "type": "object"
        },
        "gender": {
            "type": "string"
        },
        "groups": {
            "items": {
                "type": "string"
            },
            "type": "array"
        },
        "ids": {
            "type": "array"
        },
        "insuranceDetails": {
            "type": "string"
        },
        "lastDateActive": {
            "type": "timestamp-millis"
        },
        "lastDateModified": {
            "type": "timestamp-millis"
        },
        "lastMarketingDate": {
            "type": "timestamp-millis"
        },
        "longId": {
            "type": "integer"
        },
        "metrics": {
            "additionalProperties": {
                "id": "urn:jsonschema:tracking:models:Metric",
                "properties": {
                    "displayScore": {
                        "type": "string"
                    },
                    "enabled": {
                        "type": "boolean"
                    },
                    "name": {
                        "type": "string"
                    },
                    "score": {
                        "type": "number"
                    }
                },
                "type": "object"
            },
            "type": "object"
        },
        "name": {
            "type": "string"
        },
        "nextOfKin": {
            "id": "urn:jsonschema:tracking:models:NextOfKin",
            "properties": {
                "fullName": {
                    "id": "urn:jsonschema:tracking:models:FullName",
                    "properties": {
                        "first": {
                            "type": "string"
                        },
                        "last": {
                            "type": "string"
                        },
                        "middle": {
                            "type": "string"
                        }
                    },
                    "type": "object"
                },
                "relationship": {
                    "type": "string"
                },
                "telephoneNumber": {
                    "$ref": "urn:jsonschema:tracking:models:TelephoneNumber",
                    "type": "object"
                }
            },
            "type": "object"
        },
        "notes": {
            "type": "string"
        },
        "personaliseCookie": {
            "type": "string"
        },
        "phone": {
            "items": {
                "id": "urn:jsonschema:tracking:models:TelephoneNumber",
                "properties": {
                    "active": {
                        "type": "boolean"
                    },
                    "comment": {
                        "type": "string"
                    },
                    "contactId": {
                        "type": "integer"
                    },
                    "dateCreated": {
                        "type": "timestamp-millis"
                    },
                    "number": {
                        "type": "string"
                    },
                    "primary": {
                        "type": "boolean"
                    },
                    "type": {
                        "type": "string"
                    },
                    "visibleNumber": {
                        "type": "string"
                    }
                },
                "type": "object"
            },
            "type": "array"
        },
        "salutation": {
            "type": "string"
        },
        "sessionRealId": {
            "type": "string"
        },
        "sortName": {
            "type": "string"
        },
        "tags": {
            "additionalProperties": {
                "items": {
                    "id": "urn:jsonschema:data:Tag",
                    "properties": {
                        "key": {
                            "type": "string"
                        },
                        "values": {
                            "type": "array"
                        }
                    },
                    "type": "object"
                },
                "type": "array"
            },
            "type": "object"
        },
        "title": {
            "type": "string"
        }
    },
    "type": "object"
}
```
