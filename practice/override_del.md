# How to Implement Message Override and Revoke
## Supported Channels
| Platform | Message Override | Message Revoke |
| --- | --- | --- |
| Android | <li>JiGuang Channel<li>Xiaomi Channel<li>Meizu Channel<li>OPPO Channel<li>FCM Channel<li>Huawei Channel (EMUI10 and above devices) | <div style="width: 120pt"><li>JiGuang Channel<li>Xiaomi Channel<li>vivo Channel</div>|
| iOS | APNs Channel | - |
| HarmonyOS | HarmonyOS Channel | Can revoke if not delivered to vendor |

## Message Override
### Description
JPush Android is based on override_msg_id, iOS is based on apns_collapse_id to define message override logic.<br />That is, for the same application, if a new message's override_msg_id or apns_collapse_id exists and is same as an old message, it will be considered to override the old message.<br />This situation differs for whether offline messages are saved:

- If client has already received, user has clicked to open notification: Then new message (message with override_msg_id existing) will still display in notification bar, user sees there is a new message.
- If client has already received, but still in notification bar: Then new message will override old message in notification bar. User sees new message content.
- If Android client has not received yet, message still in offline messages, then: New message will override old message, user will not receive old message.
- If iOS client has not received yet, since Apple server only retains one apns message, so after online user will also not receive old message.

### Server Side Usage
When delivering, configure override_msg_id and apns_collapse_id parameters under options field to implement message override.

| Keyword | Type | Option | Meaning | Description |
| --- | --- | --- | --- | --- |
| override_msg_id | long | Optional | Message ID to override |  If current push wants to override a previous push, fill in msg_id of previous push here will produce override effect, that is:<li>Message received offline for this msg_id is overridden content, even if Android端user has already received this msg_id, if notification bar not cleared yet, new message content will override previous notification.<li>Override function effective time limit is: 1 day, if this msg_id does not exist within override specified time limit, returns 1003 error, indicating not a valid message override operation, current message will not be pushed.<li>This field only valid for Android, only supports JiGuang Channel, Xiaomi Channel, OPPO Channel, FCM Channel, Meizu Channel and Huawei Channel (EMUI10 and above devices). |
| apns_collapse_id | string | Optional | Identifier to update iOS notification | <li>APNs new notification if matches current notification center has notification with same apns_collapse_id field, will update it with new notification content and place it at top of notification center.<li>collapse id length cannot exceed 64 bytes. |

#### Android Example

```
{
    "platform": "all",
    "audience": {
        "registration_id": [
            "1507bfd3f710de7a40a"
        ]
    },
    "notification": {
        "android": {
            "alert": "Hi, JPush!fvdgtredfgerg",
            "title": "Send to androidre"
        }
    },
    "options": {
        "override_msg_id": 67554224848096790,//Message ID to override
        "third_party_channel": {
            "oppo": {
                "distribution": "jpush"
            }
        }
    }
}
```

#### iOS Example

```
{
    "platform": "all",
    "audience": {
        "registration_id": [
            "101d855909917e5faf8"
        ]
    },
    "notification": {
        "ios": {
            "alert": "Hi, JPush!!!",
            "sound": "default",
            "badge": "+1",
            "thread-id": "default",
            "extras": {
                "key": "my_extra1"
            }
        }
    },
    "options": {
        "apns_production": false,
        "apns_collapse_id": "12345"//Need to use same id as message to override, APNs new notification if matches current notification center has notification with same apns_collapse_id field, will update it with new notification content and place it at top of notification center.
    }
}
```


#### HarmonyOS Example

```
{
    "platform": "all",
    "audience": {
        "registration_id": [
            "1507bfd3f710de7a40a"
        ]
    },
    "notification": {
        "hmos": {
            "alert": "Hi, JPush!fvdgtredfgerg",
            "title": "Send to androidre"
        }
    },
    "options": {
        "override_msg_id": 67554224848096790,//Message ID to override
    }
}
```

## Message Revoke
Revoke operation first attempts to revoke from server side (Android messages, queued/sending status can be revoked from server side; iOS messages, queued status can be revoked from server side); secondly, for Push SDK (JPush Android SDK v3.5.0 and above), will attempt to revoke messages displayed but not clicked from device side.
> Note: Only Android JiGuang Channel, Xiaomi Channel, vivo Channel support message revoke.

### Call Address
DELETE [https://api.jpush.cn/v3/push/{msgid}](https://api.jpush.cn/v3/push/%7Bmsgid%7D)
### Request Example

```
DELETE /v3/push/{msgid}
    Authorization: Basic (base64 auth string)
    Content-Type: text/plain
    Accept: application/json
```

### Request Response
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
