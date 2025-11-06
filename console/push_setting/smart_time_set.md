# Smart Timing Settings
## Description
Uses JiGuang Smart AI algorithm to predict optimal timing for delivery (non-real-time delivery) of notification messages, significantly improving notification click-through rate. Non-urgent operational messages are suitable for this strategy, urgent pushes not recommended.
## Settings
### Enable Smart Timing
Enter【JiGuang Console】-【Message Push】-【Push Settings】-【Smart Timing Settings】page, click "Enable" to use smart timing function.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/16433643080398.jpg)

### Enable Strategy
Specify user ratio, if using "Smart Timing" strategy when sending push, will divide push target users by ratio into "experimental group" and "control group", delivering according to "Smart Timing" strategy and system default strategy respectively, convenient for comparing data differences.
> User ratio must be in multiples of 10%, experimental group ratio should not be lower than 10%.

![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/16433643154622.jpg)
