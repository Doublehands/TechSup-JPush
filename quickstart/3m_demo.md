# 三分钟完成 Demo 体验

本文目的在于，指导新接触极光推送的开发者，在短短几分钟时间内把极光推送跑起来：

- 安装 Demo 到客户端。
- 在 Portal 上创建推送。
- 客户端收到推送并显示在状态栏 。

## 创建极光开发者帐号

创建极光开发者帐号，请访问 [极光推送官方网站](https://www.jiguang.cn/push)。<br />![](https://img.jiguang.cn/docs/2023/jpush/quickstart/assets/16415506239090.png)

## 创建应用

完成极光开发者账号的注册后，进入极光控制台，点击“创建应用”按钮，填写应用名称即可创建应用。<br />![](https://img.jiguang.cn/docs/2023/jpush/quickstart/assets/16415506343275.png)

## 配置推送服务

选择服务“消息推送”，点击下一步。<br />![](https://img.jiguang.cn/docs/2023/jpush/quickstart/assets/16415506469244.png)

### Android 配置

在 Android 版块填上你的应用包名，并选择需要集成的厂商通道，点击下一步即可完成推送服务配置。<br />![](https://img.jiguang.cn/docs/2024/jpush/quickstart/assets/quickstart_android.png)

### iOS 配置

[上传 iOS 推送证书](/jpush/client/iOS/ios_cer_guide) 后，点击下一步即可完成推送服务配置。<br />![](https://img.jiguang.cn/docs/2024/jpush/quickstart/assets/quickstart_ios.png)

## 下载推送 Demo

### Android 平台

点击“下载推送 Demo，免集成体验移动端接收消息” ，扫码下载推送 Demo，此 Demo 是已经配置好当前应用包名与 AppKey 的示例应用，可直接安装到手机，用于客户端接收推送。<br />
<br />![](https://img.jiguang.cn/docs/2024/jpush/quickstart/assets/get_android_demo.png)

### iOS 平台

点击“下载 SDK”，并使用 Xcode 运行应用到手机。<br />![](https://img.jiguang.cn/docs/2024/jpush/quickstart/assets/get_ios_demo.png)

## 快速测试推送

安装并打开实例应用，在应用首页获取设备的 Registration ID，如下图所示。

![](https://img.jiguang.cn/docs/2023/jpush/quickstart/assets/16415507554992.png)

保持示例应用前台活跃并联网，在扫码下载推送 Demo 页面的底部输入 Registration ID，即可发送测试消息（仅支持 Android 平台）。若您需体验更多的消息样式、推送类型等，可参考下文：Portal 创建推送。<br />![](https://img.jiguang.cn/docs/2023/jpush/quickstart/assets/16415507694321.png)

## Portal 创建推送

进入【极光控制台】-【消息推送】-【创建推送】-【通知消息】，可测试更多的消息样式、推送类型，具体详情请查看 [创建推送](/jpush/console/push_manage/creat)。<br />![](https://img.jiguang.cn/docs/2024/jpush/quickstart/assets/create_push01.png)

## 客户端接收推送

在上述步骤安装推送 Demo 的手机上，你就可以收到推送的通知了。 <br />![](https://img.jiguang.cn/docs/2023/jpush/quickstart/assets/16420413252188.jpg)
