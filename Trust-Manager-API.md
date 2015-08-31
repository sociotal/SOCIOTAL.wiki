# Trust Manager API
Trust Manager (TM) is envisioned as a mixture of the REST webservice and logic with a set of different rules for building a reputation score. Generic model for rules enables mapping between provided JSON format and relational database for mining and extraction of rules previously added over a registration API. The crucial component that Trust Manager utilize to continuously maintain the updated version of score in respect to last attribute value changes is the SocIoTal Context Manager. 

## Rule registration
Registration is a process that must be done for each application that consumes final reputation score and this is a first operation that initiates the start of the score quantification. THIS should be the first operation that initiates the start of reputation computation. Trust Manager is comparing two attribute values or attribute value against custom value and assigns 5 if condition is true and 1 if not. Final score is a mean of all conditions. 

```
SERVER              SERVER_IP 
POST                /TrustManagerSociotal/rest/api/registerRules/
HEADERS             
                    Content-type       application/json
                    Accept             application/json
```
Payload (example):
```
 
[ 
  { 
    "applicationId":"iot_week",
    "attribute":{ 
      "deviceId":"SocIoTal:UNIS:SmartphoneContext:VirtualSmartphoneContext_002",
      "name":"SocialRelation"
    },

    "operandKeyword":"IS",

    "compareAttribute":{ 
         
      "value":"SOCIAL",
      "type":"String"
    }
    
   
  },

  { 
    "applicationId":"iot_week",
    "attribute":{ 
      "deviceId":"SocIoTal:UNIS:SmartphoneContext:VirtualSmartphoneContext_002",
      "name":"SocialRelation"
    },
   
   "operandKeyword":"IS",

    "compareAttribute":{ 
      "value":"PERSONAL",
     "type":"String"

    }    

  },
  
  { 
    "applicationId":"iot_week",
    "attribute":{ 
      "deviceId":"SocIoTal:UNIS:SmartphoneContext:VirtualSmartphoneContext_001",
      "name":"SocialRelation"
    },

    "operandKeyword":"IS",

    "compareAttribute":{ 
         
      "value":"SOCIAL",
      "type":"String"
    }
    
   
  },

  { 
    "applicationId":"iot_week",
    "attribute":{ 
      "deviceId":"SocIoTal:UNIS:SmartphoneContext:VirtualSmartphoneContext_001",
      "name":"SocialRelation"
    },
   
   "operandKeyword":"IS",

    "compareAttribute":{ 
      "value":"PERSONAL",
     "type":"String"

    }    

  }
]

```
The payload includes a list of rules elements, each one with the following information:
* appicationId: unique ID of the application that starts the reputation computation 
* attribute: an attribute with value that is going to be compared 
operandKeyword: keyword used for comparing two attribute, if one attribute value IS, GRATER, LESS or ISNOT equal to another attribute value (or custom provided value). Only IS is implemented right now 
* compareAttr: value used for comparison. If this is not an attribute then its type should be  "type":"String"

Error Messages (status codes):

|errorCode   | Message/additional info |
|-----------:|:-------------------------|
|200"OK"     |The request has been properly executed|
|400"BAD REQUEST" | Any of the fields have been not properly performed.|

## Reputation query

Reputation score can be queried by the application_Id used during rule registration process. Query context is described in [SocIoTal Context Manager API](https://github.com/sociotal/SOCIOTAL/wiki/SocIoTal-Context-Manager). Example of the final payload that application gets after queryContext is given below.
```
{
	"contextElements": [{
		"id": "applicationID",
		"type": "SocIoTal_Resource:Reputation",
		"isPattern": "false",
		"attributes": [{
			"name": "Reputation",
			"value": "4",
			"type": "float"			
		}]
	}],
	"updateAction": "APPEND"
}
```