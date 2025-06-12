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

```json
{
  "type" : "object",
  "properties" : {
    "id" : {
      "type" : "objectId"
    },
    "assignee" : {
      "type" : "objectId"
    },
    "author" : {
      "type" : "objectId"
    },
    "task" : see Task schema
    "association" : {
      "type" : "object",
      "properties" : {
        "owner" : {
          "type" : "string"
        },
        "ownerId" : {
          "type" : "objectId"
        },
        "organisation" : {
          "type" : "string"
        },
        "organisationId" : {
          "type" : "objectId"
        }
      }
    },
    "visitor" :see Client schema
    "assigneeTeam" : {
      "type" : "object",
      "properties" : {
        "id" : {
          "type" : "objectId"
        },
        "association" : {
          "type" : "object",
          "properties" : {
            "owner" : {
              "type" : "string"
            },
            "ownerId" : {
              "type" : "objectId"
            },
            "organisation" : {
              "type" : "string"
            },
            "organisationId" : {
              "type" : "objectId"
            }
          }
        },
        "name" : {
          "type" : "string"
        },
        "leaders" : {
          "type" : "array",
          "items" : {
            "type" : "object",
            "properties" : {
              "_id" : {
                "type" : "objectId"
              },
              "email" : {
                "type" : "string"
              },
              "fullName" : {
                "type" : "string"
              },
              "primary" : {
                "type" : "boolean",
                "required" : true
              },
              "roles" : {
                "type" : "array",
                "items" : {
                  "type" : "object",
                  "properties" : {
                    "_id" : {
                      "type" : "objectId"
                    },
                    "roleName" : {
                      "type" : "string"
                    },
                    "permissions" : {
                      "type" : "array",
                      "items" : {
                        "type" : "string"
                      }
                    },
                    "defaultRole" : {
                      "type" : "boolean",
                      "required" : true
                    }
                  }
                }
              },
              "settings" : {
                "type" : "object"
              },
              "lastActive" : {
                "type" : "timestamp-millis"
              },
              "brands" : {
                "type" : "array",
                "items" : {
                  "type" : "objectId"
                }
              },
              "importerUnique" : {
                "type" : "string"
              }
            }
          }
        },
        "members" : {
          "type" : "array",
          "items" : {
            "type" : "object",
            "properties" : {
              "_id" : {
                "type" : "objectId"
              },
              "email" : {
                "type" : "string"
              },
              "fullName" : {
                "type" : "string"
              },
              "primary" : {
                "type" : "boolean",
                "required" : true
              },
              "roles" : {
                "type" : "array",
                "items" : {
                  "type" : "object",
                  "properties" : {
                    "_id" : {
                      "type" : "objectId"
                    },
                    "roleName" : {
                      "type" : "string"
                    },
                    "permissions" : {
                      "type" : "array",
                      "items" : {
                        "type" : "string"
                      }
                    },
                    "defaultRole" : {
                      "type" : "boolean",
                      "required" : true
                    }
                  }
                }
              },
              "settings" : {
                "type" : "object"
              },
              "lastActive" : {
                "type" : "timestamp-millis"
              },
              "brands" : {
                "type" : "array",
                "items" : {
                  "type" : "objectId"
                }
              },
              "importerUnique" : {
                "type" : "string"
              }
            }
          }
        },
        "lastEdited" : {
          "type" : "timestamp-millis"
        }
      }
    },
    "previousVisitor" : {
      "type" : "objectId"
    },
    "state" : {
      "type" : "string",
      "enum" : [ "OPEN", "WAITING", "CLOSED", "COMPLETE" ]
    },
    "type" : {
      "type" : "string"
    },
    "channel" : {
      "type" : "string"
    },
    "title" : {
      "type" : "string"
    },
    "description" : {
      "type" : "string"
    },
    "source" : {
      "type" : "string"
    },
    "subSource" : {
      "type" : "string"
    },
    "created" : {
      "type" : "timestamp-millis"
    },
    "modified" : {
      "type" : "timestamp-millis"
    },
    "due" : {
      "type" : "timestamp-millis"
    },
    "closed" : {
      "type" : "timestamp-millis"
    },
    "notes" : {
      "type" : "array",
      "items" : {
        "type" : "object",
        "properties" : {
          "created" : {
            "type" : "timestamp-millis"
          },
          "expires" : {
            "type" : "timestamp-millis"
          },
          "author" : {
            "type" : "objectId"
          },
          "title" : {
            "type" : "string"
          },
          "content" : {
            "type" : "string"
          },
          "important" : {
            "type" : "boolean",
            "required" : true
          },
          "id" : {
            "type" : "string"
          }
        }
      }
    },
    "brandIds" : {
      "type" : "array",
      "items" : {
        "type" : "objectId"
      }
    },
    "brandRestrictionId" : {
      "type" : "array",
      "items" : {
        "type" : "objectId"
      }
    },
    "resolutionCode" : {
      "type" : "string"
    },
    "reference" : {
      "type" : "string"
    },
    "category" : {
      "type" : "string"
    },
    "quote" : see Quote schema
    "imported" : {
      "type" : "timestamp-millis"
    },
    "masterCountry" : {
      "type" : "string"
    }
  }
}
```
