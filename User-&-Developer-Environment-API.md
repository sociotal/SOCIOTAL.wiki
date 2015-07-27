# SocIoTal User Environment (UserEnv) API

A channel is an API connector that allows interfacing the UserEnv to a SocIoTal API (eg. A SocIoTal Context Manager) or to a 3rd party device API (e.g., Xively), or a social/online service (eg. Facebook). Each category of device or services to be managed in the UserEnv will have a corresponding Channel.

**SocIoTal UserEnv Server base URL is: http://sociotal.crs4.it/api**


## createChannel
Create a new channel inside the User Environment. This channel is created following a set of templates. One of this template is the SocIoTal Channel. 

```
POST /channels?access_token=<YOUR_AUTH_TOKEN>

HEADERS:
          
     Content-Type: application/json
```

**REQUEST PAYLOAD (JSON)**:

 `channel_type`: string, the channel type;

 `title`: string, channel title; 

 `context`: string, the name of the context;

 `unit`: string, Unit of measure for the sensor data;

 `tags`: string, comma separated list of tags associated to the channel




**REQUEST PAYLOAD (example)**:

```javascript
{ 
 "channel_type": "GenericDeviceChannel",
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

## updateChannel
Update a user's Channel inside the User Environment.

```
PUT /channels/:channelId?access_token=<YOUR_AUTH_TOKEN>

HEADERS:
          
     Content-Type: application/json
```

**REQUEST PAYLOAD (JSON)**:

 `channel_type`: string, the channel type;

 `title`: string, channel title; 

 `context`: string, the name of the context;

 `unit`: string, Unit of measure for the sensor data;

 `tags`: string, comma separated list of tags associated to the channel




**REQUEST PAYLOAD (example)**:

```javascript
{ 
 "channel_type": "GenericDeviceChannel",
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








