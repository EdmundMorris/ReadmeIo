---
title: Complaint Schema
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
> * [Client Schema](client-schema)
> * [Booking Schema](booking-schema)
> * [Quote Schema](quote-schema-1)

```json
{
    "id": "urn:jsonschema:models:Complaint",
    "properties": {
        "assignee": {
            "type": "objectId"
        },
        "assigneeTeam": {
            "id": "urn:jsonschema:models:team:Team",
            "properties": {
                "association": {
                    "$ref": "urn:jsonschema:models:Association",
                    "type": "object"
                },
                "id": {
                    "type": "objectId"
                },
                "lastEdited": {
                    "type": "timestamp-millis"
                },
                "leaders": {
                    "items": {
                        "type": "objectId"
                    },
                    "type": "array"
                },
                "members": {
                    "items": {
                        "type": "objectId"
                    },
                    "type": "array"
                },
                "name": {
                    "type": "string"
                }
            },
            "type": "object"
        },
        "associatedComplaintCount": {
            "type": "integer"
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
        "booking": see Booking schema,
        "brandIds": {
            "items": {
                "type": "objectId"
            },
            "type": "array"
        },
        "brandRestrictionId": {
            "items": {
                "type": "objectId"
            },
            "type": "array"
        },
        "category": {
            "type": "string"
        },
        "channel": {
            "type": "string"
        },
        "closed": {
            "type": "timestamp-millis"
        },
        "components": {
            "items": {
                "id": "urn:jsonschema:models:complaint:ComplaintComponent",
                "properties": {
                    "created": {
                        "type": "timestamp-millis"
                    },
                    "createdBy": {
                        "type": "timestamp-millis"
                    },
                    "description": {
                        "type": "string"
                    },
                    "endDate": {
                        "type": "timestamp-millis"
                    },
                    "id": {
                        "type": "string"
                    },
                    "knownProblemReference": {
                        "type": "string"
                    },
                    "startDate": {
                        "type": "timestamp-millis"
                    },
                    "supplier": {
                        "$ref": "urn:jsonschema:models:Supplier",
                        "type": "object"
                    },
                    "title": {
                        "type": "string"
                    },
                    "updated": {
                        "type": "timestamp-millis"
                    },
                    "updatedBy": {
                        "type": "objectId"
                    }
                },
                "type": "object"
            },
            "type": "array"
        },
        "created": {
            "type": "antimestamp-millisy"
        },
        "description": {
            "type": "string"
        },
        "due": {
            "type": "timestamp-millis"
        },
        "dueStatus": {
            "enum": [
                "RED",
                "AMBER",
                "GREEN"
            ],
            "type": "string"
        },
        "id": {
            "type": "objectId"
        },
        "knownProblem": {
            "type": "boolean"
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
        "originatingIssueTrigger": {
            "type": "objectId"
        },
        "preDeparture": {
            "type": "boolean"
        },
        "preferences": {
            "additionalProperties": {
                "items": {
                    "type": "string"
                },
                "type": "array"
            },
            "type": "object"
        },
        "previousVisitor": {
            "type": "objectId"
        },
        "priority": {
            "enum": [
                "HIGHEST",
                "HIGH",
                "MEDIUM",
                "LOW",
                "LOWEST"
            ],
            "type": "string"
        },
        "quote": see Quote schema,
        "reference": {
            "type": "string"
        },
        "resolutionCode": {
            "type": "string"
        },
        "source": {
            "type": "string"
        },
        "stage": {
            "enum": [
                "STAGE1",
                "STAGE2",
                "STAGE3",
                "STAGE4",
                "STAGE5",
                "STAGE6",
                "STAGE7",
                "STAGE8",
                "STAGE9",
                "STAGE10"
            ],
            "type": "string"
        },
        "state": {
            "enum": [
                "OPEN",
                "WAITING",
                "CLOSED",
                "COMPLETE"
            ],
            "type": "string"
        },
        "subSource": {
            "type": "string"
        },
        "supplier": {
            "$ref": "urn:jsonschema:models:Supplier",
            "type": "object"
        },
        "teamAutoAllocate": {
            "type": "boolean"
        },
        "title": {
            "type": "string"
        },
        "type": {
            "type": "string"
        },
        "visitor": see Client schema
    },
    "type": "object"
}
```
