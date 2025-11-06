# 推送计划
高效管理多条推送任务，以组合方式，精准查看整体效果，评估目标达成情况。

## 使用场景

进行各类运营促销活动时（比如 618、双11等大型促销活动），需要评估不同活动的达成效果，此时就可以使用「推送计划」功能，消息送达量、用户点击量一目了然，转化效果尽在掌握！


## 创建计划

### 通过 WebPortal 创建
页面路径：【极光控制台】-【消息推送】-【管理工具】-【推送计划】。<br />

非VIP进入页面效果如下<br />![](https://img.jiguang.cn/docs/2024/jpush/console/config_manage/assets/plan001.png)
<br />
VIP初次进入页面，选择创建计划，页面效果如下，根据页面要求填写计划内容即可。
<br />![](https://img.jiguang.cn/docs/2024/jpush/console/config_manage/assets/plan003.png)

### 通过 API 创建
推送计划增加、修改、查询查找，可参考文档【[推送计划管理 API](https://docs.jiguang.cn/jpush/server/push/rest_api_v3_push_plan)】进行。

## 查询计划
计划创建成功后，可以查询计划列表，如下：
<br />![](https://img.jiguang.cn/docs/2024/jpush/console/config_manage/assets/plan004.png)

> 说明：支持选择指定计划快速「创建推送」、查询「推送记录」、查询「推送统计」数据、「编辑」计划描述。


## 指定计划推送
### 通过 WebPortal 推送
在创建推送页面，可以选择推送计划，如下：
<br />![](https://img.jiguang.cn/docs/2024/jpush/console/config_manage/assets/plan005.png)

### 通过 API 推送
API 推送时，指定「计划标识」推送即可，将「计划标识」传值给到 Push API 协议中 options.business_operation_code 字段即可，具体字段说明参考：[创建推送 API](https://docs.jiguang.cn/jpush/server/push/rest_api_v3_push#options：可选参数e)
<br />
「计划标识」通过极光webPortal页面查找，如下：
<br />![](https://img.jiguang.cn/docs/2024/jpush/console/config_manage/assets/plan006.png)


## 使用限制
+ 仅针对 Push VIP 客户提供，非 Push VIP 客户需升级服务才能使用<br />
+ 最多允许创建 1000 个计划<br />

