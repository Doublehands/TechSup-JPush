# Push Plan
Efficiently manage multiple push tasks, in combination mode, accurately view overall effect, evaluate goal achievement.

## Usage Scenarios

When conducting various operational promotional activities (such as 618, Double 11 and other large-scale promotional activities), need to evaluate achievement effect of different activities. At this time can use「Push Plan」function. Message delivery volume, user click volume at a glance, conversion effect under control!


## Create Plan

### Create Through WebPortal
Page path:【JiGuang Console】-【Message Push】-【Management Tools】-【Push Plan】.<br />

Non-VIP entering page effect as follows<br />![](https://img.jiguang.cn/docs/2024/jpush/console/config_manage/assets/plan001.png)
<br />
VIP first time entering page, select create plan, page effect as follows. Fill in plan content according to page requirements.
<br />![](https://img.jiguang.cn/docs/2024/jpush/console/config_manage/assets/plan003.png)

### Create Through API
Push plan addition, modification, query and search, can refer to document【[Push Plan Management API](https://docs.jiguang.cn/jpush/server/push/rest_api_v3_push_plan)】.

## Query Plan
After plan is successfully created, can query plan list, as follows:
<br />![](https://img.jiguang.cn/docs/2024/jpush/console/config_manage/assets/plan004.png)

> Note: Supports selecting specified plan to quickly「Create Push」, query「Push Records」, query「Push Statistics」data,「Edit」plan description.


## Specify Plan Push
### Push Through WebPortal
On create push page, can select push plan, as follows:
<br />![](https://img.jiguang.cn/docs/2024/jpush/console/config_manage/assets/plan005.png)

### Push Through API
When pushing through API, specify「Plan Identifier」to push. Pass「Plan Identifier」value to options.business_operation_code field in Push API protocol. Specific field description refer to: [Create Push API](https://docs.jiguang.cn/jpush/server/push/rest_api_v3_push#options-optional-parameters)
<br />
Find「Plan Identifier」through JiGuang webPortal page, as follows:
<br />![](https://img.jiguang.cn/docs/2024/jpush/console/config_manage/assets/plan006.png)


## Usage Restrictions
+ Only provided for Push VIP customers. Non-Push VIP customers need to upgrade service to use<br />
+ Maximum允许creating 1000 plans<br />

