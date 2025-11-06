# Smart Timing Statistics
## Smart Timing Description
Using "Smart Timing" strategy for push can help developers intelligently select most suitable time to deliver messages, thereby improving message click-through rate. Usage details refer to [ai_opportunity description](/jpush/server/push/rest_api_v3_push#ai_opportunity).
## Statistics Description
Enter【Message Push】-【Statistical Analysis】-【Smart Timing Statistics】page, can view trend chart data and detailed data of smart timing push.
> - Experimental Group: Users who receive notifications delivered using "Smart Timing" strategy.
> - Control Group: Users who receive notifications delivered using regular strategy.
> - Delivery Rate: For sending tasks generated in this time period, total deliveries/total sends.
> - Click Rate: For sending tasks generated in this time period, total clicks/total deliveries.
> - Valid Targets: For target population selected by sending tasks generated in this time period, number of target devices after validity filtering.
> - Send Quantity: For sending tasks generated in this time period, among valid target devices, number of devices for which JiGuang server actually successfully created sending task.
> - Delivery Quantity: For sending tasks generated in this time period, delivered through JiGuang channel and vendor channels, number of receipts for notification messages actually received by device terminals.
> - Click Quantity: For sending tasks generated in this time period, after notification messages successfully displayed, number of user receipts clicking notification messages.

![](https://img.jiguang.cn/docs/2023/jpush/console/stat/assets/16426505701995.jpg)

## Export Data
Click "Export" on right side to download detailed data.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/stat/assets/16426505796232.jpg)

