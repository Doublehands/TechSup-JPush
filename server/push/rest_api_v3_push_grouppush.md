#  Application Group Push API

## Call Address

POST [https://api.jpush.cn/v3/grouppush](https://api.jpush.cn/v3/grouppush)

## Function Description

This API is used to create pushes for application groups created by developers on portal.
- Temporarily does not support override_msg_id attribute in option. Group push only supports setting scheduled on official website. Not supported when calling Schedule API.

- 2020.08.11 This interface newly added return group_msgid field, used to uniquely identify this group push request. Can be used for group push statistics subsequently.

## Call Verification

JiGuang REST API adopts [HTTP Basic Authentication](http://zh.wikipedia.org/wiki/HTTP%E5%9F%BA%E6%9C%AC%E8%AE%A4%E8%AF%81) verification method.

Basic approach is to add Authorization in HTTP Header (head):

    Authorization: Basic ${base64_auth_string}

That is above base64_auth_string generation algorithm is: `base64(username:password)`

- Header name is "Authorization", value is base64 converted "username:password" pair (with a colon in middle).
- In group push API scenario, username is "group-" prefix plus GroupKey, password is Group Master Secret. These two can be viewed in console【Group Management】-【Settings】.
![](https://img.jiguang.cn/docs/2023/jpush/server/push/assets/16599437443875.jpg)


## Request Example

Use same parameters as [Push API](/jpush/server/push/rest_api_v3_push).

```
curl --insecure -X POST -v https://api.jpush.cn/v3/grouppush -H "Content-Type: application/json" -u "group-e4c938578ee598be517a2243:71d1dc4dae126674ed386b7b" -d '{
    "platform": [
        "android"
    ],
    "audience": "all",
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

## Response Example

```
{
    "0c3de43c6a6b68c9f4261b06": {
        "msg_id": "18100286953954624",
        "sendno": "0"
    },
    "35c424abde12f475566ca8af": {
        "msg_id": "18100286970107989",
        "sendno": "0"
    },
    "8f02a4fa717a6235734d92de": {
        "msg_id": "18100286967221849",
        "sendno": "0"
    },
    "group_msgid": "cbou2uum98lps87rtic0"
}
```
## Call Return
Details refer to [Push API](/jpush/server/push/rest_api_v3_push#call-return).
