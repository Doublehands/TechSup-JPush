# 集成设置
本文旨在引导客户如何查看应用的集成设置。
## 前提条件
已经 [创建应用](/jpush/quickstart/creat_app) 并完成了推送设置。
## Android
进入【极光控制台】-【消息推送】-【推送设置】-【集成设置】-【Android】页面，可以查看应用包名、SDK 集成度和厂商通道配置信息。

- 应用包名：Android 应用程序的包名(Package Name)，在 AndroidManifest.xml 里配置使用。该包名推送、认证、分享、IM等业务共同使用，一旦指定，不可更改。
- 集成度：SDK 集成度可以帮助用户了解整体集成情况。
- 厂商通道配置：使用厂商通道需要在控制台配置厂商参数，详情参考 [厂商通道参数申请指南](/jpush/client/Android/android_3rd_param)。

![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/16433433241732.jpg)


## HarmonyOS
进入【极光控制台】-【消息推送】-【推送设置】-【集成设置】-【HarmonyOS】页面，可以查看应用包名、厂商通道配置信息。

- 应用包名：鸿蒙应用程序的包名(Package Name)，包名一旦指定，不可更改。
- 厂商参数设置：使用厂商通道需要在控制台配置厂商参数，详情参考 [厂商参数申请指南](/jpush/client/HarmonyOS/hmos_3rd_param)。

![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hmos08.png)

## iOS
进入【极光控制台】-【消息推送】-【推送设置】-【集成设置】-【iOS】页面，可以查看鉴权详情，鉴权方式配置参考 [证书设置指南](/jpush/client/iOS/ios_cer_guide#两种鉴权方式的配置)。

- Bundle ID：用来唯一标识一个 APP ID 的字符串。
- 是否将生产证书用于开发环境：Apple 的生产推送证书允许用于开发环境的推送，勾选将生产证书用于开发环境，开发者可以仅上传生产证书，即可在官网推送平台处选择开发环境做推送，不用再生成和上传开发证书。
- 若 APNS 证书文件显示“已过期”、“已注销”，请及时更新证书。
- 需要配置送达展示回调才可以统计展示数据，详情参考 [通知展示统计](/jpush/client/iOS/ios_guide_new#通知展示统计)。

![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/16433433333166.jpg)

## Quick App
进入【极光控制台】-【消息推送】-【推送设置】-【集成设置】-【Quick App】页面，可以查看应用包名和启用状态。

- 此处设置的是快应用的包名，请区别于 Android 应用的包名；包名设置后不可更改；如果要适用厂商快应用推送，请保持和在厂商设置的快应用包名一致。
- 需要先集成快应用推送 SDK，才能启用快应用推送功能；快应用厂商为可选配置，配置后快应用推送走厂商系统通道下发；如果不配置，默认通过极光通道下发，不影响功能使用。

![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/16433433412828.jpg)

