# Tag and Alias API

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px;">
<p> Device API is used to query, set, update, and delete tag and alias information of devices on the server side. When using it, be careful not to let server-side settings be overwritten by client-side operations.</p>
<ul style="margin-bottom: 0;">
   <li>If you are not familiar with the logic of tag and alias, it is recommended to use only one of client side or server side.</li>
   <li>If using both sides simultaneously, please ensure your application can handle tag and alias synchronization properly.</li>
 </ul>
</div>

<br>

* To learn more about tag and alias details, please refer to the API documentation for the corresponding client platform.

    * [Android - tag,alias](/jpush/client/Android/android_api#别名与标签-api)
    * [iOS - tag,alias](/jpush/client/iOS/ios_api#标签与别名-api（ios）)
    * [HarmonyOS - tag,alias](/jpush/client/HarmonyOS/hmos_api#标签与别名-api)

## API Overview

Device API is used to query, set, update, and delete tag and alias information of devices on the server side.

It includes three groups of APIs: device, tag, and alias. Where:

+ device is used to query/set various properties of devices, including tags and alias;
+ tag is used to query/set/delete tags of devices;
+ alias is used to query/set/delete alias of devices.

The key information needed is the registration ID:    

+ Device registration_id can be obtained after client integration. For details, see [Android](/jpush/client/Android/android_api#获取-registrationid-api), [iOS](/jpush/client/iOS/ios_api#获取-registrationid), [HarmonyOS](/jpush/client/HarmonyOS/hmos_api#获取rid（getregistrationid）) API documentation;
+ The server side does not provide an API to get the device's registrationID value. Developers need to upload it to the developer server after obtaining the registration ID on the client side.

### API Domain
https://device.jpush.cn

### Authentication
For details, see the [Authentication Method](/jpush/server/push/server_overview#鉴权方式) description in REST API Overview.

## Query Device Alias and Tags

- Get all properties of the current device, including tags, alias, and mobile number.

### API Address


```
GET /v3/devices/{registration_id}

```

### Request Example

**Request Header**

```
GET /v3/devices/{registration_id}
  Authorization: Basic (base64 auth string)
  Accept: application/json
```

**Request Parameters**

+ N/A

### Response Example

**Success Response**

```
HTTP/1.1 200 OK
  Content-Type: application/json; charset=utf-8
```

**Response Data**

```
{
     "tags": ["tag1", "tag2"],
     "alias": "alias1",
     "mobile": "13012345678"
}
```

+ Returns null if statistics item is not found, otherwise returns the value of the statistics item

## Set Device Alias and Tags

- Update specified properties of the current device. Currently supports tags, alias, and mobile number.
- For SMS service, please use in conjunction with the server-side [SMS_MESSAGE](/jpush/server/push/rest_api_v3_push#sms_message：短信) field.

### API Address
```
POST /v3/devices/{registration_id}
```

### Request Example
**Request Header**

```
POST /v3/devices/{registration_id}
  Authorization: Basic (base64 auth string)
  Accept: application/json
```

**Request Data**

```
{
        "tags":{
            "add": [
                "tag1",
                "tag2"
            ],
            "remove": [
                "tag3",
                "tag4"
            ]
        },
        "alias": "alias1",
        "mobile":"13012345678"
    }
```
**Request Parameters**

+ tags: Supports add, remove, or empty string. When the tags parameter is an empty string, it means to clear all tags; add/remove adds or deletes specified tags;
    + The limit for add/remove tags is 100 each time, each tag name length is limited to 40 bytes, and the total length cannot exceed 1000 bytes. (Length must be determined using UTF-8 encoding)
    + You can call the API multiple times to set. One device (registrationID) can set up to 1000 tags, with no limit on total application tags
    + Valid tag composition: letters (case sensitive), numbers, underscores, Chinese characters, special characters @!#$&\*+=.|
+ alias: Update device alias property; when alias is an empty string, delete the specified device's alias;
    + Note: JPush limited the upper limit of "alias setting" to 10 bound devices as of 2020/03/10. Exceeding this will report error 7015. If you need a higher limit, please [contact sales](https://www.jiguang.cn/accounts/business_contact?fromPage=push), for details please read the [announcement](https://community.jiguang.cn/notice/197).
    + Valid alias composition: letters (case sensitive), numbers, underscores, Chinese characters, special characters @!#$&\*+=.|
    + Restriction: alias name length is limited to 40 bytes. (Length must be determined using UTF-8 encoding)
+ mobile: Mobile number associated with the device; when mobile is an empty string, it means to clear the mobile number associated with the device

### Response Example
**Success Response**

```
HTTP/1.1 200 OK
  Content-Type: application/json; charset=utf-8
```

**Response Data**

+ N/A

## Query Alias

- Get devices under the specified alias, outputs up to 10. Default output is 10 if more than 10.
- Customers who have adjusted the higher limit for the "Set Device Alias" interface, please [contact sales](https://www.jiguang.cn/accounts/business_contact?fromPage=push) to apply for adjusting the upper limit of query return.

### API Address
```
GET /v3/aliases/{alias_value}
```

### Request Example
**Request Header**

```
GET /v3/aliases/{alias_value}?platform=android,ios,quickapp,hmos&new_format=true
  Authorization: Basic (base64 auth string)
  Accept: application/json
```
**Request Parameters**

+ platform: Optional parameter, defaults to all platforms if not provided.
+ new_format: Optional parameter, true means return in new format, not passed or false means return in old format.

### Response Example
**Success Response**

```
HTTP/1.1 200 OK
  Content-Type: application/json; charset=utf-8
```
**Old Response Data**

```
{
    "registration_ids": [
        "registration_id1",
        "registration_id2"
    ]
}
```

**New Response Data**
```
{
    "data": [
        {
            "registration_id": "160a3797c806b5dbb10",
            "platform": "ios",
            "last_online_date": "2022-07-18"
        },
        {
            "registration_id": "120a3797c806b5dbb10",
            "platform": "android",
            "last_online_date": "2022-01-18"
        },
        {
            "registration_id": "150a3797c806b5drf05",
            "platform": "hmos",
            "last_online_date": "2024-04-25"
        } 
    ]
}
```

+ Returns null if statistics item is not found, otherwise returns the value of the statistics item.

## Delete Alias
Delete an alias and the binding relationship between the alias and devices.

```
DELETE /v3/aliases/{alias_value}
```
### Request Example
**Request Header**

```
DELETE /v3/aliases/{alias_value}?platform=android,ios,quickapp,hmos
  Authorization: Basic (base64 auth string)
  Accept: application/json
```
**Request Parameters**

+ platform: Optional parameter, defaults to all platforms if not provided.

### Response Example

+ N/A


## Delete Device Alias

- Batch unbind the relationship between devices and alias.

### API Address
```
POST /v3/aliases/{alias_value}
```
### Request Example
**Request Header**

```
POST /v3/aliases/{alias_value}
  Authorization: Basic (base64 auth string)
  Accept: application/json
```

**Request Data**

```
{
  "registration_ids":{"remove": ["registration_id1", "registration_id2"]}
}
```

**Request Parameters**

+ registration_ids: Required parameter, registration_id values to unbind from this alias, supports up to 1000 registration_ids.

### Response Example
**Success Response**
```
HTTP/1.1 200 OK
  Content-Type: application/json; charset=utf-8
```

**Failure Response**
```
HTTP/1.1 400 BAD REQUEST
  Content-Type: application/json; charset=utf-8
```

```
{
    "error":{"code":7013,"illegal_rids":["010922a358e"]}
}
```

## Query Tag List

- Get all tag list of the current application, returns up to 100 per platform.

### API Address

```
GET /v3/tags/
```




### Request Example
**Request Header**

```
GET /v3/tags/
  Authorization: Basic (base64 auth string)
  Accept: application/json
```

**Request Parameters**

+ None

### Response Example
**Success Response**

```
HTTP/1.1 200 OK
  Content-Type: application/json; charset=utf-8
```

**Response Data**

```
{
    "tags": [
        "tag1",
        "tag2"
    ]
}
```

+ Returns null if statistics item is not found, otherwise returns the value of the statistics item.

## Query Device and Tag Binding Relationship

- Query whether a device is under a tag.

### API Address
```
GET /v3/tags/{tag_value}/registration_ids/{registration_id}

```

### Request Example
**Request Header**

```
GET /v3/tags/{tag_value}/registration_ids/090c1f59f89
  Authorization: Basic (base64 auth string)
  Accept: application/json
```

**Request Parameters**

+ registration_id: Required, device registration_id

### Response Example

**Success Response**

```
HTTP/1.1 200 OK
  Content-Type: application/json; charset=utf-8
```

**Response Data**

```
{
     "result": true/false
}
```

## Update Tag

- Add or remove devices for a tag.

### API Address
```
POST /v3/tags/{tag_value}
```
### Request Example
**Request Header**

```
POST /v3/tags/{tag_value}
  Authorization: Basic (base64 auth string)
  Accept: application/json
```
**Request Data**

```
{
        "registration_ids":{
            "add": [
                "registration_id1",
                "registration_id2"
            ],
            "remove": [
                "registration_id3",
                "registration_id4"
            ]
        }
}
```
**Request Parameters**

+ action: Operation type, two options: "add", "remove", indicating whether this request is "add" or "delete".
+ registration_ids: Device registration_ids to add/remove.
+ add/remove supports up to 1000 each;

### Response Example
**Success Response**

```
HTTP/1.1 200 OK
 Content-Type: application/json; charset=utf-8
```
**Failure Response**

```
{
    "error": {
        "code": 7016,
        "illegal_rids": [
            "160a3797c8824c6b905"
        ]
    }
}
```


## Delete Tag
Delete a tag and the association between the tag and devices.
### API Address
```
DELETE /v3/tags/{tag_value}
```
### Request Example
**Request Header**

```
DELETE /v3/tags/{tag_value}?platform=android,ios,quickapp,hmos
  Authorization: Basic (base64 auth string)
  Accept: application/json
```

**Request Parameters**

+ platform: Optional parameter, defaults to all platforms if not provided.

### Response Example
+ N/A

## Get User Online Status (VIP)

- Query whether a user is online. To enable this interface, please contact: [Sales Service](https://www.jiguang.cn/accounts/business_contact?fromPage=push_doc).

### API Address
```
POST /v3/devices/status/
```

### Request Example

**Request Header**

```
POST /v3/devices/status/
  Authorization: Basic (base64 auth string)
  Accept: application/json
```

**Request Data**

```
{
    "registration_ids": [
        "010b81b3582",
        "0207870f1b8",
        "0207870f9b8"
    ]
}
```

**Request Parameters**

+ registration_ids: User registration_ids to query online status, supports up to 1000 registration_ids;
+ An Appkey that has been approved for this service is required to call this API.


### Response Example

**Success Response**

```
HTTP/1.1 200 OK
  Content-Type: application/json; charset=utf-8
```

**Response Data**

```
{
     "010b81b3582": {
         "online": true
     },
     "0207870f1b8": {
          "online": false,
          "last_online_time": "2014-12-16 10:57:07"
     },
     "0207870f9b8": {
          "online": false
    }
}
```

**Response Parameters**

+ online
    + true: online within 10 minutes;
    + false: not online within 10 minutes;

+ last_online_time
    + When online is true, this field is not returned;
    + When online is false and this field is not returned, it means the last online time was more than two days ago;

+ For invalid regid or regid that does not belong to the appkey, the result returned for that registration id is empty;



## Test Device Management (VIP)

- Supports adding/deleting/querying/modifying test devices, ensuring that pushes in test mode only reach test users. For detailed function logic, refer to documentation: [Test Mode](https://docs.jiguang.cn/jpush/console/push_manage/testmode)</a>
- To enable this interface, please contact: [Sales Service](https://www.jiguang.cn/accounts/business_contact?fromPage=push).

### Add Test Device

- API Path: /v3/test/model/add

- Request Method: POST	

- Request Parameters:

```
{
	"device_name":string,  //Developer-defined device name
	"registration_id":string, //JPush-generated unique device identifier
}
```

- Response Parameters

```
// Normal Response
None (No parameters returned if no error occurs)

// Error Response
{
	"error": {
		"code":int,
		"message":string
	}
}

```

### Delete Test Device

- API Path: /v3/test/model/delete/{registration_id}

- Request Method: DELETE

- Request Parameters:

```
registration_id: JPush-generated unique device identifier
```

- Response Parameters

```
// Normal Response
None (No parameters returned if no error occurs)

// Error Response
{
	"error": {
		"code":int,
		"message":string
	}
}

```



### Get Test Device List

- API Path: /v3/test/model/list?page=1&page_size=10&device_name=""&registration_id=""

- Request Method: GET

- Request Parameters:

```
registration_id: Exact query, string type, JPush-generated unique device identifier
device_name: Fuzzy query, string type, developer-defined device name
page: Query page number, int type
page_size: Records per page, int type

Note:
1. Query parameters registration_id and device_name can only exist one at a time, simultaneous passing is not supported
2. If page and page_size are not passed, all data is returned by default (defaults are 1 and 200), either pass both or neither
```

- Response Parameters

```
Normal Response
{
	"total":int
	"detail":[{
		"device_name":string,  //Device name
		"device_model":string,  //Device model
		"registration_id":string,  //JPush-generated unique device identifier
		"registration_time":string,  //Device registration time, format: 2025-01-01 00:00:00 
		"create_time":string  //Information addition time, format: 2025-01-01 00:00:00 
	}]
	"page":int
	"page_size":int
}

Error Response
{
	"error": {
		"code":int,
		"message":string
	}
}
```



### Update Test Device

- API Path: /v3/test/model/update

- Request Method: PUT

- Request Parameters:

```
//Only supports modifying name
{
	"registration_id": string //JPush-generated unique device identifier
	"device_name": string //Developer-defined device name
}

```

- Response Parameters

```
// Normal Response
None (No parameters returned if no error occurs)

// Error Response
{
	"error": {
		"code":int,
		"message":string
	}
}

```



## Call Return


### Business Return Codes

<div class="table-d" align="center" >
  <table border="1" width = "100%">
    <tr  bgcolor="#D3D3D3" >
      <th >Code</th>
      <th >Description</th>
      <th style="t;" >Detailed Explanation</th>
      <th >HTTP Status Code</th>
    </tr>
    <tr >
      <td>7000</td>
      <td>Internal error</td>
      <td>System internal error</a></td>
      <td>500</td>
    </tr>
    <tr >
      <td>7001</td>
      <td>Authentication information empty</td>
      <td>Appkey and MasterSecret in <a href="/jpush/server/push/server_overview#鉴权方式">Authentication</a> are empty</td>
      <td>401</td>
    </tr>
    <tr >
      <td>7002</td>
      <td>Invalid request parameter</td>
      <td>1. Please check if there are devices that meet the target conditions of audience;</br>2. Push targets that are inactive for more than 255 days are excluded from push targets.</td>
      <td>400</td>
    </tr>
    <tr >
      <td>7004</td>
      <td>Authentication failed</td>
      <td>Check if the Appkey and MasterSecret in <a href="/jpush/server/push/server_overview#鉴权方式">Authentication</a> are correct</td>
      <td>401</td>
    </tr>
    <tr >
      <td>7008</td>
      <td>appkey does not exist</td>
      <td>Check if the Appkey in the project matches the one on the official website</td>
      <td>400</td>
    </tr>
    <tr >
      <td>7010</td>
      <td>Interface request address/path error</td>
      <td>Check interface request address</td>
      <td>404</td>
    </tr>
    <tr >
      <td>7013</td>
      <td>Partial request parameter invalid</td>
      <td>Must strictly follow parameter type and value descriptions in the documentation</td>
      <td>400</td>
    </tr>
    <tr >
      <td>7014</td>
      <td>Invalid request</td>
      <td>Detected that the cumulative operation user volume for tag/alias values in a short period of time is too large, exceeding reasonable usage range, business logic needs to be checked.</td>
      <td>400</td>
    </tr>
    <tr >
      <td>7015</td>
      <td>Number of devices bound to alias exceeds limit</td>
      <td>JPush limited the upper limit of "alias setting" to 10 bound devices as of 2020/03/10. For higher limits, please contact sales.</td>
      <td>400</td>
    </tr>
    <tr >
      <td>7016</td>
      <td>Number of tags bound to device exceeds limit</td>
      <td>A device can bind up to 1000 tags</td>
      <td>400</td>
    </tr>
    <tr >
      <td>7030</td>
      <td>System busy, retry later</td>
      <td>System busy, retry later</td>
      <td>400</td>
    </tr>
    <tr >
      <td>8002</td>
      <td>Parameter error</td>
      <td>Test device management related API interface request parameter error, possible reasons: <li>Invalid registration_id, illegal device_name length, registration_id or device_name already exists, device_name or registration_id parameter missing, etc.</li></td>
      <td>400</td>
    </tr>
    <tr >
      <td>8003</td>
      <td>No permission</td>
      <td>Test device management related API interfaces only support VIP customers, can <a href="https://www.jiguang.cn/accounts/business_contact?fromPage=push">contact sales for consultation</a></td>
      <td>403</td>
    </tr>
    <tr >
      <td>8004</td>
      <td>Device limit exceeded</td>
      <td>Up to 200 test devices can be added</td>
      <td>400</td>
    </tr>
  </table>
</div>

### Reference
Reference documentation: [Http-Status-Code](../push/http_status_code)

