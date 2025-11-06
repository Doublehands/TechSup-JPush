# Tag Management
## Tag Query

Enter【JiGuang Console】-【Message Push】-【Configuration Management】-【Tag Management】page, input tag/Registration ID, can query whether this tag/Registration ID exists.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16415495261963.png)

Click details to view all Registration IDs under this tag.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16415496146566.png)

### Registration ID Acquisition Method

After client successfully initializes JPush, JPush server will assign a Registration ID as identifier for this device (Registration ID is different for different Apps on same phone). Therefore need to obtain Registration ID to locate problems when troubleshooting. Acquisition methods: [Android](/jpush/client/Android/android_api#get-registrationid-api), [iOS](/jpush/client/iOS/ios_api#get-registrationid).

## Tag Binding

If query shows current Registration ID is not bound to this tag, need to rebind tag before pushing.

### Add Tag

If need to add new tag, click "Add Tag", fill in tag and Registration ID/Alias to add binding relationship.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16415496290494.png)
<br />

### Add Registration ID

If this tag needs to bind new device, click "RID Binding", fill in Registration ID of device to bind to add binding relationship.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16415496382118.png)

## Tag Deletion

If need to delete tag, click "Delete" operation, this tag and binding relationships between tag and all devices of application will be deleted.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16415496632104.png)

## Tag Unbinding

If need to delete some devices under tag, can enter tag details page, click "Unbind" to delete binding relationship between tag and this device.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16415496740127.png)
