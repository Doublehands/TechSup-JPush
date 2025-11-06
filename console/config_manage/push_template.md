# 推送模板
将推送时所需参数通过web页面提前配置好，形成一套“参数模板”，开发人员使用接口推送时只需指定“推送模板ID”即可，降低开发难度，节省服务器带宽成本。
webPortal推送时也可以直接指定模板推送。

## 使用场景

a. 订单、物流、告警等系统类通知，推送文案和通知属性基本类似，此时用“推送模板”功能，实现全智能化推送，增强推送个性化，提升开发和运营效率。<br />
b. 随着平台功能的持续迭代，当推送 API 新增功能参数时，开发者也无需大动干戈的进行修改，直接通过web页面配置“推送模板”，即可快速使用和适配新功能。

## 创建模板
a. 仅针对VIP客户提供，非VIP客户需升级服务才能使用<br />
b. 最多允许创建 100 个模板（所有类型模板总量，包含通知消息模板、自定义消息模板）<br />
c. 页面路径：【极光控制台】-【消息推送】-【管理工具】-【推送模板】。<br />

非VIP进入页面效果如下<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/template001.png)
<br />
VIP初次进入页面效果如下<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/template002.png)
<br />
界面选择创建模板，进入页面效果如下，根据页面要求填写模板内容即可。
<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/template003.png)

> 标题、内容、通知点击动作、附件字段，都支持使用变量传递，方便后续推送时动态调整文案、通知点击跳转页面地址、业务拓展字段等内容，如下：
<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/template006.png)

## 查询模板
模板创建成功后，可以查询模板列表 或 模板详情，如下：
<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/template004.png)
<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/template007.png)

> 模板列表：支持选择指定模板快速「创建推送」、查看模板「详情」、选择指定模板快速「复用」产生新的模板、「删除」操作。


## 指定模板推送
### 通过 WebPortal 推送
在创建推送页面，可以选择模板推送，指定模板后，模板内容会自动填充到页面，如下：
<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/template005.png)
<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/template008.png)

### 通过 API 推送
API 推送时，指定「模板ID」相关参数即可，API 协议详情参考：[推送模板 API](https://docs.jiguang.cn/jpush/server/push/rest_api_v3_push_template)
<br />
「模板ID」通过极光webPortal页面查找，如下：
<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/template009.png)




