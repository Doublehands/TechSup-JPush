# 别名管理
## 别名查询

进入【极光控制台】-【消息推送】-【配置管理】-【别名管理】页面，输入别名/Registration ID，可以查询该别名/Registration ID 是否存在。<br />
![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16415486944323.png)
<br />​

点击详情可以查看该别名下的所有 Registration ID。<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16415487118028.png)

### Registration ID 获取方法

客户端初始化 JPush 成功后，JPush 服务端会分配一个 Registration ID，作为此设备的标识（同一个手机不同 App 的 Registration ID 是不同的），因此排查时需要获取 Registration ID 定位问题，获取方法：[Android](/jpush/client/Android/android_api#获取-registrationid-api)、[iOS](/jpush/client/iOS/ios_api#获取-registrationid)。

## 别名绑定

若查询当前 Registration ID 没有绑定该别名，需要你重新绑定别名后再推送。

### 添加别名

若需要新增别名，点击“添加别名”，填写别名和 Registration ID 即可添加绑定关系。<br />
![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16425729900490.jpg)
<br />

### 添加 Registration ID

若该别名需要绑定新的设备，点击 “RID 绑定”，填写需要绑定设备的 Registration ID 即可添加绑定关系。<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16415489032573.png)
<br />

## 别名删除

若需要删除别名，点击“删除”操作，该别名以及别名和应用所有设备的绑定关系均被删除。<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16415489214525.png)

## 别名解绑

若需要删除别名下的部分设备，可以进入别名详情页面，点击“解绑”即可删除别名与该设备的的绑定关系。<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16415489340292.png)
