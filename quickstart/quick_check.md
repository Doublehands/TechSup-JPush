# Quick Troubleshooting

This document mainly guides users on how to quickly troubleshoot issues when push notifications are not received, using tools such as push records and troubleshooting tools.

## Push Records

When push notifications are not received, check whether the message in the push records was delivered normally. If the push status is "Push Failed", click on the message to view the corresponding error information, modify accordingly, and resend.<br />![](https://img.jiguang.cn/docs/2023/jpush/quickstart/assets/16419812448361.png)

## Troubleshooting Tools

### Message Query

When push notifications are not received, you can go to [JiGuang Console] - [Push Notification] - [Configuration Management] - [Troubleshooting Tools] - [Message Query] page for lifecycle troubleshooting. Enter the Message ID and Registration ID, and click Query to view the message lifecycle. The query results are as follows:<br />![](https://img.jiguang.cn/docs/2023/jpush/quickstart/assets/16415508378150.png)

> - Message Lifecycle: If sending fails, error code + error message will be displayed at the corresponding failure stage.<br />
> - Special Message Lifecycle: If the message type is notification message + custom message, the message lifecycle will have two branching paths.<br />
> - Message Basic Information: Displays message type, sending strategy, and message body. Click on the message body to view the json message body.<br />
> - Device Basic Information: Displays notification permission switch status, vendor registration status, recent online time, and other basic device information.<br />

#### How to Get Message ID

- Go to [JiGuang Console] - [Push Notification] - [Push Management] - [Push Records] page to get the Message ID.
  ![](https://img.jiguang.cn/docs/2023/jpush/quickstart/assets/16415508547012.png)

- Get from response parameters after API call:

```
{
    "sendno": "0",
    "msg_id": "54043471036732219"
}
```

#### How to Get Registration ID

After successfully initializing JPush on the client, the JPush server will assign a Registration ID as the identifier for this device (the Registration ID is different for different apps on the same phone). Therefore, when troubleshooting, you need to obtain the Registration ID to locate the problem. Methods to obtain it: [Android](/jpush/client/Android/android_api#获取-registrationid-api), [iOS](/jpush/client/iOS/ios_api#获取-registrationid).
