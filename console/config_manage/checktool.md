# Troubleshooting Tools
Troubleshooting tools include message query and quota query functions. By viewing message lifecycle and vendor quotas to determine whether messages are delivered normally. Aims to help customers quickly troubleshoot problems.

## Message Query

When push cannot be received, can enter【JiGuang Console】-【JiGuang Push】-【Management Tools】-【Troubleshooting Tools】-【Message Query】page for lifecycle troubleshooting.<br />
![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16799891981372.jpg)

Input Message ID and Registration ID, click query to view message lifecycle. Query result as shown below:<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16799893880407.jpg)


> Message Lifecycle: If sending fails, will display error code + error prompt information at corresponding failure stage.<br />
> Special Message Lifecycle: If message type is notification message + custom message, message lifecycle will produce two branch paths.<br />
> Message Basic Information: Display message type, sending strategy and message body. Click message body to view message body json.<br />
> Device Basic Information: Display notification permission switch status, vendor registration status, recent online time and other device basic information.<br />

### Message ID Acquisition Method

#### Acquire Through Console

Enter【JiGuang Console】-【Message Push】-【Push Management】-【Push Records】page, can acquire Message ID.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16799895562196.jpg)


#### Acquire Through API

Acquire in response parameters after API call:

```
{
    "sendno": "0",
    "msg_id": "54043471036732219"
}
```

### Registration ID Acquisition Method

After client successfully initializes JPush, JPush server will assign a Registration ID as identifier for this device (Registration ID is different for different Apps on same phone). Therefore need to obtain Registration ID to locate problems when troubleshooting. Acquisition methods: [Android](/jpush/client/Android/android_api#get-registrationid-api), [iOS](/jpush/client/iOS/ios_api#get-registrationid).<br />

## Quota Query

If vendor channel已经successfully integrated but push does not go through vendor channel (VIP default push strategy is vendor channel priority), can enter【JiGuang Console】-【Message Push】-【Configuration Management】-【Troubleshooting Tools】-【Quota Query】page to view whether current vendor channel quota has remaining. If quota is fully consumed, notifications for that day will all be delivered through JiGuang channel.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16799894993075.jpg)


### Query Frequency Description

| Vendor Brand | Daily Quota Query                | Latest Balance (Vendor) Query       | Real-time Balance (JiGuang) Calculation Logic             |
| -------- | --------------------------- | -------------------------- | ------------------------------------ |
| Xiaomi     | Support, query and record every 10min | Support, query and record every 300s | Latest balance - successfully submitted quantity, calculated once every 30s |
| OPPO     | Support, query and record every 10min | Support, query and record every 300s | Latest balance - successfully submitted quantity, calculated once every 30s |
| vivo     | Support, query and record every 10min | Support, query and record every 300s | Latest balance - successfully submitted quantity, calculated once every 30s |
| Huawei     | Not supported, currently not queried          | Not supported, currently not queried         | Deliver directly without calculating quota                   |
| Meizu     | Not supported, currently not queried          | Not supported, currently not queried         | Deliver directly without calculating quota                   |
| Asus     | Not supported, currently not queried          | Not supported, currently not queried         | Deliver directly without calculating quota                   |
| FCM      | Not supported, currently not queried          | Not supported, currently not queried         | Deliver directly without calculating quota                   |



## Device Query

Supports querying device online status, time registered to JiGuang server, notification switch status, whether supports vendor delivery, and vendor Token information. Can enter【JiGuang Console】-【JiGuang Push】-【Management Tools】-【Troubleshooting Tools】-【Device Query】page for query.<br />
![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/deviceinfo00.png)

Input Registration ID, click query to view device information. Query result as shown below:<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/deviceinfo01.png)
