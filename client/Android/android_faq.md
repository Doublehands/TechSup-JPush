# Android SDK FAQ

## Will JiGuang Push Android SDK automatically initialize the service for data collection?

+ If developers are using JCore Android SDK v2.3.0 and above, there will be no automatic initialization logic, and data collection will not occur before the service is initialized;
+ If developers actively call the SDK's init method or other methods with context parameters, SDK initialization will occur;
+ Considering APP compliance, developers must call the initialization interface to use JiGuang services only after APP users agree to the privacy policy;
+ For APP privacy policy recommendations and instructions, please refer to [How to Draft a Compliant Privacy Policy](/compliance_guide/app_compliance_guide/app_compliance_guide1).


## How to Handle Auto-start Compliance Issues Caused by PluginXiaomiPlatformsReceiver Broadcast?

> PluginXiaomiPlatformsReceiver is a broadcast component required by Xiaomi Push SDK configuration. In compliance testing, some devices may be determined to have compliance issues due to auto-start behavior triggered by this component. If you encounter such situations, it is recommended to confirm and handle from the following aspects:

+ Confirm if SDK is the Latest Version
    + Please ensure that your integrated JiGuang Push SDK is the latest version. JiGuang synchronizes and adapts to Xiaomi vendor SDK with each update, and using the latest version can effectively avoid known compliance issues.
+ Confirm the Xiaomi Service Framework Version of the Testing Device
    + It is recommended to check whether the device used for testing has installed and upgraded to Xiaomi Service Framework 7.4.9 and above. This version has compliance optimization for auto-start behavior on the Xiaomi side, which can effectively reduce the risk of false positives. If lower than this version, please upgrade before conducting compliance testing.
    + View and upgrade path as follows:
        + Open "Settings" → Enter "Application Settings" → Click "Application Management" → Enter "Xiaomi Service Framework" in the top search box, click to enter the application details page to upgrade or confirm the version.



## Why Can't the Application Receive Push Messages (Android)?

+ Confirm that the appKey (generated on the Portal) has been correctly written to Androidmanifest.xml
+ Confirm that the test phone (or emulator) has successfully connected to the network
+ Confirm that the client has "Login succeed" log



## Log: Java.lang.UnsatisfiedLinkError

```
E/art: No implementation found for int cn.jiguang.service.Protocol.GetSdkVersion() (tried Java_cn_jiguang_service_Protocol_GetSdkVersion and Java_cn_jiguang_service_Protocol_GetSdkVersion__)
E/JIGUANG-JCore: [JCoreGlobal] Get sdk version fail![获取sdk版本失败!]
W/System.err: java.lang.UnsatisfiedLinkError: No implementation found for int cn.jiguang.service.Protocol.GetSdkVersion() (tried Java_cn_jiguang_service_Protocol_GetSdkVersion and Java_cn_jiguang_service_Protocol_GetSdkVersion__)
W/System.err:     at cn.jiguang.service.Protocol.GetSdkVersion(Native Method)
W/System.err:     at cn.jiguang.d.a.a(Unknown Source)
W/System.err:     at cn.jiguang.d.a.d(Unknown Source)
W/System.err:     at cn.jiguang.d.a.b(Unknown Source)
W/System.err:     at cn.jiguang.api.JCoreInterface.init(Unknown Source)
W/System.err:     at cn.jiguang.d.d.j.b(Unknown Source)
W/System.err:     at cn.jiguang.api.JCoreInterface.triggerSceneCheck(Unknown Source)
W/System.err:     at cn.jiguang.a.a.d.a.onActivityStarted(Unknown Source)
E/JIGUANG-JCore: [JCoreGlobal] JCore .so file do not match JCore .jar file in the project, Failed to init JCore
W/JIGUANG-JCore: [JCoreInterface] JCore init failed
```
<br />
This error is due to not correctly loading the libjcore.so file. Please check if libjcore.so is in the correct location (libs–>armeabi–>libjcore.so)

When migrating JPush SDK to Android Studio, you need to add the .so file to be packaged into the APK's lib folder. You can edit the build.gradle script to customize the *.so directory. Refer to the Demo:

![jpush_android_so](https://img.jiguang.cn/docs/2021/jpush/client/image/dictionary_path1.png)
<br />

## Log: The permission should be defined


```
E/JIGUANG-JCore: [AndroidUtil] The permissoin is required - com.jpush.test.permission.JPUSH_MESSAGE
E/JIGUANG-JCore: [AndroidUtil] The permission should be defined - com.jpush.test.permission.JPUSH_MESSAGE
W/JIGUANG-JCore: [JCoreInterface] JCore init failed
```

This error is due to not correctly defining the permission. Please add the permission:

```
    <permission
        android:name="Your application package name.permission.JPUSH_MESSAGE"
        android:protectionLevel="signature" />
  
    <uses-permission android:name="Your application package name.permission.JPUSH_MESSAGE" />
```

<br />

## How to Obfuscate Code While Ignoring jpush-sdk-release.jar

+ Please download version 4.x and above of [proguard.jar](http://sourceforge.net/projects/proguard/files/proguard/), and replace your Android SDK "tools\proguard\lib\proguard.jar"

+ If using Eclipse or Android Studio as your development tool, configure proguard-android.txt in the project's project.properties, and configure in proguard-android.txt:

		-dontoptimize
		-dontpreverify

		-dontwarn cn.jpush.**
		-keep class cn.jpush.** { *; }

+ Please use SDK1.3.X and later versions

+ Version v2.0.5 and above introduced protobuf, so add the following configuration to exclude obfuscation based on the above:


		#==================gson==========================
		-dontwarn com.google.**
		-keep class com.google.gson.** {*;}

		#==================protobuf======================
		-dontwarn com.google.**
		-keep class com.google.protobuf.** {*;}

<br />

## Push Was Successful, Why Can't Some Clients Receive Push?

Please check the phones that cannot receive notifications:

+ Please check the log in logcat to determine if the client's jpush is integrated successfully and if there are network issues
+ Please check the log or use the isPushStopped interface to check if stoppush was called
+ Check if "Allow Push Time" is set in the phone's JPush advanced settings
+ Check if "Show Notification" is checked in the phone's applications

<br />


## Third-party Systems Cannot Receive Push Messages

Due to third-party ROM management software requiring manual user operation

+ Xiaomi【 MIUI 】
	+ Auto-start Management: Need to add the application to the 【Auto-start Management】 list, otherwise the process cannot start after killing the process or restarting the phone
	+ Notification Bar Settings: Applications default to showing notification bar notifications, if closed, no notification will be prompted when received
	+ Network Assistant: Can manually prohibit installed third-party programs from accessing 2G/3G and WIFI networks and set whether newly installed programs are allowed to access 2G/3G and WIFI networks
	+ MIUI 7 Hidden Mode: Allows applications to perform custom configuration mode, applications can stay connected in the background, otherwise when the application enters the background, the application cannot receive messages normally. 【Settings】 under Battery and Performance 【Hidden Mode】

+ Huawei【 Emotion 】
	+ Auto-start Management: Need to add the application to the 【Auto-start Management】 list, otherwise the process will not start after killing the process or restarting the phone, can only manually start the application
	+ Background Application Protection: Need to manually add the application to this list, otherwise the device will automatically kill the application process after entering sleep, can only restore operation by manually starting the application
	+ Notification Management: Application status has three types: Prompt, Allow, Prohibit. Prohibiting the application will result in no notification bar reminders

+ Meizu【 Flyme 】
	+ Auto-start Management: Need to add the application to the 【Auto-start Management】 list, otherwise the process cannot start after killing the process or restarting the phone
	+ Notification Bar Push: Closing application notifications will result in no display when messages are received
	+ Power Saving Management: Set power saving mode in the Security Center, allow the application to remain allowed during standby in 【Standby Power Consumption Management】, otherwise when the phone sleeps or the application is idle for a while, messages cannot be received normally.

+ VIVO【 Funtouch OS 】
	+ One-click Memory Cleanup: Need to add the application to the 【Whitelist】 list, otherwise the system's built-in "one-click acceleration" will kill the process
	+ Auto-start Management: Need to add the application to the 【Auto-start Management】 list in "i Manager", otherwise the process will not auto-start after restarting the phone. But if forcefully manually killing the process, even if added to this list, subsequent processes cannot auto-start.

+ OPPO【 ColorOS 】
	+ Frozen Application Management: Need to add the application to the pure background, otherwise messages cannot be received timely when the screen is locked
	+ Auto-start Management: While adding the application to the 【Auto-start Management】 list, also need to go to Settings-Applications-Running to lock the application process, otherwise the process will not start after killing the process or booting, can only manually start the application
+ Samsung
	+ One-click Memory Optimization: Need to add the application to the 【Whitelist】 list, otherwise the application process will be killed after system memory optimization


<br />


## How to Resolve SDK Conflicts with Other Third-party Push SDKs?
> This method only applies to manual integration.

If the App also integrates other third-party push SDKs, such as Getui, Umeng Push, etc., you need to perform the following steps:

**Xiaomi Vendor Channel:**<br/>
1. You can replace this JiGuang built-in Receiver with your own defined Receiver (such as: MyXmPushReceiver).<br/>
2. This Receiver must inherit from Xiaomi's com.xiaomi.mipush.sdk.PushMessageReceiver.<br/>
3. And in each callback method, callback to JiGuang's PluginXiaomiPlatformsReceiver.

```
public class MyXmPushReceiver extends PushMessageReceiver {

    final PluginXiaomiPlatformsReceiver receiver = new PluginXiaomiPlatformsReceiver();

    @Override
    public void onReceivePassThroughMessage(final Context context, final MiPushMessage message) {
        receiver.onReceivePassThroughMessage(context, message);
    }

    @Override
    public void onNotificationMessageClicked(Context context, MiPushMessage message) {
        receiver.onNotificationMessageClicked(context, message);
    }

    @Override
    public void onNotificationMessageArrived(Context context, MiPushMessage message) {
        receiver.onNotificationMessageArrived(context, message);
    }

    @Override
    public void onCommandResult(Context context, MiPushCommandMessage message) {
        receiver.onCommandResult(context, message);
    }

    @Override
    public void onReceiveRegisterResult(Context context, MiPushCommandMessage message) {
        receiver.onReceiveRegisterResult(context, message);
    }
}
```


**Huawei Vendor Channel:** <br/>
1. You can replace this JiGuang built-in Service with your own defined Service (such as: MyHwPushService).<br/>
2. Create Service inheriting from Huawei's com.huawei.hms.push.HmsMessageService.<br/>
3. In each callback method, callback to JiGuang's PluginHuaweiPlatformsService.

```
public class MyHwPushService extends HmsMessageService {

    final PluginHuaweiPlatformsService service = new PluginHuaweiPlatformsService();

    @Override
    public void onNewToken(String s) {
        service.onNewToken(s);
    }

    @Override
    public void onMessageReceived(RemoteMessage remoteMessage) {
        service.onMessageReceived(remoteMessage);
    }

    @Override
    public void onMessageSent(String s) {
        service.onMessageSent(s);
    }

    @Override
    public void onSendError(String s, Exception e) {
        service.onSendError(s,e);
    }

    @Override
    public void onDeletedMessages() {
        service.onDeletedMessages();
    }
}
```

**Meizu Vendor Channel:** <br/>
1. You can replace this JiGuang built-in Receiver with your own defined Receiver (such as: MyMZPushReceiver).<br/>
2. Create Receiver must inherit from Meizu's com.meizu.cloud.pushsdk.MzPushMessageReceiver.<br/>
3. Each callback method callbacks to JiGuang's PluginMeizuPlatformsReceiver.

```
public class MyMZPushReceiver extends MzPushMessageReceiver {

    final PluginMeizuPlatformsReceiver receiver = new PluginMeizuPlatformsReceiver();

    @Override
    public void onReceive(Context context, Intent intent) {
        receiver.onReceive(context, intent);
    }

    @Override
    public void onRegister(Context context, String s) {
        receiver.onRegister(context, s);
    }

    @Override
    public void onMessage(Context context, String s) {
        receiver.onMessage(context, s);
    }

    @Override
    public void onNotificationArrived(Context context, MzPushMessage mzPushMessage) {
        receiver.onNotificationArrived(context, mzPushMessage);
    }

    @Override
    public void onNotificationClicked(Context context, MzPushMessage mzPushMessage) {
        receiver.onNotificationClicked(context, mzPushMessage);
    }


    @Override
    public void onUnRegister(Context context, boolean b) {
        receiver.onUnRegister(context, b);
    }

    @Override
    public void onPushStatus(Context context, PushSwitchStatus pushSwitchStatus) {
        receiver.onPushStatus(context, pushSwitchStatus);
    }

    @Override
    public void onRegisterStatus(Context context, RegisterStatus registerStatus) {
        receiver.onRegisterStatus(context, registerStatus);
    }

    @Override
    public void onUnRegisterStatus(Context context, UnRegisterStatus unRegisterStatus) {
        receiver.onUnRegisterStatus(context, unRegisterStatus);
    }

    @Override
    public void onSubTagsStatus(Context context, SubTagsStatus subTagsStatus) {
        receiver.onSubTagsStatus(context, subTagsStatus);
    }

    @Override
    public void onSubAliasStatus(Context context, SubAliasStatus subAliasStatus) {
        receiver.onSubAliasStatus(context, subAliasStatus);
    }

    @Override
    public void onUpdateNotificationBuilder(PushNotificationBuilder pushNotificationBuilder) {
        receiver.onUpdateNotificationBuilder(pushNotificationBuilder);
    }
}
```

**VIVO Vendor Channel:**<br/>
1. You can replace this JiGuang built-in Receiver inherited from VIVO vendor with your own defined Receiver (such as: MyVivoPushReceiver).<br/>
2. This Receiver must inherit from VIVO's com.vivo.push.sdk.OpenClientPushMessageReceiver.<br/>
3. And in each callback method, callback to JiGuang's PluginVivoMessageReceiver.

```
public class MyVivoPushReceiver extends OpenClientPushMessageReceiver {

    final PluginVivoMessageReceiver receiver = new PluginVivoMessageReceiver();

    @Override
      public void onReceiveRegId(Context context, String regId) {
          receiver.onReceiveRegId(context, regId);
      }
}
```

**Honor Vendor Channel:**<br/>
1. You can replace this JiGuang built-in Service inherited from Honor vendor with your own defined Service (such as: MyHonorService).<br/>
2. This Service must inherit from Honor's com.hihonor.push.sdk.HonorMessageService.<br/>
3. And in each callback method, callback to JiGuang's JHonorService.

```
public class MyHonorService extends HonorMessageService {

    final JHonorService service = new JHonorService();

    
    @Override
    public void onMessageReceived(HonorPushDataMsg dataMessage) {
      service.onMessageReceived(dataMessage);
    }

    @Override
    public void onNewToken(String token) {
      service.onNewToken(token);
    }
}
```

**OPPO Vendor Channel:**<br/>
1. You can replace this JiGuang built-in Service inherited from OPPO vendor with your own defined Service (such as: MyOppoService).<br/>
2. This Service must inherit from OPPO's com.heytap.msp.push.service.CompatibleDataMessageCallbackService.<br/> <br/>



## Android 5.0 System Error: INSTALL_FAILED_DUPLICATE_PERMISSION

Related to the 5.0 multi-account system, one account installs an application, and other accounts will also automatically install this application; if one account uninstalls this application, other accounts are not affected (other accounts still have this application), so if you uninstall the application under an account and install a package with the same package name but inconsistent signature, the installation will fail.

Solution: Uninstall the applications installed on each account, then reinstall to solve this problem.

<br />

## AsyncTask Cannot Execute to onPostExecute() Method

This is a problem with old Android systems. The solution is as follows:

Add this to the onCreate method in application:

```
try {
            Class.forName("android.os.AsyncTask");
        } catch (ClassNotFoundException e) {
            e.printStackTrace();
        }
```

For details, please see the link: [https://code.google.com/p/android/issues/detail?id=20915](https://code.google.com/p/android/issues/detail?id=20915)


<br />

## Do Tag, Alias, Registration ID Need to Be Reset Every Time During Initialization? Will They Change?

+ Tag and alias can be set by referring to [Alias and Tag API](/jpush/client/Android/android_api#别名与标签-api). The interface before version 3.0.7 is an overwrite setting each time, not an incremental setting; starting from version 3.0.7, add, delete, modify, and query interfaces are provided for alias and tags. Once tag and alias are set successfully, unless canceled or overridden, they will not change. The correspondence between the set tag, alias and the client is saved on the JPush server. Currently, there is no interface to query this correspondence from the JPush server, so customers need to save the correspondence on the APP application server.

+ Registration ID is assigned by the JPush server when the client SDK successfully connects to the JPush server for the first time. You can get the Registration ID through the [Get RegistrationID](/jpush/client/Android/android_api#获取-registrationid-api) API to perform push. Registration ID corresponds to a client of an application, and Android registration ID generally will not change.

<br />

## How to Test Without a Sandbox API?

Just test directly with JPush API.

<br />

## Can JiGuang Push Be Used in Other Countries (Can JiGuang Push Be Used in Local Area Network)?

As long as you can connect to the JPush server. Method to determine if you can connect to the JPush server: ping api.jpush.cn 443

<br />

## Why Does Sending Push Prompt No Devices or API Returns 1011

![](https://img.jiguang.cn/docs/2021/jpush/client/image/none_target1.png)

This may have the following situations:

+ SDK is not integrated successfully. The client must have "Login succeed" log and obtain registration ID to indicate successful SDK integration.
+ Broadcast push has a 10-minute delay. Broadcast push immediately after the first device initialization will result in an error.
+ Setting alias or tag failed. Please pay attention to check the callback result of setting alias and tag. Starting from version 3.0.7, the new interface is asynchronous callback, and you need to configure a custom broadcast receiver in Androidmanifest. Refer to [Error Code Definition](/jpush/client/Android/android_code) to modify until a successful setting returns 0.
+ The Appkey configured on the client corresponding to the passed registration ID is inconsistent with the Appkey used for push.

<br />

## Can Open JiGuang Official Website `www.jiguang.cn`, But Cannot Open JiGuang Documentation, Prompts Cannot Find `docs.jiguang.cn`

+ Try a different browser
+ If it still doesn't work, execute the following commands to provide feedback and troubleshoot the issue
	+ ping docs.jiguang.cn
	+ nslookup docs.jiguang.cn
	+ telnet docs.jiguang.cn
	+ Check if your machine accessing other external websites is normal

<br />

## How is appkey Corresponding?

One Appkey only allows one package name to be configured. Appkey and package name uniquely determine an application in JiGuang.

<br />

## How Should JiGuang Push Be Set Up for Internal Network Use?

To use JiGuang Push on an internal network, the server needs to open the following port restrictions for JPush login registration and maintaining push long connections:

+ 19000
+ 3000-3020
+ 7000-7020
+ 8000-8020

<br />

