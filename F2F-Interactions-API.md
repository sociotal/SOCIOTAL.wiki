# F2F Interactions API
The following subsections provide the specification for the REST communication with SocIoTal Context Manager in order to query or update information related to F2F interactions. The executable .apk for the Android platform could be downloaded from the main repository at https://github.com/sociotal/SOCIOTAL/blob/master/components/f2fenabler/deployment/application/sociotal-f2fenabler.apk


## Query F2F interaction Information
Retrieve a user’s F2F interactions and additional contextual information such as social relation. Each retrieved entity consists of one attribute: 

* "**name**":“**F2FInteration**”. It specifies that it is a detected face-to-face interaction.
* "**value**": “**false**”. The value describes if a face-to-face interaction occurred or not. The non-face-to-face interactions are logged in order to detect also the social relations with people-devices that do not belong to SocIoTal platform. In that situation, only their interpersonal distance and social relation is considered.
* "**metadatas**". Included some additional information about the detected face-to-face interaction. In particular, it logs the discovered device with which it perform a face-to-face interaction, the social relation based on their interpersonal distance, the timestamp when it occurred and the location.

### Query F2F Interaction Information for a specific entity ID (i.e. device)

```
SocIoTal SERVER     xxx.xxx.xxx.xxx:xxxxx
GET                 /SocIoTal_Context_UC_REST/NGSI10_API/queryContext/Entity_ID
HEADERS             
                    Content-type     application/json
                    Accept           application/json
```

Call
```
http://xxx.xxx.xxx.xxx:xxxxx/SocIoTal_Context_UC_REST/NGSI10_API/queryContext/SocIoTal:UNIS:SmartphoneContext:VirtualSmartpho
neContext_002
```

Response JSON:
```
{
    "errorCode": {
        "details": "Count: 1",
        "reasonPhrase": "OK",
        "code": "200"
    },
    "contextResponses": [
        {
            "statusCode": {
                "reasonPhrase": "OK",
                "code": "200"
            },
            "contextElement": {
                "id": "SocIoTal:UNIS:SmartphoneContext:VirtualSmartphoneContext_002",
                "attributes": [
                    {
                        "name": "F2FInteraction",
                        "value": "false",
                        "type": "boolean",
                        "metadatas": [
                            {
                                "name": "DiscoveredDevice",
                                "value": "Nick?s MacBook Air",
                                "type": "http://sensorml.com/ont/swe/property/pseudonym"
                            },
                            {
                                "name": "SocialRelation",
                                "value": "PUBLIC",
                                "type": "string"
                            },
                            {
                                "name": "DateTimeStamp",
                                "value": "20150317T134409Z",
                                "type": "http://sensorml.com/ont/swe/property/DateTimeStamp"
                            },
                            {
                                "name": "Location",
                                "value": "12.34567, -12.34567",
                                "type": "http://sensorml.com/ont/swe/property/Location"
                            }
                        ]
                    }
                ],
                "type": "urn:x-org:sociotal:resource:device",
                "isPattern": "false"
            }
        }
    ]
}
```

### Query F2F Interaction information using a payload
* _Regular expression_. The API provides the ability to the developer to perform a query using a regular expression in the name of the device. The attribute “isPattern” should be set to true. 

```
SocIoTal SERVER     xxx.xxx.xxx.xxx:xxxxx
POST                /SocIoTal_Context_UC_REST/NGSI10_API/queryContext
HEADERS
                    Content-type     application/json
                    Accept           application/json
```
Payload:
```
{"entities":[
    {"type":"",
     "isPattern":"true",
     "id":"SocIoTal:UNIS:SmartphoneContext:VirtualSmartphoneContext*"
    }
  ]
}
```

Call
```
http://xxx.xxx.xxx.xxx:xxxxx/SocIoTal_Context_UC_REST/NGSI10_API/queryContext/
```
Response JSON:
```
{
    "errorCode": {
        "details": "Count: 1",
        "reasonPhrase": "OK",
        "code": "200"
    },
    "contextResponses": [
        {
            "statusCode": {
                "reasonPhrase": "OK",
                "code": "200"
            },
            "contextElement": {
                "id": "SocIoTal:UNIS:SmartphoneContext:VirtualSmartphoneContext_002",
                "attributes": [
                    {
                        "name": "F2FInteraction",
                        "value": "false",
                        "type": "boolean",
                        "metadatas": [
                            {
                                "name": "DiscoveredDevice",
                                "value": "Nick?s MacBook Air",
                                "type": "http://sensorml.com/ont/swe/property/pseudonym"
                            },
                            {
                                "name": "SocialRelation",
                                "value": "PUBLIC",
                                "type": "string"
                            },
                            {
                                "name": "DateTimeStamp",
                                "value": "20150317T134409Z",
                                "type": "http://sensorml.com/ont/swe/property/DateTimeStamp"
                            },
                            {
                                "name": "Location",
                                "value": "12.34567, -12.34567",
                                "type": "http://sensorml.com/ont/swe/property/Location"
                            }
                        ]
                    }
                ],
                "type": "urn:x-org:sociotal:resource:device",
                "isPattern": "false"
            }
        }
    ]
}
```

* _Specific attributes_. The API provides also the ability to the developer to specify the particular attributes to retrieve, instead of acquiring the complete entity.

```
SocIoTal SERVER     xxx.xxx.xxx.xxx:xxxxx
POST                /SocIoTal_Context_UC_REST/NGSI10_API/queryContext
HEADERS
                    Content-type     application/json
                    Accept           application/json
```
Payload:
```
{"entities":[
    {"type":"",
     "isPattern":"false",
     "id":"SocIoTal:UNIS:SmartphoneContext:VirtualSmartphoneContext_002"
    }
  ],
"attributes":["F2FInteraction"]
}
```

Call
```
http://xxx.xxx.xxx.xxx:xxxxx/SocIoTal_Context_UC_REST/NGSI10_API/queryContext/
```
Response JSON:
```
{
    "errorCode": {
        "details": "Count: 1",
        "reasonPhrase": "OK",
        "code": "200"
    },
    "contextResponses": [
        {
            "statusCode": {
                "reasonPhrase": "OK",
                "code": "200"
            },
            "contextElement": {
                "id": "SocIoTal:UNIS:SmartphoneContext:VirtualSmartphoneContext_002",
                "attributes": [
                    {
                        "name": "F2FInteraction",
                        "value": "false",
                        "type": "boolean",
                        "metadatas": [
                            {
                                "name": "DiscoveredDevice",
                                "value": "Nick?s MacBook Air",
                                "type": "http://sensorml.com/ont/swe/property/pseudonym"
                            },
                            {
                                "name": "SocialRelation",
                                "value": "PUBLIC",
                                "type": "string"
                            },
                            {
                                "name": "DateTimeStamp",
                                "value": "20150317T134409Z",
                                "type": "http://sensorml.com/ont/swe/property/DateTimeStamp"
                            },
                            {
                                "name": "Location",
                                "value": "12.34567, -12.34567",
                                "type": "http://sensorml.com/ont/swe/property/Location"
                            }
                        ]
                    }
                ],
                "type": "urn:x-org:sociotal:resource:device",
                "isPattern": "false"
            }
        }
    ]
}
```

## Update F2F Interaction Information
Update a user’s F2F interactions and additional contextual information such as social relation. In particular, updating a user’s F2F interactions consists of three main functionalities:
* APPEND. Creates a F2F Interaction entity with the given information as attributes, if the entity for a particular device does not exist. If the F2Finteraction entity exists for a particular device, then it appends the given attribute(s).
* UPDATE. Updates a F2F Interaction entity. Given the arguments, it updates - overrides the attributes of a particular F2F interaction entity. The update operation requires the entity that will be updated, already exists.
* DELETE. Deletes a F2F Interaction entity based on the attributes provided as arguments. The delete operation requires the entity that will be deleted, already exists.

### “updateAction”: “APPEND”
This action should be called in order to create an entity in the SocIoTal Context Manager or to append attributes at an existing entity. If the entity does not exist, the SocIoTal Context Manager will create a new entity described by the information specified in the payload of the post operation. If the entity exists, the SocIoTal Context Manager will append the existing entity with the specified attributes of the payload.

```
SocIoTal SERVER     xxx.xxx.xxx.xxx:xxxxx
POST                /SocIoTal_Context_UC_REST/NGSI10_API/updateContext
HEADERS
                    Content-type     application/json
                    Accept           application/json
```

Payload:
```
{
    "contextElements": [
        {
            "type": "urn:x-org:sociotal:resource:device",
            "id": "SocIoTal:UNIS:SmartphoneContext:VirtualSmartphoneContext_002",
            "attributes": [
                {
                    "type": "boolean",
                    "value": "false",
                    "metadatas": [
                        {
                            "type": "http://sensorml.com/ont/swe/property/pseudonym",
                            "value": "Kostas MacBook Pro",
                            "name": "DiscoveredDevice"
                        },
                        {
                            "type": "string",
                            "value": "PUBLIC",
                            "name": "SocialRelation"
                        },
                        {
                            "type": "http://sensorml.com/ont/swe/property/DateTimeStamp",
                            "value": "20150330T125957Z",
                            "name": "DateTimeStamp"
                        },
                        {
                            "type": "http://sensorml.com/ont/swe/property/Location",
                            "value": "12.34567, -12.34567",
                            "name": "Location"
                        }
                    ],
                    "name": "F2FInteraction"
                }
            ],
            "isPattern": "false"
        }
    ],
    "updateAction": "APPEND"
}
```

Response JSON:
```
{
    "contextResponses": [
        {
            "statusCode": {
                "reasonPhrase": "OK",
                "code": "200"
            },
            "contextElement": {
                "type": "urn:x-org:sociotal:resource:device",
                "id": "SocIoTal:UNIS:SmartphoneContext:VirtualSmartphoneContext_002",
                "isPattern": "false",
                "attributes": [
                    {
                        "type": "boolean",
                        "value": "",
                        "metadatas": [
                            {
                                "type": "http://sensorml.com/ont/swe/property/pseudonym",
                                "value": "Kostas MacBook Pro",
                                "name": "DiscoveredDevice"
                            },
                            {
                                "type": "string",
                                "value": "PUBLIC",
                                "name": "SocialRelation"
                            },
                            {
                                "type": "http://sensorml.com/ont/swe/property/DateTimeStamp",
                                "value": "20150330T125957Z",
                                "name": "DateTimeStamp"
                            },
                            {
                                "type": "http://sensorml.com/ont/swe/property/Location",
                                "value": "12.34567, -12.34567",
                                "name": "Location"
                            }
                        ],
                        "name": "F2FInteraction"
                    }
                ]
            }
        }
    ]
}
```

### “updateAction”: “UPDATE”
This action should be called in order to update an existing entity in the SocIoTal Context Manager. The developer should specify the information that should be updated in the payload, and in particular in the attributes. Any previous information will be lost and be replaced by newly specified information.

```
SocIoTal SERVER     xxx.xxx.xxx.xxx:xxxxx
POST                /SocIoTal_Context_UC_REST/NGSI10_API/updateContext
HEADERS
                    Content-type     application/json
                    Accept           application/json
```
Payload:
```
{
    "contextElements": [
        {
            "type": "urn:x-org:sociotal:resource:device",
            "id": "SocIoTal:UNIS:SmartphoneContext:VirtualSmartphoneContext_002",
            "attributes": [
                {
                    "type": "boolean",
                    "value": "false",
                    "metadatas": [
                        {
                            "type": "http://sensorml.com/ont/swe/property/pseudonym",
                            "value": "Kostas MacBook Pro",
                            "name": "DiscoveredDevice"
                        },
                        {
                            "type": "string",
                            "value": "PUBLIC",
                            "name": "SocialRelation"
                        },
                        {
                            "type": "http://sensorml.com/ont/swe/property/DateTimeStamp",
                            "value": "20150330T130017Z",
                            "name": "DateTimeStamp"
                        },
                        {
                            "type": "http://sensorml.com/ont/swe/property/Location",
                            "value": "12.34567, -12.34567",
                            "name": "Location"
                        }
                    ],
                    "name": "F2FInteraction"
                }
            ],
            "isPattern": "false"
        }
    ],
    "updateAction": "UPDATE"
}
```

Response JSON:
```
{
    "contextResponses": [
        {
            "statusCode": {
                "reasonPhrase": "OK",
                "code": "200"
            },
            "contextElement": {
                "type": "urn:x-org:sociotal:resource:device",
                "id": "SocIoTal:UNIS:SmartphoneContext:VirtualSmartphoneContext_002",
                "isPattern": "false",
                "attributes": [
                    {
                        "type": "boolean",
                        "value": "",
                        "metadatas": [
                            {
                                "type": "http://sensorml.com/ont/swe/property/pseudonym",
                                "value": "Kostas MacBook Pro",
                                "name": "DiscoveredDevice"
                            },
                            {
                                "type": "string",
                                "value": "PUBLIC",
                                "name": "SocialRelation"
                            },
                            {
                                "type": "http://sensorml.com/ont/swe/property/DateTimeStamp",
                                "value": "20150330T130017Z",
                                "name": "DateTimeStamp"
                            },
                            {
                                "type": "http://sensorml.com/ont/swe/property/Location",
                                "value": "12.34567, -12.34567",
                                "name": "Location"
                            }
                        ],
                        "name": "F2FInteraction"
                    }
                ]
            }
        }
    ]
}
```

### “updateAction”: “DELETE”
This action should be called in order to delete an existing entity in the SocIoTal Context Manager. The developer should specify the entity ID to delete and additional attributes. 

```
SocIoTal SERVER     xxx.xxx.xxx.xxx:xxxxx
POST                /SocIoTal_Context_UC_REST/NGSI10_API/updateContext
HEADERS
                    Content-type     application/json
                    Accept           application/json
```

Payload:
```
{
    "contextElements": [
        {
            "type": "",
            "id": "SocIoTal:UNIS:SmartphoneContext:VirtualSmartphoneContext_003",
            "attributes": [
                {
                    "type": "boolean",
                    "value": "false",
                    "metadatas": [
                        {
                            "type": "http://sensorml.com/ont/swe/property/pseudonym",
                            "value": "SocIoTal:UNIS:SmartphoneContext:VirtualSmartphoneContext_004",
                            "name": "DiscoveredDevice"
                        },
                        {
                            "type": "string",
                            "value": "SOCIAL",
                            "name": "SocialRelation"
                        },
                        {
                            "type": "http://sensorml.com/ont/swe/property/DateTimeStamp",
                            "value": "20150330T201213Z",
                            "name": "Timestamp"
                        },
                        {
                            "type": "http://sensorml.com/ont/swe/property/Location",
                            "value": "12.34567, -12.34567",
                            "name": "Location"
                        }
                    ],
                    "name": "F2FInteraction"
                }
            ],
            "isPattern": "false"
        }
    ],
    "updateAction": "DELETE"
}
```

Response JSON:
```
{    
"contextResponses": [
        {
            "statusCode": {
                "reasonPhrase": "OK",
                "code": "200"
            },
            "contextElement": {
                "type": "",
                "id": "SocIoTal:UNIS:SmartphoneContext:VirtualSmartphoneContext_003",
                "isPattern": "false",
                "attributes": [
                    {
                        "type": "boolean",
                        "value": "",
                        "metadatas": [
                            {
                                "type": "http://sensorml.com/ont/swe/property/pseudonym",
                                "value": "SocIoTal:UNIS:SmartphoneContext:VirtualSmartphoneContext_004",
                                "name": "DiscoveredDevice"
                            },
                            {
                                "type": "string",
                                "value": "SOCIAL",
                                "name": "SocialRelation"
                            },
                            {
                                "type": "http://sensorml.com/ont/swe/property/DateTimeStamp",
                                "value": "20150330T201223Z",
                                "name": "Timestamp"
                            },
                            {
                                "type": "http://sensorml.com/ont/swe/property/Location",
                                "value": "12.34567, -12.34567",
                                "name": "Location"
                            }
                        ],
                        "name": "F2FInteraction"
                    }
                ]
            }
        }
    ]
}
```