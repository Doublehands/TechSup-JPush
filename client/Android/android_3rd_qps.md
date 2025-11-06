# Vendor Quota and QPS Restrictions
## Overview
### JiGuang Platform Restrictions
- Send restrictions: For non-VIP applications, up to 30% of all vendor channel users can use vendor channels for delivery in each push request. The specific explanation is as follows:
  - The actual deliverable vendor user total is determined by the delivery strategy (30% is the upper limit)
  - After proportionally allocating the total vendor user volume, the actual delivery volume for each vendor channel will be randomly allocated, so the delivery volume for each channel may be different each time, which is normal.
- You can [contact sales](https://www.jiguang.cn/accounts/business_contact?fromPage=push) to upgrade to JiGuang VIP service and enjoy JiGuang unlimited service.

### Vendor Push Restrictions
Each vendor channel has corresponding vendor quotas and QPS restrictions. When requests exceed the restrictions, JiGuang will take the following measures:
- When a developer's push request exceeds the vendor quota, JiGuang will deliver messages through the JiGuang channel.
- When a developer's push request exceeds the vendor's QPS limit, JiGuang will push slowly.
- Vendor restriction rules cannot be exceeded, even JiGuang VIP users must comply.

<table>
<thead>
<tr>
<th>Vendor</th>
<th>Message Type</th>
<th>Total Push Limit</th>
<th>Single User Reception Limit</th>
</tr>
</thead>
<tbody><tr>
<td rowspan="2">vivo</td>
<td >System Messages</td>
<td>3 times the number of active users with notifications enabled. You can apply for unlimited messages via email. See <a href="https://dev.vivo.com.cn/documentCenter/doc/695">Push Message Restriction Description</a>.</td>
<td>Unlimited</td>
</tr>
<tr>
<td>Operational Messages</td>
<td><li>News category (third-level category is news): 3 times the number of active users with notifications enabled<li>Other categories: 2 times the number of active users with notifications enabled.</td>
<td><li>News category (third-level category is news): 5 messages<li>Other categories: 2 messages</td>
</td>
</tr>
<td rowspan="2">OPPO</td>
<td >Private Messages</td>
<td>Unlimited</td>
<td>Unlimited</td>
</tr>
<tr>
<td>Public Messages</td>
<td><li>Push limit: When cumulative users < 50,000, calculated as 100,000;<li>When cumulative users ≥ 50,000, cumulative users * 2.</td>
<td><li>News category (third-level category is news): 5 messages<li>Other application types: 2 messages.</td>
</td>
</tr>
<tr>
<td rowspan="3">Xiaomi</td>
<td >Private Messages</td>
<td>Unlimited</td>
<td>Unlimited</td>
</tr>
<tr>
<td>Public Messages</td>
<td>2-3 times, specific rules see <a href="https://dev.mi.com/console/doc/detail?pId=2422">Public Message Restriction Rules</a>.</td>
<td>Single application single device single day 5-8 messages</td>
</tr>
<tr>
<td>Default</td>
<td>1 time</td>
<td>Single application single device single day 1 message</td>
<tr>
<td rowspan="2">Huawei</td>
<td >Service & Communication Messages</td>
<td>Unlimited</td>
<td>Unlimited</td>
</tr>
<tr>
<td>Information & Marketing Messages</td>
<td>Unlimited</td>
<td><li>News category (third-level category is news): 5 messages<li>Other categories: 2 messages</td>
</td>
</tr>
<td rowspan="2">Honor</td>
<td >Service & Communication Messages</td>
<td>Unlimited</td>
<td>Unlimited</td>
</tr>
<tr>
<td>Information & Marketing Messages</td>
<td>Unlimited</td>
<td><li>News category (third-level category is news): 5 messages<li>Other categories: 2 messages</td>
</td>
</tr>
</tr>
</tbody></table>

### Usage Recommendations
1. Classify messages according to vendor requirements to improve the delivery rate of important messages. For details, refer to [Vendor Message Classification Usage Guide](/jpush/client/Android/android_channel_id).
2. Understand the total push quota. When the quota is exceeded, adjust the push strategy. Query quotas refer to [Console Vendor Quota Query](#console-vendor-quota-query).
3. Enable vendor operational message strategy and configure the daily upper limit of operational messages per user (must comply with the push quantity limit requirements of various vendors for different application categories). See [Configure Vendor Operational Message Strategy](#configure-vendor-operational-message-strategy).

## vivo Official Push Channel

### Definition Description

The vivo message classification function divides push message types into operational messages and system messages. To improve user message notification experience and create a good push ecosystem, vivo push service has been uniformly managing messages for different application categories since April 3, 2023.

### Quota Description

> - Active users with notifications enabled: Users who have successfully subscribed to the push-sdk integrated by the application and have been online in the past 14 days with notification permissions enabled.
> - If the number of active users with notifications enabled < 10,000, the operational message volume defaults to 10,000.
> - The number of active users with notifications enabled and the sendable operational message volume can be queried in the push operation backend.
> - Push limits are calculated by "arrival volume". If the arrival volume exceeds the limit on that day, it will be included in control.
> - Test messages are not subject to volume and frequency control restrictions. When sending test messages, be sure to fill in pushMode=1 (0: official push; 1: test push; default is 0 if not filled). If not filled, messages with the same content will be deduplicated as repeated operational messages.

| Message Type | System Messages | Operational Messages |
| --- | --- | --- |
| Push Content | Messages that users need to know in a timely manner, such as: instant messages, emails, user-set reminders, logistics notifications, etc. | Messages that users pay less attention to, such as: content recommendations, activity recommendations, social updates, etc. |
| Notification Bar Permissions |<ul><li>​Default ring, vibrate, message display<br /><li>​Default lock screen, floating<br /> | <br /><li>Default no ring, no vibration, messages collected in box when app is not alive<br /><li>​Default no floating, no lock screen<br /></ul> |
| Push Quantity Restriction | 3 times the number of active users with notifications enabled. You can apply for unlimited messages via email. See [Push Message Restriction Description](https://dev.vivo.com.cn/documentCenter/doc/695).<br /> | <ul><li>News category (third-level category is news): 3 times the number of active users with notifications enabled<li>Other categories: 2 times the number of active users with notifications enabled.</ul>|
| User Reception Quantity Restriction | Unlimited | <ul><li>News category (third-level category is news): 5 messages<li>Other categories: 2 messages</ul>|
| Configuration Method | Configure "classification": 1 when sending via API | Default |

### Quota Query Guide

  - In [vivo Open Platform](https://dev.vivo.com.cn/openAbility/pushNews) - [Push Statistics] - [Push Data], you can view SDK subscription count and total sendable messages.
 

### QPS Restriction Rules

- vivo push QPS is automatically adjusted based on the number of active users with notifications enabled, with a default minimum of 3000/second and maximum of 5000/second.

- QPS definition: Indicates the number of push messages that can be sent per second. For example: At 3000 QPS, up to 3000 messages can be pushed in 1 second.

| Number of Active Users with Notifications Enabled | Push Speed |
| --- | --- |
| 0-5M | 3000|
| 5M-8M | 4000 |
| Above 8M | 5000 | 

### QPS Increase Application

  - Not currently open for application

## OPPO Official Push Channel
### Quota Description

| Message Type | Private Messages | Public Messages |
| --- | --- | --- |
| Push Content | Information that users have a certain level of attention to and hope to receive in a timely manner, such as instant chat messages, personal order changes, express delivery notifications, subscription content updates, comment interactions, membership point changes, etc. | Public messages are information that users pay less attention to and have no psychological expectation of receiving, such as hot news, new product promotions, platform announcements, community topics, prize-winning activities, etc., which are universally applicable content for multiple users. |
| Push Quantity Restriction | Unlimited | All public message channels share push counts. When the daily push volume limit is reached, all public message channels will no longer be able to push messages;<br />Push limit: When cumulative users < 50,000, calculated as 100,000; when cumulative users ≥ 50,000, cumulative users * 2. |
| Single User Push Restriction (messages/day) | Unlimited | <ul><li>News category (third-level category is news): 5 messages<li>Other application types: 2 messages.<br />Application category is based on the "software classification" submitted in the application basic information when creating the application; if you need to modify the application category, you can update application materials in Mobile Application List - Application Details.</ul> |
| API Call | JiGuang will automatically deduct quotas by default (no distinction between public and private messages). It is recommended to set skip_quota: true to skip quota judgment and deduction when sending via API. See [REST API Documentation](/jpush/server/push/rest_api_v3_push#third_party_channel-说明). | - |

  > Note:
  > Cumulative users refers to the cumulative number of users who have installed and activated the app client that has integrated OPPO PUSH, excluding uninstalled users.

### Quota Query Guide

  - Console query: Cumulative users can be queried in [OPPO Push Operation Platform](https://push.oppo.com/), refreshed daily.
  - API query: Refer to [OPPO PUSH Server API](https://open.oppomobile.com/wiki/doc/#id=10696).

### QPS Restriction Rules
Starting from October 28, 2024, the OPPO platform implements the following new regulations. For details, refer to [OPPO Push Service Restriction Description (New)](https://open.oppomobile.com/new/developmentDoc/info?id=13190);

OPPO PUSH divides different QPS restriction speeds according to application cumulative user scale.

QPS definition: (Quantity per second) indicates the number of OPPO PUSH users that can be pushed per second. For example, for application dimension, 3000QPS means that up to 3000 users can be pushed per second for this application (all interfaces share the application dimension rate limit total).

Specific QPS corresponding values are as follows:

| No. | Cumulative Users | Push QPS Reference Value |
| --- | --- | --- |
| 1 | ≥ 10M | 5000 |
| 2 | ≥ 5M and < 10M | 3000 |
| 3 | < 5M | 2000 |

Special note:
QPS value restrictions are mainly for content and marketing (formerly public messages) messages and will not affect the delivery requests of communication and service (formerly private messages) messages. It is recommended to distinguish between public and private messages for separate request delivery strategies to avoid queuing for private message delivery, thereby affecting the reception experience of user-highly-related messages.

### QPS Increase Application

  - Not currently open for application

## Xiaomi Official Push Channel

### Quota Description
According to the [Xiaomi Push Message Classification New Regulations](https://dev.mi.com/console/doc/detail?pId=2422), Xiaomi Push divides messages into two categories: "**Private Messages**" and "**Public Messages**". If the application chooses not to integrate private or public messages, it will connect to the **Default** channel.

<table>
<thead>
<tr>
<th>Message Type</th>
<th>Default</th>
<th>Public Messages</th>
<th>Private Messages</th>
</tr>
</thead>
<tbody><tr>
<td>Push Content</td>
<td>Can follow Xiaomi's <a href="https://dev.mi.com/distribute/doc/details?pId=1655#_3">Public Message Scenario Description</a></td>
<td>Hot news, new product promotions, platform announcements, community topics, prize-winning activities, etc., universally applicable content for multiple users.</td>
<td>Chat messages, personal order changes, express delivery notifications, transaction reminders, IoT system notifications, and other content related to personal notifications.</td>
</tr>
<tr>
<td>Reminder Method</td>
<td>None</td>
<td>None</td>
<td>Ring, vibrate</td>
</tr>
<tr>
<td>Push Quantity Restriction</td>
<td>1 time</td>
<td>2-3 times, specific rules see <a href="https://dev.mi.com/console/doc/detail?pId=2422">Public Message Restriction Rules</a>.</td>
<td>Unlimited</td>
</tr>
<tr>
<td>User Reception Quantity Restriction</td>
<td>Single application single device single day 1 message</td>
<td>Single application single device single day 5-8 messages</td>
<td>Unlimited</td>
</td>
</tr>
<tr>
<td>Application Method</td>
<td>No need to apply</td>
<td colspan="2">Need to apply on Xiaomi Push platform, details see <a href="https://dev.mi.com/distribute/doc/details?pId=1655#_4">channel application and integration method</a>.</td>
</tr>
<tr>
<td>API Call</td>
<td colspan="2">-</td>
<td>JiGuang will automatically deduct quotas by default (no distinction between public and private messages). It is recommended to set skip_quota: true to skip quota judgment and deduction when sending via API. See <a href="/jpush/server/push/rest_api_v3_push#third_party_channel-说明">REST API Documentation</a>.</td>
</td>
</tr>
</tbody></table>

**Messages will officially operate according to Xiaomi's new classification from February 1, 2023.**
### Restriction Rules
The daily push quantity for private messages is unlimited. The daily push quantity for public messages will be managed with upper limits, specifically as follows:<br />
**Public message daily push total calculation formula: App installations on MIUI with notifications enabled × multiplier. Default multiplier is 2 times, applications with "Internet News Information Service License" are 3 times**, as shown in the table below. Notification-enabled count less than 10,000 is calculated as 10,000.
| **Whether having "Internet News Information Service License"** | **Single Application Single Day Single Device Notification Push Quantity Limit Multiplier**<br />**(Unit: times)** | **Single Device Single Day Single Application Reception Notification Quantity (Unit: messages)** |
| --- | --- | --- |
| Yes | 3 | 8 |
| No | 2 | 5 |

**Note:**

- Definition of "App installed on MIUI with notifications enabled": Users have activated the app and actively enabled the total message notification switch.
- Daily push limit is calculated by "delivery volume". If the delivery volume exceeds the limit on that day, it will be included in control.

  > Note:
  >
  > If special circumstances require an additional push volume increase, developers can appeal to Xiaomi Push, contact email: mipush-permission@xiaomi.com.

### Quota Query Guide

  - Console query: [Xiaomi Open Platform](https://dev.mi.com/console/appservice/push.html) - Push Operation Platform - Push Statistics - User Data - Data Details, you can query MIUI daily online device count.
  - API query: Refer to [Xiaomi Push Message Restriction Description](https://dev.mi.com/console/doc/detail?pId=2086#_0_1), query daily total sendable volume and daily delivered count.

### QPS Restriction Rules

  - Xiaomi Push's allocation of push rate (QPS) is mainly based on the App's notification switch-on count for hierarchical calculation. For the latest description, refer to the official documentation [Xiaomi Push Rate QPS Restriction](https://dev.mi.com/console/doc/detail?pId=2086#_1);

    |     MIUI Daily Online Device Count     |     QPS Limit      |
    | ------------------------ | ----------- |
    | ≥ 10M                  | 3000        |
    | ≥ 5M and < 10M          | 2500        |
    | ≥ 1M and < 5M           | 2000        |
    | ≥ 100K and < 1M            | 1000        |
    | < 100K                    | 500         |

### QPS Increase Application

  - Not currently open for application

## Meizu Official Push Channel

### Quota Description

  - Single service push has rate restrictions, default: 10,000 devices / 10 seconds.

  - Single service subscription tag count does not exceed 100.

  - If a single device is inactive for 1 month, the subscription will be cancelled.

  - Messages pushed to a single device for a single service ≥ 4 will be collapsed and displayed. System versions below Flyme 10 will collect multiple non-clicked messages into the upper right message collection box.

### QPS Restriction Rules

  - Default App is 10,000 devices / 10 seconds

### QPS Increase Application

  - You can contact Meizu official to adjust QPS, application email: push_support@meizu.com or push_support@dreamsmart.com

## Huawei Official Push Channel
### Quota Description
According to the [Message Classification Standard](https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/message-classification-0000001149358835), Huawei Push Service divides notification messages into two categories: Information & Marketing and Service & Communication. The daily push quantity for Information & Marketing messages has been managed with upper limits since **January 5, 2023** based on application type. The daily push quantity for Service & Communication messages is unlimited.

| **Message Classification** | **Service & Communication Messages** | **Information & Marketing Messages** |
| --- | --- | --- |
| Type Description |  **Social Communication:** Instant chat, audio and video calls.<br />**Service Reminder:** Subscriptions, travel, health, work task reminders, account dynamics, orders & logistics, finance, device reminders, system prompts, emails.<br /> See [Service & Communication Message Scenario Description](https://developer.huawei.com/consumer/cn/doc/HMSCore-Guides/message-classification-0000001149358835#section5101818813) for specific categories. | **Content Information:** Content recommendations, news, financial updates, life information, social updates, surveys, others.<br />**Marketing Activities:** Product promotions, feature recommendations, operational activities.<br /> See [Information & Marketing Message Scenario Description](https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/message-classification-0000001149358835#section171976503205) for specific categories. |
| Push Quantity Restriction | Unlimited | Push quantity limited daily based on application category, specific requirements see [Push Quantity Limit Requirements for Different Application Categories](https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/message-restriction-description-0000001361648361#section199311418515). |

#### Push Quantity Limit Requirements for Different Application Categories
For Information & Marketing messages in the notification bar on devices connected to Huawei Push Service, daily push quantities will be managed with upper limits based on application categories.<br/>
According to Huawei's [Push Quantity Management Rules](https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/message-restriction-description-0000001361648361), starting from **September 15, 2023**, Huawei Push Service will gradually control the frequency and classification of local notifications sent by applications. Local Information & Marketing messages sent by applications will be included in the total Information & Marketing message frequency count. There is a total daily limit on the push frequency of applications (cloud + local Information & Marketing message frequency total cannot exceed the limited frequency). It is recommended that applications reasonably plan the Information & Marketing message sending strategy for the two sending channels.<br/>

<table>
    <tr>
        <th width="20%">Secondary Classification</td>
        <th width="30%">Tertiary Classification</td>
        <th>Single Application Daily Per Device Notification Push Quantity (Unit: messages)</td>
    </tr>
    <tr>
        <td rowspan="2">News & Reading</td>
        <td>News</td>
        <td>5</td>
    </tr>
    <tr>
        <td>E-books, magazines, audio books, comics, humor, sports, classified information</td>
        <td>2</td>
    </tr>
    <tr>
        <td>Casual Puzzle</td>
        <td>All</td>
        <td>2</td>
    </tr>
    <tr>
        <td>Management Strategy</td>
        <td>All</td>
        <td>2</td>
    </tr>
    <tr>
        <td>Sports Competition</td>
        <td>All</td>
        <td>2</td>
    </tr>
    <tr>
        <td>Chess & Card</td>
        <td>All</td>
        <td>2</td>
    </tr>
    <tr>
        <td>Action Shooting</td>
        <td>All</td>
        <td>2</td>
    </tr>
    <tr>
        <td>Role Playing</td>
        <td>All</td>
        <td>2</td>
    </tr>
    <tr>
        <td>Video & Entertainment</td>
        <td>All</td>
        <td>2</td>
    </tr>
    <tr>
        <td>Practical Tools</td>
        <td>All</td>
        <td>2</td>
    </tr>
    <tr>
        <td>Social Communication</td>
        <td>All</td>
        <td>2</td>
    </tr>
    <tr>
        <td>Education</td>
        <td>All</td>
        <td>2</td>
    </tr>
    <tr>
        <td>News & Reading</td>
        <td>All</td>
        <td>2</td>
    </tr>
    <tr>
        <td>Photography & Beautification</td>
        <td>All</td>
        <td>2</td>
    </tr>
    <tr>
        <td>Food</td>
        <td>All</td>
        <td>2</td>
    </tr>
    <tr>
        <td>Travel & Navigation</td>
        <td>All</td>
        <td>2</td>
    </tr>
    <tr>
        <td>Travel & Accommodation</td>
        <td>All</td>
        <td>2</td>
    </tr>
    <tr>
        <td>Shopping & Comparison</td>
        <td>All</td>
        <td>2</td>
    </tr>
    <tr>
        <td>Business</td>
        <td>All</td>
        <td>2</td>
    </tr>
    <tr>
        <td>Children</td>
        <td>All</td>
        <td>2</td>
    </tr>
    <tr>
        <td>Finance & Money Management</td>
        <td>All</td>
        <td>2</td>
    </tr>
    <tr>
        <td>Sports & Health</td>
        <td>All</td>
        <td>2</td>
    </tr>
    <tr>
        <td>Convenient Life</td>
        <td>All</td>
        <td>2</td>
    </tr>
    <tr>
        <td>Automobile</td>
        <td>All</td>
        <td>2</td>
    </tr>
    <tr>
        <td>Themes & Personalization</td>
        <td>All</td>
        <td>2</td>
    </tr>
</table>

**Note**

- For information on application categories, see [Huawei App Market Application Classification Examples](https://developer.huawei.com/consumer/cn/doc/50103).
- "Daily" in single application daily per device message sending quantity limit refers to natural days.
- If the application is not in the above classifications, the single application daily per device notification push quantity defaults to 2 messages.

### QPS Restriction Rules

  - Sending Rate (QPS) = App MAU on Huawei Channel × Application Category Weight Coefficient × 0.00072
    
    > Note:
    >
    > MAU: The value on the last natural day of each month for the monthly active users of the push application on the Huawei channel is used as the MAU for that month.
    >
    > If not released in Huawei App Market, classified as Default, this category weight coefficient is 1.
    >
    > If your application's value calculated through the QPS formula is less than 6000, a default QPS of 6000 will be executed. If overall network traffic is high, system-level flow control may also occur.

### QPS Increase Application

  - You can contact Huawei official to adjust QPS, application email: hwpush@huawei.com

## Honor Official Push Channel
### Quota Description

  - Push quantity restriction: Refer to [Honor Push Quantity Management Rules](https://developer.honor.com/cn/docs/11002/guides/notification-push-standards).
  - Push rate restriction: Single application QPS default restriction is 3000. Reaching QPS upper limit will return httpCode 503 error code, this request fails.
  - Application recommendations:
    - (1) Reduce concurrent request volume, control requests per second within QPS quota.
    - (2) Optimize sending efficiency, carry more tokens in one request.
    > Note: QPS (Quantity Per Second): Push requests per second. Each request can carry up to 1000 tokens.


#### Push Quantity Limit Requirements for Different Application Categories
  - Honor Push Service will classify push messages into Service Communication and Information Marketing categories based on application type, message content, and message sending scenario. Refer to [Honor Message Classification Standard](https://developer.honor.com/cn/docs/11002/guides/notification-class)
  - According to Honor's [Push Quantity Management Rules](https://developer.honor.com/cn/docs/11002/guides/notification-push-standards), after **December 31, 2024**, applications that have not applied for message self-classification will have message notifications defaulted to Information Marketing category messages.<br/>


## FCM Push Channel

### Definition Description

  - Notification messages: FCM automatically displays messages to end-user devices on behalf of client applications. Notification messages contain a set of predefined user-visible keys and an optional data payload of custom key-value pairs.
 - Data messages: Use custom key-value pairs to set appropriate keys to send data payloads to client applications.

### Quota Description

  - Push messages per application are limited to 1,500,000 messages / minute to avoid overloading push target servers.

  - Receiving push messages per device is limited to 1000 messages / minute to prevent battery drain due to bad application behavior.

### QPS Restriction Rules

  - Rate limit for connecting to FCM XMPP server is 400 times / minute, FCM allows 2500 parallel connections.
    
### QPS Increase Application

  - None

## Console Vendor Quota Query
Go to [JiGuang Push] - [Management Tools] - [Troubleshooting Tools] - [Vendor Quota] page to view quotas and remaining volumes for each vendor.
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16795524773002.jpg)


### Query Frequency Description
| Vendor Brand | Daily Quota Query              | Latest Balance (Vendor) Query       | Real-time Balance (JiGuang) Calculation Logic            |
|:---------|:--------------------------|:-------------------------|:----------------------------------|
| Xiaomi     | Supported, query and record every 10min | Supported, query and record every 300s | Latest balance - successful submission count, calculated once per 30s |
| OPPO     | Supported, query and record every 10min | Supported, query and record every 300s | Latest balance - successful submission count, calculated once per 30s |
| vivo     | Supported, query and record every 10min | Supported, query and record every 300s | Latest balance - successful submission count, calculated once per 30s |
| Huawei     | Not supported, currently not queried         | Not supported, currently not queried        | No quota calculation, direct delivery                |
| Honor     | Not supported, currently not queried         | Not supported, currently not queried        | No quota calculation, direct delivery                |
| Meizu     | Not supported, currently not queried         | Not supported, currently not queried        | No quota calculation, direct delivery                |
| ASUS     | Not supported, currently not queried         | Not supported, currently not queried        | No quota calculation, direct delivery                |
| FCM      | Not supported, currently not queried         | Not supported, currently not queried        | No quota calculation, direct delivery                |

## Configure Vendor Operational Message Strategy
To adapt to the restrictions of various vendors on operational messages and system messages, JiGuang provides a vendor operational message strategy function. When the daily message quantity per user exceeds the vendor's operational message limit, the JiGuang channel will be used for push to ensure message delivery as much as possible. The push quantity limit requirements of various vendors for different application categories are as follows:
> **Note:** The vendor's user operational message restriction strategy and JiGuang's single user restriction strategy (if enabled) take effect simultaneously. The vendor's user operational message limit should be set ***less than or equal to*** [JiGuang's single device push quantity limit](/jpush/console/push_setting/push_limit#推送频率).
- "Operational messages" here correspond to Huawei vendor's "Information & Marketing Messages". Please configure according to Huawei official [「Push Quantity Limit Requirements for Different Application Categories」](https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/message-restriction-description-0000001361648361#section199311418515) documentation.
- "Operational messages" here correspond to Honor vendor's "Information & Marketing Messages". Please configure according to Honor official [「Push Quantity Management Rules」](https://developer.hihonor.com/cn/kitdoc?category=%E5%9F%BA%E7%A1%80%E6%9C%8D%E5%8A%A1&kitId=11002&navigation=guides&docId=notification-push-standards.md&token=) documentation.
- "Operational messages" here correspond to Xiaomi vendor's "Public Messages". Please configure according to Xiaomi official [「Daily Push Quantity Restriction」](https://dev.mi.com/console/doc/detail?pId=2086#_0) documentation.
- "Operational messages" here correspond to OPPO vendor's "Public Messages". Please configure according to OPPO official [「Single Device Push Quantity Restriction」](https://open.oppomobile.com/new/developmentDoc/info?id=11210) documentation.
- "Operational messages" here correspond to vivo vendor's "Operational Messages". Please configure according to vivo official [「Push Message Classification Description」](https://dev.vivo.com.cn/documentCenter/doc/359#w1-36109489) documentation.

### Operation Guide
1. Go to [Console] - [Push Settings] - [Integration Settings] - [Android] page, click "Modify Configuration".<br/>
2. Enable vendor operational message strategy and fill in the daily operational message limit per user (must comply with the push quantity limit requirements of various vendors for different application categories, fill in according to your actual situation).<br/>
3. Click Save to take effect.<br/>
> **Note:** After completing the above configuration, when delivering push notifications, you need to explicitly specify whether the notification message type is ***「System Message」or「Operational Message」***; Developers pushing through WebPortal can specify through the interface; developers pushing through Rest API refer to the protocol field:
[options.classification](/jpush/server/push/rest_api_v3_push#options%EF%BC%9A%E5%8F%AF%E9%80%89%E5%8F%82%E6%95%B0) description.

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16795523813385.jpg)

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/20230419-175726.png)
