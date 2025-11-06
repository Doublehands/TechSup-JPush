# Push Template
Configure parameters needed for push in advance through web page to form a set of "parameter template". When developers use interface to push, only need to specify "Push Template ID", reducing development difficulty, saving server bandwidth costs.
WebPortal push can also directly specify template push.

## Usage Scenarios

a. System notifications such as orders, logistics, alerts. Push copy and notification properties are basically similar. At this time use "Push Template" function to achieve fully intelligent push, enhance push personalization, improve development and operational efficiency.<br />
b. As platform functions continue to iterate, when push API adds new function parameters, developers also do not need to make major modifications. Directly configure "Push Template" through web page to quickly use and adapt to new functions.

## Create Template
a. Only provided for VIP customers. Non-VIP customers need to upgrade service to use<br />
b. Maximum allows creating 100 templates (total quantity of all types of templates, including notification message templates, custom message templates)<br />
c. Page path:【JiGuang Console】-【Message Push】-【Management Tools】-【Push Template】.<br />

Non-VIP entering page effect as follows<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/template001.png)
<br />
VIP first time entering page effect as follows<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/template002.png)
<br />
Select create template on interface, entering page effect as follows. Fill in template content according to page requirements.
<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/template003.png)

> Title, content, notification click action, attachment fields all support using variables to pass. Convenient for dynamically adjusting copy, notification click jump page address, business extension fields and other content when pushing subsequently, as follows:
<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/template006.png)

## Query Template
After template is successfully created, can query template list or template details, as follows:
<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/template004.png)
<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/template007.png)

> Template list: Supports selecting specified template to quickly「Create Push」, view template「Details」, select specified template to quickly「Reuse」to produce new template,「Delete」operation.


## Specify Template Push
### Push Through WebPortal
On create push page, can select template push. After specifying template, template content will automatically fill into page, as follows:
<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/template005.png)
<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/template008.png)

### Push Through API
When pushing through API, specify「Template ID」related parameters. API protocol details refer to: [Push Template API](https://docs.jiguang.cn/jpush/server/push/rest_api_v3_push_template)
<br />
Find「Template ID」through JiGuang webPortal page, as follows:
<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/template009.png)




