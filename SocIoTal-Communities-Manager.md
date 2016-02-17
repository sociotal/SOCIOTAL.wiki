# SocIoTal Communities Manager

SocIoTal Communities Manager will provide a standard REST API to create and manage communities within the SocIoTal framework. Through this tool, users will be able to create and manage communities to share selected information with other community members without leaking of information.

![Communities SocIoTal](images/communitiesSocIoTal.png)

Following, there are described the most important concepts to manage SocIoTal communities:
-	**User**: represents a user identity within the SocIoTal IdM. Communities Manager provides methods to register, modify and delete a user on the SocIoTal IdM. A user registration is mandatory to create/manage SocIoTal Communities.
-	**Domain**: represents a collection of communities. By the time, there exists only one domain called SocIoTal. The domain is defined by the “domain name” and the “domain id”. There cannot exist domains with the same name withn the same instance of SocIoTal Platform. New domains can be created (and published) by the SocIoTal Platform administrator.
-	**Community**: represents a collection of users and entities. The community is defined by the “community name” and the “community id”. There cannot exist communities with the same name within the same domain. Neither can exist users with the same name within the same domain.
-	**Role**: specifies the role a user assumes within a community and allows them to perform a concrete set of operations. By the time, two roles are used: owner and member. The role “owner” will allow the user to perform all operations within the community (but validate a token). On the other hand, the role “member” will only allow the operations: register a new user, get user info (by ID and name), create a community, request a token (also simple request), list available roles, auto-remove from a community, list communities and list users. New roles (and functionalities) can be defined by the SocIoTal Platform administrator.
-	**Community-Token**: the Community-Token is an alphanumeric key that will be associated to a specified user (identity) and scoped to a pointed community and domain. This way, the token will identify the requestor user, the community involved, the domain it belongs to and their corresponding role. The requestor user will be able to ask for a token to the Communities Manager by providing the corresponding authentication credentials (user/password) and specifying the selected community (not required if only authentication purposes are needed). If the user is part of that community, a token containing its role within the community (among other info) will be retrieved.  Also, it can be request a Community-Token without indicating the community parameter, that token will allow the user to perform concrete actions that does not require to be related to a concrete community but required an authorization token. An end point (the corresponding SocIoTal component) can check, against the Communities Manager, the different token parameters and validate the user through this Community-Token.


The following @IP and PORT will be available for testing purposes:  

SocIoTal_CoMM_IP = 193.144.201.50  

PORT = 3500 

###Register a user

This functionality creates a user and adds it to the SocIoTal IdM (Identity Manager). At the same time, a private community (for this new user purposes) is set up and the role “owner” for this community will be provided. When a user registers a new resource, it will be added by default to their private community and nobody will have access to the private community but the creator (and those who the creator provides access).
The users and the private communities will be defined by names and ids. The users will provide the name they want (if it does not exist), and the private community name will correspond with the “userId” value returned in the registration response. 

```
SocIoTal SERVER     SocIoTal_CoMM_IP:PORT  
PUT                 /SocIoTal_COMM_V1/USERS/registerUser
HEADERS             
                    Content-type       application/json

```

Payload (example)

```
{
"username":"User number 1",
"nickName":"user1",
"password":"passUser1",
"email": "user1@test.com",
"description":"User1 description here",
"domain":"SocIoTal",
"address":{
    "addressType":"Work",
    "addressStreetAddress":"User1Adress”,
    "addressLocality":"User1Locality",
    "addressPostalCode":"39005",
    "addressCountry":"Spain"
},
"org":"User1Organization",
"department":"User1Department",
"active":true
}
```
The payload has to include the parameters “name” and “password” (mandatory), but it can also include any of the other parameters. The “active” element sets the user as “enabled” (true) or “disabled” (false). By default, if it is not pointed, the user will be registered as “disabled” (false).

Response (example):

```
{
  "username": "User numer 1",
  "email": "user1@test.com",
  "domainId": "c43a3df1e0f74480b38158b09ebf0b56",
  "userId": "6ee840f1-601c-4bda-bc28-cb3ef9b9812a",
  "name": "user1",
  "communityId": "206fa9c0e1f344758d240099f2cb78d7"
}
```

The response returns a subset of the information provided by the user and the identifiers (Ids) for the domain, user and community. This values have to be kept by the user in order to be used in future actions. The fields “name” and “userId” will be used to identify the user in the rest of calls. The communityId corresponds to the id (not the name) of the private community of the user, which will have the same name as the value of the userId. Following the example, the name of the private community of the User1 will be 6ee840f1-601c-4bda-bc28-cb3ef9b9812a.

“id” parameter can be also provided (by those applications/developers that already provides a user id) but, by default, the SocIoTal IdM will set the user’s Id.

The “address” parameter MUST be provided with all of its components (shown in the example). If one of them is missing, the whole address element will be ignored.

###Token request
In order to perform the different actions related to the SocIoTal communities, each user will need the key that give them the correspondent rights and identifies them as member of a given community. This key is the Community-Token that connects the user, with the community and the role the user has within the community.
 
The user will need a Community-Token for each community that they belong (including the private one). Every token request including a “communityName” will provide a token valid (if the user belongs to the community and it is properly authenticated) ONLY for the community pointed. A “communityName” is unique ONLY for a given domain, pointed here by the “domainName” element. If this is not specified, the domain “SocIoTal” is assumed. If the user belongs to several communities, a different token, for each community should be requested. If no “communityName” is provided, the Community-Token retrieved will only authenticates the user and won’t be valid to access any community. 

```
SocIoTal SERVER     SocIoTal_CoMM_IP:PORT  
POST                /SocIoTal_COMM_V1/TOKEN/request
HEADERS             
                    Content-type       application/json
```
Above is presented an example to request a token for the private community of the user. The “name” field corresponds with the “nickname” of the user during the registration or, which amounts to the same, the “name” returned in the registering response. The “communityName”, which represents the name of the private community of the user, corresponds with the UserId (obtained from the response of the registering request). 

Payload (example):
```
{
"name":"user1",  
"password":"passUser1",
"communityName": "6ee840f1-601c-4bda-bc28-cb3ef9b9812a",
"domainName":"SocIoTal"
}
```

Response (example):

```
{
  "values": {
    "token": {
      "methods": [
        "password"
      ],
      "issued_at": "2016-02-04T16:00:11.676055Z",
      "community": {
        "id": "206fa9c0e1f344758d240099f2cb78d7",
        "name": "6ee840f1-601c-4bda-bc28-cb3ef9b9812a",
        "domain": {
          "id": "c43a3df1e0f74480b38158b09ebf0b56",
          "name": "SocIoTal"
        }
      },
      "expires_at": "2016-02-04T17:00:11.676023Z",
      "audit_ids": [
        "OcEtiNIYTliS1zJ60NrsPQ"
      ],
      "roles": [
        {
          "id": "ff0422fda2cf4c0c89e5b9260ec79a45",
          "name": "owner"
        }
      ],
      "user": {
        "id": "6ee840f1-601c-4bda-bc28-cb3ef9b9812a",
        "name": "user1",
        "domain": {
          "id": "c43a3df1e0f74480b38158b09ebf0b56",
          "name": "SocIoTal"
        }
      }
    }
  },
  "communityToken": "e054d935c5584fdda866ab420d48447b"
}
```

The response is a json with two main fields: the token information and the community token itself. At the example it can be identified the method with which the token has been requested (user’s password). Also it is provided the date when the token has been requested (“issued_at”) and when it will expired (“expires_at”). Also it is provided information about the user (“id”, “name” and “domain”), the community (“id”, “name” and “domain”), and the role the user plays within the community (“id” and “name”). 

###Simple token request

This call is a short version of the call presented before and it has been designed for devices that wants to avoid processing the response. The required payload is the same than the call presented before, but the response will return only the “Community-Token” as plain text. 

```
SocIoTal SERVER     SocIoTal_CoMM_IP:PORT  
POST                /SocIoTal_COMM_V1/TOKEN/simpleRequest
HEADERS             
                    Content-type       application/json
```

Above is presented an example to request a token for the private community of the user. The “name” field corresponds with the “nickname” of the user during the registration or, which amounts to the same, the “name” returned in the registering response. The “communityName”, which represents the name of the private community of the user, corresponds with the UserId (obtained from the response of the registering request). 

Payload (example):
```
{
"name":"user1",  
"password":"passUser1",
"communityName": "6ee840f1-601c-4bda-bc28-cb3ef9b9812a"
}
```

Response (example):
```
fff4ac1b24024ff181a391c835738a6f
```

###Validate a token

This functionality returns the information of the token provided as part of the URL. This action is performed by those architectural components that needs to validate if a user has the proper right to perform an action. The components will check and get the given Community-Token information (perform the validation of a token) whenever a user wants to perform and action in the architecture. The “Community-Token” parameter represents the UUID of the token (what we call Community-Token itself e.g. fff4ac1b24024ff181a391c835738a6f) and, in order to perform this call, the platform admin-token is required. This method is restricted to the SocIoTal Components that need to validate a Community-Token. In future releases, a special token for “apps” and developers will be included in order this Community-Token can be used by other components/apps outside of SocIoTal Integrated Platform.

```
SocIoTal SERVER     SocIoTal_CoMM_IP:PORT  
GET                 /SocIoTal_COMM_V1/TOKEN/validate/community-token
HEADERS             
                    Content-type       application/json
                    Community-Token    admin-token 
```

Payload (example):

```
No payload
```

Response (example using User1 private Community-Token):

```
{
  "token": {
    "methods": [
      "password"
    ],
    "issued_at": "2016-02-04T16:05:32.165294Z",
    "project": {
      "id": "206fa9c0e1f344758d240099f2cb78d7",
      "name": "6ee840f1-601c-4bda-bc28-cb3ef9b9812a",
      "domain": {
        "id": "c43a3df1e0f74480b38158b09ebf0b56",
        "name": "SocIoTal"
      }
    },
    "expires_at": "2016-02-04T17:05:32.165263Z",
    "audit_ids": [
      "M_fSR1kfR_y3wAwPXofI2A"
    ],
    "roles": [
      {
        "id": "ff0422fda2cf4c0c89e5b9260ec79a45",
        "name": "owner"
      }
    ],
    "user": {
      "id": "6ee840f1-601c-4bda-bc28-cb3ef9b9812a",
      "name": "user1",
      "domain": {
        "id": "c43a3df1e0f74480b38158b09ebf0b56",
        "name": "SocIoTal"
      }
    },
    "extras": {}
  }
}
```

The response is a json which provides information related with the Community-Token. At the example it can be identified the method with which the token has been requested (the user password). Also it is indicated the date when the token was requested (“issued_at”) and when it will expired (“expires_at”). Also it is provided information about the user (“id”, “name” and “domain”), the community which is called “project” (“id”, “name” and “domain”), and the role the user plays within the community (“id” and “name”). 

###Get user info by ID

This functionality will allow the requester to get information about a user by providing their User-id. Only users from the same community can get information about other users. The community will be pointed by the Community-Token provided in the request, so they will use the Community-Token of the same community they are requesting info. 

```
SocIoTal SERVER     SocIoTal_CoMM_IP:PORT  
GET                 /SocIoTal_COMM_V1/USERS/getUserInfo/IdUser
HEADERS             
                    Content-type       application/json
                    Community-Token    community-token
```

For the following example the user provides the Community-Token of his private community of the user, so he will receive information about himself. 

Payload (example):
```
No Body
```

Response (example):
```
{
  "user": {
    "formatted": "User number 1",
    "enabled": true,
    "department": "User1Department",
    "addressStreetAddress": " User1Adress ",
    "domain_id": "c43a3df1e0f74480b38158b09ebf0b56",
    "addressType": "Work",
    "userCommunityId": "206fa9c0e1f344758d240099f2cb78d7",
    "id": "6ee840f1-601c-4bda-bc28-cb3ef9b9812a",
    "organization": " User1Organization ",
    "username": null,
    "addressLocality": " User1Locality ",
    "attName": {
      "formatted": "User number 1"
    },
    "email": "user1@test.com",
    "nickName": "user1",
    "name": "user1",
    "userName": "User number 1",
    "addressPostalCode": "39005",
    "addressCountry": "Spain",
    "addresses": [
      {
        "streetAddress": " User1Adress”,
        "postalCode": "39005",
        "locality": " User1Locality ",
        "type": "Work",
        "country": "Spain"
      }
    ]
  }
}
```
The response provides information about the user among which you can find the the UserID, the UserName, the domain and the ID of the private community of the user. 

###Get user info by name

This functionality will allow the requester to get information about a user by providing the user name (the nick name). Only users from the same community can get information about other users. The community will be pointed by the Community-Token provided in the request, so they will use the Community-Token of the same community they’re requesting info. The user nick name will be added at the end of the URL.

```
SocIoTal SERVER     SocIoTal_CoMM_IP:PORT  
GET                 /SocIoTal_COMM_V1/USERS/getUserInfobyName/UserNickName
HEADERS             
                    Content-type       application/json
                    Community-Token    community-token
```

For the following example the user provides the Community-Token of his private community of the user, so he will receive information about himself. 

Payload (example):
```
No Payload
```

Response (example):

```
{
  "users": [
    {
      "formatted": "Carmen",
      "enabled": true,
      "department": "GIT",
      "addressStreetAddress": "Pza de la Ciencia S/N",
      "domain_id": "c43a3df1e0f74480b38158b09ebf0b56",
      "addressType": "Work",
      "userCommunityId": "206fa9c0e1f344758d240099f2cb78d7",
      "id": "6ee840f1-601c-4bda-bc28-cb3ef9b9812a",
      "organization": "UC",
      "username": null,
      "addressLocality": "Santander",
      "attName": {
        "formatted": "Carmen"
      },
      "email": "carmen@test.com",
      "nickName": "clopez",
      "name": "clopez",
      "userName": "Carmen",
      "addressPostalCode": "39005",
      "addressCountry": "Spain",
      "addresses": [
        {
          "streetAddress": "Pza de la Ciencia S/N",
          "postalCode": "39005",
          "locality": "Santander",
          "type": "Work",
          "country": "Spain"
        }
      ]
    }
  ]
}
```

The response provides information about the user among which you can find the the UserID, the UserName, the domain and the ID of the private community of the user. 

###List my communities

List the communities to which the users belongs to. The user will be identified by one of its Community-Token.

```
SocIoTal SERVER     SocIoTal_CoMM_IP:PORT  
GET                 /SocIoTal_COMM_V1/COMMUNITIES/listMyCommunities
HEADERS             
                    Content-type       application/json
                    Community-Token    community-token
```

Payload (example):
```
No payload
```

Response (example):
```
{
  "communities": [
    {
      "roleId": "ff0422fda2cf4c0c89e5b9260ec79a45",
      "communityId": "206fa9c0e1f344758d240099f2cb78d7"
    }
  ]
}
```

The response will be an array with items that identify the communities which the user belongs to, providing the communityId and the roleId of the user within the community.

###Create a community

Creates a community and assigns the “owner” role to the user which has request the petition. The tool will extract the information about who has made the request from the Community-Token attached in the headers. The required Community-Token should be only linked to the same domain the new community wants to be created. No community scoped nor specific role are required.

```
SocIoTal SERVER     SocIoTal_CoMM_IP:PORT  
PUT                 /SocIoTal_COMM_V1/COMMUNITIES/create
HEADERS             
                    Content-type       application/json
                    Community-Token    community-token
```

Payload (example):
```
{
"description": "Neighbourhood community of User1",
"communityName": "neighbourhoodUser1"
}
```

Within the payload only a description and a communityName (up to the creator) have to be provided. Further info could be provided to describe/complement the community in further versions.

Response (example):
```
{
  "community": {
    "id": "bbf0e08002fa4fe4b70c00fc79a51488",
    "name": " neighbourhoodUser1"
  },
  "domain": {
    "id": "c43a3df1e0f74480b38158b09ebf0b56",
    "name": "SocIoTal"
  },
  "owner": {
    "id": "6ee840f1-601c-4bda-bc28-cb3ef9b9812a",
    "name": "user1"
  }
}
```

Within the response, information (“id” and “name”) about the new community, the domain and the owner is provided.

###List communities

Provides a list of the communities of a domain (by default the SocIoTal domain). The user will be identified only with a Community-Token provided by the platform (it doesn’t need to be related to a concrete community). 

```
SocIoTal SERVER     SocIoTal_CoMM_IP:PORT  
GET                 /SocIoTal_COMM_V1/COMMUNITIES/list
HEADERS             
                    Content-type       application/json
                    Community-Token    community-token
```

Payload (example):
```
No Body
```

Response (example):
```
{
  "Communities": [
    {
      "id": "c606d5d1c7d346688766d9a5246597f5",
      "enabled": true,
      "description": "Private Community of [null-5aa22b15-e3e8-4777-bc6f-b8fab29caa7a]",
      "name": "5aa22b15-e3e8-4777-bc6f-b8fab29caa7a"
    },
    {
      "id": "206fa9c0e1f344758d240099f2cb78d7",
      "enabled": true,
      "description": "Private Community of [Test00_00=>6ee840f1-601c-4bda-bc28-cb3ef9b9812a]",
      "name": "6ee840f1-601c-4bda-bc28-cb3ef9b9812a"
    },
    {
      "id": "e84f65a5617c459fbe1a44f7ddbec534",
      "enabled": true,
      "description": "Private Community of [Test01_00-7a851983-01cd-4b43-8aa1-1019efff4a1f]",
      "name": "7a851983-01cd-4b43-8aa1-1019efff4a1f"
    },
    {
      "id": "3b4f05b59bc94daeb8d07be4eb350340",
      "enabled": true,
      "description": "Private Community of [Test02_00=>9349487e-6795-4925-a60d-4c70ffe5fe86]",
      "name": "9349487e-6795-4925-a60d-4c70ffe5fe86"
    },
    {
      "id": "634447987ac04ee0a7995683ad0559fe",
      "enabled": true,
      "description": "Test community",
      "name": "Test"
    },
    {
      "id": "bbf0e08002fa4fe4b70c00fc79a51488",
      "enabled": true,
      "description": "Neighbourhood community of User1",
      "name": "neighbourhoodUser1"
    }
  ],
  "domain": "SocIoTal",
  "domain_id": "c43a3df1e0f74480b38158b09ebf0b56"
}
```
The response provides a list of the available communities in the domain. It is provided the id, description and name of each community, with the domain and domain_id. 

###List available roles

List a set of roles to be applied to users when adding them to a community. The user will be identified only with a Community-Token provided by the platform (it doesn’t need to be related to a concrete community). 

```
SocIoTal SERVER     SocIoTal_CoMM_IP:PORT  
GET                 /SocIoTal_COMM_V1/COMMUNITIES/listRoles
HEADERS             
                    Content-type       application/json
                    Community-Token    community-token
```

Payload (example):
```
No payload
```

Response (example):
```
{
  "roles": [
    {
      "id": "b250ea5c0e364aa289eff45b7d0ac36c",
      "name": "member"
    },
    {
      "id": "ff0422fda2cf4c0c89e5b9260ec79a45",
      "name": "owner"
    },
    {
      "id": "5f33a94c4e2b4056bfb7f4079a2e7068",
      "name": "trial",
      "is_default": true
    },
    {
      "id": "170f266eb22849acb4a8544484683696",
      "name": "basic",
      "is_default": true
    },
    {
      "id": "02a89fc3e8154228ac7740b63520081e",
      "name": "community",
      "is_default": true
    },
    {
      "id": "5f90f828f9b7454ea1460c09740aedff",
      "name": "admin",
      "is_default": true
    }
  ]
}
```

Currently, only “member” and “owner” roles are being interpreted by the SocIoTal platform, the rest will received a response of “Unauthorized”.

###Assign a role

This functionality adds a user to a community by assigning them the role to play within the community. Only an owner of the community is able to add a user to the community, and they will use their Community-Token of the community as a header of the request. 

```
SocIoTal SERVER     SocIoTal_CoMM_IP:PORT  
PUT                 /SocIoTal_COMM_V1/COMMUNITIES/assignRole
HEADERS             
                    Content-type       application/json
                    Community-Token    community-token
```

Payload (example):
```
{
    "userId":"e697d4ff-6132-4397-ac6c-6705a26bcdcf",  
    "roleId":"b250ea5c0e364aa289eff45b7d0ac36c"
}
```

The “userId” will correspond with the Id of the user to be added. The “roleId” will correspond with the Id of the role (owner or member).

Instead of the “roleId” it can be used the “roleName”, also instead of “userId” it can be used the user Nick-Name.


Response (example):
```
{
  "community": {
    "id": "bbf0e08002fa4fe4b70c00fc79a51488",
    "name": "neighbourhoodUser1"
  },
  "domain": {
    "id": "c43a3df1e0f74480b38158b09ebf0b56",
    "name": "SocIoTal"
  },
  "role": {
    "id": "b250ea5c0e364aa289eff45b7d0ac36c",
    "name": "member"
  },
  "user": {
    "id": "e697d4ff-6132-4397-ac6c-6705a26bcdcf",
    "name": "user2"
  }
}
```

The response provides information about the community, the domain, the user and its role.	

###List users

Lists users within a community and their corresponding roles. The community will be specified by the Community-Token heading the request, since this operation only can be done by a user belonging to the community. 

```
SocIoTal SERVER     SocIoTal_CoMM_IP:PORT  
GET                 /SocIoTal_COMM_V1/COMMUNITIES/listUsers
HEADERS             
                    Content-type       application/json
                    Community-Token    community-token
```

Payload (example):
```
No payload
```

Response (example):
```
{
  "Users": [
    {
      "role": {
        "id": "ff0422fda2cf4c0c89e5b9260ec79a45",
        "name": "owner"
      },
      "user": {
        "id": "6ee840f1-601c-4bda-bc28-cb3ef9b9812a",
        "name": "user1"
      }
    }
  ],
  "community": {
    "id": "206fa9c0e1f344758d240099f2cb78d7",
    "name": "6ee840f1-601c-4bda-bc28-cb3ef9b9812a",
    "domain": "SocIoTal"
  }
}
```

The response is a json containing an array of objects presenting the users (“id” and “name”) and their corresponding roles (“id” and “name”). Also, information about the community (“id”, “name” and “domain”) is returned.

###Revoke a role 

Removes a user from a community. This is an action that can be only performed by the owner of the community (a role “owner” belonging to the referenced community is required), so the Community-Token for the heading will be the one from the owner (or an owner)  of the community.

```
SocIoTal SERVER     SocIoTal_CoMM_IP:PORT  
DELETE              /SocIoTal_COMM_V1/COMMUNITIES/revokeRole
HEADERS             
                    Content-type       application/json
                    Community-Token    community_token
```

Payload (example):
```
{
    "userId":"9c965137-61a9-4561-88b8-b3e1f448a3b9",
    "role":"member"
}
```

The “userId” and the role will correspond to the userId and the role of the user to be removed from the community.

Response (example):
```
204 No Content
```

###autoRemove from a community

The revoke role function allows the owner of a community to remove a user from the community, but if users want to remove themselves from a community they will be able to autoremove themselves from the community through this function. You must have in mind that if the user to be removed is the owner of the community, the community will remain without an owner, so most of the actions will not be performed by other users (unless the community had more than one owner). The request doesn’t require a body and the user and the community is obtained by the Community-Token of the user within the correspondent community.

```
SocIoTal SERVER     SocIoTal_CoMM_IP:PORT  
DELETE              /SocIoTal_COMM_V1/COMMUNITIES/autoRemove
HEADERS             
                    Content-type       application/json
                    Community-Token    community_token
```

Payload (example):
```
No payload
```

Response (example):
```
204 No Content
```

###Delete a user

This functionality deletes a user from the User Directory plus their private community. Only the correspondent user can remove itself. You must have in mind that if the user to be deleted is the owner of other communities, they will remain without an owner, so most of the actions will not be performed by other users (unless the community had more than one owner). 

```
SocIoTal SERVER     SocIoTal_CoMM_IP:PORT  
DELETE                 /SocIoTal_COMM_V1/USERS/deleteUser/userID
HEADERS             
                    Content-type       application/json
                    Community-Token    private_community_token
```

Payload (example):
```
No payload
```

Response (example):
```
204 No content
```

###Delete a community

This functionality deletes a community. Only an owner of the community is able to delete de community. The community to be deleted is pointed by adding the communityId to the URL.

```
SocIoTal SERVER     SocIoTal_CoMM_IP:PORT  
DELETE              /SocIoTal_COMM_V1/COMMUNITIES/deleteCommunity/communityId
HEADERS             
                    Content-type       application/json
                    Community-Token    community_token
```

Payload (example):
```
No payload
```

Response (example):
```
204 No Content
```
