# 频控设置
频控设置功能支持设置单个设备单日接收推送上限，防止推送过于频繁骚扰用户，也支持设置用户可接收推送的时间段，防止深夜推送滋扰用户。同时，为了方便企业开发和运营人员根据各类业务场景区分运营，支持区分是否系统类型消息不进行限制。

## 操作步骤
1.进入【推送设置】-【频控设置】页面，点击“编辑”。
![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/16795520781077.jpg)

2.根据业务需求选择是否启用推送频率、可接受时间段和系统消息限制。<br/>
![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/16795520208937.jpg)


### 推送频率
点击“启用”按钮，并填写单设备下发推送条数限制，每个用户每天最多允许下发 N 条消息，超过限制直接丢弃。
> 走 Android 厂商下发的“运营消息”不仅受到 [厂商推送条数上限](/jpush/client/Android/android_3rd_qps#配置厂商运营消息策略) 管控，也同样受到此策略管控。

![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/16793885907491.jpg)
### 可接受时间段
点击“启用”按钮，并选择可接受推送时间段。
>- 不在指定时间段范围，消息直接丢弃。
>- 走 Android 厂商下发的“运营消息”不仅受到 [厂商推送条数上限](/jpush/client/Android/android_3rd_qps#配置厂商运营消息策略) 管控，也同样受到此策略管控。

![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/16793898123365.jpg)



### 限制消息类型
- 频控设置功能开启后，默认对“运营消息”生效，“系统消息”是否限制您可以选择。
- 开发者需要在发起推送时主动指定消息类型是“系统消息”或“运营消息”；不指定推送消息类型默认“运营消息”，极光不对指定的消息类型进行判断或校准，会以开发者自行指定的消息类型适配 Android 厂商通道。

![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/16793889475950.jpg)


