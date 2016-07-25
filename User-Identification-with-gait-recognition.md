# User identification using the walking pattern

The SocIoTal gait recognition app aims to identify the user based on the walking pattern. 

The steps of the app are training then testing

## Training
In training mode the app gathers data while the user is walking. Readings from the 3-axis of the accelerometer are collected for approximately 5 minutes. It then uses the three axis to construct the magnitude vector of each tuple of three points. Once the magnitude vector is calculated some further pre-processing is applied and then the data is used as feature vectors into a machine learning method. This is used to construct a model of the user's walk.

## Testing
During the testing phase 30 second samples of the user's walking pattern are collected. These are then applied to the model. The model will output "rightful user" if the data closely matches the data used to construct a model. The model will output "imposter" if the data differs from that used to construct the model.

# Gait recognition API

The gait recognition app uses REST communication with the SocIoTal Context Manager in order to query or update information related to user identification. The API is based on that of the face-to-face enabler. The executable .apk for the Android platform can be downloaded from the main repository.

# Query Gait recognition information

A user's current gait recognition status can be retrieved by Context Manager. Each retrieved entity consists of one attribute:

* "name":"PhoneUser"
* "value":
* "type":"boolean"

## Adding an entity to the Context Manager

* APPEND. Creates a Gait Recognition entity with the given information as attributes, if the entity does not exist. If the entity does exist for a particular device, then the given attribute(s) are appended. 
* UPDATE. Updates a gait recognition entity. Given the arguments, it updates the attributes of a particular gait recognition entity. The update operation requires that the entity to be deleted exists.
* DELETE. Deletes the gait recognition entity based on the attributes provided as arguments. The delete operation requires that the entity to be deleted exists.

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

## Query gait recognition for a specific entity ID (i.e. device)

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


