# Vendor Channel SDK Integration Guide

This document aims to guide customers to integrate various vendor channel SDKs using automatic integration to implement offline push.
>- For SDK downloads, please see [Resource Downloads](https://docs.jiguang.cn/jpush/resources).
>- For the latest SDK version, see [Change Log](/jpush/jpush_changelog/updates_Android).

## Prerequisites

Integrating vendor channel SDKs requires first applying for vendor channel related parameters. For details, refer to [Vendor Channel Parameter Application Guide](/jpush/client/Android/android_3rd_param).

## Xiaomi Channel Integration Guide

### Configure mavenCentral Support

Configure mavenCentral support in the main gradle at the Project root directory. (Newly created projects support it by default)

```
buildscript {  
    repositories {  
        mavenCentral()  
    }  
}  

allprojects {
    repositories {  
        mavenCentral()  
    } 
}
```

### Configure Dependencies

Add the following code to the dependencies node in the application module's gradle:

```
dependencies {
    //Vendor version should match JPush SDK version
    implementation 'cn.jiguang.sdk.plugin:xiaomi:5.x.x'

    //Note: For JPush SDK v5.2.4, due to special reasons, use the following reference method
    //implementation 'cn.jiguang.sdk.plugin:xiaomi:5.2.4.a'
}
```

### Configure Parameters

Add the following code to the defaultConfig node in the application module's gradle:
> Starting from xiaomi-v5.5.3, Xiaomi parameters support not adding the "MI-" prefix.

```
manifestPlaceholders = [
    // Set variables in manifest.xml
    XIAOMI_APPKEY : "Your application's corresponding Xiaomi APPKEY",// Xiaomi platform registered appkey, starting from xiaomi-v5.5.3, no need to add "MI-" prefix
    XIAOMI_APPID : "Your application's corresponding Xiaomi APPID", // Xiaomi platform registered appid, starting from xiaomi-v5.5.3, no need to add "MI-" prefix
]
```

### Configure Code Obfuscation

If using proguard, to prevent false positive warnings from causing compilation failure, add the following content to the configuration file:

```
-dontwarn com.xiaomi.push.**
-keep class com.xiaomi.push.** { *; }
```

### Integration Result Verification

If integration is successful, the log displays as follows:

```
D/JIGUANG-JPush: [XMPlatformsReceiver] xiao mi push register success
D/JIGUANG-JPush: [ThirdPushManager] doAction,action:action_register_token,bundle:Bundle[{third_key_action=action_register_token, token=Tv3KBknVcnEaXnLe89MGEH3SWVgUYdLDYzJaST30IoIGATl2tv5eu6iuT/PTO0Mj, platform=1}],enable:true
I/JIGUANG-JPush: [ThirdPushManager] uploadRegID regid:Tv3KBknVcnEaXnLe89MGEH3SWVgUYdLDYzJaST30IoIGATl2tv5eu6iuT/PTO0Mj
```

### Xiaomi Channel Testing Method

1. Go to [JiGuang Console] - [Push Notification] - [Push Settings] - [Integration Settings] page, fill in parameters: AppKey, AppID, AppSecret, DefaultTitle, and click "Enable".![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16481903561841.jpg)
2. Kill the App process and then push. If you can receive the push, it indicates that the vendor channel integration is successful.

### Special Note for Xiaomi Android 13 and Above
- According to Xiaomi official instructions, for Android 13 and above versions, applications are required to start in accordance with Google requirements: explicit calls must precisely match Intent filters to ensure normal application experience on Xiaomi devices.<br/>
    > Please refer to Google's official documentation for more information about Intent filter requirements for Android 13 and above: [Google Official Documentation - Intent Filters](https://developer.android.google.cn/guide/components/intents-filters?hl=zh-cn#match-intent-filter)

- Developer debugging suggestion:<br/>
On Xiaomi devices, developers can find the ENFORCE_INTENTS_TO_MATCH_INTENT_FILTERS switch under "App Compatibility Changes" in Developer Options, and consider enabling this option during testing to ensure the application runs normally in all situations.


## Huawei Channel Integration Guide

### Configure mavenCentral Support

Configure mavenCentral support and agconnect dependency in the main gradle at the Project root directory.

```
buildscript {
    repositories {
        google()
        mavenCentral()
        maven {url 'https://developer.huawei.com/repo/'}
    }
}
buildscript {
    dependencies {
        classpath 'com.huawei.agconnect:agcp:1.9.1.301'
    }
}
allprojects {
    repositories {
        google()
        mavenCentral()
        maven {url 'https://developer.huawei.com/repo/'}
    }
}
```

(Optional) If using gradle 8.0 version, add the following command to the project-level "gradle.properties" file:
> **Note**: 
> If integrating AGC plugin versions lower than 1.9.1.300, which do not support gradle 8.0 version compatibility, this step is required.

``` 
apmsInstrumentationEnabled=false
``` 


### Add Huawei Plugin

Add the apply plugin code line at the bottom of the application module's build.gradle file to enable the gradle plugin:

```
apply plugin: 'com.huawei.agconnect'
```

### Configure Dependencies

Add the following code to the dependencies node in the application module's gradle. You can select the latest version according to Huawei's version updates:

```
dependencies {
    //For JPush Android SDK 4.6.0 and above, update Huawei HMS SDK version to: 6.3.0.304 and above, integration requirements: Android Studio 3.6.1 or higher, Android Gradle plugin 3.5.4 or higher.
    //implementation 'com.huawei.hms:push:6.12.0.300'//Starting from version 5.9.0, no need to configure, it will automatically pull dependencies
    
    //Vendor version should match JPush SDK version
    implementation 'cn.jiguang.sdk.plugin:huawei:5.x.x' //Starting from version 5.9.0, it will automatically pull Huawei dependency package
}
```

- If you need to use a specific version of huawei sdk, you can use the following command, no longer using automatic pulling of matching huawei sdk
```
    implementation ('cn.jiguang.sdk.plugin:huawei:5.x.x') {
       exclude group: 'cn.jiguang.sdk.plugin', module: 'huawei_th_push'   //No longer use automatic pulling of matching huawei sdk
    }
    implementation 'com.huawei.hms:push:6.12.0.300'               //Use specified huawei sdk version
```

### Configure agconnect-services.json File

Refer to [Vendor Channel Parameter Application Guide](/jpush/client/Android/android_3rd_param#华为参数获取) to obtain the agconnect-services.json file and configure it in the app directory.![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424126511793.jpg)

### Configure Signing Certificate

Configure the signature corresponding to the fingerprint certificate added in Huawei backend in build.gradle.
> HMS service requires app signature for successful registration. You can use keytool -list -v -keystore keystorefileName in terminal to obtain the corresponding fingerprint certificate.

```
signingConfigs {
        release {
            storeFile file("release.keystore")//Path of signing file
            storePassword "123456"
            keyAlias "android.keystore"
            keyPassword "123456"
        }
}

buildTypes {
        release {
            minifyEnabled true
            proguardFiles 'proguard-rules.pro'
            signingConfig signingConfigs.release
        }
        debug{
          minifyEnabled false
           signingConfig signingConfigs.release
        }
 }
```

### Configure Code Obfuscation

If using proguard, to prevent false positive warnings from causing compilation failure, add the following content to the configuration file:

```
-ignorewarnings
-keepattributes *Annotation* 
-keepattributes Exceptions 
-keepattributes InnerClasses 
-keepattributes Signature 
-keepattributes SourceFile,LineNumberTable 
-keep class com.hianalytics.android.**{*;} 
-keep class com.huawei.updatesdk.**{*;} 
-keep class com.huawei.hms.**{*;}
```

If developers use AndResGuard, add AndResGuard whitelist to the obfuscation configuration file.

```
"R.string.hms*",
"R.string.connect_server_fail_prompt_toast",
"R.string.getting_message_fail_prompt_toast",
"R.string.no_available_network_prompt_toast",
"R.string.third_app_*",
"R.string.upsdk_*",
"R.layout.hms*",
"R.layout.upsdk_*",
"R.drawable.upsdk*",
"R.color.upsdk*",
"R.dimen.upsdk*",
"R.style.upsdk*",
"R.string.agc*"
```

### Integration Result Verification

If integration is successful, the log displays as follows:

```
I/JIGUANG-JPush: [HWPushHelper] get huawei token:IQAAAACy0aL1AABEZ3l2C7jluCGX5XriooCvoOwK9TrjG1MTpH0CD47WPXFcAbtt3DdOeOPvX6d7xfAVctoyaOCGKRllRa-0RBP7WQrYI6SxnOp1GA
I/JIGUANG-JPush: [HWPushHelper] isNeedReport:true
D/JIGUANG-JPush: [ActionHelper] doAction:third_action
D/JIGUANG-JPush: [ThirdPushManager] doAction,action:action_register_token,bundle:Bundle[{third_key_action=action_register_token, token=IQAAAACy0aL1AABEZ3l2C7jluCGX5XriooCvoOwK9TrjG1MTpH0CD47WPXFcAbtt3DdOeOPvX6d7xfAVctoyaOCGKRllRa-0RBP7WQrYI6SxnOp1GA, platform=2}],enable:true
I/JIGUANG-JPush: [ThirdPushManager] uploadRegID regid:IQAAAACy0aL1AABEZ3l2C7jluCGX5XriooCvoOwK9TrjG1MTpH0CD47WPXFcAbtt3DdOeOPvX6d7xfAVctoyaOCGKRllRa-0RBP7WQrYI6SxnOp1GA
```

### Huawei Channel Testing Method

1. Go to [JiGuang Console] - [Push Notification] - [Push Settings] - [Integration Settings] page, fill in parameters: AppID, AppSecret, DefaultTitle, and click "Enable"![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424113891462.jpg)
2. Kill the App process and then push. If you can receive the push, it indicates that the vendor channel integration is successful.

## Meizu Channel Integration Guide

### Configure mavenCentral Support

Configure mavenCentral support in the main gradle at the Project root directory. (Newly created projects support it by default)

```
buildscript {  
    repositories {  
        mavenCentral()  
    }  
}  

allprojects {
    repositories {  
        mavenCentral()  
    } 
}
```

### Configure Dependencies

Add the following code to the dependencies node in the application module's gradle:

```
dependencies {
  //Vendor version should match JPush SDK version
  implementation 'cn.jiguang.sdk.plugin:meizu:5.x.x'

  //Note: For JPush SDK v5.2.4, due to special reasons, use the following reference method
  //implementation 'cn.jiguang.sdk.plugin:meizu:5.2.4.a'
}
```
### Add aar (Starting from version 5.9.0, this step is no longer required)
<text style="color: red;">Starting from JPush Android SDK v5.9.0, please ignore this step, no need to separately import Meizu vendor aar.</text>

Starting from JPush Android SDK v5.2.2, you need to separately import Meizu vendor aar, steps are as follows:<br/>

- Download [JiGuang Official SDK](https://www.jiguang.cn/downloads/sdk/android).
- Copy the aar file from `jpush-android-xxx-release/third-push/meizu/libs` to the application `module/libs`.

    ![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/meizu_guide.png)

### Configure Parameters

Add the following code to the defaultConfig node in the application module's gradle:
> Meizu parameters need to add the "MZ-" prefix.

```
manifestPlaceholders = [
     // Set variables in manifest.xml
     MEIZU_APPKEY : "MZ-Your application's corresponding Meizu APPKEY", // Meizu platform registered appkey
     MEIZU_APPID : "MZ-Your application's corresponding Meizu APPID", // Meizu platform registered appid
]
```

### Configure Code Obfuscation

If using proguard, to prevent false positive warnings from causing compilation failure, add the following content to the configuration file:

```
-dontwarn com.meizu.cloud.**
-keep class com.meizu.cloud.** { *; }
```

### Integration Result Verification

If integration is successful, the log displays as follows:

```
D/JIGUANG-JPush: [ActionHelper] doAction:third_action
D/JIGUANG-JPush: [ThirdPushManager] doAction,action:action_register_token,bundle:Bundle[{third_key_action=action_register_token, token=DDI5c060475064d447b40670206756d73605705037205, platform=3}],enable:true
I/JIGUANG-JPush: [ThirdPushManager] uploadRegID regid:DDI5c060475064d447b40670206756d73605705037205
```

### Meizu Vendor Testing Method

1. Go to [JiGuang Console] - [Push Notification] - [Push Settings] - [Integration Settings] page, fill in parameters: AppKey, AppID, AppSecret, DefaultTitle, and click "Enable".![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424114842075.jpg)
2. Kill the App process and then push. If you can receive the push, it indicates that the vendor channel integration is successful.

## vivo Channel Integration Guide

### Configure mavenCentral Support

Configure mavenCentral support in the main gradle at the Project root directory. (Newly created projects support it by default)

```
buildscript {  
    repositories {  
        mavenCentral()  
    }  
}  

allprojects {
    repositories {  
        mavenCentral()  
    } 
}
```

### Configure Dependencies

Add the following code to the dependencies node in the application module's gradle:

```
dependencies{  
    //Vendor version should match JPush SDK version
    implementation 'cn.jiguang.sdk.plugin:vivo:5.x.x'
} 

//Special note: If you are using JPush Android SDK v5.2.0 version, you need to write as follows
dependencies{
    implementation 'cn.jiguang.sdk.plugin:vivo:5.2.0.a'
} 
```

### Configure Parameters

Add the following code to the defaultConfig node in the application module's gradle:

```
manifestPlaceholders=[  
    VIVO_APPKEY : "Your application's corresponding VIVO APPKEY", // VIVO platform registered appkey
    VIVO_APPID : "Your application's corresponding VIVO APPID", // VIVO platform registered appid
] 
```

### Integration Result Verification

If integration is successful, the log displays as follows:

```
D/JIGUANG-JPush: [PushMessageReceiver] Vivo regId:15723354120401574713525
D/JIGUANG-JPush: [ActionHelper] doAction:third_action
D/JIGUANG-JPush: [ThirdPushManager] doAction,action:action_register_token,bundle:Bundle[{third_key_action=action_register_token, token=15723354120401574713525, platform=5}],enable:true
I/JIGUANG-JPush: [ThirdPushManager] uploadRegID regid:15723354120401574713525
```

### Configure Code Obfuscation

If using proguard, to prevent false positive warnings from causing compilation failure, add the following content to the configuration file:

```
-dontwarn com.vivo.push.**
-keep class com.vivo.push.**{*; }
-keep class com.vivo.vms.**{*; }
```

### vivo Channel Testing Method

1. Go to [JiGuang Console] - [Push Notification] - [Push Settings] - [Integration Settings] page, fill in parameters: AppKey, AppID, AppSecret, DefaultTitle, and click "Enable".![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424122223374.jpg)
2. Kill the App process and then push. If you can receive the push, it indicates that the vendor channel integration is successful.

> If vivo is not released to market, you need to add test devices on the vivo push platform during push testing, and can only deliver via API by specifying the push parameter push_mode.

```
"third_party_channel": {
    "vivo": {
        "distribution": "ospush",
        "classification": 1,
        "push_mode": 1//Optional, newly added on 2020/09/21, corresponds to vivo's pushMode field, value is int type, values are: "0" means official push; "1" means test push, default is 0 if not filled
    }
}
```

## OPPO Channel Integration Guide

### Configure mavenCentral Support

Configure mavenCentral support in the main gradle at the Project root directory. (Newly created projects support it by default)

```
buildscript {  
    repositories {  
        mavenCentral()  
    }  
}  

allprojects {
    repositories {  
        mavenCentral()  
    } 
}
```

### Add aar (Starting from version 5.9.0, this step is no longer required)
Starting from JPush Android SDK v5.9.0, please ignore this step, no need to separately import OPPO vendor aar.
Starting from JPush Android SDK v4.6.0, you need to separately import OPPO vendor aar.
> Note: Version 3.1.0 requires JPush SDK 4.8.1 and above.

- Download [JiGuang Official SDK](https://www.jiguang.cn/downloads/sdk/android).
- Copy the aar file from `jpush-android-xxx-release/third-push/oppo/libs` to the application `module/libs`.



![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16939708299266.jpg)



### Configure Dependencies

Add the following code to the dependencies node in the application module's gradle:

```
dependencies{  
    //Vendor version should match JPush SDK version
    implementation 'cn.jiguang.sdk.plugin:oppo:5.x.x'

    //Import aar from libs, no need to repeat if project already has this dependency
    implementation fileTree(include: ['*.jar','*.aar'], dir: 'libs')

    //OPPO 3.1.0 aar and above versions need to add the following dependencies
    implementation 'com.google.code.gson:gson:2.6.2'
    //implementation 'commons-codec:commons-codec:1.6' //Starting from version 5.9.0, no need for this configuration
    implementation 'androidx.annotation:annotation:1.1.0'
} 
```

### Configure Parameters

Add the following code to the defaultConfig node in the application module's gradle:
> OPPO parameters need to add the "OP-" prefix.

```
manifestPlaceholders=[  
    OPPO_APPKEY : "OP-Your application's corresponding OPPO APPKEY", // OPPO platform registered appkey
    OPPO_APPID : "OP-Your application's corresponding OPPO APPID", // OPPO platform registered appid
    OPPO_APPSECRET: "OP-Your application's corresponding OPPO APPSECRET"//OPPO platform registered appsecret
] 
```

### Configure Code Obfuscation

If using proguard, to prevent false positive warnings from causing compilation failure, add the following content to the configuration file:

```
-dontwarn com.coloros.mcsdk.**
-keep class com.coloros.mcsdk.** { *; }

-dontwarn com.heytap.**
-keep class com.heytap.** { *; }

-dontwarn com.mcs.**
-keep class com.mcs.** { *; }
```

### Integration Result Verification

If integration is successful, the log displays as follows:

```
D/JIGUANG-JPush: [OPushCallback] OPush registerID is OnePlus_CN_0e3c2f966c9d01d4e2423cbc9e7598b6
D/JIGUANG-JPush: [ActionHelper] doAction:third_action
D/JIGUANG-JPush: [ThirdPushManager] doAction,action:action_register_token,bundle:Bundle[{third_key_action=action_register_token, token=OnePlus_CN_0e3c2f966c9d01d4e2423cbc9e7598b6, platform=4}],enable:true
I/JIGUANG-JPush: [ThirdPushManager] uploadRegID regid:OnePlus_CN_0e3c2f966c9d01d4e2423cbc9e7598b6
```

### OPPO Channel Testing Method

1. Go to [JiGuang Console] - [Push Notification] - [Push Settings] - [Integration Settings] page, fill in parameters: AppKey, AppID, AppSecret, MasterSecret/AppServerSecret, DefaultTitle, and click "Enable".![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424123064073.jpg)
2. Kill the App process and then push. If you can receive the push, it indicates that the vendor channel integration is successful.

> If the application is not released to market, you need to apply for push testing permission on OPPO Open Platform. Each application can push 1000 public channel messages per day.

## FCM Channel Integration Guide

### Configure mavenCentral Support

Configure mavenCentral support and google-services dependency in the main gradle at the Project root directory.

```
buildscript {
    repositories {
        mavenCentral() 
    }
    dependencies {
        classpath 'com.google.gms:google-services:4.3.8'
    }
}

allprojects {
    repositories {
        mavenCentral()
        maven { url "https://maven.google.com" }
    }
}
```

### Add FCM Plugin

Add the apply plugin code line at the bottom of the application module's build.gradle file to enable the gradle plugin:

```
apply plugin: 'com.google.gms.google-services'
```

### Configure Dependencies

- Method 1 (Online dependency): Add the following code to the dependencies node in the application module's gradle:

```
dependencies {
    //Vendor version should match JPush SDK version
    implementation 'cn.jiguang.sdk.plugin:fcm:5.x.x' //Starting from version 5.9.0, it will automatically pull FCM dependency package    
    //implementation 'com.google.firebase:firebase-messaging:23.0.5'//Starting from version 5.9.0, no need to configure, it will automatically pull dependencies
}
```
- If you need to use a specific version of FCM sdk, you can use the following command, no longer using automatic pulling of matching FCM sdk
```
    implementation ('cn.jiguang.sdk.plugin:fcm:5.x.x') {
       exclude group: 'cn.jiguang.sdk.plugin', module: 'fcm_th_push'   //No longer use automatic pulling of matching fcm sdk
    }
    implementation 'com.google.firebase:firebase-messaging:23.0.5'               //Use specified fcm sdk version
```

- Method 2 (Local dependency): Download local package integration

Local package download address: [FCM Local Dependency Package](https://jverification-1307281694.cos.ap-guangzhou.myqcloud.com/scripts/fcm-23.2.0.zip) 

### Configure google-services.json File

Refer to [Vendor Channel Parameter Application Guide](/jpush/client/Android/android_3rd_param#创建应用-4) to obtain the google-services.json file and configure it in the app directory.

### Configure FCM Notification Icon

Add the following configuration in AndroidManifest.xml to set the FCM notification icon.

```
<meta-data android:name="com.google.firebase.messaging.default_notification_icon"  
     android:resource="@drawable/Your notification icon to configure" />  
```

### Integration Result Verification

If integration is successful, the log displays as follows:

```
D/JIGUANG-JPush: [FCMPushHelper] fcm token is success dj793yH_RO6FqNyKImQJYV:APA91bExj3PSVv50pwtl83LXVeB_HKOCSkyB6qCE12TIwIRl-RKiqCfXjvCshcqVrqn_8htlNBa8_A_8ixq7YIxfrloxig2BryZPCkunyx_z2drz0L-C2K8R7J8Yrojs61WCsF-BZj8h
D/JIGUANG-JPush: [ActionHelper] doAction:third_action
D/JIGUANG-JPush: [ThirdPushManager] doAction,action:action_register_token,bundle:Bundle[{third_key_action=action_register_token, token=dj793yH_RO6FqNyKImQJYV:APA91bExj3PSVv50pwtl83LXVeB_HKOCSkyB6qCE12TIwIRl-RKiqCfXjvCshcqVrqn_8htlNBa8_A_8ixq7YIxfrloxig2BryZPCkunyx_z2drz0L-C2K8R7J8Yrojs61WCsF-BZj8h, platform=8}],enable:true
I/JIGUANG-JPush: [ThirdPushManager] uploadRegID regid:dj793yH_RO6FqNyKImQJYV:APA91bExj3PSVv50pwtl83LXVeB_HKOCSkyB6qCE12TIwIRl-RKiqCfXjvCshcqVrqn_8htlNBa8_A_8ixq7YIxfrloxig2BryZPCkunyx_z2drz0L-C2K8R7J8Yrojs61WCsF-BZj8h
```

### FCM Channel Testing Method

1. Testing Prerequisites

- Mobile phone system has GooglePlay service and the version is not lower than 17.3.4.
- Testing requires connecting to an overseas VPN node, and the phone network can normally access Google.
- If testing with domestic phones, can only test in the background, cannot close the background. Domestic vendors have adjusted the system, closing the background will kill the process.
- Remove pushservice multi-process configuration.
  ![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16484361349433.jpg)

2. Go to [JiGuang Console] - [Push Notification] - [Push Settings] - [Integration Settings] page, fill in parameter: App Secret, and click "Enable".![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424123793213.jpg)
3. If testing in China, you need to set the country code after initialization.


```java
public class ExampleApplication extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
        JPushInterface.setDebugMode(true);
        
      // Adjustment point 1: Add setAuth call before calling code to enable push business functionality
      boolean isPrivacyReady; // app assigns value based on whether privacy authorization has been obtained through popup
      if(!isPrivacyReady){
        // For versions before JCore 5.0.4, explicitly set false
        if (JCoreInterface.getJCoreSDKVersionInt() < 504) { // version 5.0.4 corresponds to 504
          JCollectionAuth.setAuth(context, false);
        }
        // All versions should not initialize SDK when unauthorized
        return;
      }
      JPushInterface.init();
      JCoreInterface.testCountryCode("us");

      // Adjustment point 2: Call after app user agrees to privacy policy authorization and developer confirms to enable push service
      // JCore 5.0.4+ will automatically handle authorization status, no need to explicitly set true
      JCollectionAuth.setAuth(context, true);
    }
}
```

4. Check in JiGuang backend whether the push record is FCM channel or JiGuang channel.
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424128074026.jpg)

## ASUS Vendor Channel
### Function Description

+ Before integrating vendor channel, please ensure JPush service is correctly integrated.

+ ASUS system channel function is deeply embedded into existing JPush SDK.
  + If using automatic integration, developers do not need additional integration work. As long as using Android JPush SDK v3.5.6 and above, all automatically support.
  + If using manual integration, need to add AsusPushMessageReceiver in configuration manifest:
  `<receiver android:name="cn.jpush.android.asus.AsusPushMessageReceiver"></receiver>`


+ On ASUS devices, JPush channel and ASUS channel coexist.

+ After ASUS channel initialization, all functions supported by JPush platform are supported. Push and integration are all through JiGuang platform, just follow JiGuang integration steps. Developers do not need to integrate with other platforms additionally.

### ASUS Channel Enabling Method

Go to [JiGuang Console] - [Push Notification] - [Push Settings] - [Integration Settings] page, click "Enable".
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16481899008371.jpg)

***Note:***  Based on differences between ASUS system versions, JiGuang adopts the solution of supporting ASUS service system, notifications go through ASUS channel; for unsupported models or systems, still use JiGuang channel.

### ASUS Supported Models and System Description

| Phone Model| Android Version| System Version|
| ----------- | ---------- | --------------- |
| ROG2 | Android 9 | 16.0640.1910.8 |
| ROG3 | android 10 | 17.0823.2007.23 |
| ROG5 | android 11 | 18.0810.2011.30 |
| ROG5s| android 11 | 18.1220.2105.29 |
| ROG6	| android 12| 32.2810.2209.195|
| ROG6 Dimensity Edition| android 12| 31.0840.0840.42|

## Honor Channel Integration Guide

### Usage Restrictions
+ Device requirements: Honor devices Magic UI 4.0+, devices that do not meet system version requirements will register to Huawei channel.

### Add Honor SDK to Project  
| + Find the honor directory under the third-push directory, copy the aar package from libs to the project's libs directory.
| + aar package description:
| 	* HiPushSdk-vxxx.aar  : honor push package

### Configure mavenCentral Support
Configure mavenCentral support in the main gradle at the Project root directory. (Newly created projects support it by default)

```
buildscript {
    repositories {
      ...
      mavenCentral()
      maven { url 'https://developer.hihonor.com/repo' }//Need to add starting from v5.9.0
      ...
    }
}

allprojets {
    repositories {
        ...
        mavenCentral()
        maven { url 'https://developer.hihonor.com/repo' }//Need to add starting from v5.9.0
        ...
    }
}
```

### Add aar (Starting from version 5.9.0, this step is no longer required)
Starting from JPush Android SDK v5.9.0, please ignore this step, no need to separately import Honor vendor aar.
Starting from JPush Android SDK v4.7.0, need to import Honor vendor aar.
- Download [JiGuang Official SDK](https://www.jiguang.cn/downloads/sdk/android).
- Copy the aar file from `jpush-android-xxx-release/third-push/honor/libs` to the application `module/libs`.

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16939712968520.jpg)


### Configure Parameters and Dependencies
Add the following code to the project module's build.gradle:

```
  defaultConfig {
        ...
        manifestPlaceholders = [
               ...
               HONOR_APPID : "Your application's corresponding Honor APP ID", // Honor platform registered APP ID
               ...
        ]
        ...
    }
  dependencies {
        ...
        //Vendor version should match JPush SDK version
        implementation 'cn.jiguang.sdk.plugin:honor:5.x.x' 
        //Import aar from libs, no need to repeat if project already has this dependency
        implementation fileTree(include: ['*.jar','*.aar'], dir: 'libs')
        ...
  }

```

***Note 1***: JiGuang integrated Honor channel added in JPush Android SDK 4.7.0, corresponding tested Honor SDK version: HiPushSdk-v6.0.4.101-release.aar, HiPushSdkCommon-v6.0.4.101-release.aar.

***Note 2***: JPush Android SDK 4.8.1 upgraded Honor SDK version, corresponding version: HiPushSdk-6.0.4.200.aar, HiPushSdkCommon-6.0.4.200.aar.

***Note 3***: JiGuang integrated Honor channel added in JPush Android SDK 4.8.3, corresponding tested Honor SDK version: HiPushSdk-v7.0.1.103.aar (Note: Honor SDK only keeps HiPushSdk, the original HiPushSdkCommon needs to be deleted).

***Note 4***: [Honor Push SDK Official Documentation](https://developer.hihonor.com/cn/kitdoc?category=%E5%9F%BA%E7%A1%80%E6%9C%8D%E5%8A%A1&kitId=11002&navigation=guides&docId=intergrate.md&token=).

### Configure Signing Certificate

Configure the signature corresponding to the fingerprint certificate added in Honor backend in build.gradle.
>- Honor service requires app signature for successful registration.
>- You can use keytool -list -v -keystore <absolute path of signing file> in terminal to obtain the corresponding fingerprint certificate.
>- If you don't have signing file or key password, you can also use keytool -list -printcert -jarfile <absolute path of Apk file> in terminal to obtain the corresponding fingerprint certificate.
  

### Integration Result Verification

If integration is successful, the log displays as follows:

```
[HonorPushHelper] get honor token:s18069ps301291893q1ssro2o40s1630-n262n542r9669q62o83s390306179rro-775875632-654-6105326555582-PA-0052993947080949113-5

```

### Configure Code Obfuscation

If using proguard, to prevent false positive warnings from causing compilation failure, add the following content to the configuration file:

```

-ignorewarnings
-keepattributes *Annotation*
-keepattributes Exceptions
-keepattributes InnerClasses
-keepattributes Signature
-keepattributes SourceFile,LineNumberTable
-keep class com.hihonor.push.**{*;}
  
```

### Honor Channel Testing Method
1. Go to [JiGuang Console] - [Push Notification] - [Push Settings] - [Integration Settings] page, fill in parameters: App ID, Client ID, Client Secrect, App Secret, and click "Enable".

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16546583507370.jpg)

2. Kill the App process and then push. If you can receive the push, it indicates that the vendor channel integration is successful.


## NIO Channel Integration Guide

### Usage Restrictions
+ Device requirements: NIO devices.

### Add Nio SDK to Project   
| + Find the nio directory under the third-push directory, copy the aar package from libs to the project's libs directory.
| + aar package description:
| 	* niopush-sdk-vXX.aar  : nio push package

### Configure mavenCentral Support
Configure mavenCentral support in the main gradle at the Project root directory. (Newly created projects support it by default)

```
buildscript {
    repositories {
      ...
      mavenCentral()
      ...
    }
}

allprojets {
    repositories {
        ...
        mavenCentral()
        ...
    }
}
```

### Add aar (Starting from version 5.9.0, this step is no longer required)
Starting from JPush Android SDK v5.9.0, please ignore this step, no need to separately import NIO vendor aar.
Starting from JPush Android SDK v5.6.0, need to import NIO vendor aar.
- Download [JiGuang Official SDK](https://www.jiguang.cn/downloads/sdk/android).
- Copy the aar file from `jpush-android-xxx-release/third-push/nio/libs` to the application `module/libs`.

![](https://img.jiguang.cn/docs/2025/jpush/client/Android/assets/nio01.png)


### Configure Parameters and Dependencies
Add the following code to the project module's build.gradle:

```
  defaultConfig {
        ...
        manifestPlaceholders = [
               ...
               NIO_APPID : "Your application's corresponding NIO APP ID", // NIO platform registered APP ID
               ...
        ]
        ...
    }
  dependencies {
        ...
        //Vendor version should match JPush SDK version
        implementation 'cn.jiguang.sdk.plugin:nio:5.x.x' //Starting from version 5.9.0, it will automatically pull NIO dependency package
        //Import aar from libs, no need to repeat if project already has this dependency
        implementation fileTree(include: ['*.jar','*.aar'], dir: 'libs')
        ...
  }

```

***Note 1***: JiGuang integrated NIO channel added in JPush Android SDK 5.6.0, corresponding tested NIO SDK version: niopush-sdk-v1.0.aar.


### Configure Signing Certificate

Configure the signature corresponding to the fingerprint certificate added in NIO backend in build.gradle.
>- NIO service requires app signature for successful registration.
>- You can use keytool -list -v -keystore <absolute path of signing file> in terminal to obtain the corresponding fingerprint certificate.
>- If you don't have signing file or key password, you can also use keytool -list -printcert -jarfile <absolute path of Apk file> in terminal to obtain the corresponding fingerprint certificate.


### Integration Result Verification

If integration is successful, the log displays as follows:

```
[NioPushHelper]onRegister rid=ChDAF4t2zkZzHW73lI-FopjvEAEYr7cEII-XQw==

```

### Configure Code Obfuscation

If using proguard, to prevent false positive warnings from causing compilation failure, add the following content to the configuration file:

```

-ignorewarnings
-keepattributes *Annotation*
-keepattributes Exceptions
-keepattributes InnerClasses
-keepattributes Signature
-keepattributes SourceFile,LineNumberTable
-keep class com.skyui.push.**{*; }
  
```

### NIO Channel Testing Method
1. Go to [JiGuang Console] - [Push Notification] - [Push Settings] - [Integration Settings] page, fill in parameters: App ID, Client ID, Client Secrect, App Secret, and click "Enable".

![](https://img.jiguang.cn/docs/2025/jpush/client/Android/assets/nio_setting.png)

2. Kill the App process and then push. If you can receive the push, it indicates that the vendor channel integration is successful.
