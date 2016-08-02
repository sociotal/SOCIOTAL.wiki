# User identification using the walking pattern

The SocIoTal gait recognition app aims to identify the user based on the walking pattern. The executable .apk for the Android platform could be downloaded from the main repository at https://github.com/sociotal/gait-recognition/blob/master/deployment/application/gait_recognition.apk 

The first stage is for the algorithm to be trained on your walking pattern, and the next stage is the test phase where the user is continuously authenticated in the background.

## Training
In training mode the app gathers data while the user is walking. Readings from the 3-axis of the accelerometer are collected for approximately 5 minutes. It then uses the three axis to construct the magnitude vector of each tuple of three points. Once the magnitude vector is calculated some further pre-processing is applied and then the data is used as feature vectors into a machine learning method. This is used to construct a model of the user's walk.

## Testing
During the testing phase 30 second samples of the user's walking pattern are collected. These are then applied to the model. The model will output "rightful user" if the data closely matches the data used to construct a model. The model will output "imposter" if the data differs from that used to construct the model.

# Gait recognition API

The gait recognition app uses REST communication with the SocIoTal Context Manager in order to query or update information related to user identification. The API is based on that of the face-to-face enabler. The executable .apk for the Android platform can be downloaded from the main repository.

# Query Gait recognition information

A user's current gait recognition status can be retrieved by Context Manager. Each retrieved entity consists of one attribute:

* "**name**":"**PhoneUser**"
* "**value**":"**true**" or "**false**". True indicates that the "rightful user" is in possession of the phone. "False" indicates that the phone is being used by another person.
* "**type**":"**boolean**"
* "**metadatas**". Additional information is included in the form of metadata. Both the timestamp and the location are included.

## Adding an entity to the Context Manager

* APPEND. Creates a Gait Recognition entity with the given information as attributes, if the entity does not exist. If the entity does exist for a particular device, then the given attribute(s) are appended. 
* UPDATE. Updates a gait recognition entity. Given the arguments, it updates the attributes of a particular gait recognition entity. The update operation requires that the entity to be deleted exists.
* DELETE. Deletes the gait recognition entity based on the attributes provided as arguments. The delete operation requires that the entity to be deleted exists.

### “updateAction”: “APPEND”
This action should be called in order to create an entity in the SocIoTal Context Manager or to append attributes at an existing entity. If the entity does not exist, the SocIoTal Context Manager will create a new entity described by the information specified in the payload of the post operation. If the entity exists, the SocIoTal Context Manager will append the existing entity with the specified attributes of the payload.

```
SocIoTal SERVER     xxx.xxx.xxx.xxx:xxxxx
POST                /SocIoTal_CM_REST_V3/NGSI10_API/updateContext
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
            "id": "SocIoTal:UNIS:SmartphoneContext:VirtualSmartphoneContext_222",
            "attributes": [
                {
                    "type": "boolean",
                    "value": "true",
                    "metadatas": [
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
                    "name": "PhoneUser"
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
        "id": "SocIoTal:UNIS:SmartphoneContext:VirtualSmartphoneContext_222",
        "attributes": [
          {
            "name": "PhoneUser",
            "value": "true",
            "type": "boolean",
            "metadatas": [
              {
                "name": "DateTimeStamp",
                "value": "20150330T125957Z",
                "type": "http://sensorml.com/ont/swe/property/DateTimeStamp"
              },
              {
                "name": "Location",
                "value": "12.34567, -12.34567",
                "type": "http://sensorml.com/ont/swe/property/Location"
              }
            ]
          },
          {
            "name": "owner",
            "value": "",
            "type": "identitier:UUID"
          },
          {
            "name": "update",
            "value": "",
            "type": "text"
          }
        ],
        "type": "urn:x-org:sociotal:resource:device",
        "isPattern": "false"
      }
    }
  ]
}
```

### “updateAction”: “UPDATE”
This action should be called in order to update an existing entity in the SocIoTal Context Manager. The developer should specify the information that should be updated in the payload, and in particular in the attributes. Any previous information will be lost and be replaced by newly specified information.

```
SocIoTal SERVER     xxx.xxx.xxx.xxx:xxxxx
POST                /SocIoTal_CM_REST_V3/NGSI10_API/updateContext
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
            "id": "SocIoTal:UNIS:SmartphoneContext:VirtualSmartphoneContext_222",
            "attributes": [
                {
                    "type": "boolean",
                    "value": "false",
                    "metadatas": [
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
                    "name": "PhoneUser"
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
```

### “updateAction”: “DELETE”
This action should be called in order to delete an existing entity in the SocIoTal Context Manager. The developer should specify the entity ID to delete and additional attributes. 

```
SocIoTal SERVER     xxx.xxx.xxx.xxx:xxxxx
POST                /SocIoTal_CM_REST_V3/NGSI10_API/updateContext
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
            "id": "SocIoTal:UNIS:SmartphoneContext:VirtualSmartphoneContext_222",
            "attributes": [
                {
                    "type": "boolean",
                    "value": "false",
                    "metadatas": [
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
                    "name": "PhoneUser"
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
        "id": "SocIoTal:UNIS:SmartphoneContext:VirtualSmartphoneContext_222",
        "attributes": [
          {
            "name": "PhoneUser",
            "value": "true",
            "type": "boolean",
            "metadatas": [
              {
                "name": "DateTimeStamp",
                "value": "20150330T130017Z",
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

## Query gait recognition for a specific entity ID (i.e. device) 

### Without a payload

```
SocIoTal SERVER     xxx.xxx.xxx.xxx:xxxxx
GET                 /SocIoTal_Context_UC_REST/NGSI10_API/queryContext/Entity_ID
HEADERS             
                    Content-type     application/json
                    Accept           application/json
```

Call
```
http://xxx.xxx.xxx.xxx:xxxxx/SocIoTal_Context_UC_REST/NGSI10_API/queryContext/SocIoTal:UNIS:SmartphoneContext:VirtualSmartphoneContext_222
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
        "id": "SocIoTal:UNIS:SmartphoneContext:VirtualSmartphoneContext_222",
        "attributes": [
          {
            "name": "PhoneUser",
            "value": "true",
            "type": "boolean",
            "metadatas": [
              {
                "name": "DateTimeStamp",
                "value": "20150330T130017Z",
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


### Using a payload

```
SocIoTal SERVER     xxx.xxx.xxx.xxx:xxxxx
GET                 /SocIoTal_CM_REST_V3/NGSI10_API/queryContext/Entity_ID
HEADERS             
                    Content-type     application/json
                    Accept           application/json
```

Payload:
```
{"entities":[
    {"type":"",
     "isPattern":"false",
     "id":"SocIoTal:UNIS:SmartphoneContext:VirtualSmartphoneContext_222"
    }
  ],
"attributes":["PhoneUser"]
}
```
Call
```
http://xxx.xxx.xxx.xxx:xxxxx/SocIoTal_CM_REST_V3/NGSI10_API/queryContext/"SocIoTal:UNIS:SmartphoneContext:VirtualSmartphoneContext_222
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
        "id": "SocIoTal:UNIS:SmartphoneContext:VirtualSmartphoneContext_222",
        "attributes": [
          {
            "name": "PhoneUser",
            "value": "true",
            "type": "boolean",
            "metadatas": [
              {
                "name": "DateTimeStamp",
                "value": "20150330T125957Z",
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

# Configuration

## The IP address of the Context Manager

It is necessary to specify the IP address of the Context Manager. This is done by tapping the screen three times. The following dialogue box will appear in which the IP address of the Context Manager can be entered.

![Figure 1 - Alter the IP address of the Context Manager](https://github.com/sociotal/SOCIOTAL/blob/master/components/gaitrecognitionenabler/documentation/images/alter_CM_ip.png)

_**Figure 1 - Alter the IP address of the Context Manager**_

## Certificate for secure communication with the Context Manager

In order to post data securely to the Context Manager, some certificates are needed. These need to be placed in the root of the file system of the mobile device.

# Operation

![Figure 2 - App Screen](https://github.com/sociotal/SOCIOTAL/blob/master/components/gaitrecognitionenabler/documentation/images/app_screen.png)

_**Figure 2 - App Screen**_

Figure 2 displays the app screen.

* Class: 0 for rightful user, 1 for imposter
* Train Status: Current training status and whether training has been performed
* Train Process: If training is being done, the current process that is occurring
* Security Status: Current testing status and whether testing is being performed
* Test Process: If testing is being done, the current process that is occurring
* Current Activity: The current activity that the phone has detected using Google Play Services
* Auth Result: A history of the authentication results. Black square for '''rightful user''', white square for '''imposter'''
* Current Test Score: The score from the last authentication
* A list of the time authentications occurred and their score.
