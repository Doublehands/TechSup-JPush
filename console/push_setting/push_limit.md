# Frequency Control Settings
Frequency control settings function supports setting daily push receiving limit for single device, preventing pushes from being too frequent and disturbing users. Also supports setting time periods users can receive pushes, preventing late night pushes from disturbing users. At the same time, to facilitate enterprise development and operation personnel to distinguish operations according to various business scenarios, supports distinguishing whether system type messages are not restricted.

## Operation Steps
1. Enter【Push Settings】-【Frequency Control Settings】page, click "Edit".
![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/16795520781077.jpg)

2. Select whether to enable push frequency, acceptable time period and system message restrictions according to business needs.<br/>
![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/16795520208937.jpg)


### Push Frequency
Click "Enable" button, and fill in limit for number of pushes delivered to single device. Each user allows maximum N messages delivered per day, exceeding limit directly discards.
> "Operational messages" delivered through Android vendors are not only controlled by [vendor push quantity upper limit](/jpush/client/Android/android_3rd_qps#configure-vendor-operational-message-strategy), but also controlled by this strategy.

![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/16793885907491.jpg)
### Acceptable Time Period
Click "Enable" button, and select acceptable push time period.
>- If not in specified time period range, messages are directly discarded.
>- "Operational messages" delivered through Android vendors are not only controlled by [vendor push quantity upper limit](/jpush/client/Android/android_3rd_qps#configure-vendor-operational-message-strategy), but also controlled by this strategy.

![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/16793898123365.jpg)



### Restrict Message Types
- After frequency control settings function is enabled, by default takes effect for "Operational messages". Whether to restrict "System messages" you can choose.
- Developers need to actively specify message type as "System message" or "Operational message" when initiating push. Not specifying push message type defaults to "Operational message". JiGuang does not judge or calibrate specified message type, will adapt Android vendor channels with message type specified by developers themselves.

![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/16793889475950.jpg)


