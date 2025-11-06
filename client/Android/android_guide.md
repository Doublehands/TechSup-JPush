# Android SDK Integration Guide

## Usage Tips

This document is the standard integration guide for JPush Android SDK. It is intended to guide the usage of the SDK, assuming readers are already familiar with basic usage of IDEs (Eclipse or Android Studio) and have a certain foundation in Android programming.

This guide is applicable to JPush Android SDK version 3.0.0 and later.

- [Complete Demo Experience in 3 Minutes (Android)](/jpush/quickstart/3m_demo): If you want to quickly test and experience JiGuang Push, please refer to this document to run the demo in a few minutes.
- The JiGuang Push [Documentation Website](http://docs.jiguang.cn/) contains all guides, APIs, tutorials, and documentation related to JiGuang Push, including updated versions of this document that will be published promptly.
- If you are viewing this document but have not downloaded the Android SDK yet, please visit [Assemble SDK Services](/jpush/client/Android/android_guide#assemble-services-integration-steps) to download.

## Product Feature Description

JiGuang Push (JPush) is an end-to-end push service that enables server-side messages to be pushed to end-user mobile phones in a timely manner, allowing developers to actively maintain connections with users, thereby increasing user activity and improving app retention rates. JiGuang Push client supports both Android and iOS platforms.

This Android SDK facilitates developers to quickly add push functionality to Android apps based on JPush.

### Main Functions

- Maintains a long connection with the server to enable instant push message delivery to clients
- Receives notifications and custom messages and passes relevant information to the developer's app

### Main Features

- Client connection maintenance uses minimal resources and low power consumption
- Rich SDK interfaces for customizable notification bar prompt styles
- Large-capacity, stable servers

### Android System Versions Supported by SDK

- Currently, the SDK only supports Android 2.3 or higher phone systems
- Rich media information stream functionality requires Android 3.0 or higher

## mavenCentral Automatic Integration (Recommended)

Developers using mavenCentral automatic integration do not need to add jar and so files to the project, as mavenCentral will automatically handle dependencies; no need to add any JPush SDK-related configurations in AndroidManifest.xml, as mavenCentral will automatically import them.

> If you need to process received messages or use the new alias and tag interfaces supported in version 3.0.7, you still need to manually configure custom broadcast receivers in AndroidManifest. Please refer to the AndroidManifest.xml sample file in the SDK compressed package.

### Modify Component Properties

If developers need to modify component properties, they can define components with the same name in the local AndroidManifest and configure the desired properties, then use xmlns:tools to control local components to override components on mavenCentral. Example:

```
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.android.tests.flavorlib.app"
    xmlns:tools="http://schemas.android.com/tools">

    <application
        android:icon="@drawable/icon"
        android:name="com.example.jpushdemo.ExampleApplication"
        android:label="@string/app_name" >

  </application>

</manifest>

```

### Configure mavenCentral Support

Confirm that mavenCentral support is configured in the main gradle file of the Android Studio project root directory. (Newly created projects support this by default)

```
buildscript {
    repositories {
        mavenCentral()
    }
    ......
}

allprojects {
    repositories {
        mavenCentral()
    }
}
```

### Configure Dependencies and Replace Variables

Add dependencies and AndroidManifest replacement variables in the module's gradle file.

```
android {
    ......
    defaultConfig {
    applicationId "com.xxx.xxx" //Package name registered on JPush.
    ......

    ndk {
        //Select the .so library for corresponding CPU types to add.
        abiFilters 'armeabi', 'armeabi-v7a', 'arm64-v8a'
        // Can also add 'x86', 'x86_64', 'mips', 'mips64'
    }

    manifestPlaceholders = [
        JPUSH_PKGNAME : applicationId,
        JPUSH_APPKEY : "Your Appkey ", //Appkey corresponding to the package name registered on JPush.
        JPUSH_CHANNEL : "developer-default", //Fill in default value for now.
    ]
    ......
}
......
}

dependencies {
......

implementation 'cn.jiguang.sdk:jpush:5.8.0'        // Required, using JPush 5.8.0 version as example, note: version 5.0.0 and above can automatically pull JCore package without separate configuration
implementation 'cn.jiguang.sdk:joperate:2.0.2'     // Optional, after integrating JiGuang Analytics SDK, supports behavior-triggered push messages, push conversion rate statistics, user behavior analysis, and user tags

}

```
> For more features and APIs of JiGuang Analytics SDK, please refer to [JiGuang Analytics SDK Integration Guide](https://docs.jiguang.cn/public_service/client/Android/sdk_guide)

- If you need to use a specific version of JCore, you can use the following command to no longer automatically pull the latest version of jcore:
```
implementation ('cn.jiguang.sdk:jpush:5.8.0'){
       exclude group: 'cn.jiguang.sdk', module: 'jcore'   //No longer use the automatically pulled latest version of JCore
}
implementation 'cn.jiguang.sdk:jcore:5.x.x'               //Use specified JCore version
```

- When using JPush ≥ 5.0.0 and JCore < 4.2.0, you need to add the following configuration in the manifest file:

```
<provider tools:node="remove"
            android:exported="false"
            android:authorities="${applicationId}.jiguang.InitProvider"
            android:name="cn.jpush.android.service.InitProvider"></provider>
```

- If using JPush < 5.0.0 version, you need to configure JCore dependency:

```
implementation 'cn.jiguang.sdk:jpush:4.x.x'
implementation 'cn.jiguang.sdk:jcore:4.x.x'

```

  
### Google Play Version

**If you want to use the Google Play version, you need to select the Google Play version SDK when automatically integrating**
- Starting from version 5.0.0, JCore package can be automatically pulled without separate configuration, configured as follows:<br/>


```
dependencies {
......

implementation 'cn.jiguang.sdk:jpush-google:5.8.0'  // Using JPush 5.8.0 Google Play version as example

}

```

- If you want to remove JPush's automatic dependency on JCore, you can use the following method:

```

implementation ('cn.jiguang.sdk:jpush-google:5.8.0'){
       exclude group: 'cn.jiguang.sdk', module: 'jcore-google'//Will automatically remove JCore
}
```

- **Note**: When using JPush 5.0.0 and above, if users remove JPush's automatic JCore dependency and use their own JCore dependency version when JCore version < 4.2.0, you need to add the following configuration in the manifest file:

```
<provider tools:node="remove"
            android:exported="false"
            android:authorities="${applicationId}.jiguang.InitProvider"
            android:name="cn.jpush.android.service.InitProvider"></provider>
```

- If using JPush 5.0.0 and below, you need to configure JCore dependency:

```
implementation 'cn.jiguang.sdk:jpush-google:4.x.x'
implementation 'cn.jiguang.sdk:jcore-google:4.x.x'

```

### Configure Service

If you are using JCore version 2.0.0 or above, you need to additionally configure a Service in Androidmanifest to obtain more stable support on more phone platforms. Example below. (JCore1.x versions do not need this)

```
 <!-- Since JCore2.0.0 Required SDK core function-->
 <!-- Can configure android:process parameter to put Service in other processes; android:enabled attribute cannot be false -->
 <!-- This is a custom Service that must inherit JiGuang's JCommonService to keep push channels more stable on more phone platforms -->
 <service android:name="xx.xx.XService"
         android:enabled="true"
         android:exported="false"
         android:process=":pushcore">
         <intent-filter>
             <action android:name="cn.jiguang.user.service.action" />
         </intent-filter>
 </service>

```



### Configure Receiver



Starting from JPush 3.0.7, you need to configure a broadcast that inherits JPushMessageReceiver. The original MyReceiver can now be deprecated. Example below.

```
 <!-- Required since 3.0.7 -->
 <!-- The new tag/alias interface result return requires developers to configure a custom broadcast -->
 <!-- Starting from 3.3.0, all events will be called back through this class -->
 <!-- This broadcast must inherit JPush's JPushMessageReceiver class and add an Intent-Filter as shown below -->
 <receiver
       android:name="Custom Receiver"
       android:enabled="true"
       android:exported="false" >
       <intent-filter>
            <!-- Starting from JPush v5.4.0 version, please pay special attention to RECEIVER_MESSAGE writing format, if configured incorrectly, callback class cannot be found -->
            <action android:name="cn.jpush.android.intent.RECEIVER_MESSAGE" />
            <category android:name="Your application package name" />
       </intent-filter>
 </receiver>
```
***Note***: SDK callback method explanation 
* SDK version: 3.0.7<= x < 5.2.0 and 5.4.0 and above use receiver method
* SDK version: 5.2.0<= x <=5.3.1 use service method

***Note***: If after adding the above abiFilter configuration, Android Studio displays the following message:

```
NDK integration is deprecated in the current plugin. Consider trying the new experimental plugin
```

Then add the following in the gradle.properties file in the project root directory:

    android.useDeprecatedNdk=true

***Note***: When using NDK r17, Android Studio may display the following message:

```
A problem occurred starting process 'command
'/Users/xxx/Library/Android/sdk/ndk-bundle/toolchains/mips64el-linux-android-4.9/prebuilt
/darwin-x86_64/bin/mips64el-linux-android-strip"

System cannot find specified file
```

This is because NDK r17 and later no longer support the mips platform. Adding the following configuration in build.gradle can solve this:

```
android {

    defaultConfig {
        .....
    }

    packagingOptions {
        doNotStrip '*/mips/*.so'
        doNotStrip '*/mips64/*.so'
    }
}
```

> If there is no res/drawable-xxxx/jpush_notification_icon resource, the application icon will be used as the notification icon by default. On Android 5.0+ systems, using the application icon as statusbar icon may display abnormally. Users can define an icon without shadows and gradients to replace this file, but do not change the file name.



## Configuration and Code Description

### Required Permissions Description

<div class="table-d" align="center" >
  <table border="1" width = "100%">
    <tr  bgcolor="#D3D3D3" >
      <th >Permission</th>
      <th >Purpose</th>
    </tr>
    <tr >
      <td>You Package.permission.JPUSH_MESSAGE</td>
      <td>Officially defined permission that allows the application to receive broadcast messages sent by JPush internal code.</td>
    </tr>
    <tr >
      <td>INTERNET</td>
      <td>Allows the application to access the network.</td>
    </tr>
    <tr >
      <td>ACCESS_NETWORK_STATE</td>
      <td>Allows the application to get network information status, such as whether the current network connection is valid.</td>
    </tr>
  </table>
</div>

### ProGuard for Integrating JPush Android SDK

- Please download proguard.jar version 4.x and above from [proguard.jar](http://sourceforge.net/projects/proguard/files/proguard/) and replace your Android SDK's "tools\proguard\lib\proguard.jar"

- Please add the following configuration to your project's ProGuard file:

```
    -dontoptimize
    -dontpreverify

    -dontwarn cn.jpush.**
    -keep class cn.jpush.** { *; }
    -keep class * extends cn.jpush.android.service.JPushMessageReceiver { *; }

    -dontwarn cn.jiguang.**
    -keep class cn.jiguang.** { *; }
```

- Versions 2.0.5 ~ 2.1.7 introduced gson and protobuf, add exclusion from obfuscation configuration. (Version 2.1.8 does not need this)

```
        #==================gson && protobuf==========================
        -dontwarn com.google.**
        -keep class com.google.gson.** {*;}
        -keep class com.google.protobuf.** {*;}
```

### About Resource Obfuscation
JiGuang SDK resources cannot be obfuscated. If you have resource obfuscation, you need to add the following whitelist:

```
andResGuard {
   ...
    whiteList = [
        "R.xml.jpush*",
        "R.drawable.jpush*",
        "R.layout.jpush*",
        "R.layout.push*",
        "R.string.jg*",
        "R.style.MyDialogStyle",
        "R.style.JPushTheme"
    ]
    ...
}
```

### Add Code

The API interfaces provided by JPush SDK are mainly concentrated in the cn.jpush.android.api.JPushInterface class.

#### Basic APIs

- init API to initialize SDK and start push service

>**Special Note:** <br/>1. Considering APP online compliance, developers must call this interface to enable push business functions and use JiGuang services only after APP users have agreed to the privacy policy and developers have determined to start providing push services to App users.<br/>2. For APP privacy policy recommendations and instructions, please refer to [JPush SDK Compliance Guide](/jpush/client/jghgzy_a_i_h).

```
public static void init(Context context, JPushConfig config);
```

- setDebugMode Set debug mode

Note: This interface needs to be called before the init interface to avoid some logs not being printed. In multi-process situations, it is recommended to call in onCreate of custom Application.

    // You can enable debug mode in developing state. You should close debug mode when release.
    public static void setDebugMode(boolean debugEnalbed)

#### Add Statistics Code

- Reference document: [Statistics Analysis API](/jpush/client/Android/android_api#statistics-analysis-api)

#### Call Sample Code (Refer to example project)

- init only needs to be called once when the application starts.

- The following code defines a custom Application class for this application. It needs to be configured in AndoridManifest.xml. Please refer to the AndroidManifest.xml fragment above or the example project.

```java
public class ExampleApplication extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
        JPushInterface.setDebugMode(true);

      // Adjustment point 1: Add setAuth call before calling code to enable push business functionality
      boolean isPrivacyReady; // app assigns value based on whether privacy authorization has been obtained via popup
      if(!isPrivacyReady){
        // For JCore versions before 5.0.4, need to explicitly set false
        if (JCoreInterface.getJCoreSDKVersionInt() < 504) { // Version 5.0.4 corresponds to 504
          JCollectionAuth.setAuth(context, false);
        }
        // All versions should not initialize SDK when not authorized
        return;
      }
      JPushInterface.init();


      // Adjustment point 2: After App user agrees to privacy policy authorization and developer determines to start push service, call
      // JCore 5.0.4+ will automatically handle authorization status, no need to explicitly set true
      JCollectionAuth.setAuth(context, true);
      
    }
}
```

### Test Confirmation

- Confirm that all required permissions have been added. If required permissions are not added, the log will display an error.
- Confirm that the AppKey (generated on the Portal) has been correctly written into Androidmanifest.xml.
- Confirm that the init(context) interface was called when the program started
- Confirm that the test phone (or emulator) is successfully connected to the network
  + After the client calls init, if everything is normal, there should be successful login log information soon
- Start the application and send custom messages or notification bar alerts to the application on the Portal. For details, please refer to [Create Push](/jpush/console/creat_push_detail).
- Within a few seconds, the client should receive the pushed notification or custom message. If the SDK is working properly, the log information will be as follows:

```
[JPushInterface] action:init
.......
[ConnectingHelper] Login succeed
```

As shown in the figure, client startup is divided into 4 steps:

- Check metadata appKey and channel, if they do not exist, startup fails
- Initialize JPush SDK, check the validity of JNI and other library files, if library files are invalid, startup fails
- Check Androidmanifest.xml, if any Required permissions do not exist, startup fails
- Connect to server to login, if there are network issues, login fails, or if there are issues in the previous three steps, JPush SDK will not start

## Advanced Features

### Interaction Suggestions for Obtaining Registration ID

Since all forms of push by JiGuang Push are ultimately converted to pushing to Registration ID, you need to provide the Registration ID when troubleshooting customer issues. To facilitate online customers in accurately providing information and reducing communication costs, we recommend that after completing SDK integration, you display the customer's Registration ID in UI areas that are not frequently used in the app, such as [About], [Feedback], [My], etc.

Sample code:

```
JPushInterface.getRegistrationID(getContext());
```

Effect shown in the figure:

![](https://img.jiguang.cn/docs/2021/jpush/client/image/android_getrid.png)

#### Other Features

Please refer to:

[API: Android](android_api)

## Other Integration Methods
### Assemble Services Integration Method

The package assembly service is an encapsulation service for manual SDK integration. By combining the SDK into a separate jiguang module, common configuration business of manual integration is hidden, and developers only need to focus on their own personalized configuration, reducing integration steps and improving developer integration efficiency.

If you need to use the Jpush package assembly service, please check the JPush service on the package assembly service interface and [Assemble SDK](https://www.jiguang.cn/sdk-download?platform=android&service=push).
![jpush_android_3m](https://img.jiguang.cn/docs/2021/jpush/client/image/configuration.png)

#### jiguang_sdk.zip Integration Package Contents Description

- jiguang

  - JIGUANG SDK combined package
  - JPush jar package, resource files, etc. are already dependent in this package, no need to manually copy dependencies

- jiguang-demo
  - JIGUANG SDK combined package integration demo.
  - A complete Android project that demonstrates basic usage of the package assembly service and can be used as reference.
  - Automatically combined and built based on the services you checked, preset configurations will be embedded in the demo simultaneously

#### Import JIGUANG SDK

Import the SDK as a module into the project via AS

Import steps: AndroidStudio -> File -> New -> Import Module -> Select jiguang to import

#### Configure JIGUANG SDK

settings.gradle configuration add:

```
include  ':jiguang'
```

Add SDK dependency in application gradle

```
android {
    ......
    defaultConfig {
        applicationId "com.xxx.xxx" //Package name registered on JPush.
        ......

        manifestPlaceholders = [
            JPUSH_PKGNAME : applicationId,
            JPUSH_APPKEY : "Your Appkey ", //Appkey corresponding to package name registered on JPush.
            JPUSH_CHANNEL : "developer-default", //Fill in default value for now.
        ]
        ......
    }
    ......
}

dependencies {
    ......

    implementation project(':jiguang')
    ......
}
```

Configure in application Androidmanifest

```
<!-- Since JCore2.0.0 Required SDK core function-->
<!-- Can configure android:process parameter to put Service in other processes; android:enabled attribute cannot be false -->
<!-- This is a custom Service that must inherit JiGuang's JCommonService to keep push channels more stable on more phone platforms -->
<service android:name="xx.xx.XService"
        android:enabled="true"
        android:exported="false"
        android:process=":pushcore">
        <intent-filter>
            <action android:name="cn.jiguang.user.service.action" />
        </intent-filter>
</service>

 <!-- Required since 3.0.7 -->
 <!-- The new tag/alias interface result return requires developers to configure a custom broadcast -->
 <!-- Starting from 3.3.0, all events will be called back through this class -->
 <!-- This broadcast must inherit JPush's JPushMessageReceiver class and add an Intent-Filter as shown below -->
 <receiver
       android:name="Custom Receiver"
       android:enabled="true"
       android:exported="false" >
       <intent-filter>
            <action android:name="cn.jpush.android.intent.RECEIVER_MESSAGE" />
            <category android:name="Your application package name" />
       </intent-filter>
 </receiver>
```

### Manual Integration Method

Manual integration package download link: [Download Now](https://www.jiguang.cn/sdk-download?platform=android&service=push)

#### jpush-android-3.x.x-release.zip Integration Package Contents

- AndroidManifest.xml
  - Reference configuration file for client SDK embedding
- libs/jcore-android.x.x.x.jar
  - JiGuang Developer Services core package.
- libs/jpush-android-3.x.y.jar
  - JPush SDK development package.
- libs/(cpu-type)/libjcore1xx.so
  - Native development packages for various CPU types.
- res
  - Resource files that must be added for SDK integration
- example
  - A complete Android project that demonstrates basic usage of JPush SDK and can be used as reference.

#### SDK File Migration

- Unzip the jpush-android--3.x.x-release.zip integration package.
- Copy libs/jcore-android-x.x.x.jar to the project's libs/ directory.
- Copy libs/jpush-android-3.x.x.jar to the project's libs/ directory.
- Copy libs/(cpu-type)/libjcore1xy.so to your project's directory for storing corresponding CPU type files.
- Copy resource files from drawable-hdpi, layout, values folders in res/ to your project's res/ corresponding directories with the same name.

**Note 1**: If there is no res/drawable-xxxx/jpush_notification_icon resource, the application icon will be used as the notification icon by default. On Android 5.0+ systems, using the application icon as statusbar icon may display abnormally. Users can define an icon without shadows and gradients to replace this file, but do not change the file name.

**Note 2**: For developers using Android Studio, if using jniLibs folder to import so files, just copy all CPU type folders in; if adding so files in the module's libs folder, note to add the following configuration in the module's gradle configuration:

    android {
        ......
        sourceSets {
            main {
                jniLibs.srcDirs = ['libs']
                ......
            }
            ......
        }
        ......
    }

#### Configure AndroidManifest.xml

Configure the application project's AndroidManifest.xml according to the AndroidManifest.xml sample file in the SDK compressed package.

Main steps:

- Copy parts annotated as "Required"
- Replace parts marked as "Your application package name" with current application's package name
- Replace parts marked as "Your application Appkey" with the Appkey from application information after creating the application on the Portal, for example: 9fed5bcb7b9b87413678c407

> Note:
>
> If using Android Studio, you can reference the applicationId value in AndroidManifest, configured in the defaultConfig node in build.gradle configuration, such as:

```
defaultConfig {
    applicationId "cn.jpush.example" //Your application package name
......
}
```

> Use ${applicationId} in AndroidManifest to reference the package name defined in gradle

**AndroidManifest Example**

```
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="Your application package name"
    android:versionCode="316"
    android:versionName="3.1.6"
    >
    <uses-sdk android:minSdkVersion="9" android:targetSdkVersion="23" />

    <!-- Required -->
    <permission
        android:name="Your application package name.permission.JPUSH_MESSAGE"
        android:protectionLevel="signature" />
    <uses-permission android:name="Your application package name.permission.JPUSH_MESSAGE" />
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
	<!-- Adapt to Android13, required permission for notifications to pop up-->
	 <uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>

    <!-- Optional. Required for location feature -->
    <!-- To improve SDK's ability to identify unique users and ensure accurate push message delivery, it is recommended to integrate the following permissions (optional)-->
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.QUERY_ALL_PACKAGES" />
    <uses-permission android:name="android.permission.GET_TASKS" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />

   <!-- If you need to access geofencing business, it is recommended to integrate the following permissions (optional)-->
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />

    <!-- If you need corresponding device notification-related capabilities, it is recommended to integrate the following permissions (optional)-->
    <uses-permission android:name="com.huawei.android.launcher.permission.CHANGE_BADGE" /><!-- Huawei badge -->
    <uses-permission android:name="com.vivo.notification.permission.BADGE_ICON" /><!-- VIVO badge permission -->
	<uses-permission android:name="com.hihonor.android.launcher.permission.CHANGE_BADGE" /><!--honor badge-->
    <uses-permission android:name="android.permission.VIBRATE" /><!--Vibrator permission, JPUSH supports notification vibration function, required for Xiaomi push-->
    
    <!-- Extended backup permissions (optional)-->
    <permission android:name="${applicationId}.permission.JOPERATE_MESSAGE" android:protectionLevel="signature"/>
    <uses-permission android:name="${applicationId}.permission.JOPERATE_MESSAGE" />


    <application
        android:icon="@drawable/ic_launcher"
        android:label="@string/app_name"
        android:name="Your Application Name">

        <!-- Required SDK core function-->
        <!-- Can configure android:process parameter to put PushService in other processes -->
        <service
            android:name="cn.jpush.android.service.PushService"
            android:enabled="true"
            android:exported="false" >
            <intent-filter>
                <action android:name="cn.jpush.android.intent.REGISTER" />
                <action android:name="cn.jpush.android.intent.REPORT" />
                <action android:name="cn.jpush.android.intent.PushService" />
                <action android:name="cn.jpush.android.intent.PUSH_TIME" />
            </intent-filter>
        </service>


 <!-- since 3.0.9 Required SDK core function-->
        <provider
            android:authorities="Your application package name.DataProvider"
            android:name="cn.jpush.android.service.DataProvider"
            android:exported="true"
            android:process=":pushcore"
        />

        <!-- Required SDK core function-->
        <receiver
            android:name="cn.jpush.android.service.PushReceiver"
            android:exported="false"
            android:enabled="true" >
          <intent-filter>
                <action android:name="cn.jpush.android.intent.NOTIFICATION_RECEIVED_PROXY" />
                <category android:name="Your application package name"/>
            </intent-filter>
        </receiver>

        <!-- Required SDK core function-->
        <activity
            android:name="cn.jpush.android.ui.PushActivity"
            android:configChanges="orientation|keyboardHidden"
            android:theme="@android:style/Theme.NoTitleBar"		
            android:exported="true" >
            <intent-filter>
                <action android:name="cn.jpush.android.ui.PushActivity" />
                <category android:name="android.intent.category.DEFAULT" />
                <category android:name="Your application package name" />
            </intent-filter>
        </activity>
        <!-- SDK core function-->
        <activity
            android:name="cn.jpush.android.ui.PopWinActivity"
            android:configChanges="orientation|keyboardHidden"
            android:exported="true"            
            android:theme="@style/JPushDialogStyle">
            <intent-filter>
                <category android:name="android.intent.category.DEFAULT" />
				<action android:name="cn.jpush.android.ui.PopWinActivity" />
                <category android:name="Your application package name" />
            </intent-filter>
        </activity>

        

        <!-- Since JCore2.0.0 Required SDK core function-->
     <!-- Can configure android:process parameter to put Service in other processes; android:enabled attribute cannot be false -->
        <!-- This is a custom Service that must inherit JiGuang's JCommonService to keep push channels more stable on more phone platforms -->
         <service android:name="xx.xx.XService"
                 android:enabled="true"
                 android:exported="false"
                 android:process=":pushcore">
                 <intent-filter>
                     <action android:name="cn.jiguang.user.service.action" />
                 </intent-filter>
         </service>

        <!-- Required SDK core function-->
        <receiver android:name="cn.jpush.android.service.AlarmReceiver" />

        <!-- The new tag/alias interface result return requires developers to configure a custom Service -->
        <!-- This broadcast must inherit JPush's JPushMessageReceiver class and add an Intent-Filter as shown below -->
        <receiver
            android:name="Custom Receiver"
            android:enabled="true"
            android:exported="false" >
            <intent-filter>
                <action android:name="cn.jpush.android.intent.RECEIVER_MESSAGE" />
                <category android:name="Your application package name" />
            </intent-filter>
        </receiver>

       
        

        <!--Required SDK core function since 3.3.0, mainly used to unify jump logic of major push vendors, transparent window is also to keep UI effect consistent during notification jump.-->
        <activity
            android:name="cn.jpush.android.service.JNotifyActivity"
            android:exported="true"
            android:taskAffinity=""			
            android:theme="@style/JPushTheme">
            <intent-filter>
                <action android:name="cn.jpush.android.intent.JNotifyActivity" />
                <category android:name="android.intent.category.DEFAULT" /><!--Required SDK core function since 4.2.2-->
                <category android:name="Your application package name" />
            </intent-filter>
        </activity>
        <!-- since 4.6.0 Required SDK core function, backup Activity for major push vendor jumps. Prevents notifications from not jumping after JNotifyActivity is blocked. -->
        <activity
            android:name="cn.android.service.JTransitActivity"
            android:exported="true"
            android:taskAffinity=""
            android:theme="@style/JPushTheme" >
            <intent-filter>
                <action android:name="cn.android.service.JTransitActivity" />
                <category android:name="android.intent.category.DEFAULT"/>
                <category android:name="${applicationId}" />
            </intent-filter>
        </activity>
        <!-- since 5.0.0 Required SDK core function -->
        <provider
            android:name="cn.jpush.android.service.InitProvider"
            android:authorities="${applicationId}.jiguang.InitProvider"
            android:exported="false"
            android:readPermission="${applicationId}.permission.JPUSH_MESSAGE"
            android:writePermission="${applicationId}.permission.JPUSH_MESSAGE" />
        <!-- Required. For publish channel feature -->
        <!-- JPUSH_CHANNEL is for developers to easily count APK distribution channels.-->
        <!-- For example: -->
        <!-- APKs released to Google Play can be set to google-play; -->
        <!-- APKs released to other markets can be set to xxx-market. -->
        <meta-data android:name="JPUSH_CHANNEL" android:value="developer-default"/>
        <!-- Required. AppKey copied from Portal -->
        <meta-data android:name="JPUSH_APPKEY" android:value="Your application Appkey"/>
    </application>
</manifest>
```

## Technical Support

When problems occur:

- Please carefully read [Android FAQ](/jpush/client/Android/android_faq) document to see if anything was missed.
- You can search for similar problems on the JiGuang Community
- Send us an email at support: [support@jiguang.cn](mailto:support@jiguang.cn)

To resolve issues more quickly, please provide the following information when seeking help:

- The product you need to consult is JPush, whether you are using other JiGuang products at the same time
- What API you are calling, what parameters you passed, complete error information, and when the exception occurred
- If you cannot receive messages, provide the application Appkey, message Message ID, device registration ID information
- If it's an SDK problem, please provide the corresponding SDK version and complete log records, upload log information in TXT file format
- The device experiencing the exception is Android, list specific phone model and system
