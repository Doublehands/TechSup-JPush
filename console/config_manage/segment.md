# 用户分群
本文旨在指导用户如何在极光控制台上使用用户分群功能。
## 创建用户分群
进入【极光控制台】-【消息推送】-【配置管理】-【用户分群】页面，点击“创建用户分群”。<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431938526040.jpg)
<br />在【创建用户分群】页面需要填写群组名称，并至少配置一项分群纬度。<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431938602158.jpg)

### 标签过滤
与推送时的标签一样是通过客户端 API 进行标签设置。
>- 满足任意一个：tag 之间为并集关系。
>- 同时满足所有：tag 之间为交集关系。

![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431938737208.jpg)

### 地理位置
添加用户归属城市和省份，也可以通过添加排除区域细化结果。例：如果选择广东省，排除深圳市那么将推送给所有非深圳的广东用户。![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431938806802.jpg)

### 活跃用户
用户在统计时间范围内打开过 APP 则记为"活跃用户"。例：3天内活跃是最近3天内用户打开过应用。![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431938890331.jpg)

### 系统版本
iOS 版本过滤：可以通过 iOS 系统版本条件进行过滤，系统版本是指操作系统的版本，如： iOS  7.1。<br />Android 版本过滤：可以通过 Android 系统版本条件进行过滤，系统版本是指操作系统的版本，如： Android  4.2。<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431938958586.jpg)

### 应用版本
应用 APP 的版本号，如： APP iOS 端 的 1.0 版本，APP Android 端的 2.0 版本。<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431939036276.jpg)

### 发布渠道
应用上架到指定应用市场的渠道号。<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431939105025.jpg)

### 智能标签
和 push 标签概念不同，智能标签是极光通过大数据分析为客户端动态打上的属性标签。
> - 可添加多个属性，属性之间是交集关系。
> - 一个属性后可选择多个值，值之间是并集关系。

![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431939173910.jpg)

### 在线用户
用户在统计时间范围内与 JPush 服务器有过连接则记为"在线用户"。例：Android 应用虽然用户没有打开但是如果后台在线也属于在线用户，iOS 应用"在线"则与"活跃"一致。<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431939237448.jpg)

### 注册用户
用户首次开启 APP 会向 JPush 服务器发起注册，作为注册用户（也做新增用户）。<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431939312703.jpg)

## 编辑用户分群
在【用户分群】页面，点击“编辑”即可对已经创建的“用户分群”进行修改。<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431939429069.jpg)

## 快速创建
在【用户分群】页面，点击“快速创建”，此操作会跳转到创建用户分群的页面，并将现有应用户分群条件复制填充到创建页面，方便您快速的创建一个新的用户分群。![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431939501611.jpg)

## 删除用户分群
在【用户分群】页面，点击“删除”，经过二次确认即可删除该用户分群。<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431939693340.jpg)

## 使用用户分群
在【创建推送】页面，配置推送参数后，目标人群选择“用户分群推送”-已经创建的用户分群，即可对该用户分群的用户进行推送。<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431939769223.jpg)
