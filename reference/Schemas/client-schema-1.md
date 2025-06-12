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
> Please note that Visitor and Client are used interchangeably in Holistic so you may see references to both

> 🚧 Auto-generated fields
>
> Please be aware that the schema below has been generated with "JSON Schema for Jackson". As such, there are fields such as "properties" and "items" which have been auto-generated but these are not real data fields; you should look at the fields nested within these fields instead. See [https://github.com/FasterXML/jackson-module-jsonSchema](https://github.com/FasterXML/jackson-module-jsonSchema) for more information

```json
{
    "properties": {
        "_id": {
            "type": "objectId"
        },
        "address": {
            "properties": {
                "active": {
                    "required": true,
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
                    "required": true,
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
                "properties": {
                    "active": {
                        "required": true,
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
                        "required": true,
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
            "type": "array"
        },
        "age": {
            "type": "integer"
        },
        "assignees": {
            "items": {
                "type": "objectId"
            },
            "type": "array"
        },
        "associatedVisitors": {
            "items": {
                "type": "number"
            },
            "type": "array"
        },
        "association": {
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
            "type": "number"
        },
        "customFields": {
            "type": "object"
        },
        "dateOfBirth": {
            "type": "timestamp-millis"
        },
        "dateRegistered": {
            "type": "timestamp-millis"
        },
        "deceased": {
            "required": true,
            "type": "boolean"
        },
        "email": {
            "type": "string"
        },
        "emailAddress": {
            "items": {
                "properties": {
                    "active": {
                        "required": true,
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
                        "required": true,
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
                "properties": {
                    "active": {
                        "required": true,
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
                        "required": true,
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
        "fullName": {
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
            "items": {
                "type": "any"
            },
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
            "type": "number"
        },
        "name": {
            "type": "string"
        },
        "nextOfKin": {
            "properties": {
                "fullName": {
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
                    "properties": {
                        "active": {
                            "required": true,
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
                            "required": true,
                            "type": "boolean"
                        },
                        "type": {
                            "type": "string"
                        }
                    },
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
                "properties": {
                    "active": {
                        "required": true,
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
                        "required": true,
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
        "salutation": {
            "type": "string"
        },
        "sessionRealId": {
            "type": "string"
				},
        "sortName": {
            "type": "string"
        },
        "metrics": {
          	"items": {
              	"properties": {
                  	"name": {
                      		"required": true,
                      		"type": "string"
                    },
                  	"score": {
                      		"required": true,
                      		"type": "number"
                    },
                  	"enabled": {
                      		"required": true,
                      		"type": "boolean"
                    },
                  	"type": "object"
                },
                  "type": "array"
            }
        },
        "tags": {
            "type": "object"
        },
        "title": {
            "type": "string"
        }
    },
    "type": "object"
}
```
