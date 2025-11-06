# Push Statistics

This document aims to introduce各statistical pages of push statistics, convenient for users to quickly query statistical data.

## Push AI Analysis
> Special note: If you are VIP customer, can [contact sales](https://www.jiguang.cn/accounts/business_contact?fromPage=push) to apply for [AI Smart Analysis](https://docs.jiguang.cn/jpush/console/stat/push_stat) function experience. Helps you deeply understand your push data current situation and provides valuable insights and suggestions!

![](https://img.jiguang.cn/docs/2025/jpush/console/stat/assets/AI01.png)
![](https://img.jiguang.cn/docs/2025/jpush/console/stat/assets/AI02.png)

## Data Overview
Enter【JiGuang Push】-【Overview】page, can view this application's real-time data, yesterday's overview, conversion trends and loss reason analysis.
### Real-time Data
Real-time data displays overall push situation for current day in hourly dimension. Can click valid target count, send quantity, delivery quantity, display quantity and click quantity respectively to view corresponding trend charts.

>- Valid Target Count: Target device count after validity filtering of target population selected by push task.
>- Send Quantity: Among valid target devices, device count for which JiGuang server actually successfully created sending task.
>- Delivery Quantity: Number of receipts for notification messages actually received by device terminals delivered through JiGuang channel and vendor channels. Delivery quantity after 5 days not counted. For vendor delivery refer to [Vendor Channel Receipt Configuration Guide](/jpush/client/Android/android_callback).
>- Display Quantity: Number of receipts for notification messages successfully displayed on device terminals after notification messages delivered to device terminals. Display quantity after 5 days not counted.
>- Click Quantity: Number of user receipts clicking notification messages after notification messages successfully displayed. Click quantity after 5 days not counted.

### Yesterday's Overview
Yesterday's overview displays push conversion funnel and notification permission status distribution, convenient for users to understand yesterday's overall push conversion.

### Conversion Trends
Conversion trends can view trend charts of delivery rate, display rate, click rate within selected period, convenient for users to make operational push adjustments based on data.
>- Delivery Rate: For sending tasks generated in this time period, total deliveries/total sends.
>- Display Rate: For sending tasks generated in this time period, total displays/total deliveries.
>- Click Rate: For sending tasks generated in this time period, total clicks/total deliveries.

### Loss Reason Analysis
Loss reasons can view specific reasons for losses at each stage by platform, helps users quickly locate reasons, timely adjust push parameters and push targets etc., improve conversion rate.<br />


![](https://img.jiguang.cn/docs/2023/jpush/console/stat/assets/16425802904877.jpg)

## Message Push Statistics
Enter【Message Push】-【Statistical Analysis】-【Push Statistics】-【Message Push Statistics】page, can view push trends within selected period.

> Click "?" to view detailed data description.

<br />![](https://img.jiguang.cn/docs/2023/jpush/console/stat/assets/16425803349763.jpg)

## Push User Statistics
Enter【Message Push】-【Statistical Analysis】-【Push Statistics】-【Push User Statistics】page, can view trends and detailed data of push users within selected period.
>- Push New Users: Newly registered jpush sdk users.
>- Online Users: Users who successfully established network connection between Jpush SDK and jpush server (regardless of foreground/background).
>- Active Users: Users who had application running in foreground on device.
>- Notification Closed Users: Users who closed notification permission for this application.
>- Uninstall Users: Users detected by JiGuang to have uninstalled this application. Cannot distinguish channels and APP versions.

![](https://img.jiguang.cn/docs/2023/jpush/console/stat/assets/16425803461146.jpg)

## Notification Permission Statistics
Enter【Message Push】-【Statistical Analysis】-【Push Statistics】-【Notification Permission Statistics】page, can view notification enable trends and detailed data within selected period.
>- Notification Enabled: Total number of users whose notification permission status for this application is enabled.
>- Notification Disabled: Total number of users whose notification permission status for this application is disabled.
>- Newly Enabled: Users who newly enabled notification permission for this application.
>- Newly Disabled: Users who newly disabled notification permission for this application.

![](https://img.jiguang.cn/docs/2023/jpush/console/stat/assets/16425803556286.jpg)

## API Call Statistics
Enter【Message Push】-【Statistical Analysis】-【Push Statistics】-【API Call Statistics】page, can view API call trends and detailed data within selected period.
> - API Call Count: Total number of times calling Push API within statistical duration.
> - API count different from message count. One broadcast push and one alias push both count as 1 API call.

![](https://img.jiguang.cn/docs/2023/jpush/console/stat/assets/16425803674541.jpg)

