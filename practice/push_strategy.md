# Notification Delivery Strategy
As vendor servers gradually tighten [vendor quotas and QPS limits](/jpush/client/Android/android_3rd_qps), push arrival rate and delivery speed are affected accordingly. To better improve arrival rate and delivery speed, JiGuang Push provides notification delivery strategy function. You can customize notification delivery strategies for different channels when pushing, refer to details below.
## Channel Description
> Notification delivery strategy is only valid for Android platform devices that have integrated vendor channels. For vendor channel integration refer to [Vendor Channel SDK Integration Guide](/jpush/client/Android/android_3rd_guide).

| Channel | Description | Supported Phone Types |
| --- | --- | --- |
| JiGuang Channel | JiGuang channel is self-built channel, needs to rely on long connection to receive push, messages will not be delivered when device is offline. | All phone models that can successfully register JiGuang channel. |
| Vendor Channel | <li>Vendor channel is system channel, can receive push even when device is offline. <li>Supports Xiaomi, Huawei, OPPO, vivo, Meizu, FCM channels. | Xiaomi, Huawei, OPPO, vivo, Meizu, Google phones etc. |

## Usage Instructions
### Server Side Usage
When delivering, configure third_party_channel field under options field, and configure strategy parameters under corresponding vendor key to push according to strategy.

- Key of options.third_party_channel only supports xiaomi, huawei, meizu, oppo, vivo, fcm type users. Key can be one or multiple of above 6 types simultaneously, keys not passed will have corresponding vendor delivery follow default delivery logic.
- Default delivery logic:
   - Free users: distribution default value is secondary_push, distribution_fcm default value is secondary_fcm_push.
   - VIP users: distribution default value is first_ospush, distribution_fcm default value is fcm.
- 3 strategy parameters corresponding to vendor type key are described as follows:

| Keyword | Type | Option | Meaning | Description |
| --- | --- | --- | --- | --- |
| distribution | string | Optional | Notification bar message delivery logic | Value cannot be empty string.<li>first_ospush (VIP): Devices successfully registered to vendor channel use vendor channel, devices only registered to JiGuang channel use JiGuang channel.<li>ospush (VIP): Indicates push is forced to use vendor channel delivery. Need special attention, as long as vendor corresponding to this value has insufficient quota, push request will fail, returning 1012 error code.<br />Example: Assume specifying a Xiaomi user's RegistrationID for push, when requesting specified "ospush" for Xiaomi, OPPO and other vendor channels, and OPPO vendor channel quota is already used up, push will also return 1012 error, indicating vendor quota insufficient.<li>jpush: Indicates push is forced to use JiGuang channel delivery.<li>secondary_push: Indicates push prioritizes JiGuang, uses vendor when JiGuang is offline, vendor as auxiliary (recommend this method).|
| distribution_fcm | string | Optional | Notification bar message fcm+ domestic vendor combination type delivery logic | Value cannot be empty string.<li>jpush: Indicates push is forced to use JiGuang channel delivery.<li>fcm (VIP): Indicates push is forced to use fcm channel delivery.<li>pns (VIP): Indicates push is forced to use Xiaomi / Huawei / Meizu /oppo/vivo channel delivery.<li>secondary_fcm_push: Indicates for fcm+ domestic vendor combination type users, push prioritizes JiGuang, uses fcm channel when JiGuang is offline, fcm as auxiliary.<li>secondary_pns_push: Indicates for fcm+ domestic vendor combination type users, push prioritizes JiGuang, uses vendor channel when JiGuang is offline, vendor as auxiliary.|
| distribution_customize | string | Optional | Custom message domestic vendor type delivery logic | Defines logic for delivering custom messages to domestic vendor type users (currently only effective for xiaomi, huawei), value cannot be empty string, this function requires Android push SDK ≥ V3.9.0.<li>jpush: Indicates push is forced to use JiGuang channel delivery.<li>first_ospush (VIP): Devices successfully registered to vendor channel use vendor channel, devices only registered to JiGuang channel use JiGuang channel.<li>secondary_push: Indicates push prioritizes JiGuang, uses vendor when JiGuang is offline, vendor as auxiliary.|

#### API Example

```
"third_party_channel":{
    "xiaomi":{
              "distribution":"jpush",
              "distribution_fcm":"fcm",
              "distribution_customize":"first_ospush",
    },
    "huawei":{
              "distribution":"secondary_push", 
              "distribution_fcm":"jpush", 
              "distribution_customize":"first_ospush",
    },
    "meizu":{
              "distribution":"jpush",
              "distribution_fcm":"pns" 
    },
    "fcm":{   // This parameter does not support distribution_fcm field
              "distribution":"jpush"  
    },
    "oppo":{
              "distribution":"ospush", 
              "distribution_fcm":"secondary_fcm_push", 
    },
    "vivo":{
            "distribution":"jpush",
            "distribution_fcm":"secondary_pns_push", 
    }
}
```

### Console Usage
#### Notification Message
Enter [JiGuang Push]-[Create Push]-[Notification Message] page, click [Android Platform]-[Advanced Settings]-[Notification Delivery Strategy], select notification delivery strategy that needs to be configured.
> Vendor channel status shows current application's vendor channel activation and configuration situation, notification delivery strategy is only valid for devices that have integrated vendor channels.

![](https://img.jiguang.cn/docs/2023/jpush/practice/assets/16535546994947.jpg)


#### Custom Message
Enter [JiGuang Push]-[Create Push]-[Custom Message] page, click [Android Platform]-[Advanced Settings]-[Notification Delivery Strategy], select notification delivery strategy that needs to be configured.
> Vendor channel status shows current application's vendor channel activation and configuration situation, notification delivery strategy is only valid for devices that have integrated vendor channels.

![](https://img.jiguang.cn/docs/2023/jpush/practice/assets/16518967618544.jpg)
