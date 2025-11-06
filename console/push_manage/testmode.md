# 测试模式
为解决开发者在推送功能中区分测试用户与生产用户的难题，我们新推出了测试模块功能。该功能确保每次推送仅触达测试用户，无需手动标记或创建多应用，简化运营流程，提升推送效率，让测试更精准、高效。

## 使用步骤
1. 添加「测试设备」：
支持通过极光 WebPortal 添加/删除/修改设备，也支持通过 Reset API 接口添加/删除/修改设备，详见下文说明。
<br/>
2. 指定**「测试模式」**下发推送：
支持通过极光 WebPortal 发送，也支持通过 Reset API 接口发送，详见下文说明。
<br/>
3. 查看「测试记录」：
仅支持通过极光 WebPortal 查看。

## WebPortal

### 测试设备
在【推送管理】-【测试模式】-【测试设备】页面添加测试设备，后续测试消息仅发送给在测试设备列表的目标用户。<br />
![](https://img.jiguang.cn/docs/2025/jpush/console/push_manage/assets/test_mode_01.png)

### 测试消息
在【推送管理】-【测试模式】-【测试消息】页面可创建测试模式推送消息，支持「通知消息」、「自定义消息」、「应用内消息」、「实时活动消息」几种类型；其功能逻辑、操作和使用方式同<a href="https://docs.jiguang.cn/jpush/console/push_manage/creat">正式创建推送</a>，区别在于此处目标人群只针对给测试设备。<br />
![](https://img.jiguang.cn/docs/2025/jpush/console/push_manage/assets/test_mode_02.png)

### 测试记录
测试消息发送完成后，可通过专属【推送管理】-【测试模式】-【测试记录】页面查看发送记录情况，其功能逻辑、操作和使用方式同<a href="https://docs.jiguang.cn/jpush/console/push_manage/record">正式推送记录</a>，区别在于此页面仅仅只展示测试记录。<br />
![](https://img.jiguang.cn/docs/2025/jpush/console/push_manage/assets/test_mode_03.png)


## API

### 测试设备管理 API
支持通过 Rest API 接口新增、删除、查询、修改 测试设备，此部分接口具体可参考文档：<a href="https://docs.jiguang.cn/jpush/server/push/rest_api_v3_device#测试设备管理（vip）">测试设备管理</a>。<br />

### 创建测试模式消息 API
使用 Push API 接口对接时，其协议中 [options.test_model](https://docs.jiguang.cn/jpush/server/push/rest_api_v3_push#测试模式-说明) 字段即表示是否测试模式消息：
- false：正式模式消息（默认值）
- true：测试模式消息
按照业务实际场景，指定 options.test_model 字段为对应值推送即可。