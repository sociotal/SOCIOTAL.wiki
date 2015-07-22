# SocIoTal Context Manager API

SocIoTal Context Manager (SCM) will provide a standard REST API OMA compliant, implementing both NGSI9 and NGSI10 to gain access to context information and manage context entities. SCM implements authentication support and PEP (Policy Enforcement Point) functionalities based on the SocIoTal Capability Token developed within SocIoTal project.

## NGSI9 API
Oriented to Manage Context Entities: define, register, modify, discover and subscribe context entities and their attributes. It can be seen as a Context Entities Directory, (or a RESOURCE DIRECTORY) providing info about the entities registered and their set of attributes but not attribute values.

SocIoTal Context Manager NGSI9 API is represented by the URI:

```
/SocIoTal_CM_REST_V2/NGSI9_API/{method}

```

###registerContext
Register NEW Context Entities or UPDATE existing ones, including their attribute names and availability. THIS should be the first operation to be performed when creating a new Context Entity.
```
SocIoTal SERVER     SocIoTal_CM_V2_IP:PORT  
POST                /SocIoTal_CM_REST_V2/NGSI9_API/registerContext
HEADERS             
                    Content-type       application/json
                    Accept             application/json
                    Capability-token   [JSON file/text including SocIoTal Capability token]
```

Payload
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
		"providingApplication": "http://capella.tlmat.unican.es:3500/SocIoTal_Context_UC_REST/NGSI10_API"
	}],
	"duration": "P1M"
}
```
The payload includes a list of **contextRegistration** elements, each one with the following information:
* **entities**: entities to be registered; the example only shows one entity (SocIoTal:IoTWeek:WeatherStation:Dev_001) but one payload can be used to register several entities (if they share the same set of attributes) by just adding them as a list of entities. For each entity we specify a **type** and an **ID**. The isPattern field is not actually used in registerContext, so it always has a value of "false".
* **attributes**: a list of attributes to register for the entities. In our case, they are the “AmbientTemperature”, “HumidityValue” and “Location” attributes, according to what have been discussed within SocIoTal related to Context Model. For each one, we define a name, a type and whether it is a domain attribute or not. Current version of SocIoTal Context Manager does not support domain attributes, so isDomain must always be set to "false". IMPORTANT, this set of attributes will be defined for all entities within the list specified above.
* **providing application** (or Context Provider):  the URL that represents the actual context information for the entities and attributes being registered. In the example we are assuming that all the sensors info (attribute values) are provided by [http://capella.tlmat.unican.es:3500/SocIoTal_Context_UC_REST/NGSI10_API] (currently, just an example). IMPORTANT: if we’re defining a list of entities within the same registration request, all will share the same “providing application” value.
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
		"providingApplication": "http://capella.tlmat.unican.es:3500/SocIoTal_Context_UC_REST/NGSI10_API"
	}],
	"duration": "PT1H",
	"registrationId": "549304a81860a3e2039f5ae4"
}
```
This is the way to **MODIFY** existing context registrations. The example above changes de duration of the registered context to 1 hour, but other attributes, types or names could also be modified by including them in the “registerContext” payload.
OMA NGSI9 does not (currently) provide methods to **DELETE** context registrations.
**PROVIDING APPLICATION** element: as mentioned above, this element will provide (when discovering request is performed) the URL of the service providing the related Context Information --> The Context Provider. 

Using ORION Context Broker when implementing SocIoTal Context Manager (centralized), when a query or update operation (NGSI10) is requested and the targeted context element is not stored locally (i.e. in Orion’s internal database) but a Context Provider is registered (“providingApplication” element is defined) for that context element, then this request (NGSI10 context query/update) will be forwarded to the Context Provider URL specified. In this case, Orion acts as a pure "NGSI proxy" (i.e. doesn't cache the result of the query internally) and, from the point of view of the client launching the original request, the process is mostly transparent. In this case, the Context Provider specified is supposed to implement the NGSI10 API (at least partially) to support the query/update operation.

###discoverContextAvailability
Allows the synchronous discovery of Context Entities previously registered, providing access to their context structure (entities’ ID, set of attributes and providing applications).

```
SocIoTal SERVER     SocIoTal_CM_V2_IP:PORT  
POST                /SocIoTal_CM_REST_V2/NGSI9_API/discoverContextAvailability
HEADERS             
                    Content-type       application/json
                    Accept             application/json
                    Capability-token   [JSON file/text including SocIoTal Capability token]
``` 
Payload
```
{
	"entities": [{
		"type": "",
		"isPattern": "true",
		"id": "SocIoTal.*"
	}]
}

```
This example searches for all context provided by SocIoTal entities. The response will include all registered (using NGSI9) entities which id starts with “SocIoTal”: 
```
{
	"contextRegistrationResponses": [{
		"contextRegistration": {
			"providingApplication": "http://capella.tlmat.unican.es:3500/SocIoTal_Context_UC_REST/NGSI10_API"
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
SocIoTal SERVER     SocIoTal_CM_V2_IP:PORT  
POST                /SocIoTal_CM_REST_V2/NGSI9_API/subscribeContextAvailability
HEADERS             
                    Content-type       application/json
                    Accept             application/json
                    Capability-token   [JSON file/text including SocIoTal Capability token]
``` 
Payload
```
{
	"entities": [{
		"type": "urn:x-org:sociotal:resource:device",
		"isPattern": "true",
		"id": "SocIoTal.*"
	}],
	"attributes": ["AmbientTemperature", "HumidityValue"],
	"reference": "http://capela.unican.es:1650/Callback_Apps/Listeners/LogWriterFile",
	"duration": "P1M"
}
```
This request will return a subscriptionId which will identify the context subscription.

###unsubscribeContextAvailability
Just deletes an existing subscription to discover Context Information. The payload will only contain the “subscriptionId” returned by the “subscribeContextAvailability” method.
```
SocIoTal SERVER     SocIoTal_CM_V2_IP:PORT  
POST                /SocIoTal_CM_REST_V2/NGSI9_API/unsubscribeContextAvailability
HEADERS             
                    Content-type       application/json
                    Accept             application/json
                    Capability-token   [JSON file/text including SocIoTal Capability token]
``` 
Payload
```
{
    "subscriptionId": "55a51fbad9e4be3111e2a2d1"
}
```
###updateContextAvailabilitySubscription
This method updates an existing context availability subscription (performed using NGSI9 “subscribeContextAvailability). The request includes, in its payload, the “subscriptionId” element that identifies the subscription to modify and the set of elements to be updated:
```
SocIoTal SERVER     SocIoTal_CM_V2_IP:PORT  
POST                /SocIoTal_CM_REST_V2/NGSI9_API/updateContextAvailabilitySubscription
HEADERS             
                    Content-type       application/json
                    Accept             application/json
                    Capability-token   [JSON file/text including SocIoTal Capability token]
``` 
Payload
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
Oriented to Manage (get, update, discover and subscribe) Context Information. Version 2 of the SocIoTal CM’s NGSI10 API is represented by the URI:

```
/SocIoTal_CM_REST_V2/NGSI10_API/{method}
```



