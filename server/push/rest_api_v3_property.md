# User Property API

## Overview

API level support for user property functionality. This module API's main function is to query, add, update, delete and other operations on user properties of applications and devices. Refer to the following for specific request methods.  

### Call Restrictions
API request frequency limit is shared with [Push API](/jpush/server/push/rest_api_v3_push) interface.
### API Domain

https://api.jpush.cn/v3/property

### Authentication
For details, see the [Authentication Method](/jpush/server/push/server_overview#鉴权方式) description in REST API Overview.

## Add User Property

Add a user property under the application.

### API Address

POST https://api.jpush.cn/v3/property

### Request Example

**Request Header**

```
POST /v3/property
  Authorization: Basic (base64 auth string)
  Accept: application/json
```

**Request Data**

```
{
    "property_name": "property_name",
    "property_desc": "property_desc",
    "property_type": "string"
}
```

**Request Parameters**

+ property_name: User property name
    + Length limit 50 bytes
+ property_desc: User property description
    + Length limit 50 bytes
+ property_type: User property field type
    + Value range (string, number, bool, datetime)

### Response Example
**Success Response**

```
HTTP/1.1 200
```

**Response Parameters**

- N/A

## Query User Properties

Query user property list, including number of bound devices.

### API Address

GET https://api.jpush.cn/v3/property?page=1&page_size=10&keyword=&start_time=&end_time=

### Request Example

**Request Header**

```
GET /v3/property?page=1&page_size=10&keyword=property_name&start_time=2022-08-03 09:00:00&end_time=2022-08-03 22:00:00
  Authorization: Basic (base64 auth string)
  Accept: application/json
```


**Request Parameters**

+ page: Page number, defaults to page 1
+ page_size: Page size, defaults to 10 items
+ keyword: Search box, search by user property name or description
+ start_time: Search box, start time
    + Format yyyy-MM-dd HH:mm:ss
+ end_time: Search box, end time
    + Format yyyy-MM-dd HH:mm:ss

### Response Example
**Success Response**

```
HTTP/1.1 200
```

**Response Data**

```
{
    "total": 1,
    "data": [
        {
            "property_name": "property_name",
            "property_desc": "property_desc",
            "property_type": "string",
            "device_num": 0,
            "last_update_time": "2022-08-03 14:55:35"
        }
    ]
}
```

**Response Parameters**

+ total: Total number of property names
+ data: Property name array data
    + property_name: User property name
    + property_desc: User property description
    + property_type: User property field type
    + device_num: Number of bound devices
    + last_update_time: Last update time
        + Format yyyy-MM-dd HH:mm:ss

## Update User Property

Update user property of the application.

### API Address

PUT https://api.jpush.cn/v3/property/{property_name}

### Request Example

**Request Header**

```
PUT /v3/property/property_name
  Authorization: Basic (base64 auth string)
  Accept: application/json
```

**Request Data**

```
{
    "property_desc": "update_sec"
}
```

**Request Parameters**

+ property_name: Specific user property name
+ property_desc: User property description
    + Length limit 50 bytes

### Response Example

**Success Response**
```
HTTP/1.1 200
```

**Response Parameters**

- N/A

## Delete User Property

Delete user property and unbind it from all devices.

### API Address

DELETE https://api.jpush.cn/v3/property/{property_name}

### Request Example

**Request Header**

```
DELETE /v3/property/property_name
  Authorization: Basic (base64 auth string)
  Accept: application/json
```

**Request Parameters**

+ property_name: Specific user property name

### Response Example

**Success Response**

```
HTTP/1.1 200
```

**Response Parameters**

- N/A

## Query User Property Device Details

Query number of bound devices and device regid details for specified user property.

### API Address

GET https://api.jpush.cn/v3/property/{property_name}?page=1&page_size=1000

### Request Example

**Request Header**

```
GET /v3/property/property_name?page=1&page_size=1000
  Authorization: Basic (base64 auth string)
  Accept: application/json
```


**Request Parameters**

+ property_name: Specific user property name
+ page: Page number, defaults to page 1
+ page_size: Page size, defaults to 1000 items

### Response Example
**Success Response**

```
HTTP/1.1 200
```

**Response Data**

```
{
    "device_num": 2,
    "registration_ids": [
        "1a0018970aa97f72bb6",
        "121c83f7602bda9ba31"
    ]
}
```

**Response Parameters**

+ device_num: Number of bound devices
+ registration_ids: Device registration_id array

## Query Total Number of User Properties Created

Query total number of user properties created.

### API Address

GET https://api.jpush.cn/v3/property/total_num

### Request Example

**Request Header**

```
GET /v3/property/total_num
  Authorization: Basic (base64 auth string)
  Accept: application/json
```


**Request Parameters**
- N/A

### Response Example
**Success Response**

```
HTTP/1.1 200
```

**Response Data**

```
{
    "total": 94
}
```

**Response Parameters**

+ total: Number of user properties created




## Query Device User Properties

Query user properties of a registration_id.

### API Address

GET https://api.jpush.cn/v3/property/bind/{registration_id}

### Request Example

**Request Header**

```
GET /v3/property/bind/121c83f7602bda9ba31
  Authorization: Basic (base64 auth string)
  Accept: application/json
```


**Request Parameters**

+ registration_id: Device registration_id.

### Response Example
**Success Response**

```
HTTP/1.1 200
```

**Response Data**

```
[
    {
        "property_name": "autotest_key",
        "property_value": "myvalue1",
        "bind_time": "2022-07-21 15:17:12"
    },
    {
        "property_name": "property_name",
        "property_value": "property_name",
        "bind_time": "2022-08-03 16:50:18"
    }
]
```

**Response Parameters**

+ Returns array
+ property_name: User property name
+ property_value: User property value
+ bind_time: Binding time
    + Format yyyy-MM-dd HH:mm:ss

## Add/Update Device User Properties

Bind user properties to specified registration_ids.
- If the passed user property does not have a binding relationship with the device, it binds the user property to the device.
- If the passed user property already has a binding relationship with the device, it updates the user property value of the device.

### API Address

POST https://api.jpush.cn/v3/property/bind/registration_ids

### Request Example

```
POST /v3/property/bind/registration_ids
  Authorization: Basic (base64 auth string)
  Accept: application/json
```

**Request Data**

```
{
    "registration_id1": {
        "property_name1": "property_value1",
        "property_name2": "property_value2"
    },
    "registration_id2": {
        "property_name1": "property_value1"
    }
}
```


**Request Parameters**

+ registration_id*: Specific registration_id
    + Quantity limit, 1000 registration_ids at a time
+ property_name*: Specific user property name
+ property_value*: Specific user property value bound to user property name, will be used to replace value when pushing

### Response Example
**Success Response**

```
HTTP/1.1 200
```
**Response Data**
```

{
    "success": [
        "registration_id1",
        "registration_id2"
    ],
    "error": {
        "registration_id3": {
            "code": 1101,
            "msg": "property name exist"
        }
    }
}
```

**Response Parameters**

JSON Array

+ success: Array of successful registration_ids.
+ error: Partial failure information.
    + Error information under registration_id

## Delete Device User Property

Unbind the binding relationship between specified registration_id and user property.

### API Address

DELETE https://api.jpush.cn/v3/property/{property_name}/bind/{registration_id}

### Request Example

**Request Header**

```
DELETE /v3/property/property_name/bind/121c83f7602bda9ba31
  Authorization: Basic (base64 auth string)
  Accept: application/json
```

**Request Parameters**

+ registration_id: Device registration_id
+ property_name: Specific user property name

### Response Example
**Success Response**

```
HTTP/1.1 200
```

**Response Parameters**

- N/A


## Query Device and User Property Binding Relationship

Query whether a device is bound to a user property.

### API Address

GET https://api.jpush.cn/v3/property/{property_name}/bind/{registration_id}

### Request Example

**Request Header**

```
GET /v3/property/property_name/bind/121c83f7602bda9ba31
  Authorization: Basic (base64 auth string)
  Accept: application/json
```

**Request Parameters**

+ registration_id: Device registration_id
+ property_name: Specific user property name

### Response Example
**Success Response**

```
HTTP/1.1 200
```

**Response Data**

```
{
    "result": true
}
```

**Response Parameters**

+ result 
    + true: Binding relationship exists
    - false: No binding relationship


## Call Return

<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th >Code</th>
            <th > Description </th>
            <th > Detailed Explanation </th>
            <th >HTTP Status Code</th>
        </tr>
        <tr >
            <td>9001</td>
            <td> Permission error </td>
            <td> Authentication failed, must be corrected. Check Appkey and MasterSecret, for details see: <a href="#调用验证"> Authentication </a>.</td>
            <td>401</td>
        </tr>
        <tr >
            <td>9002</td>
            <td> Permission error </td>
            <td> No permission to call this interface, please contact sales to enable permission.</td>
            <td>401</td>
        </tr>
        <tr >
            <td>9003</td>
            <td> Business error </td>
            <td> Invalid request parameters, possible situations:<br/>
            <li> property_name or property_value exceeds 50 characters.
            <li>  page, page_size are not integers.
            <li> Invalid registration_id parameter.
            <li> registration_id does not belong to appkey.
            <li> Specified property_name does not belong to appkey.
            <li> property_value and property_type do not match.
            <li>  property_type only supports bool, number, string, datetime.
            <li> Maximum 1000 registration_ids allowed.
            <td>400</td>
        </tr>
        <tr >
            <td>9004</td>
            <td> Server error </td>
            <td> System service exception, please retry later. </td>
            <td>500</td>
        </tr>
    </table>
</div>
