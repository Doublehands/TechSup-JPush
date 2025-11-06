# Advanced Features API

## Get Push Unique Identifier (cid)

### Feature Description

- cid is a push parameter defined to prevent duplicate pushes on the server side caused by API caller retries. After a user pushes with a cid, using the same cid to push again will directly return the result of the first successful push, and will not push again.

- The validity period of cid is 1 day. The format of cid is: {appkey}-{uuid}

- Before using cid, you must obtain your cid pool through the interface. When obtaining, set type=push or do not pass the type value.

### API Address

GET https://api.jpush.cn/v3/push/cid[?count=n[&type=xx]]

### Authentication
For details, see the [Authentication Method](/jpush/server/push/server_overview#鉴权方式) description in REST API Overview.

### Request Example

**Request Header**

```
curl --insecure -X GET -v https://api.jpush.cn/v3/push/cid?count=3 -H "Content-Type: application/json" -u "2743204aad6fe2572aa2d8de:e674a3d0fd42a53b9a58121c"
```

```
GET /v3/push/cid?count=3
Authorization: Basic (base64 auth string)
Content-Type: text/plain
Accept: application/json
```

**Request Parameters**

```
count
    Optional parameter. Number of CIDs, numeric type, defaults to 1 if not passed.
    Special note:
    a. If you are a VIP application, this value ranges from [1, 1000];
    b. If you are a non-VIP application, this value ranges from [1, 10], values>10 default to 10.
type
    Optional parameter. CID type. Values: push (default), schedule
```

### Response Example
**Success Response**

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

 Response Data

{
    "cidlist": [
        "8103a4c628a0b98994ec1949-128eeb45-471c-49f3-b442-a05c20c9ed56",
        "8103a4c628a0b98994ec1949-6e44d7f1-89f5-48a8-bec4-e359c15b13e5",
        "8103a4c628a0b98994ec1949-47e0a960-ce67-4e71-94ce-b4b9e8813af0"
    ]
}
```

**Response Parameters**

```
cidlist
    List of cids
```

## Push Validation API

### Feature Description

This API is only used to verify whether a push call can succeed. The difference from the Push API is that it does not send any messages to users.<br/>
For other field descriptions: same as [Push API](/jpush/server/push/rest_api_v3_push).

### API Address

POST https://api.jpush.cn/v3/push/validate

### Authentication
For details, see the [Authentication Method](/jpush/server/push/server_overview#鉴权方式) description in REST API Overview.

### Request Example

```
curl --insecure -X POST -v https://api.jpush.cn/v3/push/validate -H "Content-Type: application/json" -u "7d431e42dfa6a6d693ac2d04:5e987ac6d2e04d95a9d8f0d1" -d '{
    "platform": "all",
    "audience": "all",
    "notification": {
        "alert": "Hi,JPush !",
        "android": {
            "extras": {
                "android-key1": "android-value1"
            }
        },
        "ios": {
            "sound": "sound.caf",
            "badge": "+1",
            "extras": {
                "ios-key1": "ios-value1"
            }
        }
    }
}'

> POST /v3/push HTTP/1.1
> Authorization: Basic N2Q0MzFlNDJkZmE2YTZkNjkzYWMyZDA0OjVlOTg3YWM2ZDJlMDRkOTVhOWQ4ZjBkMQ==
```

### Response Example

```
< HTTP/1.1 200 OK
< Content-Type: application/json
{
    "sendno": "0",
    "msg_id": "18100287008546343"
}
```

## Push Revocation API

### Feature Description

The revocation operation will first attempt to revoke from the server side (Android messages can be revoked from server side when in queued/sending status; iOS messages can be revoked from server side when in queued status); secondly, for Push SDK (JPush Android SDK v3.5.0 and above and JPush iOS SDK v3.2.8 and above), it will attempt to revoke displayed but unclicked messages from the device side. (Currently, the main Android vendors that support this and have been adapted by JPush are Xiaomi and Vivo)

### API Address

DELETE https://api.jpush.cn/v3/push/{msgid}

### Authentication
For details, see the [Authentication Method](/jpush/server/push/server_overview#鉴权方式) description in REST API Overview.

### Request Example

```
DELETE /v3/push/{msgid}
    Authorization: Basic (base64 auth string)
    Content-Type: text/plain
    Accept: application/json
```

### Response Example

**Success Response**

```
HTTP/1.0 200
  Content-Type: application/json
  Content-Length: 0
```

**Failure Response**

```
HTTP/1.0 400
  Content-Type: application/json
  Content-Length: 0
```

```
{
  "error":{
    "code":1003,
    "message":"msgid doesn't exist"
  }
}
```


## Vendor Quota Query API

### Feature Description

In order to control the push message frequency of applications, vendors calculate the daily push quantity limit based on the daily active connections of the application on the vendor platform. Currently, Xiaomi, OPPO, and Vivo are known to have daily quota controls. The quota can be queried in the vendor backend or through the JPush WebPortal console. To further facilitate developers, JPush has integrated the query interfaces of these three platforms for developer calls.

### API Address

GET https://api.jpush.cn/v3/push/quota

### Authentication
For details, see the [Authentication Method](/jpush/server/push/server_overview#鉴权方式) description in REST API Overview.

### Request Example

```
GET /v3/push/quota
    Authorization: Basic (base64 auth string)
    Content-Type: text/plain
    Accept: application/json
```

### Response Example

**Success Response**

```
HTTP/1.0 200
  Content-Type: application/json
  Content-Length: 0
```

```
{
	"code": 0, // code 0 indicates successful API call
	"message": "success" // success indicates successful API call
	"data": {
		"xiaomi_quota": { // Xiaomi quota
			"operation": { // Operational messages
				"total": 100, // Total available quota
				"used": 20 // Used quota
			}
		},
		"oppo_quota": { // OPPO quota
			"operation": { // Operational messages
				"total": 100,
				"used": 20
			}
		},
		"vivo_quota": { // Vivo quota
			"system": { // System messages
				"total": 100, // Returns -1 when unlimited is enabled
				"used": 20 // Returns -1 when unlimited is enabled
			},
			"operation": { // Operational messages
				"total": 100,
				"used": 20
			}
		}
	} // Return data, interfaces that need to return data will place data in this field
}
```

**Failure Response**

```
HTTP/1.0 400
  Content-Type: application/json
  Content-Length: 0
```

```
{
	"code": 1004, // code non-0 indicates failure
	"message": "app_key does not exist" // If API call fails, the failure reason is prompted
}
```

### Notes

- The frequency of the Vendor Quota Query API interface and the Push API interface are shared, consuming the Push API interface frequency.


## File Push API

### Feature Description

Supports pushing with a specified file unique identifier (file_id). The file unique identifier (file_id) can be obtained by referring to the [File Upload Interface](/jpush/server/push/rest_api_v3_file#上传文件) of File API v3.

### Authentication
For details, see the [Authentication Method](/jpush/server/push/server_overview#鉴权方式) description in REST API Overview.

### API Address

#### File Immediate Push

POST https://api.jpush.cn/v3/push/file

#### File Scheduled Push

POST https://api.jpush.cn/v3/schedules

### API Description

The supported parameters for push are consistent with the parameters of the regular [Push API v3](/jpush/server/push/rest_api_v3_push), except that the audience parameter differs from the Push API v3 interface. This interface only supports passing file for the audience parameter.

### Request Example
**File Immediate Push**

```
{
    "platform":"all",
    "audience":{
        "file":{"file_id":"004f2b2c3d8fc649fa60ad2c-15563487-577d-4bb0-806b-56f1a19e06c1"}
    },
    "notification":{"alert":"Hello, JPush!"},
    "message":{"msg_content":"Hello, JPush!"},
    "options":{
        "time_to_live":600,
        "apns_production":false
    }
}
```

**File Scheduled Push** 

```
{
    "cid": "7103a4c428a0b98974ec1849-711161d4-5f17-4d2f-b855-5e5a8909b26e",
    "name":"Schedule_Name",
    "enabled":true,
    "trigger":{
        "periodical":{
            "start":"2021-02-19 12:00:00",
            "end":"2021-03-19 18:30:00",
            "time":"18:05:00",
            "time_unit":"day",
            "frequency":1
        }
    },
    "push":{
        "platform":"all",
        "audience":{
            "file":{"file_id":"004f2b2c3d8fc649fa60ad2c-15563487-577d-4bb0-806b-56f1a19e06c1"}
        },
        "notification":{"alert":"Hello, JPush!"},
        "message":{"msg_content":"Hello, JPush!"},
        "options":{
            "time_to_live":600,
            "apns_production":false
        }
    }
}
```
### Response Example

```
< HTTP/1.1 200 OK
< Content-Type: application/json
{
    "sendno": "0",
    "msg_id": "18100287008546343"
}
```

### Notes

- The frequency of File Push (File Immediate Push / File Scheduled Push) API interface follows the same rule as [File API v3](/jpush/server/push/rest_api_v3_file) at 20 times/min, and the frequencies of various file-related interfaces will consume each other.
- For immediate push, it is recommended to perform file deletion operation 5 minutes after creating the push task, otherwise the push task may fail.
- For file scheduled push, after successfully creating a scheduled task, if the file is deleted before the task is executed, the push action will fail when the task is executed.



## App Group File Push API (VIP)

### Feature Description

This API is used for developers to perform file push to app groups created on the portal, with push parameters and format same as file push.

>- This interface only supports customers who have been granted permission. Customers without permission will receive error return code 2007.
>- When calling the file upload interface to get file_id, you need to use dev_key and dev_secret for authentication, refer to [File Upload Interface](/jpush/server/push/rest_api_v3_file#调用验证-1) for details.

### API Address

POST [https://api.jpush.cn/v3/grouppush/file](https://api.jpush.cn/v3/grouppush/file)

### Authentication

Note that this interface authentication uses base64(groupkey:group_secret)

The groupkey can be obtained from the created group information. It is used similar to AppKey, but it needs to be prefixed with "group-" when used. The group_secret corresponds to the Group Master Secret in the group information. For details, refer to [Group Push API](/jpush/server/push/rest_api_v3_push_grouppush#调用验证).


### Request Example

```
curl --insecure -X POST -v https://api.jpush.cn/v3/grouppush/file -H "Content-Type: application/json" -u "group-e4c938578ee598be517a2243:71d1dc4dae126674ed386b7b" -d '{
    "platform": [
        "android"
    ],
    "audience": {
        "file": {
            "file_id": "9516d30d2c128dd2000e35b6-e4b030ed-6f89-468c-8f3a-41302f88fe44"
        }
    },
    "notification": {
        "android": {
            "alert": "notification content",
            "title": "notification title"
        }
    },
    "message": {
        "msg_content": "message content"
    }
}'
```

### Response Example

```
{
    "0c3de43c6a6b68c9f4261b06": {
        "msg_id": "18100287417805254",
        "sendno": "0"
    },
    "35c424abde12f475566ca8af": {
        "msg_id": "18100287207481882",
        "sendno": "0"
    },
    "8f02a4fa717a6235734d92de": {
        "msg_id": "18100287420699802",
        "sendno": "0"
    },
    "group_msgid": "cbp0jnu09s687o2j1oa0"
}
```
## Call Return
For details, refer to [Push API](/jpush/server/push/rest_api_v3_push#调用返回).
