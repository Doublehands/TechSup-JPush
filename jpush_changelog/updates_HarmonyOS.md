# 最近更新

### JPush HarmonyOS SDK v1.3.1

#### 更新时间

+ 2025-08-08

#### Change Log
+ 修复已知问题

#### 升级提示

+ 如果您是从 v1.1.0 及其以下版本升级上来，请注意初始化接口更新
    + 参数从 JPushInterface.init(uiContext: common.ApplicationContext) 变成 JPushInterface.init(uiContext: common.UIAbilityContext | common.AbilityStageContext
)
+ 从 v1.1.1 开始，setClickWant 新增加了反回结果数据，可通知获取到结果数据，不再强依赖回调接口
    + 从 JPushInterface.setClickWant(want) 变成 JPushInterface.setClickWant(want): Promise<JMessage_ | undefined>
+ 从 v1.1.1 开始，receiveExtraDataMessage 新增加参数，需传入 RemoteNotificationExtensionAbility 对象
    + 从 JPushInterface.receiveExtraDataMessage(remoteNotificationInfo: pushCommon.RemoteNotificationInfo): Promise<JMessageExtra_ | undefined> 变成 JPushInterface.receiveExtraDataMessage(rNEAbility: RemoteNotificationExtensionAbility,remoteNotificationInfo: pushCommon.RemoteNotificationInfo): Promise<JMessageExtra_ | undefined>
+ 以上变动可参考[ API 接口文档](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api)


### JPush HarmonyOS SDK v1.3.0

#### 更新时间

+ 2025-08-04

#### Change Log
+ 支持推送走极光自建通道下发
+ 新增相关功能 API 接口
    + 详细说明参考[API接口文档](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api)中从 JPush HarmonyOS SDK v1.3.0 开始支持的功能接口
+ 修复已知问题

#### 升级提示

+ 如果您是从 v1.1.0 及其以下版本升级上来，请注意初始化接口更新
    + 参数从 JPushInterface.init(uiContext: common.ApplicationContext) 变成 JPushInterface.init(uiContext: common.UIAbilityContext | common.AbilityStageContext
)
+ 从 v1.1.1 开始，setClickWant 新增加了反回结果数据，可通知获取到结果数据，不再强依赖回调接口
    + 从 JPushInterface.setClickWant(want) 变成 JPushInterface.setClickWant(want): Promise<JMessage_ | undefined>
+ 从 v1.1.1 开始，receiveExtraDataMessage 新增加参数，需传入 RemoteNotificationExtensionAbility 对象
    + 从 JPushInterface.receiveExtraDataMessage(remoteNotificationInfo: pushCommon.RemoteNotificationInfo): Promise<JMessageExtra_ | undefined> 变成 JPushInterface.receiveExtraDataMessage(rNEAbility: RemoteNotificationExtensionAbility,remoteNotificationInfo: pushCommon.RemoteNotificationInfo): Promise<JMessageExtra_ | undefined>
+ 以上变动可参考[ API 接口文档](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api)


### JPush HarmonyOS SDK v1.2.0

#### 更新时间

+ 2025-02-12

#### Change Log
+ 历史功能优化
+ 新增接口 setCustomMessageMaxCacheCount，支持设置本地缓存的自定义消息条数。


#### 升级提示

+ 如果您是从 v1.1.0 及其以下版本升级上来，请注意初始化接口更新
    + 参数从 JPushInterface.init(uiContext: common.ApplicationContext) 变成 JPushInterface.init(uiContext: common.UIAbilityContext | common.AbilityStageContext
)
+ 从 v1.1.1 开始，setClickWant 新增加了反回结果数据，可通知获取到结果数据，不再强依赖回调接口
    + 从 JPushInterface.setClickWant(want) 变成 JPushInterface.setClickWant(want): Promise<JMessage_ | undefined>
+ 从 v1.1.1 开始，receiveExtraDataMessage 新增加参数，需传入 RemoteNotificationExtensionAbility 对象
    + 从 JPushInterface.receiveExtraDataMessage(remoteNotificationInfo: pushCommon.RemoteNotificationInfo): Promise<JMessageExtra_ | undefined> 变成 JPushInterface.receiveExtraDataMessage(rNEAbility: RemoteNotificationExtensionAbility,remoteNotificationInfo: pushCommon.RemoteNotificationInfo): Promise<JMessageExtra_ | undefined>
+ 以上变动可参考[ API 接口文档](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api)


### JPush HarmonyOS SDK v1.1.1

#### 更新时间

+ 2024-10-08

#### Change Log
+ 历史功能优化
+ 新增接口 setMobileNumber，支持推送不到使用短信补充下发功能。


#### 升级提示

+ 初始化接口更新
    + 参数从 JPushInterface.init(uiContext: common.ApplicationContext) 变成 JPushInterface.init(uiContext: common.UIAbilityContext | common.AbilityStageContext
)
+ setClickWant 新增加了反回结果数据，可通知获取到结果数据，不再强依赖回调接口
    + 从 JPushInterface.setClickWant(want) 变成 JPushInterface.setClickWant(want): Promise<JMessage_ | undefined>
+ receiveExtraDataMessage 新增加参数，需传入 RemoteNotificationExtensionAbility 对象
    + 从 JPushInterface.receiveExtraDataMessage(remoteNotificationInfo: pushCommon.RemoteNotificationInfo): Promise<JMessageExtra_ | undefined> 变成 JPushInterface.receiveExtraDataMessage(rNEAbility: RemoteNotificationExtensionAbility,remoteNotificationInfo: pushCommon.RemoteNotificationInfo): Promise<JMessageExtra_ | undefined>
+ 以上变动可参考[ API 接口文档](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api)


### JPush HarmonyOS SDK v1.1.0

#### 更新时间

+ 2024-08-13

#### Change Log
+ 新增支持鸿蒙「BackgroundPayload 后台消息」
+ 新增支持鸿蒙「ExtensionPayload 通知扩展消息」
+ 新增支持鸿蒙「VoIPCallPayload VoIP呼叫消息」
+ 新增「停止和恢复通知」功能接口「stopPush 和 resumePush」
+ 新增角标设置接口「setBadgeNumber」
+ 更新接口 onClickMessage(jMessage: JMessage) 返回数据
    + JMessage 返回数据中的 extras 字段从 string 调整为 Record<string, Object>

#### 升级提示

+ 符合最新官方要求，升级为字节码打包
    + 您需要升级 DevEco Studio 到 5.0.3.500 及以上版本：[>>工具下载地址](https://developer.huawei.com/consumer/cn/download/)
+ 本次集成配置更新，具体参考文档：[ HarmonyOS SDK 集成指南 ](/jpush/client/HarmonyOS/hmos_guide)
    + 工程级（最外层）build-profile.json5，配置"useNormalizedOHMUrl": true



### JPush HarmonyOS SDK v1.0.0

#### 更新时间

+ 2024-04-25

#### Change Log
+ 极光推送 HarmonyOS Next 原生鸿蒙支持 SDK 首次发布

#### 升级提示

+ 集成使用方式参考[ HarmonyOS SDK 集成指南 ](/jpush/client/HarmonyOS/hmos_guide)。

