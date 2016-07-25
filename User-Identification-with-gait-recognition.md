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


