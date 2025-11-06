# Alert Settings
## Overview
Enabling push service alert function can provide early warning for abnormal scenarios in push business. Allows enterprise development and operation personnel to perceive in advance before service may experience anomalies and timely make business adjustments to avoid affecting own business.
>- Monitoring and alerting function is VIP customer function. Free users cannot use.
>- VIP customers need to apply separately for function permission activation, not activated by default.

## Enable Alerts
Enter【JiGuang Push】-【Push Settings】-【Alert Settings】-【Basic Settings】page, click「Contact Sales」to apply.
![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/16787610278406.jpg)

After successful activation, can perform basic settings and alert settings. Page display as follows:
![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/16787612445133.jpg)
![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/16787613206243.jpg)


## Settings Description
### Basic Settings
Basic settings support setting alert time, alert method and receiving list. You can set alerts according to business needs. Click「Edit」to start setting, click「Save」to complete setting.
![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/16787629089769.jpg)
- Alert Time:
    - Any Time: No time limit requirements.
    - Custom Time: If alert occurs outside custom time, directly discard alert.

- Alert Method: Currently supports four alert methods: SMS, email, Enterprise WeChat and DingTalk. Developers freely choose and configure.
| Alert Method | Configuration Method |
|----------|----------|
| SMS     | Add phone number to recipient list         |
| Email     | Add email address to recipient list         |
| Enterprise WeChat | 1. Need to create Bot robot in Enterprise WeChat, get robot webhook address <br/>2. Add webhook address to recipient list         |
| DingTalk     | 1. Need to create Bot robot in DingTalk, get robot webhook address <br/>2. Add webhook address to recipient list         |

    - Enterprise WeChat webhook configuration guide as follows:
     ![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/wechat.png)  

    - DingTalk webhook configuration guide as follows:
     ![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/dingtalk.png)  


- Recipient List: Fill in recipient contact information who needs to receive alerts.
    - Click「Add XX」in recipient list - fill in phone number / email /webhook address - click「Confirm」to save successfully.
    - Supports deleting recipients, click「Delete」to delete.

### Alert Settings
Enter【Alert Settings】page, can select needed alerts to enable. If need to customize alert frequency and other settings, click「Settings」to set.
![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/16787652170793.jpg)

Detailed alert rules and supported operations as follows:

| Alert Option  | Alert Rule  | Operation |
|---|---|---|
|API Request Frequency Limit Alert |	Triggers alert when actual usage frequency of each API interface >= 100% of allowed usage frequency  | Supports customizing alert frequency |
| Broadcast Count Limit Alert	| Triggers alert when application's actual daily broadcast count reaches self-set alert threshold | Supports customizing alert threshold |
| Scheduled Task Count Limit Alert | Triggers alert when total number of valid scheduled tasks being executed by application reaches self-set alert threshold | Supports customizing alert threshold |
| File Count Limit Alert | Triggers alert when total number of files used by application within validity period reaches self-set alert threshold | Supports customizing alert threshold |
| Vendor Quota Balance Alert | JiGuang platform regularly syncs quota data from各vendor platforms. Triggers alert when push usage quota exceeds self-set alert threshold | Supports customizing alert frequency and alert threshold |
|API Request Success Rate Alert | Triggers alert when JiGuang server Rest API success rate is below 99% continuously for 5 minutes.| Supports customizing alert frequency |
| Vendor Push Submission Success Rate Alert | Triggers alert when vendor push request submission to vendor (APNs, FCM, Xiaomi, Huawei, Honor, OPPO, vivo, Meizu, Asus) servers has success rate below 99% continuously for 5 minutes.| Supports customizing alert frequency |
|IP Whitelist Monitoring Alert | Takes effect when application has enabled IP whitelist restriction function. Triggers alert when server initiating push request is not in configured IP whitelist.| Supports customizing alert frequency |
|APNs Push Certificate Expiration Alert |Triggers alert 90 days before iOS platform APNs push certificate expires.| Supports customizing alert frequency |
| Online User Count Fluctuation Alert | Daily (defined as T) judges fluctuation of online user count during T-1 00:00:00 ～ 23:59:59 period compared to critical value. Triggers alert when fluctuation reaches floating ratio.| Supports customizing alert threshold, up/down floating ratio and alert frequency |
| New User Count Fluctuation Alert | Daily (defined as T) judges fluctuation of new user count during T-1 00:00:00 ～ 23:59:59 period compared to critical value. Triggers alert when fluctuation reaches floating ratio.| Supports customizing alert threshold, up/down floating ratio and alert frequency |
| Delivery Count Fluctuation Alert | Daily (defined as T) judges fluctuation of delivery count during T-1  00:00:00 ～ 23:59:59 period compared to critical value. Triggers alert when fluctuation reaches floating ratio.  | Supports customizing alert threshold, up/down floating ratio and alert frequency |

