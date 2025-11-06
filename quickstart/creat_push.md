# Create Push Task

This document aims to guide customers on how to quickly create push tasks in the JiGuang Console. For more push parameter configurations, please refer to the [Create Push](/jpush/console/push_manage/creat) documentation.

## Push Configuration Instructions

After completing the SDK integration, you can go to [Push Notification] - [Push Management] - [Create Push] - [Notification Message] page to create push tasks. The necessary configurations are as follows:

- Select Target Platform: Based on the platform where the SDK is integrated, select the platform you want to push to.
- Notification Title: The title of the push message. Please avoid meaningless content such as "test, testing, pure numbers", otherwise it may be blocked by vendors and fail to receive notification messages.
- Notification Content: The content of the push message. Please avoid meaningless content such as "test, testing, pure numbers", otherwise it may be blocked by vendors and fail to receive notification messages.
- Select Target: The target audience for the push. When testing, it is recommended to use the registrationID obtained from the registration log for pushing.

![](https://img.jiguang.cn/docs/2024/jpush/quickstart/assets/create_push01.png)

## Send Preview

After configuring the push parameters, click Send Preview to view the configured push parameters and estimated number of push recipients.<br />![](https://img.jiguang.cn/docs/2023/jpush/quickstart/assets/16419803017941.jpg)
<br />Confirm that the estimated number > 0, click Confirm to successfully create a push task.<br />![](https://img.jiguang.cn/docs/2023/jpush/quickstart/assets/16419804258981.jpg)
<br />If the estimated number is 0, the push cannot be sent and the following error will be returned:<br />![](https://img.jiguang.cn/docs/2023/jpush/quickstart/assets/16419804970819.jpg)
