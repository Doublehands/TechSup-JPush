# How to Implement Personalized Content Push

- JiGuang Push provides personalized content push service, users can deliver personalized parameters by binding device user property values to achieve higher user click rates.
- User Property: Unified identifier for a certain type of user information. For example: user nickname, preferences, province/city location, etc.
  
## Supported Versions
- Android SDK 4.8.0 and later versions.
- iOS SDK 4.8.0 and later versions.

## Usage Scenarios

Product activation scenario:
```
Hi @{{nickname}}, your membership expires in {{days}} days, recharge now to enjoy 30% discount!
```

Social application scenario:
```
Hi @{{nickname}}, {{answer_num}} friends replied to your comment, come check it out>>>
```

## Add User Property
Supports adding user properties through console and server side two methods.
### Console Settings
Enter [Configuration Management]-[User Property] page, click "Add User Property".
![](https://img.jiguang.cn/docs/2023/jpush/practice/assets/16607027487342.jpg)
Fill in field property name and property description, select field type and click "Confirm" to complete user property creation.
![](https://img.jiguang.cn/docs/2023/jpush/practice/assets/16607027989668.jpg)



### Server Side Settings

Server side call reference [Add User Property API](/jpush/server/push/rest_api_v3_property#add-user-property).

## Set Device User Property
Supports binding device user property through client or server side two methods.
### Client Settings
- Android reference [Android User Property API](/jpush/client/Android/android_api#add-update-user-property).
- iOS reference [iOS User Property API](/jpush/client/iOS/ios_api#add-update-user-property).

### Server Side Settings
Details refer to [Add/Update Device User Property API](/jpush/server/push/rest_api_v3_property#add-update-device-user-property).

## Create Personalized Push Content

### Parameter Description
Need to configure alternate_set parameter under options field, and configure title, alternate_title, alert/content/msg_content, alternate_alert/alternate_content and other parameters under supported message types and platforms, parameter details see table below.
> If personalized content function is enabled and user property value cannot be obtained, and no alternate content is set, property value will display as empty. For example: "Hi @{{nickname}}, recharge membership now to enjoy 30% discount!" will display as "Hi @ , recharge membership now to enjoy 30% discount!".

| Keyword | Type | <div style="width: 125pt">Parent Item</div>  |Meaning |Description |
|---|---|---|---|---|
| alert | string |<li>notification<li>notification.android<li>notification.ios<li>notification.quick_app| Notification content |<li>Supports setting personalized content, such as: {{name}}, name is application's user property, specific value is property value bound to device. <li>ios supports string or JSON Object type, alert and alternate_alert must use same data type.|
| alternate_alert |string |<li>message<li>notification<li>notification.android<li>notification.ios<li>notification.quick_app| Alternate content for alert | <li>Only valid when personalized content function is enabled.<li>When backend queries personalized content property value is empty, use alternate content value to define alert.<li>ios supports string or JSON Object type, alert and alternate_alert must use same data type. |
| title | string |<li>message<li>notification.android<li>notification.quick_app<li>notification_3rd|Notification title | <li>Supports setting personalized content, such as: {{name}}, name is application's user property, specific value is property value bound to device. |
| alternate_title | string | <li>message<li>notification.android<li>notification.quick_app<li>notification_3rd|Alternate content for title | <li>Only valid when personalized content function is enabled.<li>When backend queries personalized content property value is empty, use alternate content value to define title. |
| content | string | <li>notification_3rd|Notification content | Notification content |<li>Supports setting personalized content, such as: {{name}}, name is application's user property, specific value is property value bound to device.|
| msg_content | string | <li>message|Notification content |Notification content |<li>Supports setting personalized content, such as: {{name}}, name is application's user property, specific value is property value bound to device.|
| alternate_content | string | <li>message<li>notification_3rd|Alternate content for content or msg_content | <li>Only valid when personalized content function is enabled.<li>When backend queries personalized content property value is empty, use alternate content value to define content or msg_content. |
| alternate_set | boolean | options|Personalized content function switch | Whether to enable personalized content function, default is false.<li>true: Enable personalized content function.<li>false: Disable personalized content function. |

### Example
```
{
    "platform": "all",
    "audience": {
        "registration_id": [
            "160a3797c806b5dbb10"
        ]
    },
    "message": {
        "msg_content": "Hi,{{name}}",
        "alternate_content": "Hi, JPush",
        "title": "msg title {{title}}",
        "alternate_title": "default msg title"
    },
    "notification": {
        "alert": "notification {{content}}",
        "alternate_alert": "notification hello world",
        "android": {
            "alert": "android alert {{content}}",
            "alternate_alert": "android alert hello world",
            "title": "android title {{title}}",
            "alternate_title": "android title hello world"
        },
        "ios": {
            "alert": {
                "title": "ios alert title {{title}}",
                "subtitle": "ios alert subtitle {{subtitle}}",
                "body": "ios alert body {{content}}"
            },
            "alternate_alert": {
                "title": "ios alert title hello",
                "subtitle": "ios alert subtitle hello",
                "body": "ios alert body hello"
            }
        },
        "quickapp": {
            "alert": "quickapp alert {{content}}",
            "alternate_alert": "quickapp alert hello world",
            "title": "quickapp title {{title}}",
            "alternate_title": "quickapp title hello world"
        }
    },
    "notification_3rd": {
        "content": "notification_3rd content {{content}}",
        "alternate_content": "notification_3rd content hello world",
        "title": "notification_3rd title {{title}}",
        "alternate_title": "notification_3rd title hello world"
    },
    "options": {
        "alternate_set": true
    }
}
```
