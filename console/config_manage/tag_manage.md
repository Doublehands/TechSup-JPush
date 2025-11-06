# 标签管理
## 标签查询

进入【极光控制台】-【消息推送】-【配置管理】-【标签管理】页面，输入标签/Registration ID，可以查询该标签/Registration ID 是否存在。<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16415495261963.png)

点击详情可以查看该标签下的所有 Registration ID。<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16415496146566.png)

### Registration ID 获取方法

客户端初始化 JPush 成功后，JPush 服务端会分配一个 Registration ID，作为此设备的标识（同一个手机不同 App 的 Registration ID 是不同的），因此排查时需要获取 Registration ID 定位问题，获取方法：[Android](/jpush/client/Android/android_api#获取-registrationid-api)、[iOS](/jpush/client/iOS/ios_api#获取-registrationid)。

## 标签绑定

若查询当前 Registration ID 没有绑定该标签，需要你重新绑定标签后再推送。

### 添加标签

若需要新增标签，点击“添加标签”，填写标签和 Registration ID/Alias（别名） 即可添加绑定关系。<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16415496290494.png)
<br />

### 添加 Registration ID

若该标签需要绑定新的设备，点击 “RID 绑定”，填写需要绑定设备的 Registration ID 即可添加绑定关系。<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16415496382118.png)

## 标签删除

若需要删除标签，点击“删除”操作，该标签以及标签和应用所有设备的绑定关系均被删除。<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16415496632104.png)

## 标签解绑

若需要删除标签下的部分设备，可以进入标签详情页面，点击“解绑”即可删除标签与该设备的的绑定关系。<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16415496740127.png)
