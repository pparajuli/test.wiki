# Introduction
This document is an API level description of the methods that needs to be available to enable internet services in Tele’s backbone to be able to sell E2H solutions. 
It defines methods to provision, un-provision, upgrade, downgrade and terminate a user on Tele’s internet backbone. 
Following are the systems that are affected by it.

* Radius Db
* Radius Server
* ACS
* PE-Router/BNG

Document is intended primarily for **Software developers** and **architects** and expects a degree of API/programming knowledge.

# API Methods
## ProvisionUser
This method provisions a user in Radius and ACS. The functions of the method are described below:

* Verifies if the profile exists in Radius DB.
* Creates user in radcheck
* Adds profile for user in radusergroup.
* Create ACS
   * Activate deviceConfig 
   * Activate dataAccount

### HTTP Request
### POST
/radius/provisionUser

### Request Body
```json
{
  "user_name": "xxx",
  "password": "yyy",
  "profile": "zzz",
  "cpe_id": "www"
}
```
### HTTP Response
### OK Response
```json
{
"data": {
    "id": "1"
  }
}
```
### Possible Errors:
* Missing parameters
* Failed connection to Radius db.
* Failed to connect to ACS
* Failed to activate device config and or data account in ACS
* Missing profile in Radius DB

## UnprovisionUser
This method deletes a user from E2H backbone and is to be called when an E2H subscription is terminated. The functions of the method are described below:

* Deletes user from radcheck
* Removes profile from radusergroup for username
* Delete ACS
   * Deactivate data account
   * Deactivate device config
* Sends Disconnect Request [CoA disconnect], if the user has an active session.


### HTTP Request
### DELETE
/radius/unprovisionUser?user_name{userName}&cpe_id={cpeid}


### HTTP Response
### OK Response
```json
{
"data": {
    "id": "1"
  }
}
```
### Possible Errors:
* Missing parameters – username, cpe id
* User not in Radius DB
* Failed to delete DataAccount/DeviceConfig in ACS
* CoA request timeout or fails

### GetProfile
Gets speed profile name for given username.

### HTTP Request
### GET
/radius/getProfile/{userName}

### HTTP Response
### OK Response
```json
{
 "data": {
    "profileGroupName": "ETHER-10-5"
     }
}
```

### Possible Errors:
•	No user with username in Radius DB.
•	Connection to DB times out.

## SetProfile
Sets profile for username in Radius DB.
If the user has an active session, then it sends CoA request to BNG to enforce the profile in BNG.

### HTTP Request
### PATCH
/radius/setProfile?user_name={userName}&profile={profileGroupName}
	
### HTTP Response
### OK Response
```json
{
  "data": {
    "message": "User profile {profileGroupName} successfully set for {username}"
  }
}
```
### Possible Errors:
* No user with username in Radius DB.
* ProfileGroupName not found
* Connection to DB times out.
* CoA request timeout or fails

### GetAllProfiles
Get all profiles defined in Radius DB.

### HTTP Request
### GET
/radius/getAllProfiles

### HTTP Response
### OK Response
```json
{
  "data": {
    "profiles": [
      "ETHER-10-5",
      "ETHER-20-10"
    ]
  }
}
```
Possible Errors:
* Connection to DB times out.

## GetUserSession
Get the latest active Radius session for a user within a time period.

### HTTP Request
### GET
/radius/getUserSession/user_name={userName}&startTime={startDateTime}&endTime={endDateTime}

### HTTP Response
### OK Response
```json
{
  "data": {
    "sessions": [
      {
        "sessionId": "0448211F",
        "Starttime": "2019-12-10 4:02:49",
        "Stoptime": "NULL",
        "SessionTime": "2 days 10:48:00",
        "Upload": "966.66M",
        "Download": "39736.11M",
        "StopReason": "Admin-Reset",
        "ModemIP": "88:83:9:236",
        "Updatetime": "2019-12-12 14:50:49"
      },
      {
        "sessionId": "0558211E",
        "Starttime": "2019-12-11 4:02:49",
        "Stoptime": "NULL",
        "SessionTime": "3 days 10:48:00",
        "Upload": "966.66M",
        "Download": "39736.11M",
        "StopReason": "Admin-Reset",
        "ModemIP": "88:83:9:236",
        "Updatetime": "2019-12-13 14:50:49"
      }
    ]
  }
}
```
Possible Errors:
* Connection to DB times out.

## Disconnect Request
Sends disconnect session request to PE.
### HTTP Request
### DELETE
/radius/sendDisconnectRequest/{userName}

### HTTP Response
### OK Response
```json
{
  "data": {
    "message": "User {username} successfully disconnected."
  }
}
```
# Possible Errors:
•	No active session in Radius
•	CoA request timeout or returns error
### Error Response example
```json{
"error": {
"code": "1000",
"message": "User session not found",
"description": "No active session for username was found"
}
}
```

## HTTP Status Codes
* 200	Ok
* 201	Created
* 304	Not Modified
* 400	Bad Request
* 401	Not Authorized
* 403	Forbidden
* 404	Page/ Resource Not Found
* 405	Method Not Allowed
* 415	Unsupported Media Type
* 500	Internal Server Error

