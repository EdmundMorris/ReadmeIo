---
title: Enquiry Schema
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
> * [Task Schema](task-schema-1)
> * [Client Schema](client-schema-1)
> * [Quote Schema](quote-schema-1)
> * [Booking Schema](booking-schema-1)

```json
{
    "id": "urn:jsonschema:models:Enquiry",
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
        "created": {
            "type": "timestamp-millis"
        },
        "cssColour": {
            "type": "string"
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
        "important": {
            "type": "boolean"
        },
        "imported": {
            "type": "timestamp-millis"
        },
        "masterCountry": {
            "type": "string"
        },
        "metrics": {
            "additionalProperties": {
                "$ref": "urn:jsonschema:tracking:models:Metric",
                "type": "object"
            },
            "type": "object"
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
        "retailBranch": {
            "$ref": "urn:jsonschema:models:access:RetailBranch",
            "type": "object"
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
        "task": see Task schema,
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
