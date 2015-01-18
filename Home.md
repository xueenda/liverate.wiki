#API Version 1 Design
This document is an overview of the first iteration of the rate API and associated infrastructure, to support third party company with rate-limiting and security.

#URL Convention
The external API is accessed with the following URL layout:

http://api.rate.com/versionid/entity/action

VersionID is v1. Results of all commands are returned in JSON format.

#Authentication
Authentication tokens are sent in the request header. An example request header would look like the following:
```
API: API_KEY
Signature: SIGNATURE
Timestamp: UNIX_TIMESTAMP
```

#Error Codes
```
2000  Ok
2100  Entity Created On Server
2101  Device Registered

2600  Partial Content Uploaded.
2601  File Content Complete.

4000  Bad Request
4001  API Key Is Missing
4002  Device Key Is Missing
4003  API Not Registered
4004  Device Not Registered
4005  Missing Signature
4006  Signature Is Invalid
4007  Some Or All Device Information Missing
4010  User Registration Failed
4011  User Login Failed
4012  User Already Followed
4013  User Not Followed
4014  No User Following
4015  User Authentication Required
4016  The Search Term is Empty     
4020  Some Or All Request Parameters Missing
4030  No Image Uploaded
4031  Invalid Image Type. Valid Types Are JPEG, PNG, and GIF
4032  Image Too Large. Maximum Image Size Is 2MB
4033  Invalid Stream Event Types.
4034 Cannot post duplicate comment
4035 File checksum failed
4040 Update profile error
4041 You have already reported this user

4100  Unauthorized Request
4101  API Key Provided Is Unauthorized To Access This Method
4102  Device Key Is Unauthorized To Access This Method
4103  User Is Unauthorized To View Private Message
4204  This user has disabled commenting on their keeks.
4205  User Is Unauthorized To Send Private Message
4206  User Is Unauthorized To Delete
4207  User Is Unauthorized To Flag
4208  User Is Unauthorized To Edit This Keek
4214  This user has restricted commenting to people they follow or are subscribed to.
4215  Private account request sent.
4216  This is a private account.

4300  Forbidden Request
4301  API Key Is Currently Blocked
4302  Device Key Is Currently Blocked
4303  User Already Flagged This Item
4304  Reach Max Subscription Number
4305  You have been blocked by this user
4306  You are currently blocking this user

4400  Not Found
4401  Requested API Method Not Found
4402  User Not Found
4403  Users External Tokens Were Not Found
4404  Device Type Not Found
4405  Keek Not Found
4406  Parent Keek Not Found
4407  Keekback Not Found
4408  Comment Not Found
4409  Keekmail Not Found
4410  File Not Found
4411  Keek Is Already Liked
4412  Keek Has Not Been Liked
     
4500  Request Method Used Is Not Allowed  (usually when POST used instead of GET or vice-versa)
4501  Requested API Method Supports HTTPS Only
     
5000  Internal Server Error
5001  Keek Upload Internal Server Error
5002  Video/Image Files Were Not Uploaded Or Invalid
5003  Error occurred during transcoding process.

5999  There was a problem connecting to Keek. Please check your connection and try again later.

6000 App Version No Longer Supported. Please Upgrade.
```

#Rate Limiting
In order to avoid abuse of the API system, limits are placed on the number of accesses per hour, by Device Key, then by API Key. This limit varies by call but is automatically enforced by the system.

The API Key limit is a percentage based on the number of Device Keys assigned to that API Key reaching their limit per hour. For example, if the limit is 50%, and an API Key has 10 assigned Devices, and 5 of those devices reach the Device limit, that disables the entire API Key for one hour. The percentage is to be determined.

When a Device or API reaches its limit, all subsequent calls will return an error code for one hour, until the reset time is reached.

**Headers**
Every API call returns the following headers:

* Limit: The hard per hour limit for that API call.
* Remaining: The number of API calls left for that Device Key for this hour.
* Timeout: The timestamp of when service will resume, returned in standard HTTP date format (Tue, 15 Nov 1994 08:12:31 GMT). Zero if Remaining is non-zero.
Remaining is set by a Device Key's first call to the API and deducted for each subsequent call from that point to an hour forward, at which point it is reset to the set limit.

If Remaining reaches zero, it increases the API Key rate limit count. If that number reaches a to-be-determined number, the entire API Key is disabled for one hour.

Limit is zero on non-limited calls, and Remaining is set to the system-wide limit.

This information will allow third-party developers to manage their apps appropriately.

#Objects
Common objects returned from the API. Embedded objects are referenced using "<objectName>" notation.

**Status**
```
"status": {
    "code": 2000,
    "message": "Ok",
    "details": "A user friendly status message."
}
```
**Object**
Every entity is marked as Object which includes(user, company, service, product and etc)
```
"object": {
    "id": "5397c4ff64e040000064db09",
    "name": "nexus 5",
    "object_id": "1234567890",
    "rate": 0,
    "provider": "53855ce554f713eb2829c9dd",
    "feedback": {
        "good": 0,
        "normal": 0,
        "bad": 0
    },
    "score": 0.5,
    "popularity": 1,
    "create_at": 1402455295308,
    "categories": {
        "item_as_described": {
            "rate": 0,
            "count": 0
        },
        "communication": {
            "rate": 0,
            "count": 0
        },
        "shipping_time": {
            "rate": 0,
            "count": 0
        },
        "shipping_charges": {
            "rate": 5,
            "count": 1
        }
    }
}
```
**Rate**
```
"rate": {
    "id": 32456y7u8i,
    
}
```
**Feedback**
```
"feedback": {
            "id": "53981d77f5c77e000078d7a6",
            "object_id": "1234567890",
            "user": "sasdfssa",
            "feedback": "bad test1",
            "create_at": 1402477943790,
            "grade": "bad"
        }
```
#Global Parameters
**delay_response**
Value: Non-empty (i.e. "1", "true")

Intentionally delays the response sent back from the API. The length of the delay is controlled within the API and cannot be modified by the client.

#Command Reference

## **/v2/rate/save** ##

Request method: POST

Authentication Level: API

Rate Limit: None

Save a rate

### Parameters ###

* **object_id** the object id from third party

* **name** the name of the object

* **provider** the provider of id (local, facebook, twitter and etc)

* **user_id** the user id from third party who rates this object

* **rate** The score of the rate (0 ~ 5)

* **type** The type of this object e.g. book, agent, lawyer, mobile and etc. (option)

* **category** The category of this rate (required, if app is defined with categories)


### Output ###
status
object

### Example ###

http://api.rate.com/v2/rate/save
####  App with categories ####

```
#!json
{
   "status":{
      "code":2000,
      "message":"OK"
   },
   "object":{
      "id":"5397c4ff64e040000064db09",
      "name":"Enda Xue",
      "object_id":"1234567890",
      "rate":0,
      "provider":"53855ce554f713eb2829c9dd",
      "feedback":{
         "good":3,
         "normal":2,
         "bad":2
      },
      "score":10.5,
      "popularity":21,
      "create_at":1402455295308,
      "categories":{
         "item_as_described":{
            "rate":3,
            "count":4
         },
         "communication":{
            "rate":4,
            "count":2
         },
         "shipping_time":{
            "rate":3,
            "count":3
         },
         "shipping_charges":{
            "rate":5,
            "count":1
         }
      }
   }
}

```
## **/v2/rate/get** ##

Request method: GET

Authentication Level: API

Rate Limit: None

Get rate of the Object

### Parameters ###

* **object_id** the object id from third party


### Output ###
status
object

### Example ###

http://api.rate.com/v2/rate/get?object_id=1234567890
####  App with categories ####

```
#!json
{
   "status":{
      "code":2000,
      "message":"OK"
   },
   "object":<object>
}

```
## **/v2/feedback/save** ##

Request method: POST

Authentication Level: API

Rate Limit: None

Save a feedback

### Parameters ###

* **object_id** the object id from third party

* **name** the name of the object

* **provider** the provider of id (local, facebook, twitter and etc)

* **user_id** the user id from third party who rates this object

* **type** the type of this object e.g. book, agent, lawyer, mobile and etc. (option)

* **feedback** feedback of a user from the App

* **grade** ['good','normal','bad'] the grade of the feedback 


### Output ###
status
object

### Example ###

http://api.rate.com/v2/feedback/save
####  App with categories ####

```
#!json
{
   "status":{
      "code":2000,
      "message":"OK"
   },
   "object":<object>
}
```
## **/v2/feedback/get** ##

Request method: GET

Authentication Level: API

Rate Limit: None

Get feedbacks of the Object

### Parameters ###

* **object_id** the object id from third party

* **grade** the grade of the feedbacks ["good","normal","bad"] (options)

* **since_id** pagination id to get previous feedbacks (options)

* **max_id** pagination id to get next feedbacks (options)

* **number** the number of returns (options)


### Output ###
status
feedbacks

### Example ###

http://api.rate.com/v2/feedback/get?object_id=1234567890
####  App with categories ####

```
#!json
{
    "status": {
        "code": 2000,
        "message": "OK"
    },
    "feedbacks": [<feedback>,<feedback>,<feedback>]
}
```
## **/v2/object/list** ##

Request method: GET

Authentication Level: API

Rate Limit: None

List objects by type("mobile","agent") of the App. e.g. Get mobile phones / Real estate agent by rating score

### Parameters ###

* **type** the type of objects (the type in rate/save or feedback/save api call) e.g. TV, agent

* **sort_by** the field of the sorting list ["score","popularity","latest"], "score" by default (options)

* **since_id** pagination id, score or popularity to get previous load of objects.  (options)

* **max_id** pagination id, score or popularity to get next load of objects (options)

* **number** the number of returns (options)

note: the relationship between sort_by and since_id/max_id should follow this: ["score" => score, "popularity"=>popular,"latest"=>id]

### Output ###
status
feedbacks

### Example ###

http://api.rate.com/v2/feedback/get?object_id=1234567890
####  App with categories ####

```
#!json
{
    "status": {
        "code": 2000,
        "message": "OK"
    },
    "feedbacks": [<feedback>,<feedback>,<feedback>]
}
```
