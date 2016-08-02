# SocIoTal User Environment (UserEnv) API


##Endpoints Base URL

SocIoTal UserEnv base URL is: **`https://sociotal.crs4.it/api`**

Although the API endpoints can be reached also through http protocol, **using https protocol is highly recommended**.

Next versions of API could deprecate http.



##API Authorization
ALL the endpoints **require** authentication & authorization through an **Authorization Token** (AUTH_TOKEN).

**AUTH_TOKEN** **must** be provided using the **`access_token`** URL param in **every** API call.

AUTH_TOKEN is an unique token associated to a UserEnv user and can be obtained from the user profile web page.


##Supported Formats
ALL the endpoints requests and response bodies are represented in **JSON** format. It is the only supported format.

***
##Channel Management API
A **Channel** is an API connector that allows interfacing the UserEnv to a SocIoTal API (eg. A SocIoTal Context Manager) or to a 3rd party device API (e.g., Xively), or a social/online service (eg. Facebook). Each category of device or services to be managed in the UserEnv will have a corresponding Channel.

### createChannel
Create a new Channel inside the User Environment. A Channel is created following a set of templates. One of this template is the SocIoTal Channel. 

```
POST /channels?access_token=AUTH_TOKEN

HEADERS:
          
     Content-Type: application/json
```

**REQUEST PAYLOAD**:

 `channel_type`: string, the Channel type (required);

 `title`: string, Channel title (required); 

 `context`: string, the name of the context;

 `unit`: string, unit of measurement for the sensor data;

 `tags`: string, comma separated list of tags associated to the Channel




**REQUEST PAYLOAD (example)**:

```javascript
{ 
 "channel_type": "DebugChannel",
 "title": "MyTemperature",
 "context": "bed room",
 "unit": "centigrade",
 "description": "this is my temperature sensor in my bed room",
 "tags": "bed, room, sens" 
}
```


**STATUS CODES and ERROR MESSAGES**

|Status Code   | Message/additional info |
|-----------:|:-------------------------|
|201 Created     | New Channel successfully created|
|401 Unauthorized | AUTH_TOKEN missing or not valid|
|400 Bad Request | Check JSON payload, the request is malformed|           

***

### updateChannel
Update a user's Channel inside the User Environment.

```
PUT /channels/:channelId?access_token=AUTH_TOKEN

URL Params:
    
      channelId: the Channel Id

HEADERS:
          
     Content-Type: application/json
```

**REQUEST PAYLOAD**:

 `channel_type`: string, the Channel type (required);

 `title`: string, Channel title (required); 

 `context`: string, the name of the context;

 `unit`: string, unit of measurement for the sensor data;

 `tags`: string, comma separated list of tags associated to the Channel




**REQUEST PAYLOAD (example)**:

```javascript
{ 
 "channel_type": "DebugChannel",
 "title": "MyTemperature",
 "context": "bed room",
 "unit": "centigrade",
 "description": "this is my temperature sensor in my bed room",
 "tags": "bed, room, sens" 
}
```


**STATUS CODES and ERROR MESSAGES**

|Status Code   | Message/additional info |
|-----------:|:-------------------------|
|200 Ok     | Channel successfully updated|
|404 Not Found | No Channel found with specified `channelId`|
|401 Unauthorized | AUTH_TOKEN missing or not valid|
|400 Bad Request | Check JSON payload, the request is malformed|           

***

### deleteChannel
Remove a user's Channel from the User Environment.

```
DELETE /channels/:channelId?access_token=AUTH_TOKEN

URL Params:
    
      channelId: the Channel Id
```


**STATUS CODES and ERROR MESSAGES**

|Status Code   | Message/additional info |
|-----------:|:-------------------------|
|200 Ok     | Channel successfully deleted|
|404 Not Found | No Channel found with specified `channelId`|
|401 Unauthorized | AUTH_TOKEN missing or not valid|

***

### getChannelList
Return the list of all the Channels belonging to a user.

```
GET /channels?access_token=AUTH_TOKEN
```

**RESPONSE (example)**:

```javascript
{
    "channels": [
        {
            "id": "54e4bd424f38c75d3047fe46",
            "_type": "GenericDeviceChannel",
            "user": {
                "_id": "543e77c7814100d1110479e3",
                "username": "Test",
                "name": "UserTest"
            },
            "context": "12",
            "unit": "centigrade",
            "__v": 0,
            "connections": [],
            "interval_sec": 60,
            "createdAt": "2015-02-18T16:26:42.593Z",
            "image": {
                "files": []
            },
            "isRunning": false,
            "outbox": [],
            "inbox": [],
            "tags": [
                "bed",
                " room",
                " sens"
            ],
            "description": "this is my temperature sensor in my bed room",
            "channel_type": "GenericDeviceChannel",
            "title": "MyTemperature"
        },
        ...
     ]
}

```


**STATUS CODES and ERROR MESSAGES**

|Status Code   | Message/additional info |
|-----------:|:-------------------------|
|200 Ok     | Valid request|
|401 Unauthorized | AUTH_TOKEN missing or not valid|
        

***

### getChannelInformation
Return a Channel data representation

```
GET /channels/:channelId?access_token=AUTH_TOKEN

URL Params:
    
      channelId: the Channel Id
```

**RESPONSE (example)**:

```javascript
{
            "id": "54e4bd424f38c75d3047fe46",
            "_type": "GenericDeviceChannel",
            "user": {
                "_id": "543e77c7814100d1110479e3",
                "username": "Test",
                "name": "UserTest"
            },
            "context": "12",
            "unit": "centigrade",
            "__v": 0,
            "connections": [],
            "interval_sec": 60,
            "createdAt": "2015-02-18T16:26:42.593Z",
            "image": {
                "files": []
            },
            "isRunning": false,
            "outbox": [],
            "inbox": [],
            "tags": [
                "bed",
                " room",
                " sens"
            ],
            "description": "this is my temperature sensor in my bed room",
            "channel_type": "GenericDeviceChannel",
            "title": "MyTemperature"
       
}

```

**STATUS CODES and ERROR MESSAGES**

|Status Code   | Message/additional info |
|-----------:|:-------------------------|
|200 Ok     | Valid request|
|404 Not Found | No Channel found with specified `channelId`|
|401 Unauthorized | AUTH_TOKEN missing or not valid|


***

### getChannelData
Return the data stored in the channel of all the Channels belonging to a user.

```
GET /channels/:id/data?access_token=AUTH_TOKEN&limit=2&skip=0

URL Params:
	limit: the number of elements requested
	skip: from which element the data should be returned
```

**RESPONSE (example)**:

```javascript
{
  "results": [
    {
      "_id": "5731b6bbb432bf744f0c8fd5",
      "valid": true,
      "unit": "",
      "value": "1785",
      "data_type": "Atmospheric_CO2",
      "request_type": "read",
      "date_created": "2016-05-10T10:23:55.907Z"
    },
    {
      "_id": "5731b6bbb432bf744f0c8fd4",
      "valid": true,
      "unit": "",
      "value": "1011.7",
      "data_type": "Atmospheric_Pressure",
      "request_type": "read",
      "date_created": "2016-05-10T10:23:55.905Z"
    }
  ],
  "_metadata": {
    "totalCount": 76,
    "limit": 2,
    "skip": 0
  }
}
```


**STATUS CODES and ERROR MESSAGES**

|Status Code   | Message/additional info |
|-----------:|:-------------------------|
|200 Ok     | Valid request|
|401 Unauthorized | AUTH_TOKEN missing or not valid|
        

***
##Process Modelling: Composition API
These APIs allow a user to create compositions between triggers and actions of different Channels. 
A trigger, registered in a business logic composition, is a condition to be evaluated on the incoming data on the source entity. An action is the set of operations to be executed on the destination entity when the trigger is valid. 	
First three methods aim to handle the management of Composition objects. A Composition object is composed by a trigger for the source entity and an action for a destination entity.


### addComposition
To connect a source Channel that produces data, to a target Channel able to receive and read the data. This data is the result of a triggered composition. 

```
POST /channels/:channelId/compositions?access_token=AUTH_TOKEN

URL Params:
    
      channelId: the Channel Id

HEADERS:
          
     Content-Type: application/json
```

**REQUEST PAYLOAD**:

 `trigger`: JSON, where (required):

           `attribute`: string, the attribute to trigger;

           `name`: string, name of the compare operation;

**Here you can find the name of the available triggers. Channels with triggers are Sociotal and Xively. The following table shows some examples with the sociotal channel.**

| Channel | triggerName | description |
|---------:|:-------------------------|:--------------|
|SociotalChannel| greaterThan| attribute greater than "check" value|
|SociotalChannel| lessThan| attribute lesser than "check" value |
|SociotalChannel| equalsTo| attribute equals to "check" value |
|SociotalChannel| notEqualsTo| attribute not equals to "check" value |
|SociotalChannel| stringEqualsTo| string attribute not equals to "check" value |

           `check`: string, the argument to compare;

 `action`: JSON, where (required):

           `targetChannelId`: string, Id of the target Channel;

           `actionName`: string, name of the action;

**Here you can find the actionName and the description. Channels with actions are DebugChannel, Community Mail Channel and Smartphone Channel**

|Channel   | actionName | description
|-----------:|:-------------------------|:--------------|
|DebugChannel    | logAction| print a message in the channel |
|CommunityMailChannel | emailAction |Send email to community members|
|SmartphoneChannel | sendNotification |Send notification message to the phone|


 `label`: string, the message to send to the trigger Channel (required);


**REQUEST PAYLOAD (example)**:

```javascript
{ 
  "trigger": {
               "attribute": "Speed", 
               "name": "greaterThan", 
               "check": "56" 
             },
  "action": 
             {
               "targetChannelId": "54d38e928ae5cd360fc3ec23",
               "actionName": "logAction",
               "arg": "you are driving nicely!!!" 
              },
  "label": "WHEN Speed greater than 56 DO mydebug.consoleAction('you are driving nicely!!!')" 
          
}

```

**RESPONSE PAYLOAD (Example)**
```
{
   "compositions": [
       {
           "label": "WHEN Speed greater than 56 DO mydebug.consoleAction('you are driving nicely!!!')",
           "id": "54d8832245d0ed612953fcda",
           "active": false,
           "action": {
               "targetChannelId": "54d38e928ae5cd360fc3ec23",
               "actionName": "consoleAction",
               "arg": "you are driving nicely!!!"
           },
           "trigger": {  "attribute": "Speed",  "name": "greaterThan",  "check": "56",  "negation": false}
       },
       {
           "label": "WHEN Fuel lower than 10 DO mydebug.consoleAction('WARNING: search a gas station!!!')",
           "_id": "54d8b52805bd390136359e3c",
           "active": false,
           "action": {
               "targetChannelId": "54d38e928ae5cd360fc3ec23",
               "actionName": "consoleAction",
               "arg": "WARNING: search a gas station!!!"
           },
           "trigger": { "attribute": "Fuel",  "name": "lowerThan",  "check": "10",  "negation": false}
       }
   ]
}	

```

**STATUS CODES and ERROR MESSAGES**

|Status Code   | Message/additional info |
|-----------:|:-------------------------|
|201 Created     | New Composition successfully created|
|401 Unauthorized | AUTH_TOKEN missing or not valid|
|400 Bad Request | Check JSON payload, the request is malformed|           

***

### getCompositionsList
Return all the Compositions for a Channel

```
GET /channels/:channelId/compositions?access_token=AUTH_TOKEN

URL Params:
    
      channelId: the Channel Id

```


**RESPONSE PAYLOAD (Example)**
```
{
   "compositions": [
       {
           "label": "WHEN Speed greater than 56 DO mydebug.consoleAction('you are driving nicely!!!')",
           "id": "54d8832245d0ed612953fcda",
           "active": false,
           "action": {
               "targetChannelId": "54d38e928ae5cd360fc3ec23",
               "actionName": "consoleAction",
               "arg": "you are driving nicely!!!"
           },
           "trigger": {
               "attribute": "Speed",
               "name": "greaterThan",
               "check": "56",
               "negation": false
           }
       },
       {
           "label": "WHEN Fuel lower than 10 DO mydebug.consoleAction('WARNING: search a gas station!!!')",
           "id": "54d895f705bd390136359e3a",
           "active": false,
           "action": {
               "targetChannelId": "54d38e928ae5cd360fc3ec23",
               "actionName": "consoleAction",
               "arg": "WARNING: search a gas station!!!"
           },
           "trigger": {
               "attribute": "Fuel",
               "name": "lowerThan",
               "check": "10",
               "negation": false
           }
       }
   ]
}


```

**STATUS CODES and ERROR MESSAGES**

|Status Code   | Message/additional info |
|-----------:|:-------------------------|
|200 Ok     | Valid request|
|401 Unauthorized | AUTH_TOKEN missing or not valid|

***

### getComposition
Return a Composition representation given a Channel

```
GET /channels/:channelId/compositions/:compositionId?access_token=AUTH_TOKEN

URL Params:
    
      channelId: the Channel Id;

      compositionId: the Composition Id

```


**RESPONSE PAYLOAD (Example)**
```
{
  "composition": [
    {
      "label": "WHEN AmbientTemperature greater than 24 DO TestDebug.consoleAction(>24)",
      "id": "55b77a6296c543151c427078",
      "active": false,
      "action": {
        "targetChannelId": "55b77a4f96c543151c42704d",
        "actionName": "consoleAction",
        "arg": ">24"
      },
      "trigger": {
        "attribute": "AmbientTemperature",
        "name": "greaterThan",
        "check": "24",
        "negation": false
      }
    }
  ]
}

```

**STATUS CODES and ERROR MESSAGES**

|Status Code   | Message/additional info |
|-----------:|:-------------------------|
|200 Ok     | Valid request|
|401 Unauthorized | AUTH_TOKEN missing or not valid|
|404 Not Found | Composition or Channel not found |

***

### updateComposition
Update a Composition for a Channel

```
PUT /channels/:channelId/compositions/:compositionId?access_token=AUTH_TOKEN

URL Params:
    
      channelId: the Channel Id;

      compositionId: the Composition Id

HEADERS:
          
     Content-Type: application/json
```

**REQUEST PAYLOAD**:

 `trigger`: JSON, where (required):

           `attribute`: string, the attribute to trigger;

           `name`: string, name of the compare operation;

           `arg`: string, the argument to compare;

 `action`: JSON, where (required):

           `targetChannelId`: string, Id of the target Channel;

           `actionName`: string, name of the action;


 `label`: string, the message to send to the trigger Channel (required);


**REQUEST PAYLOAD (example)**:

```javascript
{ 
  "trigger": {
               "attribute": "Speed", 
               "name": "greaterThan", 
               "check": "56" 
             },
  "action": 
             {
               "targetChannelId": "54d38e928ae5cd360fc3ec23",
               "actionName": "consoleAction",
               "arg": "you are driving nicely!!!" 
              },
  "label": "WHEN Speed greater than 56 DO mydebug.consoleAction('you are driving nicely!!!')" 
          
}

```


**RESPONSE PAYLOAD (Example)**
```
{
   "compositions": [
       {
           "label": "WHEN Speed greater than 56 DO mydebug.consoleAction('you are driving nicely!!!')",
           "id": "54d8832245d0ed612953fcda",
           "active": false,
           "action": {
               "targetChannelId": "54d38e928ae5cd360fc3ec23",
               "actionName": "consoleAction",
               "arg": "you are driving nicely!!!"
           },
           "trigger": {"attribute": "Speed",  "name": "greaterThan",  "check": "56", "negation": false}
       },
       {
           "label": "WHEN Fuel lower than 10 DO mydebug.consoleAction('WARNING: search a gas station!!!')",
           "id": "54d895f705bd390136359e3a",
           "active": false,
           "action": {
               "targetChannelId": "54d38e928ae5cd360fc3ec23",
               "actionName": "consoleAction",
               "arg": "WARNING: search a gas station!!!"
           },
           "trigger": {"attribute": "Fuel",  "name": "lowerThan",  "check": "10", "negation": false},
       }
   ]
}

```

**STATUS CODES and ERROR MESSAGES**

|Status Code   | Message/additional info |
|-----------:|:-------------------------|
|200 Ok     | Valid request|
|401 Unauthorized | AUTH_TOKEN missing or not valid|
|404 Not Found | Composition or Channel not found |


***

### deleteComposition
Remove a Channel Composition from the User Environment.

```
DELETE /channels/:channelId/compositions/:compositionId?access_token=AUTH_TOKEN

URL Params:
    
      channelId: the Channel Id;

      compositionId: the Composition Id
```


**STATUS CODES and ERROR MESSAGES**

|Status Code   | Message/additional info |
|-----------:|:-------------------------|
|200 Ok     | Composition successfully deleted|
|404 Not Found | No Composition or Channel found with specified Ids|
|401 Unauthorized | AUTH_TOKEN missing or not valid|

***

##Phone Management API
This API allows users to add a new virtual entity representing a smartphone and to send to it push notifications.
Currently, only Android platform is supported.

### registerDevice
Register an Android smartphone device giving a GCM (Google Cloud Messaging) token. It is useful to send push notification from the User Environment.

```
POST /users/devices/register?access_token=AUTH_TOKEN

HEADERS:
          
     Content-Type: application/json

REQUEST FIELDS:
    
      title: the name of the smartphone;

      channel_type: must be always PhoneChannel

      registration_id: the GCM token

```
**REQUEST PAYLOAD (Example)**
```
{
  "title": "PHONE_NAME",
  "registration_id": "APA91bHLHmeaprOqFZRh93A2EaAAAzZCaMsrY9xNb1I5AX_9b18geATDvE7WWFBxlGoTri0Ad4f378nwb9pzwnD-_meL26H3aASUJO6w3DLYxRmOJa4Cujc",
  "channel_type": "PhoneChannel"            
}

```

**STATUS CODES and ERROR MESSAGES**

|Status Code   | Message/additional info |
|-----------:|:-------------------------|
|201 Ok     | Created|
|400 Bad Request | Check JSON payload, the request is malformed|
|401 Unauthorized | AUTH_TOKEN missing or not valid|

