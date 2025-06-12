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
    "reference" : {
      "type" : "string"
    },
    "identifiers" : {
      "type" : "array",
      "items" : {
        "type" : "object",
        "properties" : {
          "type" : {
            "type" : "string"
          },
          "value" : {
            "type" : "string"
          }
        }
      }
    },
    "childQuoteReferences" : {
      "type" : "array",
      "items" : {
        "type" : "string"
      }
    },
    "abta" : {
      "type" : "string"
    },
    "enquiryId" : {
      "type" : "objectId"
    },
    "address" : {
      "type" : "object",
      "properties" : {
        "address1" : {
          "type" : "string"
        },
        "address2" : {
          "type" : "string"
        },
        "address3" : {
          "type" : "string"
        },
        "city" : {
          "type" : "string"
        },
        "countyProvince" : {
          "type" : "string"
        },
        "zipOrPostcode" : {
          "type" : "string"
        },
        "country" : {
          "type" : "string"
        },
        "point" : {
          "type" : "object",
          "properties" : {
            "latitude" : {
              "type" : "number"
            },
            "longitude" : {
              "type" : "number"
            }
          }
        }
      }
    },
    "created" : {
      "type" : "timestamp-millis"
    },
    "imported" : {
      "type" : "timestamp-millis"
    },
    "author" : {
      "type" : "objectId"
    },
    "modified" : {
      "type" : "timestamp-millis"
    },
    "outbound" : {
      "type" : "timestamp-millis"
    },
    "inbound" : {
      "type" : "timestamp-millis"
    },
    "visitor" : see Client Schema
    "previousVisitor" : {
      "type" : "objectId"
    },
    "passengers" : {
      "type" : "array",
      "items" : {
        "type" : "object",
        "properties" : {
          "id" : {
            "type" : "string"
          },
          "title" : {
            "type" : "string"
          },
          "firstName" : {
            "type" : "string"
          },
          "lastName" : {
            "type" : "string"
          },
          "dateOfBirth" : {
            "type" : "timestamp-millis"
          },
          "type" : {
            "type" : "string",
            "enum" : [ "ADULT", "CHILD", "INFANT" ]
          },
          "lead" : {
            "type" : "boolean",
            "required" : true
          }
        }
      }
    },
    "currency" : {
      "type" : "string"
    },
    "price" : {
      "type" : "number"
    },
    "duration" : {
      "type" : "integer"
    },
    "productCode" : {
      "type" : "string"
    },
    "productName" : {
      "type" : "string"
    },
    "passengerSummary" : {
      "type" : "object",
      "properties" : {
        "total" : {
          "type" : "integer"
        },
        "adults" : {
          "type" : "integer"
        },
        "children" : {
          "type" : "integer"
        },
        "infants" : {
          "type" : "integer"
        }
      }
    },
    "accommodation" : {
      "type" : "array",
      "items" : {
        "type" : "object",
        "properties" : {
          "passengers" : {
            "type" : "array",
            "items" : {
              "type" : "string"
            }
          },
          "startDate" : {
            "type" : "timestamp-millis"
          },
          "endDate" : {
            "type" : "timestamp-millis"
          },
          "name" : {
            "type" : "string"
          },
          "resort" : {
            "type" : "string"
          },
          "boardBasis" : {
            "type" : "string"
          },
          "rateCode" : {
            "type" : "string"
          },
          "marketCode" : {
            "type" : "string"
          },
          "guaranteeCode" : {
            "type" : "string"
          },
          "type" : {
            "type" : "string"
          },
          "room" : {
            "type" : "string"
          },
          "address" : {
            "type" : "object",
            "properties" : {
              "address1" : {
                "type" : "string"
              },
              "address2" : {
                "type" : "string"
              },
              "address3" : {
                "type" : "string"
              },
              "city" : {
                "type" : "string"
              },
              "countyProvince" : {
                "type" : "string"
              },
              "zipOrPostcode" : {
                "type" : "string"
              },
              "country" : {
                "type" : "string"
              },
              "point" : {
                "type" : "object",
                "properties" : {
                  "latitude" : {
                    "type" : "number"
                  },
                  "longitude" : {
                    "type" : "number"
                  }
                }
              }
            }
          },
          "supplier" : {
            "type" : "object",
            "properties" : {
              "code" : {
                "type" : "string"
              },
              "name" : {
                "type" : "string"
              }
            }
          },
          "supplements" : {
            "type" : "array",
            "items" : {
              "type" : "string"
            }
          },
          "rateCodeFlags" : {
            "type" : "array",
            "items" : {
              "type" : "string"
            }
          }
        }
      }
    },
    "flights" : {
      "type" : "array",
      "items" : {
        "type" : "object",
        "properties" : {
          "passengers" : {
            "type" : "array",
            "items" : {
              "type" : "string"
            }
          },
          "startDate" : {
            "type" : "timestamp-millis"
          },
          "endDate" : {
            "type" : "timestamp-millis"
          },
          "sequenceNumber" : {
            "type" : "integer"
          },
          "direction" : {
            "type" : "string",
            "enum" : [ "OUTBOUND", "INBOUND" ]
          },
          "reference" : {
            "type" : "string"
          },
          "airline" : {
            "type" : "string"
          },
          "departureAirport" : {
            "type" : "object",
            "properties" : {
              "code" : {
                "type" : "string"
              },
              "name" : {
                "type" : "string"
              }
            }
          },
          "arrivalAirport" : {
            "type" : "object",
            "properties" : {
              "code" : {
                "type" : "string"
              },
              "name" : {
                "type" : "string"
              }
            }
          }
        }
      }
    },
    "transfers" : {
      "type" : "array",
      "items" : {
        "type" : "object",
        "properties" : {
          "passengers" : {
            "type" : "array",
            "items" : {
              "type" : "string"
            }
          },
          "startDate" : {
            "type" : "timestamp-millis"
          },
          "endDate" : {
            "type" : "timestamp-millis"
          },
          "vehicle" : {
            "type" : "string"
          },
          "supplier" : {
            "type" : "object",
            "properties" : {
              "code" : {
                "type" : "string"
              },
              "name" : {
                "type" : "string"
              }
            }
          }
        }
      }
    },
    "extras" : {
      "type" : "array",
      "items" : {
        "type" : "object",
        "properties" : {
          "passengers" : {
            "type" : "array",
            "items" : {
              "type" : "string"
            }
          },
          "startDate" : {
            "type" : "timestamp-millis"
          },
          "endDate" : {
            "type" : "timestamp-millis"
          },
          "name" : {
            "type" : "string"
          },
          "supplier" : {
            "type" : "object",
            "properties" : {
              "code" : {
                "type" : "string"
              },
              "name" : {
                "type" : "string"
              }
            }
          }
        }
      }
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
    "importerUnique" : {
      "type" : "string"
    },
    "customFields" : {
      "type" : "object"
    },
    "quote" : see Quote schema
    "cost" : {
      "type" : "number"
    },
    "paid" : {
      "type" : "number"
    },
    "due" : {
      "type" : "number"
    },
    "margin" : {
      "type" : "number"
    },
    "status" : {
      "type" : "string",
      "enum" : [ "CANCELLED", "CONFIRMED", "OPTIONED", "UNKNOWN", "RESERVED", "REVISED" ]
    },
    "statusHistory" : {
      "type" : "object",
      "properties" : {
        "history" : {
          "type" : "array",
          "items" : {
            "type" : "object",
            "properties" : {
              "status" : {
                "type" : "string",
                "enum" : [ "CANCELLED", "CONFIRMED", "OPTIONED", "UNKNOWN", "RESERVED", "REVISED" ]
              },
              "date" : {
                "type" : "timestamp-millis"
              }
            }
          }
        }
      }
    },
    "source" : {
      "type" : "string"
    },
    "confirmed" : {
      "type" : "timestamp-millis"
    },
    "cancelled" : {
      "type" : "timestamp-millis"
    },
    "rebooked" : {
      "type" : "boolean",
      "required" : true
    }
  }
}
```
