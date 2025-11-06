# Batch Single Push API (VIP)

## Feature Description

You can use this interface if you need to push different content to each user.

To enable this interface, please contact: [Sales Service](https://www.jiguang.cn/accounts/business_contact?fromPage=push_doc)

## API Address
### RegID Method

POST https://api.jpush.cn/v3/push/batch/regid/single 

### Alias Method

POST https://api.jpush.cn/v3/push/batch/alias/single

## Authentication
For details, see the [Authentication Method](/jpush/server/push/server_overview#鉴权方式) description in REST API Overview.

## API Description

Before using this interface, you need to use the [Get Push Unique Identifier](/jpush/server/push/rest_api_v3_push_advanced#获取推送唯一标识cid) interface in advance to obtain a cid pool. When obtaining, set type=push or do not pass the type value. After obtaining the cid value, pass the parameter in the following format:

```
{"pushlist":{
    "cid value 1":{...},
    "cid value 2":{...},
    ...
}}
```

## Request Example

**Request Header**

```
> POST /v3/push/batch/regid/single HTTP/1.1
> Authorization: Basic N2Q0MzFlNDJkZmE2YTZkNjkzYWMyZDA0OjVlOTg3YWM2ZDJlMDRkOTVhOWQ4ZjBkMQ==
```

Or

```
> POST /v3/push/batch/alias/single HTTP/1.1
> Authorization: Basic N2Q0MzFlNDJkZmE2YTZkNjkzYWMyZDA0OjVlOTg3YWM2ZDJlMDRkOTVhOWQ4ZjBkMQ==
```

**Request Parameters**

```
pushlist
    Required parameter. JSON type, supports up to 1000 cid values.
cid value
    Required parameter. JSON type, value: push (default), JSON Value part specific fields refer to the table description below.
```

<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th> Key </th>
            <th > Option </th>
            <th > Meaning </th>
        </tr>
        <tr >
            <td>platform</td>
            <td> Required </td>
            <td> Push platform setting, for details refer to <a href="/jpush/server/push/rest_api_v3_push#platform：推送平台">Push API</a> .</td>
        </tr>
        <tr >
            <td>target</td>
            <td> Required </td>
            <td> Push device specification. <li> If calling RegID method batch single push interface (/v3/push/batch/regid/single), this specifies the regid value.</li><li> If calling Alias method batch single push interface (/v3/push/batch/alias/single), this specifies the alias value.</li></td>
        </tr>
        <tr >
            <td>notification</td>
            <td> Optional </td>
            <td> <li>Notification content body, the content pushed to the client, for details refer to <a href="/jpush/server/push/rest_api_v3_push#notification：通知">Push API</a> .</li><li>Must have either one with message, can coexist.</li></td>
        </tr>
        <tr >
            <td>message</td>
            <td> Optional </td>
            <td> <li>Message content body, the content pushed to the client, for details refer to <a href="/jpush/server/push/rest_api_v3_push#message：自定义消息">Push API</a>.</li><li>Must have either one with notification, can coexist.</li></td>
        </tr>
        <tr>
            <td>sms_message</td>
            <td> Optional </td>
            <td> SMS channel supplementary delivery content body, for details refer to <a href="/jpush/server/push/rest_api_v3_push#sms_message：短信">Push API</a>. </td>
        </tr>
        <tr >
            <td>options</td>
            <td> Optional </td>
            <td> Push optional parameters, for details refer to <a href="/jpush/server/push/rest_api_v3_push#options：可选参数">Push API</a>. </td>
        </tr>
        <tr >
            <td>callback</td>
            <td> Optional </td>
            <td> Push optional parameters, for details refer to <a href="/jpush/server/push/rest_api_v3_push#callback：回调参数">Push API</a>. </td>
        </tr>
        <tr >
            <td>notification_3rd</td>
            <td> Optional </td>
            <td> <li>Custom message to vendor notification content body.</li><li>Used together with message.</li> </td>
        </tr>        
    </table>
</div>

Complete parameter example:

```
{"pushlist":{
    "cid1":{
        "platform": "all",
        "target": "aliasvalue1",       // This is filled with regid value or alias value
        "notification": {...    // Omitted parameters same as push api section},
        "message": {...   // Omitted parameters same as push api section},
        "sms_message":{...  // Omitted parameters same as push api section},
        "options": {...  // Omitted parameters same as push api section},
        "callback":{... // Omitted parameters same as push api section}
    },
    "cid2":{
        "platform": "all",
        "target": "aliasvalue2",       // This is filled with regid value or alias value
        "message": {...},
        "notification_3rd":{...},
        "options": {
            "notification_3rd_ver": "v2"    // Custom message to vendor notification feature needs special attention to this field, refer to push api documentation for details; omitted other parameters same as push api section
        }
        "callback":{...}
    },
    ...
}}
```

## Response Example

***Success Response***

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

Success Response Data
{
    "cid1":{"msg_id":134123478},
    "cid1":{
        "msg_id":134123478,
        "error":{
            "code":1011,
            "message":"****"
        }
    },
    "cid3":{
        "error":{
            "code":1009,
            "message":"****"
        }
    },
    ...
}
```

***Failure Response***

```
HTTP/1.1 400 OK
Content-Type: application/json; charset=utf-8

 Failed Response Data
{
    "error":{
        "message":"Authen failed",
        "code":1004
    }
}
```

## Call Return
For details, refer to [Push API](/jpush/server/push/rest_api_v3_push#调用返回).


## Call Restrictions

+ The frequency of all API interfaces above is shared with [Push API v3](rest_api_v3_push/) interface frequency, and will affect and consume each other.
    - Example: Using batch single push interface to push 1 regid or 1 alias, consumes Push API frequency of 1.
