# Push Records
This document aims to guide users on how to view and use push records on JiGuang console.

> Note: Starting from 2025.02.17, non-VIP customers only support querying「Broadcast」push records.

## Push Records Description
Enter【JiGuang Console】-【Message Push】-【Push Management】-【Push Records】page, click "Notification Message", "Custom Message", "A/B Test Records" to view corresponding types of push records. Move mouse to "Delivery Rate", "Click Rate", "Push Status" etc. to view term explanations.
- Delivery Rate: This notification message's delivery quantity/send quantity. Delivery data continuously counted for 5 days. In-app reminder message weighted: If this message has enabled in-app reminder function, weighted delivery rate = in-app reminder message delivery quantity/notification message send quantity.
- Click Rate: This notification message's click quantity/delivery quantity. Delivery data continuously counted for 5 days. In-app reminder message weighted: If this message has enabled in-app reminder function, weighted click rate = in-app reminder message click quantity/notification message send quantity.
- Push Status: Push success indicates JiGuang push service has completed processing this push task request, but does not represent messages have all been pushed to user terminals. Processing indicates push task is processing. End time determined by notification message's offline save duration.
- Active Count (A/B): User activity data for 1 natural day from test time.

> When push status is "Push Failed", this push displays in red. Click symbol on right side of "Push Failed" to view detailed error information.

![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16431056932656.jpg)

## Query Push Records
Input "Content/msg ID/tag/alias/RegID" in search box to perform push record query.
> Search content and push target must be consistent with push time.

![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16431044621418.jpg)

## Details
### Notification Messages/Custom Messages
On【Push Records】-【Notification Messages/Custom Messages】page, click "Details" to enter push details page.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16431044736580.jpg)

**Basic Information**

Click message body to view this push's json message body, convenient for users to perform subsequent problem location.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16431044813873.jpg)

**Notification Messages**

Select corresponding platform to view detailed push data for this platform's different channels.
> - Huawei and Meizu channels need to configure delivery receipt to calculate delivery data. Details refer to [Vendor Channel Receipt Configuration Guide](/jpush/client/Android/android_callback).
> - Only Xiaomi and JiGuang channels support display rate statistics.

![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16431044910340.jpg)

**Custom Messages**

> Only Xiaomi, Huawei, FCM vendors support custom messages. Devices need to be online to receive custom messages.

![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16431044989091.jpg)

**Loss Reason Analysis**

- Click ring area to view subdivided loss reasons.
- Can filter different platforms and stages to view corresponding loss reason proportions.

![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16431045073780.jpg)

**Average Comparison**

- Average Comparison - Delivery Rate - This APP Average: Within 30 days, delivery quantities of msgids belonging to this APPKEY added together/send quantity.
- Average Comparison - Click Rate - This APP Average: Within 30 days, click quantities of msgids belonging to this APPKEY added together/delivery quantity.

![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16431045194500.jpg)

### A/B Test

On【Push Records】-【A/B Test Records】page, click "Details" to enter push details page.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16431045268622.jpg)

**Basic Information**

A/B test will return two pushes' Message IDs and two message bodies.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16431045337186.jpg)

**Push Trend Analysis**

Select corresponding platform to view detailed push data for this platform's different channels. All A/B test data displayed in two groups.
> - Huawei and Meizu channels need to configure delivery receipt to calculate delivery data. Details refer to [Vendor Channel Receipt Configuration Guide](/jpush/client/Android/android_callback).
> - Only Xiaomi and JiGuang channels support display rate statistics.

![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16431045429718.jpg)

**Loss Reason Analysis**

- Click ring area to view subdivided loss reasons.
- Can filter different platforms and stages to view corresponding loss reason proportions.

![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16431045516723.jpg)

**Average Comparison**

- Average Comparison - Delivery Rate - This APP Average: Within 30 days, delivery quantities of msgids belonging to this APPKEY added together/send quantity.
- Average Comparison - Click Rate - This APP Average: Within 30 days, click quantities of msgids belonging to this APPKEY added together/delivery quantity.

![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16431045611726.jpg)

## Forward
On push records page, click "Forward" will enter create push page again and reuse all configurations of original push message.
> - Forward function only supports use when pushing through console. API push temporarily not supported.
> - A/B test does not support forward.

![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16431045690392.jpg)

## Recall
On push records page, select messages that need to be recalled, click "Recall".
> Only JiGuang channel and Xiaomi channel support recalling notification messages displayed but not clicked.

![](https://img.jiguang.cn/docs/2024/jpush/console/push_manage/assets/16431045774244.png)
<br />Click "Continue Recall" for secondary confirmation. Messages not yet delivered will stop delivery and revoke messages already displayed but not clicked from device side.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16431045847321.jpg)

## Message Troubleshooting
On push records page, click "Message Troubleshooting" to quickly query overall message lifecycle situation.
> Note message lifecycle troubleshooting requires specifying messageid + device registrationid for joint query. You need to confirm device registrationid value yourself. 

![](https://img.jiguang.cn/docs/2024/jpush/console/push_manage/assets/16431045921049.png)

## Export Application
Click "Export Application" to enter export push records page.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16431046055018.jpg)
<br />After clicking "Initiate Application", click view application records to download push records.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16431046124452.jpg)
<br />![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16431046207407.jpg)
