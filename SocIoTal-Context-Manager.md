# SocIoTal Context Manager API

SocIoTal Context Manager (SCM) will provide a standard REST API OMA compliant, implementing both NGSI9 and NGSI10 to gain access to context information and manage context entities. SCM implements authentication support and PEP (Policy Enforcement Point) functionalities based on the SocIoTal Capability Token developed within SocIoTal project.

The SCM is complemented with the SocIoTal Communities Manager, which provides a set of functionalities to create and manage groups of users and resources as well as controlling the access to these groups (info available in [Communities Manager API](https://github.com/sociotal/SOCIOTAL/wiki/SocIoTal-Communities-Manager)). 
The first step to use the SocIoTal tools is to create a user (through the call [registerUser](https://github.com/sociotal/SOCIOTAL/wiki/SocIoTal-Communities-Manager#register-a-user)). By default, a private community will be created for that user. Once the registration has been completed the user will be able to create new communities and register new resources into the platform. To register a new context entity in SCM, they will have to specify the community it will belong to. The user have three options when selecting a community: the private community, a new one created by the user or to which they belongs, or the default one (default community to which everyone has access to). Depending the selection they will have to add the corresponding token as a header in the calls of the SCM to point the chosen community. These tokens can be obtained through the corresponding call to the SocIoTal Communities Manager API. The token will relate the user with the community and their role within the community. In case of “Default Community” no Community-Token is required.

The following @IP and PORT will be available for testing purposes:

SocIoTal_CM_V3_IP =  platform.sociotal.eu

PORT = http --> 3500   https--> 8443

## NGSI9 API
Oriented to Manage Context Entities: define, register, modify, discover and subscribe context entities and their attributes. It can be seen as a **Context Entities Directory** (or a resource directory), providing info about the entities registered and their set of attributes but not attribute values.

SocIoTal Context Manager NGSI9 API is represented by the URI:

```
/SocIoTal_CM_REST_V3/NGSI9_API/{method}

```

###registerContext
Register NEW Context Entities or UPDATE existing ones, including their attribute names and availability. This should be the first operation to be performed when creating a new Context Entity.
```
SocIoTal SERVER     SocIoTal_CM_V3_IP:PORT  
POST                /SocIoTal_CM_REST_V3/NGSI9_API/registerContext
HEADERS             
                    Content-type       application/json
                    Accept             application/json
                    Capability-token   [JSON file/text including SocIoTal Capability token]
                    Community-Token    community-token value                  
```

Payload (example):
```
{
	"contextRegistrations": [{
		"entities": [{
			"id": "SocIoTal:IoTWeek:WeatherStation:Dev_001",
			"type": "urn:x-org:sociotal:resource:device",
			"isPattern": "false"
		}],
		"attributes": [{
			"name": "AmbientTemperature",
			"isDomain": "false",
			"type": "http://sensorml.com/ont/swe/property/AmbientTemperature"
		},
		{
			"name": "HumidityValue",
			"isDomain": "false",
			"type": "http://sensorml.com/ont/swe/property/HumidityValue"
		},
		{
			"name": "Location",
			"isDomain": "false",
			"type": "http://sensorml.com/ont/swe/property/Location"
		}],
		"providingApplication": "http://SocIoTal_CM_V3_IP:PORT/SocIoTal_CM_REST_V3/NGSI10_API"
	}],
	"duration": "P1M"
}
```
Error Messages (status codes):

|errorCode   | Message/additional info |
|-----------:|:-------------------------|
|200"OK"     |The request has been properly executed and the result has been included in the response payload. (Initial versions won’t show error code in this case)|
|400"BAD REQUEST" | Any of the fields have been not properly performed. The response payload will include further info if available.|
|401"UNAUTHORIZED"|The Capability-token is either corrupted, not valid or does not contain the appropriated credentials|
|403"FORBIDDEN|The response payload will include further info if available.|
|405"METHOD NOT ALLOWED"|Check you’re using POST |
|415"UNSUPPORTED MEDIA TYPE"|Check “Content-type application/json” header and the payload|
|500"INTERNAL SERVER ERROR"|Error accessing Context Manager server/service|

The payload includes a list of **contextRegistration** elements, each one with the following information:
* **entities**: entities to be registered; the example only shows one entity (SocIoTal:IoTWeek:WeatherStation:Dev_001) but one payload can be used to register several entities (if they share the same set of attributes) by just adding them as a list of entities. For each entity we specify a type and an ID. The isPattern field is mandatory, it will be set as “true” when performing complex searches or subscriptions using regular expressions in the “id” field. However, within the rest of requests, as for example this contextRegistration, this pattern will be set as “false” because it is not actually used. 
* **attributes**: a list of attributes to register for the entities. In our case, they are the “AmbientTemperature”, “HumidityValue” and “Location” attributes, according to what have been discussed within SocIoTal related to Context Model. For each one, we define a name, a type and whether it is a domain attribute or not. Current version of SocIoTal Context Manager does not support domain attributes, so isDomain must always be set to "false". IMPORTANT, this set of attributes will be defined for all entities within the list specified above.
* **providing application** (or Context Provider):  the URL that represents the actual context information for the entities and attributes being registered. In the example we are assuming that all the sensors info (attribute values) are provided by http://a.sociotal.server:3500/SocIoTal_Context_UC_REST/NGSI10_API (currently, just an example). IMPORTANT: if we’re defining a list of entities within the same registration request, all will share the same “providing application” value.
* **duration**: sets the duration of the registration so after that time has passed it can be considered as expired (however, duration can be extended). ISO 8601 standard is used for duration format, for example "P1M" means "one month".

When performing the above example, the response payload will be something similar to:
```
{
	"duration": "P1M",
	"registrationId": "549304a81860a3e2039f5ae4"
}
```
The registrationId provides a unique reference to the registration. It is used for updating (when needed) the registration of the entity/ies, by adding it to a new “registerContext” request (within the payload), for example:
```
{
	"contextRegistrations": [{
		"entities": [{
			"id": "SocIoTal:IoTWeek:WeatherStation:Dev_001",
			"type": "urn:x-org:sociotal:resource:device",
			"isPattern": "false"
		}],
		"attributes": [{
			"name": "AmbientTemperature",
			"isDomain": "false",
			"type": "http://sensorml.com/ont/swe/property/AmbientTemperature"
		},
		{
			"name": "HumidityValue",
			"isDomain": "false",
			"type": "http://sensorml.com/ont/swe/property/HumidityValue"
		},
		{
			"name": "Location",
			"isDomain": "false",
			"type": "http://sensorml.com/ont/swe/property/Location"
		}],
		"providingApplication": "http://SocIoTal_CM_V3_IP:PORT/SocIoTal_CM_REST_V3/NGSI10_API"
	}],
	"duration": "PT1H",
	"registrationId": "549304a81860a3e2039f5ae4"
}
```
This is the way to **MODIFY** existing context registrations. The example above changes de duration of the registered context to 1 hour, but other attributes, types or names could also be modified by including them in the “registerContext” payload.

OMA NGSI9 does not (currently) provide methods to **DELETE** context registrations, but you can change the duration of the registration to a value as small as you want.

**PROVIDING APPLICATION** element: as mentioned above, this element will provide (when discovering request is performed) the URL of the service providing the related Context Information --> The Context Provider. 

Using ORION Context Broker when implementing SocIoTal Context Manager (centralized), when a query or update operation (NGSI10) is requested and the targeted context element is not stored locally (i.e. in Orion’s internal database) but a Context Provider is registered (“providingApplication” element is defined) for that context element, then this request (NGSI10 context query/update) will be forwarded to the Context Provider URL specified. In this case, Orion acts as a pure "NGSI proxy" (i.e. doesn't cache the result of the query internally) and, from the point of view of the client launching the original request, the process is mostly transparent. In this case, **the Context Provider specified is supposed to implement the NGSI10 API (at least partially) to support the query/update operation**.

###discoverContextAvailability
Allows the synchronous discovery of Context Entities previously registered, providing access to their context structure (entities’ ID, set of attributes and providing applications).

```
SocIoTal SERVER     SocIoTal_CM_V3_IP:PORT  
POST                /SocIoTal_CM_REST_V3/NGSI9_API/discoverContextAvailability
HEADERS             
                    Content-type       application/json
                    Accept             application/json
                    Capability-token   [JSON file/text including SocIoTal Capability token]
                    Community-Token    community-token value 
``` 
Payload (example):
```
{
	"entities": [{
		"type": "",
		"isPattern": "true",
		"id": "SocIoTal.*"
	}]
}

```
Error Messages (status codes):

|errorCode   | Message/additional info |
|-----------:|:-------------------------|
|200"OK"     |The request has been properly executed and the result has been included in the response payload. (Initial versions won’t show error code in this case)|
|400"BAD REQUEST" | Any of the fields have been not properly performed. The response payload will include further info if available.|
|401"UNAUTHORIZED"|The Capability-token is either corrupted, not valid or does not contain the appropriated credentials|
|403"FORBIDDEN|The response payload will include further info if available.|
|404"NOT FOUND"|No context elements found (Check the discovering parameters/set of attributes)|
|405"METHOD NOT ALLOWED"|Check you’re using POST |
|415"UNSUPPORTED MEDIA TYPE"|Check “Content-type application/json” header and the payload|
|500"INTERNAL SERVER ERROR"|Error accessing Context Manager server/service|

Here you can use the "isPattern" field in "true" and perform slightly more complex searches using regular expressions within the "id". The payload example below searches for all context provided by SocIoTal entities. The response will include all registered entities (using NGSI9) which id starts with “SocIoTal”: 
```
{
	"contextRegistrationResponses": [{
		"contextRegistration": {
			"providingApplication": "http://SocIoTal_CM_V3_IP:PORT/SocIoTal_CM_REST_V3/NGSI10_API"
			"attributes": [{
				"isDomain": "false",
				"name": "AmbientTemperature",
				"type": "http://sensorml.com/ont/swe/property/AmbientTemperature"
			},
			{
				"isDomain": "false",
				"name": "HumidityValue",
				"type": "http://sensorml.com/ont/swe/property/HumidityValue"
			},
			{
				"isDomain": "false",
				"name": "Location",
				"type": "http://sensorml.com/ont/swe/property/Location"
			}],
			"entities": [{
				"id": "SocIoTal:IoTWeek:WeatherStation:Dev_001",
				"type": "urn:x-org:sociotal:resource:device",
				"isPattern": "false"
			}]
		}
	}]
}
```
Using an empty set of attributes (by not providing an “attributes” element, as in the example) in the request, the discovering process searches for any registered entity matching the “entities” element, no matter which attributes have been registered. If a discovering process based on an attribute or a set of attributes is required, the name (or names) of the attribute(s) to search for should be included in the request, within the “attributes” element:

Payload (example):
```
{
	"entities": [{
		"type": "",
		"isPattern": "true",
		"id": "SocIoTal.*"
	}],
	"attributes": ["AmbientTemperature"]
}
```
###subscribeContextAvailability
Allows the asynchronous discovery of the potential set of context entities belonging to an identified type and/or providing desired attributes. This is, by using this method, we will could receive (by POST method) an asynchronous notification (to the “reference” registered callback function) when a new entity is added to SocIoTal group (or an existing one changes), when a new device appears or when a new “AmbientTemperature” attribute is added (by a new entity or an existing one). Also, different options can be combined, in order to subscribe e.g. to devices registered within SocIoTal and providing “AmbientTemperature” information.
```
SocIoTal SERVER     SocIoTal_CM_V3_IP:PORT  
POST                /SocIoTal_CM_REST_V3/NGSI9_API/subscribeContextAvailability
HEADERS             
                    Content-type       application/json
                    Accept             application/json
                    Capability-token   [JSON file/text including SocIoTal Capability token]
                    Community-Token    community-token value 
``` 
Payload (example):
```
{
	"entities": [{
		"type": "urn:x-org:sociotal:resource:device",
		"isPattern": "true",
		"id": "SocIoTal.*"
	}],
	"attributes": ["AmbientTemperature", "HumidityValue"],
	"reference": "http://SocIoTal_CM_V3_IP:PORT/Callback_Apps/Listeners/LogWriterFile", //Add your listeners
	"duration": "P1M"
}
```
Error Messages (status codes):

|errorCode   | Message/additional info |
|-----------:|:-------------------------|
|200"OK"     |The request has been properly executed and the result has been included in the response payload. (Initial versions won’t show error code in this case)|
|400"BAD REQUEST" | Any of the fields have been not properly performed. The response payload will include further info if available.|
|401"UNAUTHORIZED"|The Capability-token is either corrupted, not valid or does not contain the appropriated credentials|
|403"FORBIDDEN|The response payload will include further info if available.|
|405"METHOD NOT ALLOWED"|Check you’re using POST |
|415"UNSUPPORTED MEDIA TYPE"|Check “Content-type application/json” header and the payload|
|500"INTERNAL SERVER ERROR"|Error accessing Context Manager server/service|

The payload is conformed by the following elements:
* **entityIdList and attributeList**: here it is defined the context availability information we are interested in, selecting the context registrations to include in the notifications. In the payload example, as we use regular expressions to define the “id”, the “isPattern” field is set to “true”.
* **reference**: is the callback URL to send notifications. Only one reference can be included per subscribeContextAvailability request. However, you can have several subscriptions on the same context availability elements.
* **duration**: specifies the duration of the subscription. Once the duration expires, the subscription is ignored. The format to specify the duration follows the ISO 8601 standard.  

This request will return a subscriptionId which will identify the context subscription.

Response example:
```
{
    "duration": "P1M",
    "subscriptionId": "55c1bac3d9c4edb2597aee69"
}  
```   

###unsubscribeContextAvailability
Just deletes an existing subscription to discover Context Information. The payload will only contain the “subscriptionId” returned by the “subscribeContextAvailability” method.
```
SocIoTal SERVER     SocIoTal_CM_V3_IP:PORT  
POST                /SocIoTal_CM_REST_V3/NGSI9_API/unsubscribeContextAvailability
HEADERS             
                    Content-type       application/json
                    Accept             application/json
                    Capability-token   [JSON file/text including SocIoTal Capability token]
                    Community-Token    community-token value 
``` 
Payload (example):
```
{
    "subscriptionId": "55a51fbad9e4be3111e2a2d1"
}
```
Error Messages (status codes):

|errorCode   | Message/additional info |
|-----------:|:-------------------------|
|200"OK"     |The request has been properly executed and the result has been included in the response payload. (Initial versions won’t show error code in this case)|
|400"BAD REQUEST" | Any of the fields have been not properly performed. The response payload will include further info if available.|
|401"UNAUTHORIZED"|The Capability-token is either corrupted, not valid or does not contain the appropriated credentials|
|403"FORBIDDEN|The response payload will include further info if available.|
|404"NOT FOUND"|No context elements found (Check the discovering parameters/set of attributes)|
|405"METHOD NOT ALLOWED"|Check you’re using POST |
|415"UNSUPPORTED MEDIA TYPE"|Check “Content-type application/json” header and the payload|
|500"INTERNAL SERVER ERROR"|Error accessing Context Manager server/service|

###updateContextAvailabilitySubscription
This method updates an existing context availability subscription (performed using NGSI9 “subscribeContextAvailability). The request includes, in its payload, the “subscriptionId” element that identifies the subscription to modify and the set of elements to be updated:
```
SocIoTal SERVER     SocIoTal_CM_V3_IP:PORT  
POST                /SocIoTal_CM_REST_V3/NGSI9_API/updateContextAvailabilitySubscription
HEADERS             
                    Content-type       application/json
                    Accept             application/json
                    Capability-token   [JSON file/text including SocIoTal Capability token]
                    Community-Token    community-token value 
``` 
Payload (example):
```
{
	"entities": [{
		"type": "urn:x-org:sociotal:resource:device",
		"isPattern": "true",
		"id": "SocIoTal.*"
	}],
	"attributes": ["HumidityValue"],
	"duration": "P1D",
	"subscriptionId": "54b406a01860a3cc3260a7e0"
}
```
Error Messages (status codes):

|errorCode   | Message/additional info |
|-----------:|:-------------------------|
|200"OK"     |The request has been properly executed and the result has been included in the response payload. (Initial versions won’t show error code in this case)|
|400"BAD REQUEST" | Any of the fields have been not properly performed. The response payload will include further info if available.|
|401"UNAUTHORIZED"|The Capability-token is either corrupted, not valid or does not contain the appropriated credentials|
|403"FORBIDDEN|The response payload will include further info if available.|
|404"NOT FOUND"|No context elements found (Check the discovering parameters/set of attributes)|
|405"METHOD NOT ALLOWED"|Check you’re using POST |
|415"UNSUPPORTED MEDIA TYPE"|Check “Content-type application/json” header and the payload|
|500"INTERNAL SERVER ERROR"|Error accessing Context Manager server/service|

This example will keep the devices, but changes the attributes (this time only devices providing Humidity values will be targeted) and the duration, set to 1 day. 

####What can be updated through a Context Availability Subscription?
Although the payload used by an updateContextAvailabilitySubscription is pretty similar to the one in the subscribeContextAvailability request, not all fields can be updated. In particular, the following fields cannot be updated:
*	subscriptionId (you must include it in the request but you can’t change it)
*	reference

The following fields can be updated:

*	entityIdList 
*	attributeList
*	duration

##NGSI10 API
Oriented to Manage (get, update, discover and subscribe) Context Information. SocIoTal CM’s NGSI10 API is represented by the URI:

```
/SocIoTal_CM_REST_V3/NGSI10_API/{method}
```

###updateContext
Update Context NGSI10 method provides 3 main functionalities (specified through its JSON payload element UPDATEACTION values):
*	APPEND --> to create a new context entity and/or add new attributes to the context (NGSI10 level).
*	UPDATE --> to replace existing attributes values (and metadata) of a given entity (or context element) with the current values
*	DELETE --> removes an existing context entity (only at NGSI10 level. It won’t remove the corresponding –if exists- NGSI9 instance)   

####"updateAction": "APPEND"
If the entity described through “type” and “id” elements does not exist, the given entity (a NEW contextElement) with the set of attributes (context) specified in the JSON payload will be created, included the values also given in the request.

If the entity pointed already exists, it will add all the new attributes specified in the JSON payload to the entity context. No checking of any value included in the attribute elements is initially performed, so temperatures like “-10000 ºC” or “hot” could be added as context values.

When a user registers a resource adding the Community-Token header, the platform will automatically add and manage two new attributes to the entity: “owner” and “update”. The “owner” attribute will specify the userID of the user who has registered the resource, and will be extracted first form the attached Community-Token or, in second choice, from the AuthTokenID header. If no authentication token is attached to the request, the “none” value will be set and all users will be able to update any of its attributes and even delete the context entity. The owner value can be later changed by the owner to point other user. The “update” attribute will describe who will be able to update the resource, if the value is “restricted” only the owner will be able to update it, if it is “open” everyone belonging to the community will be able to update the resource. This value is set by default to “restricted” and can only be changed to “open” by the owner. 

```
SocIoTal SERVER     SocIoTal_CM_V3_IP:PORT  
POST                /SocIoTal_CM_REST_V3/NGSI10_API/updateContext
HEADERS             
                    Content-type       application/json
                    Accept             application/json
                    Capability-token   [JSON file/text including SocIoTal Capability token]
                    Community-Token    community-token value 
``` 
Payload (example):
```
{
	"contextElements": [{
		"type": "urn:x-org:sociotal:resource:device",
		"isPattern": "false",
		"id": "SocIoTal:IoTWeek:WeatherStation:Dev_001",
		"attributes": [{
			"name": "AmbientTemperature",
				"value": "25.44",
				"type": "http://sensorml.com/ont/swe/property/AmbientTemperature",
				"metadatas": [{
					"name": "DateTimeStamp",
					"value": "20141030T113343Z",
					"type": "http://sensorml.com/ont/swe/property/DateTimeStamp"
				},
				{
					"name": "Unit",
					"value": "celsius",
					"type": "http://purl.oclc.org/NET/ssnx/qu/qu#Unit"
				},
				{
					"name": "accuracy",
					"value": "0,5",
					"type": "http://sensorml.com/ont/swe/property/QuantitativeAttributeAccuracy"
				},
                                                                     {
					"name": "DataDescription",
					"value": "float",
					"type": "http://sensorml.com/ont/swe/property/DataDescription"
				}]
			},
			{
				"name": "HumidityValue",
				"value": "59",
				"type": "http://sensorml.com/ont/swe/property/HumidityValue",
				"metadatas": [{
					"name": "DateTimeStamp",
					"value": "20141030T113343Z",
					"type": "http://sensorml.com/ont/swe/property/DateTimeStamp"
				},
				{
					"name": "Unit",
					"value": "percentage",
					"type": "http://purl.oclc.org/NET/ssnx/qu/qu#Unit"
				},
				{
					"name": "accuracy",
					"value": "1",
					"type": "http://sensorml.com/ont/swe/property/QuantitativeAttributeAccuracy"
				},
                                                                     {
					"name": "DataDescription",
					"value": "integer",
					"type": "http://sensorml.com/ont/swe/property/DataDescription"
				}]
			},
			{
				"name": "Location",
				"value": "43.472057, -3.800156",
				"type": "http://sensorml.com/ont/swe/property/Location",
				"metadatas": [{
					"name": "WorldGeographicReferenceSystem",
					"value": "WSG84",
					"type": "http://sensorml.com/ont/swe/property/WorldGeographicReferenceSystem"
				}]
			}]

	}],
	"updateAction": "APPEND"
}
```
Response (example):

```
{
  "contextResponses": [{
    "statusCode": {
      "reasonPhrase": "OK",
      "code": "200"
    },
    "contextElement": {
      "id": "SocIoTal:IoTWeek:WeatherStation:Dev_001",
      "attributes": [{
        "name": "AmbientTemperature",
        "value": "",
        "type": "http://sensorml.com/ont/swe/property/AmbientTemperature",
        "metadatas": [{
          "name": "DateTimeStamp",
          "value": "20141030T113343Z",
          "type": "http://sensorml.com/ont/swe/property/DateTimeStamp"
        }, {
          "name": "Unit",
          "value": "celsius",
          "type": "http://purl.oclc.org/NET/ssnx/qu/qu#Unit"
        }, {
          "name": "accuracy",
          "value": "0,5",
          "type": "http://sensorml.com/ont/swe/property/QuantitativeAttributeAccuracy"
        }, {
          "name": "DataDescription",
          "value": "float",
          "type": "http://sensorml.com/ont/swe/property/DataDescription"
        }]
      }, {
        "name": "HumidityValue",
        "value": "",
        "type": "http://sensorml.com/ont/swe/property/HumidityValue",
        "metadatas": [{
          "name": "DateTimeStamp",
          "value": "20141030T113343Z",
          "type": "http://sensorml.com/ont/swe/property/DateTimeStamp"
        }, {
          "name": "Unit",
          "value": "percentage",
          "type": "http://purl.oclc.org/NET/ssnx/qu/qu#Unit"
        }, {
          "name": "accuracy",
          "value": "1",
          "type": "http://sensorml.com/ont/swe/property/QuantitativeAttributeAccuracy"
        }, {
          "name": "DataDescription",
          "value": "integer",
          "type": "http://sensorml.com/ont/swe/property/DataDescription"
        }]
      }, {
        "name": "Location",
        "value": "",
        "type": "http://sensorml.com/ont/swe/property/Location",
        "metadatas": [{
          "name": "WorldGeographicReferenceSystem",
          "value": "WSG84",
          "type": "http://sensorml.com/ont/swe/property/WorldGeographicReferenceSystem"
        }]
      }, {
        "name": "owner",
        "value": "",
        "type": "identitier:UUID"
      }, {
        "name": "update",
        "value": "",
        "type": "text"
      }],
      "type": "urn:x-org:sociotal:resource:device",
      "isPattern": "false"
    }
  }]
}

```

Error Messages (status codes):

|errorCode   | Message/additional info |
|-----------:|:-------------------------|
|200"OK"     |The request has been properly executed and the result has been included in the response payload. (Initial versions won’t show error code in this case)|
|400"BAD REQUEST" | Any of the fields have been not properly performed. The response payload will include further info if available.|
|401"UNAUTHORIZED"|The Capability-token is either corrupted, not valid or does not contain the appropriated credentials|
|403"FORBIDDEN|The response payload will include further info if available.|
|405"METHOD NOT ALLOWED"|Check you’re using POST |
|415"UNSUPPORTED MEDIA TYPE"|Check “Content-type application/json” header and the payload|
|500"INTERNAL SERVER ERROR"|Error accessing Context Manager server/service|

#####How to manage attributes with the same name
It could happen that you may need to add attributes with the same name and type to an entity. In order to differentiate them we will use a metadata named by ID. For example:

Payload (example):
```
{
    "contextElements": [
        {
            "type": "urn:x-org:sociotal:resource:device",
            "isPattern": "false",
            "id": "SocIoTal:IoTWeek:WeatherStation:Dev_001",
            "attributes": [
                {
                    "name": "AmbientTemperature",
                    "value": "25.4",
                    "type": "http://sensorml.com/ont/swe/property/AmbientTemperature",
                    "metadatas": [
                        {
                            "name": "ID",
                            "value": "ground",
                            "type": "TBD"
                        }
                    ]
                },
                {
                    "name": "AmbientTemperature",
                    "value": "28.2",
                    "type": "http://sensorml.com/ont/swe/property/AmbientTemperature",
                    "metadatas": [
                        {
                            "name": "ID",
                            "value": "wall",
                            "type": "TBD"
                        }
                    ]
                }
            ]
        }
    ],
    "updateAction": "APPEND"
}
```
If we add some equal attributes and we do not use the differentiation by ID name we will receive the error presented below:

Error messages (status codes):

|errorCode   | Message/additional info |
|-----------:|:-------------------------|
|472"     |"request parameter is invalid/not allowed" - Attributes with same name with ID and not ID at the same time in the same entity are forbidden|

#####Structures for attribute values
Apart from simple strings such as "22.5" or "ground", you can use complex structures as **attribute** values (this is not valid for values within metadata). In particular, an attribute can be set to a vector or to a key-value map (usually referred to as an "object").

Payload (example):
```
{
    "contextElements": [
        {
            "type": "urn:x-org:sociotal:resource:device",
            "isPattern": "false",
            "id": "SocIoTal:IoTWeek:WeatherStation:Dev_001",
            "attributes": [
                {
                    "name": "AmbientTemperature",
                    "value": [
                        "22",
                        {"x": ["x1","x2"],
                         "y": "3"
                        },
                        ["z1",
                         "z2"
                        ]
                    ],
                    "type": "http://sensorml.com/ont/swe/property/AmbientTemperature"
                },
                {
                    "name": "Humidity",
                    "value": {
                        "x": {
                            "x1": "a",
                            "x2": "b"
                        },
                        "y": ["y1","y2"]
                    },
                    "type": "http: //sensorml.com/ont/swe/property/HumidityValue"
                }
            ]
        }
    ],
    "updateAction": "APPEND"
}

```
#####"updateAction": "UPDATE"
The Update Action “UPDATE” will put in the existing context of the pointed entity the last value (removing the previous one) measured for the attribute (or list of attributes) specified in the payload, as well as updates the associated metadata (if proceeds).
```
SocIoTal SERVER     SocIoTal_CM_V3_IP:PORT  
POST                /SocIoTal_CM_REST_V3/NGSI10_API/updateContext
HEADERS             
                    Content-type       application/json
                    Accept             application/json
                    Capability-token   [JSON file/text including SocIoTal Capability token]
                    Community-Token    community-token value 
``` 
Payload (example):
```
{
	"contextElements": [{
		"id": "SocIoTal:IoTWeek:WeatherStation:Dev_001",
		"type": "urn:x-org:sociotal:resource:device",
		"isPattern": "false",
		"attributes": [{
			"name": "AmbientTemperature",
				"value": "25.44",
				"type": "http://sensorml.com/ont/swe/property/AmbientTemperature",
				"metadatas": [{
					"name": "DateTimeStamp",
					"value": "20141030T113343Z",
					"type": "http://sensorml.com/ont/swe/property/DateTimeStamp"
				},
				{
					"name": "Unit",
					"value": "celsius",
					"type": "http://purl.oclc.org/NET/ssnx/qu/qu#Unit"
				},
				{
					"name": "accuracy",
					"value": "0,5",
					"type": "http://sensorml.com/ont/swe/property/QuantitativeAttributeAccuracy"
				},
                                                                     {
					"name": "DataDescription",
					"value": "float",
					"type": "http://sensorml.com/ont/swe/property/DataDescription"
				}]
			}]
	}],
	"updateAction": "UPDATE"
}
```

Error Messages (status codes):

|errorCode   | Message/additional info |
|-----------:|:-------------------------|
|200"OK"     |The request has been properly executed and the result has been included in the response payload. (Initial versions won’t show error code in this case)|
|400"BAD REQUEST" | Any of the fields have been not properly performed. The response payload will include further info if available.|
|401"UNAUTHORIZED"|The Capability-token is either corrupted, not valid or does not contain the appropriated credentials|
|403"FORBIDDEN|The response payload will include further info if available.|
|404"NOT FOUND"|No context elements found (Check the discovering parameters/set of attributes)|
|405"METHOD NOT ALLOWED"|Check you’re using POST |
|415"UNSUPPORTED MEDIA TYPE"|Check “Content-type application/json” header and the payload|
|500"INTERNAL SERVER ERROR"|Error accessing Context Manager server/service|

#####"updateAction":"DELETE"
DELETE value is used to:
-	Delete and attribute (and its associated metadata) of a given entity, pointing the selected attribute (or list of attributes) in the payload (but not including the attribute value nor the metadata specified).
-	Delete a whole context entity, by passing no attributes in the payload, only the type, isPattern and id elements.
```
SocIoTal SERVER     SocIoTal_CM_V3_IP:PORT  
POST                /SocIoTal_CM_REST_V3/NGSI10_API/updateContext
HEADERS             
                    Content-type       application/json
                    Accept             application/json
                    Capability-token   [JSON file/text including SocIoTal Capability token]
                    Community-Token    community-token value 
``` 
Payload (example):
```
{
	"contextElements": [{
		"id": "SocIoTal:IoTWeek:WeatherStation:Dev_001",
		"type": "urn:x-org:sociotal:resource:device",
		"isPattern": "false",
		"attributes": [{
			"name": "AmbientTemperature",
			"value": "",
			"type": "http://sensorml.com/ont/swe/property/AmbientTemperature"
		}]
	}],
	"updateAction": "DELETE"
}
```

Error Messages (status codes):

|errorCode   | Message/additional info |
|-----------:|:-------------------------|
|200"OK"     |The request has been properly executed and the result has been included in the response payload. (Initial versions won’t show error code in this case)|
|400"BAD REQUEST" | Any of the fields have been not properly performed. The response payload will include further info if available.|
|401"UNAUTHORIZED"|The Capability-token is either corrupted, not valid or does not contain the appropriated credentials|
|403"FORBIDDEN|The response payload will include further info if available.|
|404"NOT FOUND"|No context elements found (Check the discovering parameters/set of attributes)|
|405"METHOD NOT ALLOWED"|Check you’re using POST |
|415"UNSUPPORTED MEDIA TYPE"|Check “Content-type application/json” header and the payload|
|500"INTERNAL SERVER ERROR"|Error accessing Context Manager server/service|

###queryContext
Retrieval of Context Information. The requestor can specify restrictions on returned Context Information and perform context searching. The standard response includes all the attributes belonging to the given entities with their current values. An empty attributes element in the request will return all the attributes of the entity. If you include an actual list of attributes (e.g. “AmbientTemperature”) only that are retrieved. A powerful feature (based on functionalities provided by Orion Context Broker) is that a regular expression for the entity ID can be used. For example, all SocIoTal Weather Stations context information could be retrieved by using “SocIoTal:IoTWeek:WeatherStation:.*” as “id” and “true” as “isPattern” elements. In the case that a list of context entities are required, a “limit” param can be included, so the response will be limited to the first “n” hits. 
```
SocIoTal SERVER     SocIoTal_CM_V3_IP:PORT  
POST                /SocIoTal_CM_REST_V3/NGSI10_API/queryContext?limit=1
HEADERS             
                    Content-type       application/json
                    Accept             application/json
                    Capability-token   [JSON file/text including SocIoTal Capability token]
                    Community-Token    community-token value 
``` 
Payload (example):
```
{"entities":[
    {"type":"",
     "isPattern":"false",
     "id":"SocIoTal:IoTWeek:WeatherStation:Dev_001"
    }
  ],
"attributes":["AmbientTemperature"]
}
```
Error Messages (status codes):

|errorCode   | Message/additional info |
|-----------:|:-------------------------|
|200"OK"     |The request has been properly executed and the result has been included in the response payload. (Initial versions won’t show error code in this case)|
|400"BAD REQUEST" | Any of the fields have been not properly performed. The response payload will include further info if available.|
|401"UNAUTHORIZED"|The Capability-token is either corrupted, not valid or does not contain the appropriated credentials|
|403"FORBIDDEN|The response payload will include further info if available.|
|404"NOT FOUND"|No context elements found (Check the discovering parameters/set of attributes)|
|405"METHOD NOT ALLOWED"|Check you’re using POST |
|415"UNSUPPORTED MEDIA TYPE"|Check “Content-type application/json” header and the payload|
|500"INTERNAL SERVER ERROR"|Error accessing Context Manager server/service|

Response (example):
```
{
	"errorCode": {
		"details": "Count: 1",
		"reasonPhrase": "OK",
		"code": "200"
	},
	"contextResponses": [{
		"statusCode": {
			"reasonPhrase": "OK",
			"code": "200"
		},
		"contextElement": {
			"id": "SocIoTal:IoTWeek:WeatherStation:Dev_001",
			"attributes": [{
				"name": "AmbientTemperature",
				"value": "25.44",
				"type": "http://sensorml.com/ont/swe/property/AmbientTemperature",
				"metadatas": [{
					"name": "DateTimeStamp",
					"value": "20141030T113343Z",
					"type": "http://sensorml.com/ont/swe/property/DateTimeStamp"
				},
				{
					"name": "Unit",
					"value": "celsius",
					"type": "http://purl.oclc.org/NET/ssnx/qu/qu#Unit"
				},
				{
					"name": "accuracy",
					"value": "0,5",
					"type": "http://sensorml.com/ont/swe/property/QuantitativeAttributeAccuracy"
				},
                                                                     {
					"name": "DataDescription",
					"value": "float",
					"type": "http://sensorml.com/ont/swe/property/DataDescription"
				}]
			}],
			"type": "urn:x-org:sociotal:resource:device",
			"isPattern": "false"
		}
	}]
}
```

###subscribeContext
According to NGSI10 specification, this method provides asynchronous retrieval of specified context information. Based on NGSI and the ORION context broker provided by FI-WARE, SocIoTal Context Manager will provide 3 different notification triggers:
-	ONTIMEINTERVAL: will send a notification when the time interval specified in the “notifyConditions” element is reached.
-	ONCHANGE: provides a notification every time a change in the specified context attributes happens
-	ONVALUE (currently not implemented)
```
SocIoTal SERVER     SocIoTal_CM_V3_IP:PORT  
POST                /SocIoTal_CM_REST_V3/NGSI10_API/subscribeContext
HEADERS             
                    Content-type       application/json
                    Accept             application/json
                    Capability-token   [JSON file/text including SocIoTal Capability token]
                    Community-Token    community-token value 
``` 
Payload **ONCHANGE** (example):
```
{
	"entities": [{
		"type": "urn:x-org:sociotal:resource:device",
		"isPattern": "false",
		"id": "SocIoTal:IoTWeek:WeatherStation:Dev_001"
	}],
	"reference": "http://SocIoTal_CM_V3_IP:PORT/Callback_Apps/Listeners/LogWriterFile", //please write here your reference listener
	"duration": "P1M",
	"notifyConditions": [{
		"type": "ONCHANGE",
		"condValues": ["AmbientTemperature"]
	}],
	"throttling": "PT5S"
}
```
Payload **ONTIMEINTERVAL** (example):
```
{
	"entities": [{
		"type": "urn:x-org:sociotal:resource:device",
		"isPattern": "false",
		"id": "SocIoTal:IoTWeek:WeatherStation:Dev_001"
	}],
	"attributes": ["HumidityValue"],
	"reference": "http://SocIoTal_CM_V3_IP:PORT/Callback_Apps/Listeners/LogWriterFile", //please write here your reference listener
	"duration": "P1M",
	"notifyConditions": [{
		"type": "ONTIMEINTERVAL",
		"condValues": ["PT10S"]
	}]
}
```
Error Messages (status codes):

|errorCode   | Message/additional info |
|-----------:|:-------------------------|
|200"OK"     |The request has been properly executed and the result has been included in the response payload. (Initial versions won’t show error code in this case)|
|400"BAD REQUEST" | Any of the fields have been not properly performed. The response payload will include further info if available.|
|401"UNAUTHORIZED"|The Capability-token is either corrupted, not valid or does not contain the appropriated credentials|
|403"FORBIDDEN|The response payload will include further info if available.|
|405"METHOD NOT ALLOWED"|Check you’re using POST |
|415"UNSUPPORTED MEDIA TYPE"|Check “Content-type application/json” header and the payload|
|500"INTERNAL SERVER ERROR"|Error accessing Context Manager server/service|


*	**“entities”** and **“attributes”** define which context elements will be included in the notification message. They work the same way as in the queryContext request, so lists of attributes or patterns in the entity id can be included to specify a set of entities and/or attributes the requestor would like to be subscribed.
*	**“reference”** element specifies the callback function where the Context Manager is going to send the notifications (when happen). It will POST a JSON object including the context information to the URL pointed here.
*	**“duration”** gives the subscription duration, specified using the ISO 8601 standard format, for example “P1M” means 1 moth. 
*	**“condValues”** specifies:
  * **ONCHANGE** subscription: the attribute or set of attributes that, when changing, triggers a notification.
  * **ONTIMEINTERVAL** subscription: the time between received notifications.
*	**“throttling”** specifies a minimum inter-notification arrival time. So, setting throttling to 5 seconds as in the example above makes that a notification will not be sent if a previous notification was sent less than 5 seconds ago, no matter how many actual changes take place in that period.

Response (example):
```
{
  "subscribeResponse" : {
     “duration”: "P1M",
     “throttling”: "PT5S",  //if “ONCHANGE” type is selected 
     “subscriptionId” : "51de3b21e7256c1b36dad955",
  }
}
```
The response given by the SocIoTal context manager will include the subscription ID, used lately to modify and/or delete it.

###unsubscribeContext
This method deletes the context subscription pointed by the “subscriptionId” element of the payload.

```
SocIoTal SERVER     SocIoTal_CM_V3_IP:PORT  
POST                /SocIoTal_CM_REST_V3/NGSI10_API/unsubscribeContext
HEADERS             
                    Content-type       application/json
                    Accept             application/json
                    Capability-token   [JSON file/text including SocIoTal Capability token]
                    Community-Token    community-token value 
``` 
Payload (example):
```
{
	"subscriptionId" : "51de3b21e7256c1b36dad955"
}
```

Error Messages (status codes):

|errorCode   | Message/additional info |
|-----------:|:-------------------------|
|200"OK"     |The request has been properly executed and the result has been included in the response payload. (Initial versions won’t show error code in this case)|
|400"BAD REQUEST" | Any of the fields have been not properly performed. The response payload will include further info if available.|
|401"UNAUTHORIZED"|The Capability-token is either corrupted, not valid or does not contain the appropriated credentials|
|403"FORBIDDEN|The response payload will include further info if available.|
|404"NOT FOUND"|No context elements found (Check the discovering parameters/set of attributes)|
|405"METHOD NOT ALLOWED"|Check you’re using POST |
|415"UNSUPPORTED MEDIA TYPE"|Check “Content-type application/json” header and the payload|
|500"INTERNAL SERVER ERROR"|Error accessing Context Manager server/service|

###updateContextSubscription
Subscriptions can be updated using this NGSI10 updateContextSubscription method. The request includes a subscriptionId that identifies the subscription to modify, and the actual update payload, including the new values of the subscription the requester would like to change. 

```
SocIoTal SERVER     SocIoTal_CM_V3_IP:PORT  
POST                /SocIoTal_CM_REST_V3/NGSI10_API/updateContextSubscription
HEADERS             
                    Content-type       application/json
                    Accept             application/json
                    Capability-token   [JSON file/text including SocIoTal Capability token]
                    Community-Token    community-token value 
``` 
Payload [ONCHANGE] **e.g. changes the duration, the attribute triggering the notification and the throttling**
```
{
	"subscriptionId" : "51de3b21e7256c1b36dad955",
	"duration": "P2M",
	"notifyConditions": [{
		"type": "ONCHANGE",
		"condValues": ["HumidityValue"]
	}],
	"throttling": "PT10S"
}
```
Payload [ONTIMEINTERVAL] **e.g. changes the time interval**
```
{
	"subscriptionId" : "51de3b21e7256c1b36dad955",
	"notifyConditions": [{
		"type": "ONTIMEINTERVAL",
		"condValues": ["PT20S"]
	}]
}
```
Error Messages (status codes):

|errorCode   | Message/additional info |
|-----------:|:-------------------------|
|200"OK"     |The request has been properly executed and the result has been included in the response payload. (Initial versions won’t show error code in this case)|
|400"BAD REQUEST" | Any of the fields have been not properly performed. The response payload will include further info if available.|
|401"UNAUTHORIZED"|The Capability-token is either corrupted, not valid or does not contain the appropriated credentials|
|403"FORBIDDEN|The response payload will include further info if available.|
|404"NOT FOUND"|No context elements found (Check the discovering parameters/set of attributes)|
|405"METHOD NOT ALLOWED"|Check you’re using POST |
|415"UNSUPPORTED MEDIA TYPE"|Check “Content-type application/json” header and the payload|
|500"INTERNAL SERVER ERROR"|Error accessing Context Manager server/service|

####What can be updated in a Context Subscription?
Not all the fields can be updated through the updateContextSubscription request. In particular, the following fields can’t be updated:
*	subscriptionId (you must include it in the request but you can’t change it)
*	entityIDList
*	attributeList
*	reference

The following fields can be modified:

*	notifyConditions
*	throttling
*	duration
*	restriction

##Extended methods
In addition to the pure NGSI9 and 10 interfaces, SocIoTal CM implements a set of extended functionalities to facilitate the use of its features. SocIoTal CM’s Extended methods API is represented by the URI:
```
/SocIoTal_CM_REST_V3/EXTENDED/{method}
```

###createContextEntity
This method creates an entity and registers it through both NGSI9 and NGSI10.The "entity" element describes the entity for both NGSI0 and NGSI10. The "attributes" element describes the information about entity's attributes needed to perform the registration in NGSI9 (name and type) and NGSI10 (name, type and value). Finally, the "duration" and the "providingApplication" are provided in order to serve this info to NGSI9. If the duration is not provided a default value of PT24H is set. 
```
SocIoTal SERVER     SocIoTal_CM_V3_IP:PORT  
POST                /SocIoTal_CM_REST_V3/EXTENDED/createContextEntity
HEADERS             
                    Content-type       application/json
                    Accept             application/json
                    Capability-token   [JSON file/text including SocIoTal Capability token]
                    Community-Token    community-token value 
``` 
Payload (example):
```
{
	"entity": {
		"type": "urn:x-org:sociotal:resource:device",
		"isPattern": "false",
		"id": "SocIoTal:IoTWeek:WeatherStation:Dev_001"
	},
	"attributes": [{
		"name": "AmbientTemperature",
		"value": "25.44",
		"type": "http://sensorml.com/ont/swe/property/AmbientTemperature",
		"metadatas": [{
			"name": "DateTimeStamp",
			"value": "20141030T113343Z",
			"type": "http://sensorml.com/ont/swe/property/DateTimeStamp"
		},
		{
			"name": "Unit",
			"value": "celsius",
			"type": "http://purl.oclc.org/NET/ssnx/qu/qu#Unit"
		},
		{
			"name": "accuracy",
			"value": "0,5",
			"type": "http://sensorml.com/ont/swe/property/QuantitativeAttributeAccuracy"
		},
		{
			"name": "DataDescription",
			"value": "float",
			"type": "http://sensorml.com/ont/swe/property/DataDescription"
		}]
	},
	{
		"name": "HumidityValue",
		"value": "59",
		"type": "http://sensorml.com/ont/swe/property/HumidityValue",
		"metadatas": [{
			"name": "DateTimeStamp",
			"value": "20141030T113343Z",
			"type": "http://sensorml.com/ont/swe/property/DateTimeStamp"
		},
		{
			"name": "Unit",
			"value": "percentage",
			"type": "http://purl.oclc.org/NET/ssnx/qu/qu#Unit"
		},
		{
			"name": "accuracy",
			"value": "1",
			"type": "http://sensorml.com/ont/swe/property/QuantitativeAttributeAccuracy"
		},
		{
			"name": "DataDescription",
			"value": "integer",
			"type": "http://sensorml.com/ont/swe/property/DataDescription"
		}]
	},
	{
		"name": "Location",
		"value": "43.472057, -3.800156",
		"type": "http://sensorml.com/ont/swe/property/Location",
		"metadatas": [{
			"name": "WorldGeographicReferenceSystem",
			"value": "WSG84",
			"type": "http://sensorml.com/ont/swe/property/WorldGeographicReferenceSystem"
		}]
	}],
	"duration": "PT1H",
    "providingApplication": "http://SocIoTal_CM_V3_IP:PORT/SocIoTal_CM_REST_V3/NGSI10_API"
}
```
Error Messages (status codes)

|errorCode   | Message/additional info |
|-----------:|:-------------------------|
|200"OK"     |The request has been properly executed and the result has been included in the response payload. (Initial versions won’t show error code in this case)|
|400"BAD REQUEST"|The response payload will include further info if available.|
|401"UNAUTHORIZED"|The Capability-token is either corrupted, not valid or does not contain the appropriated credentials|
|403"FORBIDDEN"|The response payload will include further info if available.|
|405"METHOD NOT ALLOWED"|Check you’re using POST |
|409"CONFLICT"| device_ID already exists within NGSI9 and/or NGSI10 |
|500"INTERNAL SERVER ERROR"|Error accessing Context Manager server/service|

Response (example):
```
{
  "id": "SocIoTal:IoTWeek:WeatherStation:Dev_001",
  "duration": "PT1H",
  "registrationId": "561e8609d92469c5e54bd1af"
}
```
###deleteContextEntity
This method deletes an entity in NGSI9 and/or NGSI10. The "id" will be the responsible to identify the entity to be deleted in NGSI10. On the other hand, the "registrationId" will point the entity to be deleted in NGSI9 and it can be obtained from the response when registering the entity through NGSI9 or using the extended method "createContextEntity". 
```
SocIoTal SERVER     SocIoTal_CM_V3_IP:PORT  
DELETE              /SocIoTal_CM_REST_V3/EXTENDED/deleteContextEntity
HEADERS             
                    Content-type       application/json
                    Accept             application/json
                    Capability-token   [JSON file/text including SocIoTal Capability token]
                    Community-Token    community-token value 
``` 

Payload (example)
```
{
  "id": "SocIoTal:IoTWeek:WeatherStation:Dev_001",
  "registrationId": "561e8609d92469c5e54bd1af"
}
```
Error Messages (status codes)

|errorCode   | Message/additional info |
|-----------:|:-------------------------|
|200"OK"     |The request has been properly executed and the result has been included in the response payload. (Initial versions won’t show error code in this case)|
|400"BAD REQUEST"|The response payload will include further info if available.|
|401"UNAUTHORIZED"|The Capability-token is either corrupted, not valid or does not contain the appropriated credentials|
|403"FORBIDDEN"|The response payload will include further info if available.|
|404"NOT FOUND"|No context elements found (Check the discovering parameters/set of attributes)|
|405"METHOD NOT ALLOWED"|Check you’re using POST |
|500"INTERNAL SERVER ERROR"|Error accessing Context Manager server/service|

Response (example)
```
{
  "NGSI9Resp": {
    "duration": "PT1S",
    "registrationId": "561e8609d92469c5e54bd1af"
  },
  "NGSI10Resp": {
    "contextResponses": [
      {
        "statusCode": {
          "reasonPhrase": "OK",
          "code": "200"
        },
        "contextElement": {
          "id": "SocIoTal:IoTWeek:WeatherStation:Dev_001",
          "type": "urn:x-org:sociotal:resource:device",
          "isPattern": "false"
        }
      }
    ]
  }
}
```
###queryContext by entityID
Retrieval of Context Information. This method (not NGSI native) will retrieve the whole current context of the Entity ID passed as an http parameter.
```
SocIoTal SERVER     SocIoTal_CM_V3_IP:PORT  
GET                 /SocIoTal_CM_REST_V3/EXTENDED/queryContext/Entity_ID
HEADERS             
                    Content-type       application/json
                    Accept             application/json
                    Capability-token   [JSON file/text including SocIoTal Capability token]
                    Community-Token    community-token value 
``` 
Call example: 
```
IP:PORT/SocIoTal_CM_REST_V3/EXTENDED/queryContext/SocIoTal:IoTWeek:WeatherStation:Dev_001
```

Error Messages (status codes)

|errorCode   | Message/additional info |
|-----------:|:-------------------------|
|200"OK"     |The request has been properly executed and the result has been included in the response payload. (Initial versions won’t show error code in this case)|
|401"UNAUTHORIZED"|The Capability-token is either corrupted, not valid or does not contain the appropriated credentials|
|403"FORBIDDEN|The response payload will include further info if available.|
|404"NOT FOUND"|No context elements found (Check the discovering parameters/set of attributes)|
|405"METHOD NOT ALLOWED"|Check you’re using POST |
|500"INTERNAL SERVER ERROR"|Error accessing Context Manager server/service|

Response (example):
```
{
  "errorCode": {
    "details": "Count: 1",
    "reasonPhrase": "OK",
    "code": "200"
  },
  "contextResponses": [{
    "statusCode": {
      "reasonPhrase": "OK",
      "code": "200"
    },
    "contextElement": {
      "id": "SocIoTal:IoTWeek:WeatherStation:Dev_001",
      "attributes": [{
        "name": "AmbientTemperature",
        "value": "25.44",
        "type": "http://sensorml.com/ont/swe/property/AmbientTemperature",
        "metadatas": [{
          "name": "DateTimeStamp",
          "value": "20141030T113343Z",
          "type": "http://sensorml.com/ont/swe/property/DateTimeStamp"
        }, {
          "name": "Unit",
          "value": "celsius",
          "type": "http://purl.oclc.org/NET/ssnx/qu/qu#Unit"
        }, {
          "name": "accuracy",
          "value": "0,5",
          "type": "http://sensorml.com/ont/swe/property/QuantitativeAttributeAccuracy"
        }, {
          "name": "DataDescription",
          "value": "float",
          "type": "http://sensorml.com/ont/swe/property/DataDescription"
        }]
      }, {
        "name": "HumidityValue",
        "value": "59",
        "type": "http://sensorml.com/ont/swe/property/HumidityValue",
        "metadatas": [{
          "name": "DateTimeStamp",
          "value": "20141030T113343Z",
          "type": "http://sensorml.com/ont/swe/property/DateTimeStamp"
        }, {
          "name": "Unit",
          "value": "percentage",
          "type": "http://purl.oclc.org/NET/ssnx/qu/qu#Unit"
        }, {
          "name": "accuracy",
          "value": "1",
          "type": "http://sensorml.com/ont/swe/property/QuantitativeAttributeAccuracy"
        }, {
          "name": "DataDescription",
          "value": "integer",
          "type": "http://sensorml.com/ont/swe/property/DataDescription"
        }]
      }, {
        "name": "Location",
        "value": "43.472057, -3.800156",
        "type": "http://sensorml.com/ont/swe/property/Location",
        "metadatas": [{
          "name": "WorldGeographicReferenceSystem",
          "value": "WSG84",
          "type": "http://sensorml.com/ont/swe/property/WorldGeographicReferenceSystem"
        }]
      }, {
        "name": "owner",
        "value": "be54ac16-5a6f-413f-9e73-6c29b236924a",
        "type": "identitier:UUID"
      }, {
        "name": "update",
        "value": "restricted",
        "type": "text"
      }],
      "type": "urn:x-org:sociotal:resource:device",
      "isPattern": "false"
    }
  }]
}

```