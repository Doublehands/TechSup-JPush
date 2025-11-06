# Alias Management
## Alias Query

Enter【JiGuang Console】-【Message Push】-【Configuration Management】-【Alias Management】page, input alias/Registration ID, can query whether this alias/Registration ID exists.<br />
![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16415486944323.png)
<br />​

Click details to view all Registration IDs under this alias.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16415487118028.png)

### Registration ID Acquisition Method

After client successfully initializes JPush, JPush server will assign a Registration ID as identifier for this device (Registration ID is different for different Apps on same phone). Therefore need to obtain Registration ID to locate problems when troubleshooting. Acquisition methods: [Android](/jpush/client/Android/android_api#get-registrationid-api), [iOS](/jpush/client/iOS/ios_api#get-registrationid).

## Alias Binding

If query shows current Registration ID is not bound to this alias, need to rebind alias before pushing.

### Add Alias

If need to add new alias, click "Add Alias", fill in alias and Registration ID to add binding relationship.<br />
![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16425729900490.jpg)
<br />

### Add Registration ID

If this alias needs to bind new device, click "RID Binding", fill in Registration ID of device to bind to add binding relationship.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16415489032573.png)
<br />

## Alias Deletion

If need to delete alias, click "Delete" operation, this alias and binding relationships between alias and all devices of application will be deleted.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16415489214525.png)

## Alias Unbinding

If need to delete some devices under alias, can enter alias details page, click "Unbind" to delete binding relationship between alias and this device.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16415489340292.png)
