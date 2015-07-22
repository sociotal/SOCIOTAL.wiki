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


