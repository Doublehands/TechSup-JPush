# 创建推送任务

本文旨在指导客户如何在极光控制台上快速创建推送任务，更多推送参数配置参考 [创建推送](/jpush/console/push_manage/creat) 文档。

## 推送配置说明

完成 SDK 接入后，可以进入【消息推送】-【推送管理】-【创建推送】-【通知消息】页面创建推送任务，必要配置如下：

- 选择目标平台：根据集成 SDK 的平台，选择需要推送的平台。
- 通知标题：推送消息的标题，请尽量避免“test、测试、纯数字” 等无意义内容，否则可能会被厂商拦截而无法接收到通知消息。
- 通知内容：推送消息的内容，请尽量避免“test、测试、纯数字” 等无意义内容，否则可能会被厂商拦截而无法接收到通知消息。
- 选择目标：需要推送的目标人群，测试时建议使用注册日志中获取的 registrationID 进行推送。

![](https://img.jiguang.cn/docs/2024/jpush/quickstart/assets/create_push01.png)

## 发送预览

配置推送参数后，点击发送预览，可以查看配置的推送参数和预估推送人数。<br />![](https://img.jiguang.cn/docs/2023/jpush/quickstart/assets/16419803017941.jpg)
<br />确认预估人数>0，点击确认即可成功创建推送任务。<br />![](https://img.jiguang.cn/docs/2023/jpush/quickstart/assets/16419804258981.jpg)
<br />若预估人数为 0，推送无法发送，并会返回以下错误：<br />![](https://img.jiguang.cn/docs/2023/jpush/quickstart/assets/16419804970819.jpg)
