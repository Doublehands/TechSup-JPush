# Vendor Message Classification Usage Guide

## Message Classification Description
Starting from Android 8.0 (API level 26), all messages must be delivered through the corresponding Channel ID. Currently, to improve the end-user push experience and create a good sustainable notification ecosystem, vendors classify push messages according to message content. Different message classifications are mainly distinguished through Channel ID. Currently, messages are mainly classified into the following two categories:

| Message Type | Important Level Messages | Normal Level Messages |
| --- | --- | --- |
| Push Content | Instant messaging messages, personal attention dynamic reminders, personal task reminders, personal order status changes, personal financial reminders, and other personal important notification reminders. | Hot news, new product promotions, platform announcements, community topics, prize-winning activities, etc., mostly universal content for users. |

## JiGuang Channel Message Classification Usage
If you need to classify messages according to push content, you can customize the Channel ID.

- [Create client custom channel](/jpush/client/Android/android_api#notificationchannel-配置).
- Deliver the corresponding channel ID when pushing.

The channel_id parameter is under the android field of notification.

| Keyword | Type | Option | Meaning | Description |
| --- | --- | --- | --- | --- |
| channel_id | string | Optional | android notification channel_id | No more than 1000 bytes, specify notification bar display effect based on Channel ID. |

Example:
```java
{
    "platform": "all",
    "audience": {
        "registration_id": [
            "1104a8979278ae64e75"
        ]
    },
    "notification": {
        "android": {
            "alert": "message alert",
            "channel_id": "your channel_id"
        }
    }
}
```

- If you need to deliver important level messages through vendor channels, please refer to the usage guides for various vendor message classifications below.

## Xiaomi Message Classification Usage Guide
### Xiaomi Message Classification Description
According to the "[Xiaomi Push Message Classification New Rules](https://dev.mi.com/console/doc/detail?pId=2422)", Xiaomi Push divides messages into two categories: "**Private Messages**" and "**Public Messages**". If the application chooses not to access private or public messages, message push will fail.

<table>
<thead>
<tr>
<th>Message Type</th>
<th>Public Messages</th>
<th>Private Messages</th>
</tr>
</thead>
<tbody><tr>
<td>Push Content</td>
<td>Hot news, new product promotions, platform announcements, community topics, prize-winning activities, etc., content that is universal to many users.</td>
<td>Chat messages, personal order changes, express notifications, transaction reminders, IoT system notifications, and other content related to private notifications.</td>
</tr>
<tr>
<td>Reminder Method</td>
<td>None</td>
<td>Ringtone, vibration</td>
</tr>
<tr>
<td>Push Quantity Limit</td>
<td>2-3 times, please refer to "<a href="https://dev.mi.com/distribute/doc/details?pId=1656">Public Message Restriction Rules</a> for specific rules.</td>
<td>Unlimited</td>
</tr>
<tr>
<td>User Reception Quantity Limit</td>
<td>Single application single device single day 5-8 messages</td>
<td>Unlimited</td>
</tr>
<tr>
<td>Application Method</td>
<td colspan="2">Need to apply on Xiaomi Push platform, please refer to <a href="https://dev.mi.com/distribute/doc/details?pId=1655#_4">channel application and access method</a> for details.</td>
</tr>
<tr>
<td>API Call</td>
<td>-</td>
<td>JiGuang will automatically determine whether to deduct quota according to message classification. It is recommended to set options.classification to 1 when delivering via API, see <a href="/jpush/server/push/rest_api_v3_push#third_party_channel-说明">REST API Documentation</a> for details.</td>
</tr>
</tbody></table>

> Note: According to [Xiaomi Push Message Classification New Rules](https://dev.mi.com/distribute/doc/details?pId=1655), there is no default message classification anymore. Developers must access message classification according to official new rules and migrate to new channel delivery. That is, the channel_id field must be passed when pushing, otherwise the vendor will return a push failure error, and JiGuang will treat it as "parameter error" type, with Phase 2 loss processing.


### Xiaomi Important Level Message Application
For application methods, please refer to Xiaomi's official document [channel Application and Access Method](https://dev.mi.com/distribute/doc/details?pId=1655#_4).
> Note: You must receive an approval email to use the private message function! And when pushing, you must pass the channel_id field, otherwise the vendor will return a push failure error, and JiGuang will treat it as "parameter error" type, with Phase 2 loss processing.
### Xiaomi Message Classification Usage
#### Server-side Usage
The classification parameter is under the options field;<br/>
The channel_id parameter is under the third_party_channel field of options.

| Keyword | Type | Option | Meaning | Parent Item | Description |
| --- | --- | --- | --- | --- | --- |
| classification | int | Optional | Message type classification | options | JiGuang does not judge or calibrate the specified message type, and will adapt Android vendor channels according to the message type specified by the developer. Default is 0 if not filled.<li>0: Represents operational message.<li>1: Represents system message.|
| channel_id | string | Optional | android notification channel_id | options.third_party_channel.xiaomi | <li>No more than 1000 bytes. Starting from Android 8.0, [NotificationChannel Configuration](/jpush/client/Android/android_api#notificationchannel-配置) can be performed, specifying notification bar display effect based on channel ID.<li>There is also a channel_id field under android, which takes effect for both JiGuang channel and supported vendor channels.<li>If this field is not filled, use the channel id field defined in android. If this field is filled, use this field first.|

Example:
```java
{
    "options": {
        "classification":1,
        "third_party_channel": {
            "xiaomi": {
                "channel_id": "channel id registered on Xiaomi Push platform"
            }
        }
    }
}
```

#### Console Usage
- Private messages need to select "System Message".

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16939735887459.jpg)

- Fill in the channel id registered on Xiaomi Push platform.

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16939735425472.jpg)

## Huawei Message Classification Usage Guide
### Huawei Message Classification Description
According to message content, Huawei Push classifies notifications into two major categories: Service and Communication, and Information and Marketing, and differentially manages the reminder methods and message styles of different categories of messages, as follows:

| Message Type | Service and Communication | Information and Marketing |
| --- | --- | --- |
| Push Content | Includes social communication messages and service reminder messages. | Includes information messages and marketing messages, referring to activity information, content recommendations, information, etc., sent by operators to users. |
| Reminder Method (EMUI 10.0 and above) | Lock screen, ringtone, vibration | Silent notification, only displays messages in pull-down notification bar |
| Message Style | Text + small image | Text only |
| Push Quantity | Unlimited | Starting from **January 05, 2023**, information and marketing messages have upper limit management on daily push quantity according to application type. For specific requirements, see [Push Quantity Upper Limit Requirements for Different Application Categories](https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/message-restriction-description-0000001361648361#section199311418515). |
| Configuration Method | Need to apply to Huawei for self-classification rights. After approval, the classification information provided by the developer will be trusted, and messages will not go through intelligent classification. | Default |

### Huawei Message Classification Method
**Huawei Classification Standard**<br />Starting from September 15, 2023, Huawei Push Service will classify notifications into "Cloud Notifications" and "Local Notifications" based on "Huawei Message Classification Standard". For details, refer to [Huawei Message Classification Management Solution](https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/message-classification-0000001149358835#section1653845862216).

### Huawei Message Classification "Cloud Notification" Usage Method
#### "Cloud Notification" Server-side Usage
After the message classification application is approved, you can specify classification and importance for delivery,<br />
The classification parameter is under the options parameter field.<br />
The importance parameter is under the third_party_channel field of the options optional parameter.

| Keyword | Type | Option | Meaning | Parent Item | Description |
| --- | --- | --- | --- | --- |--- |
| classification | int | Optional | Message type classification | options | JiGuang does not judge or calibrate the specified message type, and will adapt Android vendor channels according to the message type specified by the developer. Default is 0 if not filled.<li>0: Represents operational message.<li>1: Represents system message.|
| importance | string | Optional | Huawei notification bar message intelligent classification | options.third_party_channel.huawei| <li>When the value is "LOW", it indicates that the message is information and marketing.<br /> <li>When the value is "NORMAL", it indicates that the message is service and communication.<br /><li>Note 1: Starting from 2023.09.15, Huawei jointly controls cloud notifications and local notifications based on "Huawei Message Classification Standard". When developers initiate push through JiGuang service, please note that this field value must comply with Huawei official "cloud notification importance" value requirements, and correspond to <a href="https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/message-classification-0000001149358835#section153801515616">"Huawei cloud notification category" value</a> requirements. |
| category | string | Optional | Huawei vendor message scene identifier | options.third_party_channel.huawei| To adapt to Huawei mobile phone vendor messages, after completing [self-classification rights application](/jpush/client/Android/android_channel_id#华为消息分类使用指南), it is used to identify message types, determine message reminder methods, and accelerate sending for specific types of messages. For corresponding values and their descriptions, refer to [category value description](https://developer.huawei.com/consumer/cn/doc/development/HMSCore-References/https-send-api-0000001050986197#ZH-CN_TOPIC_0000001134031085__p5203378238).<li>If the application does not have self-classification rights, or the application has self-classification rights but the push message does not carry the category field, the application's push message will be automatically classified through intelligent classification.<li>If the application has self-classification rights and the push message carries the category field, the classification information provided by the developer will be trusted, and the message will not go through intelligent classification.<li>Note: Starting from 2023.09.15, Huawei jointly controls cloud notifications and local notifications based on "Huawei Message Classification Standard". When developers initiate push through JiGuang service, please note that this field value must comply with Huawei official <a href="https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/message-classification-0000001149358835#section153801515616">"Huawei cloud notification category" value</a> requirements. |


Code example:
```java
{
    "options": {
        "classification":1,
        "third_party_channel": {
            "huawei": {
                "importance": "NORMAL",
                "category":"IM"
            }
        }
    }
}
```

#### "Cloud Notification" Console Usage
- Service and communication messages need to select "System Message".

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16939735887459.jpg)
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/yunduan.png)


### Huawei Message Classification "Local Notification" Usage Method
#### "Local Notification" Server-side Usage
Specify category for delivery,<br />This parameter is an optional parameter of notification.android.

| Keyword | Type | Option | Meaning | Parent Item | Description |
| --- | --- | --- | --- | --- |--- |
| category | string | Optional | Notification bar message classification item | notification.android | <li>Note 1: Starting from 2023.09.15, Huawei controls local notification push based on <a href="https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/message-classification-0000001149358835#section153801515616">"Huawei Message Classification Standard"</a>, refer to: <a href="https://developer.huawei.com/consumer/cn/doc/development/hmscore-common-Guides/push_notice_local-0000001615143510">"Huawei Local Notification Frequency and Classification Control Notification"</a>, this field value corresponds to "local notification" category value. When developers initiate push through JiGuang service, if this field value is passed, please be sure to pass it according to Huawei official requirements. JiGuang will automatically adapt Huawei local notification importance value, no additional processing by developers is needed.<li>Note 2: Considering the situation where one push contains users of multiple vendors, it is recommended that the field value passed here should correspond to the channel effect created in your APP development code (category value consistent). It is best to create a new channelId to avoid the inability to modify what has been created. |
| priority | string | Optional | Notification bar display priority | notification.android | <li> Default is 0, range is -2~2.<li>Note 1: Starting from 2023.09.15, Huawei controls local notification push based on <a href="https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/message-classification-0000001149358835#section153801515616">"Huawei Message Classification Standard"</a>, refer to: <a href="https://developer.huawei.com/consumer/cn/doc/development/hmscore-common-Guides/push_notice_local-0000001615143510">"Huawei Local Notification Frequency and Classification Control Notification"</a>. When developers initiate push through JiGuang service, if this field value is passed, please note that this field should be used together with category; conversely, if category is passed and this value is not passed, JiGuang will automatically help you adapt priority processing.<li>When priority = -2, it corresponds to Huawei local notification importance level IMPORTANCE_MIN; when priority = 0, it corresponds to Huawei local notification importance level IMPORTANCE_DEFAULT. |


Code example:
```java
{
    "notification": {
        "android": {
            "alert": "Hi, JPush!",
            "title": "Send to Android",
            "category": "CATEGORY_NAVIGATION",
            "priority": "0"
        }
    }
}
```

#### "Local Notification" Console Usage
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/bendi001.png)
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/bendi002.png)


### Huawei Message Classification Correspondence Table
> As the message sending scenarios of applications continue to change, Huawei Push classification standards will continue to evolve and be supplemented. Please pay attention to the latest classification instructions in Huawei official documents in a timely manner. Refer to [Message Classification Standard](https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/message-classification-0000001149358835#section1653845862216) for queries.
<br/>
> For cloud notification importance value rules, refer to the importance field description in "Huawei Message Classification 'Cloud Notification' Usage Method" above.

| Message Type/Level 1 Classification | Message Type/Level 2 Classification | Message Type/Level 3 Classification | Cloud Notification category Value | Local Notification category Value | Local Notification importance Value |
| --- | --- | --- | --- | --- |--- |
| Service and Communication | Social Communication | Instant Chat | IM | CATEGORY_MESSAGE | IMPORTANCE_DEFAULT |
| Service and Communication | Social Communication | Audio, Video Call | VOIP | CATEGORY_CALL | IMPORTANCE_DEFAULT |
| Service and Communication | Service Reminder | Subscription | SUBSCRIPTION | - | - |
| Service and Communication | Service Reminder | Travel | TRAVEL | CATEGORY_NAVIGATION | IMPORTANCE_DEFAULT |
| Service and Communication | Service Reminder | Health | HEALTH | - | - |
| Service and Communication | Service Reminder | Work Task Reminder | WORK | CATEGORY_REMINDER | IMPORTANCE_DEFAULT |
| Service and Communication | Service Reminder | Account Activity | ACCOUNT | - | - |
| Service and Communication | Service Reminder | Order & Logistics | EXPRESS | - | - |
| Service and Communication | Service Reminder | Finance | FINANCE | CATEGORY_SERVICE | IMPORTANCE_DEFAULT |
| Service and Communication | Service Reminder | Device Reminder | DEVICE_REMINDER | - | - |
| Service and Communication | Service Reminder | Email | MAIL | CATEGORY_EMAIL | IMPORTANCE_DEFAULT |
| Service and Communication | Service Reminder | Alarm/Timer | - | CATEGORY_ALARM | IMPORTANCE_DEFAULT |
| Service and Communication | Service Reminder | Stopwatch | - | CATEGORY_STOPWATCH | IMPORTANCE_DEFAULT |
| Service and Communication | Service Reminder | Progress | - | CATEGORY_PROGRESS | IMPORTANCE_DEFAULT |
| Service and Communication | Service Reminder | Location Sharing | - | CATEGORY_LOCATION_SHARING | IMPORTANCE_DEFAULT |
| Information and Marketing | Content Information | Content Recommendation | MARKETING | CATEGORY_RECOMMENDATION | IMPORTANCE_MIN |
| Information and Marketing | Content Information | News | MARKETING | CATEGORY_RECOMMENDATION | IMPORTANCE_MIN |
| Information and Marketing | Content Information | Financial News | MARKETING | CATEGORY_RECOMMENDATION | IMPORTANCE_MIN |
| Information and Marketing | Content Information | Life Information | MARKETING | CATEGORY_RECOMMENDATION | IMPORTANCE_MIN |
| Information and Marketing | Content Information | Social Dynamics | MARKETING | CATEGORY_SOCIAL | IMPORTANCE_MIN |
| Information and Marketing | Content Information | Survey | MARKETING | CATEGORY_PROMO | IMPORTANCE_MIN |
| Information and Marketing | Content Information | Other | MARKETING | CATEGORY_PROMO | IMPORTANCE_MIN |
| Information and Marketing | Marketing Activities | Product Promotion | MARKETING | CATEGORY_PROMO | IMPORTANCE_MIN |
| Information and Marketing | Marketing Activities | Feature Recommendation | MARKETING | CATEGORY_PROMO | IMPORTANCE_MIN |
| Information and Marketing | Marketing Activities | Operational Activities | MARKETING | CATEGORY_PROMO | IMPORTANCE_MIN |


## Honor Message Classification Usage Guide
### Honor Message Classification Description
According to message content, Honor Push classifies notifications into two major categories: Service and Communication, and Information and Marketing, and differentially manages the reminder methods and message styles of different categories of messages, as follows:

| Message Type | Service and Communication | Information and Marketing |
| --- | --- | --- |
| Push Content | Includes social communication messages and service reminder messages. | Includes information messages and marketing messages, referring to activity information, content recommendations, information, etc., sent by operators to users. |
| Reminder Method | Lock screen display + pull-down notification bar display, supports ringtone, vibration | Silent notification, only displays messages in pull-down notification bar |
| Message Style | Text + small image | Text only |
| Push Quantity | Unlimited | Information and marketing messages have upper limit management on daily push quantity according to application type,<li>News category (Level 3 classification is news category): 5 messages<li>Other application types: 2 messages.<br />For specific requirements, see [Push Quantity Upper Limit Requirements for Different Application Categories](https://developer.hihonor.com/cn/kitdoc?category=%E5%9F%BA%E7%A1%80%E6%9C%8D%E5%8A%A1&kitId=11002&navigation=guides&docId=notification-push-standards.md&token=#%E4%B8%8D%E5%90%8C%E5%BA%94%E7%94%A8%E7%B1%BB%E5%88%AB%E7%9A%84%E6%8E%A8%E9%80%81%E6%95%B0%E9%87%8F%E4%B8%8A%E9%99%90%E8%A6%81%E6%B1%82). |
| REST API Configuration | <li>Set options.classification to 1</li><li>Specify importance as normal</li> |  <li>Set options.classification to 0</li><li>Specify importance as low</li> |


### Honor Message Classification Method
According to Honor official instructions: **Before December 31, 2024, developers need to log in to the Honor Developer Service Platform to apply for self-classification rights** to classify push service messages. If the application does not have self-classification rights, or the application has self-classification rights but the push message does not carry the importance field, the application's push message will be automatically classified as information and marketing message. For details, see <a href="https://developer.honor.com/cn/docs/11002/guides/notification-class#消息分类方式">Honor Message Classification Method</a>.


### Honor Message Classification Usage
#### Server-side Usage
Specify classification and importance for delivery;<br/>
The classification parameter is under the options parameter field;<br/>
The importance parameter is under the third_party_channel field of the options optional parameter.

| Keyword | Type | Option | Meaning | Parent Item | Description |
| --- | --- | --- | --- | --- |--- |
| classification | int | Optional | Message type classification | options | JiGuang does not judge or calibrate the specified message type, and will adapt Android vendor channels according to the message type specified by the developer. Default is 0 if not filled.<li>0: Represents operational message.</li><li>1: Represents system message.</li><li>This field has the highest priority and will override the value set by options.third_party_channel.honor.importance.</li>|
| importance | string | Optional | Honor notification bar message intelligent classification | options.third_party_channel.honor| <li>When the value is "LOW", it indicates that the message is information and marketing.<br /> <li>When the value is "NORMAL", it indicates that the message is service and communication.<br /> |


Example:
```java
{
    "options": {
        "classification":1,  // Special note: This field has higher priority. When the classification specified value is inconsistent with the importance specified value, this field value shall prevail
        "third_party_channel": {
            "honor": {
                "importance": "NORMAL"
            }
        }
    }
}
```
#### Console Usage
- Service and communication messages need to select "System Message".

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16939735887459.jpg)
- Service and communication messages need to set importance to NORMAL.

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16939742758402.jpg)

## OPPO Message Classification Usage Guide
### OPPO Message Classification Description
- OPPO vendor implemented <a href="https://open.oppomobile.com/new/developmentDoc/info?id=13189">OPPO Message Classification New Rules</a> on 2024.11.20. Messages are divided into two major categories: "Communication and Service" and "Content and Marketing", corresponding to JiGuang platform's "System Message" and "Operational Message" respectively. According to the attention level to different categories of messages, OPPO official provides corresponding permissions as follows:

| Message Type | Definition Scope | Push Content Direction | Reminder Method | Push Volume |
| --- | --- | --- | --- | --- |
| Communication and Service | 1. Chat messages, call information, etc., between users;<br/>2. Important notification reminders closely related to the user's own situation, users have expectations for receiving such messages; | 1. Point-to-point chat messages (or private messages) between users, group chat messages, video and voice reminders;<br/>2. Personal account and asset changes; personal device reminders; personal order/logistics status changes, etc.; | Default <notification bar, lock screen>; can be upgraded to <notification bar, lock screen, banner, ringtone, vibration> strong reminder method (need to apply to OPPO official); | Sending volume and receiving volume are both unlimited |
| Content and Marketing | Developers actively send notifications to users for content or product promotion | Content recommendations, platform activities, social dynamics, etc.; | Only displays in pull-down notification bar | Limits daily push volume and single user reception count, for details refer to: <a href="https://open.oppomobile.com/new/developmentDoc/info?id=13190">"Push Service Restriction Description"</a> |

### OPPO Push Quantity Limit

<div class="table-d" align="center" >
    <table width = "100%" style="table-layout: fixed;">
        <tr>
            <th width="20%"> Push Permission </th>
            <th > Message Classification </th>
            <th width="6%"> Application Category </th>
            <th > Total Push Quantity </th>
            <th width="45%"> Single Device Push Count Limit </th>
        </tr>
        <tr >
            <td rowspan="3">Formal Permission</td>
            <td>Communication and Service (formerly Private Message)</td>
            <td> / </td>
            <td> Unlimited </td>
            <td> Unlimited </td>
        </tr>
        <tr >
            <td>Content and Marketing (formerly Public Message)</td>
            <td>News category (Level 3 classification is news category)</td>
            <td> Cumulative users < 10000, total calculated as 20000/day; cumulative users ≥ 10000, total = cumulative users * 2/day; </td>
            <td> 5 messages </td>
        </tr>
        <tr >
            <td></td>
            <td>Other application types</td>
            <td></td>
            <td> 2 messages </td>
        </tr>
        <tr >
            <td rowspan="2">Test Permission</td>
            <td>Communication and Service (formerly Private Message)</td>
            <td> / </td>
            <td> Not supported </td>
            <td> </td>
        </tr>
        <tr >
            <td>Content and Marketing (formerly Public Message)</td>
            <td> / </td>
            <td> 1000 </td>
            <td> 2 messages </td>
        </tr>
    </table>
</div>

### OPPO Message Classification Usage

- Step1: Server-side focus on (classification, channel_id, category, notify_level) 4 fields. For detailed field descriptions, see below, or check <a href="https://docs.jiguang.cn/jpush/server/push/rest_api_v3_push#third_party_channel-%E8%AF%B4%E6%98%8E">JiGuang Push API Documentation</a>.<br /> 
- Step2: Carry the above fields when configuring push messages, and messages will be delivered in the corresponding reminder method.<br />

| Keyword | Type | Option | Meaning | Parent Item | Description |
| --- | --- | --- | --- | --- | --- |
| classification | int | Optional | Message type classification | options | JiGuang does not judge or calibrate the specified message type, and will adapt Android vendor channels according to the message type specified by the developer. Default is 0 if not filled.<li>0: Represents operational message.</li><li>1: Represents system message.</li><li>This field has the highest priority and will override vendor message classification field set values, etc.</li>|
| channel_id | string | Optional | android notification channel_id | options.third_party_channel.oppo |  <li>To adapt vendor notification bar message classification, applied by the developer to the mobile phone vendor. For specific application rules, refer to: <a href="/jpush/client/Android/android_channel_id"> Vendor Message Classification Usage Guide </a>.</li><li>There is also a channel_id field under android. If this field is filled, use it first; if not, use the definition of <a href="#android"> android.channel_id </a>.</li><li>Special note: Due to OPPO vendor implementing <a href="https://open.oppomobile.com/new/developmentDoc/info?id=13189">OPPO Message Classification New Rules</a> on 2024.11.20, it is recommended that you fill in this field and the category and notify_level fields below at the same time.</li>|
| category | string | Optional | Huawei, vivo, OPPO vendor message scene identifier | options.third_party_channel.oppo | <li>For corresponding values and their descriptions, refer to: <a href="https://open.oppomobile.com/new/developmentDoc/info?id=13189">oppo category value description</a></li><li>OPPO implemented message classification new rules on 2024.11.20. For specific rules, refer to <a href="https://open.oppomobile.com/new/developmentDoc/info?id=13189">OPPO Official Description</a>.</li> |
| notify_level | int | Optional | OPPO notification bar message reminder level | options.third_party_channel.oppo | <li>Note 1: Official value definition: 1-notification bar, 2-notification bar+lock screen, 16-notification bar+lock screen+banner+vibration+ringtone; please pass according to the official definition, JiGuang only performs transparent transmission processing.</li><li>Note 2: According to official instructions, the notify_level field only takes effect for "Service and Communication" messages</li><li>Note 3: When using the notify_level parameter, the category parameter must be passed</li>|

Example:
```java
{
    "options": {
        "classification":1,
        "third_party_channel": {
            "oppo": {
                "channel_id": "Channel ID registered on OPPO official website"
                "category": "IM"
                "notify_level": 16
            }
        }
    }
}
```

#### Console Usage
- Private messages need to select "System Message", please select correctly according to actual situation.

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16939735887459.jpg)

- Fill in OPPO message classification parameters, ensure data is filled correctly.

![](https://img.jiguang.cn/docs/2024/jpush/client/Android/assets/oppo_set.png)

## vivo Message Classification Usage Guide
### vivo Message Classification Description
> - Notification enabled valid users: Application integrated push-sdk subscribed successfully, and device has been connected to the internet in the last 14 days with notification permission enabled users.
> - When notification enabled valid users < 10000, operational message volume defaults to 10000.
> - The number of notification enabled valid users and sendable operational message volume can be queried in the push operation backend.
> - Push limit is calculated by "arrival volume". If arrival volume exceeds the limit on that day, it will be included in control.
> - Test messages are not subject to volume and frequency control restrictions. When sending test messages, pay attention to fill in pushMode=1 (0: formal push; 1: test push; default is 0 if not filled). If not filled, when the text is the same, it will be treated as a duplicate operational message and deduplicated.

| Message Type | System Message | Operational Message |
| --- | --- | --- |
| Push Content | Messages that users need to know in time, such as: instant messages, emails, user-set reminders, logistics notifications, etc. | Messages that users have relatively low attention to, such as: content recommendations, activity recommendations, social dynamics notifications, etc. |
| Notification Bar Permission |<li>Default ringtone, vibration, message external display<br /><li>Default lock screen, floating<br /> | <br /><li>Default no ringtone, no vibration, message collected in box when application is not alive<br /><li>Default no floating, no lock screen<br /> |
| Push Quantity Limit | 20 times notification enabled valid users (can apply for unlimited message permission via email, see [Push Message Restriction Description](https://dev.vivo.com.cn/documentCenter/doc/695) for details).<br /> | <li>News category (Level 3 classification is news category): 3 times notification enabled valid users<li>Other categories: 2 times notification enabled valid users.|
| User Reception Quantity Limit | Unlimited | <li>News category (Level 3 classification is news category): 5 messages<li>Other categories: 2 messages|
| Configuration Method | Set options.classification to 1 | Set options.classification to 0 |


### vivo System Message Usage
**1. Pass corresponding parameters through API**<br />Special note: Support message classification through API interface, deliver classification parameter, this parameter is under options optional parameter field. There are 2 complete classification fields, described as follows:

| Keyword | Type | Option | Meaning | Parent Item | Description |
| --- | --- | --- | --- | --- |--- |
| classification | int | Optional | Message type classification | options | JiGuang does not judge or calibrate the specified message type, and will adapt Android vendor channels according to the message type specified by the developer. Default is 0 if not filled.<li>0: Represents operational message.</li><li>1: Represents system message.</li><li>This field has the highest priority and will override the value set by options.third_party_channel.vivo.classification, etc.</li><li>Please pay special attention to set this field value correctly, it needs to match the category field value.</li>|
| category | string | Optional | Vendor message scene identifier | options.third_party_channel.vivo| To adapt vivo mobile phone vendor messages, used to identify message types, determine message reminder methods, and accelerate sending for specific types of messages. For corresponding values and their descriptions, refer to: [vivo Classification Standard](https://dev.vivo.com.cn/documentCenter/doc/359#w2-67805227). <li>If the push message does not carry the category field, vivo vendor will default to deliver according to operational message category, subject to user reception count frequency control restrictions.<li>If the push message carries the category field, the classification information provided by the developer will be trusted, and the message will not go through intelligent classification.<li>For vivo specific effective time and rules, refer to [vivo Official Description](https://dev.vivo.com.cn/documentCenter/doc/359#w1-36109489). |


Example:
```java
{
    "options": {
        "classification":1,
        "third_party_channel": {
            "vivo": {
                "distribution": "secondary_push",
                "category":"IM"
            }
        }
    }
}
```

- Console usage: System messages need to select "System Message".

    ![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16939735887459.jpg)

- Configure category that complies with vivo classification standard.

    ![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16939745935740.jpg)

**2. Intelligent Classification Secondary Correction**

- Passing "0" as parameter represents operational message, does not go through intelligent classification secondary correction, directly deducts quota from operational message total, and is subject to frequency control of user reception count restrictions.
- Passing "1" as parameter represents system message, goes through intelligent classification secondary correction. If intelligent classification identifies it is not a system message, it will automatically correct to operational message and deduct operational message quota; if identified as system message, deduct quota from system message total.


### vivo Local Notification

> - Official regulations refer to: <a href="https://dev.vivo.com.cn/documentCenter/doc/930#s-6hp7bndz"> vivo Local Notification </a>
> - According to official regulations, remote Push delivered through App long connection through JiGuang channel also belongs to vivo local notification category. Please pay attention, developers, when delivering through JiGuang channel, the specified channel_id value needs to be created first at the App code level, and needs to be reviewed through vivo open platform.

This parameter is under the notification.android field. Described as follows:

| Keyword | Type | Option | Meaning | Parent Item | Description |
| --- | --- | --- | --- | --- |--- |
| channel_id | String | Optional | android notification channel_id | notification.android | <li>Specify notification bar display effect based on channel ID, no more than 1000 bytes.</li><li>Starting from Android 8.0, <a href="/jpush/client/Android/android_api#notificationchannel-配置">NotificationChannel Configuration </a> can be performed.</li><li>NIO, Xiaomi, OPPO, and Huawei vendor parameters under options.third_party_channel also have channel_id fields. If filled, use them first; if not, use this field definition.</li><li>Special note: According to <a href="https://dev.vivo.com.cn/documentCenter/doc/930#s-lo7yeb24">"vivo Local Notification"</a> regulations, remote Push delivered through App long connection through JiGuang channel also belongs to vivo local notification category. Please pay attention, developers, the channel_id value specified here needs to be created first at the App code level, and needs to be reviewed through vivo open platform</li> |


Example:
```java
{
    "notification" : {
        "android" : {
             "alert" : "hello, JPush!",
             "title" : "JPush",
             "channel_id" : "Activity Reminder",
             "category":"category001",
             "intent": {
                "url": "intent:#Intent;component=com.jiguang.push/com.example.jpushdemo.SettingActivity;end"
             }
        }
    },
    "options":{
        "third_party_channel":{
            "xiaomi":{
                "channel_id":"Activity Reminder"
            },
            "huawei":{
                "channel_id":"Activity Reminder"
            },
            "oppo":{
                "channel_id":"Activity Reminder"
            },
            "nio":{
                "channel_id":"Activity Reminder"
            }
        }
    }
}
```


## Meizu Message Classification Usage Guide
### Meizu Message Classification Description
According to "[Meizu Push Message New Rules](https://open.flyme.cn/docs?id=329)", starting from May 07, 2025, Meizu Push divides messages into two categories: "**Private Messages**" and "**Public Messages**", allowing developers to classify messages according to Meizu push message classification specifications. The platform daily checks the access situation of message classification. If it is found that the push content does not comply with the corresponding scenario, strict treatment will be carried out.

<table>
<thead>
<tr>
<th>Message Type</th>
<th>Public Messages</th>
<th>Private Messages</th>
</tr>
</thead>
<tbody><tr>
<td>Division Principle</td>
<td>Users have no expectation to receive such messages, and attention level is low.</td>
<td>Users have expectations to receive such messages, or messages that need to be known in time. Missing them may lead to adverse effects.</td>
</tr>
<tr>
<td>User Reception Quantity Limit</td>
<td>Single application single device single day 3-5 messages, see <a href="https://open-res.flyme.cn/fileserver/upload/file/202504/b63c69b072164cbfa343bc2b52c440a4.pdf">Meizu Push Message Restriction Description</a> for details</td>
<td>Unlimited</td>
</tr>
<tr>
<td>API Call</td>
<td>When delivering via API, set options.classification to 0, see <a href="/jpush/server/push/rest_api_v3_push#classification-说明">REST API Documentation</a> for details.</td>
<td>When delivering via API, set options.classification to 1, see <a href="/jpush/server/push/rest_api_v3_push#classification-说明">REST API Documentation</a> for details.</td>
</tr>
</tbody></table>

### Meizu Message Classification Usage
#### API Interface Usage
Special note: Support message classification through API interface, deliver classification parameter, this parameter is under options optional parameter field. There are 2 complete classification fields, described as follows:

| Keyword | Type | Option | Meaning | Parent Item | Description |
| --- | --- | --- | --- | --- |--- |
| classification | int | Optional | Message type classification | options | JiGuang does not judge or calibrate the specified message type, and will adapt Android vendor channels according to the message type specified by the developer. Default is 0 if not filled.<li>0: Represents operational message.</li><li>1: Represents system message.</li><li>This field has the highest priority and will override vendor message classification set values. Please pay special attention to set this field value correctly.</li>|


Example:
```java
{
    "options": {
        "classification":1,  // Please pay special attention to set this field value correctly
        "third_party_channel": {
            "meizu": {
                "distribution": "secondary_push"
            }
        }
    }
}
```

#### Console Usage
- System messages need to select "System Message".

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16939735887459.jpg)

