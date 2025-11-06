# Android Quick Integration

This document aims to guide users to quickly integrate push services. For detailed integration steps, please refer to [SDK Integration Guide](/jpush/client/Android/android_guide) and [Vendor Channel SDK Integration Guide](/jpush/client/Android/android_3rd_guide).
> For SDK downloads, please see [Resource Downloads](https://docs.jiguang.cn/jpush/resources).

## Add Project Configuration

### Project Root Directory Main gradle Configuration

Confirm that mavenCentral support is configured in the main gradle of the Project root directory in Android Studio (new Project default configuration supports it), configure Huawei and FCM Maven repositories, and select the latest version according to the version updates released by Huawei and FCM:

```java
buildscript {
                repositories {
                    google()
                    mavenCentral()
                    // hms, skip directly if not integrating Huawei vendor channel
                    maven { url 'https://developer.huawei.com/repo/'}
                    // fcm, skip directly if not integrating FCM channel
                    maven { url "https://maven.google.com" }
                  }

                 dependencies {
                    // fcm, skip directly if not integrating FCM channel
                    classpath 'com.google.gms:google-services:4.3.8'
                    // hms, skip directly if not integrating Huawei vendor channel
                    classpath 'com.huawei.agconnect:agcp:1.6.0.300'
                 }
             }

            allprojects {
                  repositories {
                    google()
                    mavenCentral()
                    //hms, skip directly if not integrating Huawei vendor channel
                    maven {url 'https://developer.huawei.com/repo/'}
                    //fcm, skip directly if not integrating FCM channel
                    maven { url "https://maven.google.com" }
                  }
              }
```

### Module gradle Configuration

Add dependencies and AndroidManifest replacement variables in the Module's gradle to integrate JiGuang Push SDK and vendor channel SDK. You can select the required channels from the vendor combinations.

```java
android {
                ......
                defaultConfig {
                    applicationId "com.xxx.xxx" //Package name registered on JPush.
                    ......

                    ndk {
                        //Select the .so library for the corresponding cpu type to add.
                        abiFilters 'armeabi', 'armeabi-v7a', 'arm64-v8a'
                        // Can also add 'x86', 'x86_64', 'mips', 'mips64'
                    }

                    manifestPlaceholders = [
                        JPUSH_PKGNAME : applicationId,
                        //Appkey corresponding to the package name registered on JPush.
                        JPUSH_APPKEY : "Your Appkey ", 
                        //Fill in the default value for now.
                        JPUSH_CHANNEL : "developer-default",

                        //Skip the following configurations if not integrating vendor channels
                        MEIZU_APPKEY : "MZ-Meizu's APPKEY",
                        MEIZU_APPID : "MZ-Meizu's APPID",
                        XIAOMI_APPID : "MI-Xiaomi's APPID",
                        XIAOMI_APPKEY : "MI-Xiaomi's APPKEY",
                        OPPO_APPKEY : "OP-OPPO's APPKEY",
                        OPPO_APPID : "OP-OPPO's APPID",
                        OPPO_APPSECRET : "OP-OPPO's APPSECRET",
                        VIVO_APPKEY : "VIVO's APPKEY",
                        VIVO_APPID : "VIVO's APPID",
                        HONOR_APPID : "Honor's APP ID", 
                        NIO_APPID : "NIO's APP ID", 
                    ]
                    ......
                }
                repositories {
                    flatDir {
                        dirs 'libs'
                    }
                }       
                ......
            }


            dependencies {
                ......
                // Here uses JPush 5.6.0 version as an example. Note: From version 5.0.0, JCore package can be automatically pulled, no need for additional configuration
                implementation 'cn.jiguang.sdk:jpush:5.6.0'  
                
                //Skip the following dependencies if not integrating vendor channels
                // JiGuang vendor plugin version should be consistent with JPush version, same below
                // Integrate Huawei vendor
                implementation 'com.huawei.hms:push:6.13.0.300'
                implementation 'cn.jiguang.sdk.plugin:huawei:5.6.0'
                
                // Integrate FCM vendor
                implementation 'com.google.firebase:firebase-messaging:24.1.0'
                implementation 'cn.jiguang.sdk.plugin:fcm:5.6.0'
                
                // Integrate Meizu vendor
                implementation 'cn.jiguang.sdk.plugin:meizu:5.6.0'
                 // Starting from JPush Android SDK v5.2.3, Meizu vendor aar needs to be imported separately. Please download the official SDK package and copy the aar file from jpush-android-xxx-release/third-push/meizu/libs to the application module/libs
                implementation(name: 'push-internal-5.0.3', ext: 'aar')
                
                // Integrate VIVO vendor
                implementation 'cn.jiguang.sdk.plugin:vivo:5.6.0'
                
                
                // Integrate Xiaomi vendor
                implementation 'cn.jiguang.sdk.plugin:xiaomi:5.6.0'
                
                // Integrate OPPO vendor
                implementation 'cn.jiguang.sdk.plugin:oppo:5.6.0'
                // Starting from JPush Android SDK v4.6.0, OPPO vendor aar needs to be imported separately. Please download the official SDK package and copy the aar file from jpush-android-xxx-release/third-push/oppo/libs to the application module/libs
                implementation(name: 'com.heytap.msp_3.5.3', ext: 'aar')
                //Dependencies required for OPPO 3.1.0 aar
                implementation 'com.google.code.gson:gson:2.10.1'
                implementation 'commons-codec:commons-codec:1.6'
                implementation 'androidx.annotation:annotation:1.1.0'
                
                // Integrate Honor vendor
                implementation 'cn.jiguang.sdk.plugin:honor:5.6.0' 
                //Honor vendor aar needs to be imported separately. Please download the official SDK package and copy the aar file from jpush-android-xxx-release/third-push/honor/libs to the application module/libs
                implementation(name: 'HiPushSDK-8.0.12.307', ext: 'aar')
                
                // Integrate NIO vendor
                implementation 'cn.jiguang.sdk.plugin:nio:5.6.0' 
                //Starting from JPush Android SDK v5.6.0, NIO vendor aar needs to be imported separately. Please download the official SDK package and copy the aar file from jpush-android-xxx-release/third-push/nio/libs to the application module/libs
                implementation(name: 'niopush-sdk-v1.0', ext: 'aar')
                ......
            }

            apply plugin: 'com.google.gms.google-services'
            apply plugin: 'com.huawei.agconnect'
```

### Application Module Configuration

If the selected vendor channels include Huawei vendor channel and FCM vendor channel, you need to perform the following additional operations. If not selected, you can skip this step.<br />FCM: Create an application with the same package name as JPush on [Firebase](https://firebase.google.com/). After creation, download the `google-services.json` configuration file of the application and add it to the application's module directory.<br />Huawei: Create an application with the same package name as JPush on [Huawei](https://developer.huawei.com/). After creation, download the `agconnect-services.json` configuration file of the application and add it to the application's module directory.

## Configure Required Push Components

Configure a Service and Receiver in AndroidManifest to obtain more stable support on more mobile platforms. Example as follows:

```java
<!-- Since JCore2.0.0 Required SDK core functionality-->
<!-- Can configure android:process parameter to place Service in other processes; android:enabled attribute cannot be false -->
<!-- This is a custom Service that inherits from JCommonService, which can make the push channel more stable on more mobile platforms -->
<service android:name="xx.xx.XService"
        android:enabled="true"
        android:exported="false"
        android:process=":pushcore">
        <intent-filter>
            <action android:name="cn.jiguang.user.service.action" />
        </intent-filter>
</service>

<!-- The new tag/alias interface result return requires developers to configure a custom Receiver -->
<!-- This broadcast needs to inherit from the JPushMessageReceiver class provided by JPush, and add an Intent-Filter as follows -->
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

- For other notes on mavenCentral integration, [view solutions](/jpush/client/Android/android_guide#mavencentral-自动集成步骤).
- For manual integration, [view integration tutorial](/jpush/client/Android/android_guide#手动集成步骤).

## Initialize Push Service

The API interfaces provided by JPush SDK are mainly concentrated in the `cn.jpush.android.api.JPushInterface` class.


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

      // Adjustment point 2: Call after app user agrees to privacy policy authorization and developer confirms to enable push service
      // JCore 5.0.4+ will automatically handle authorization status, no need to explicitly set true
      JCollectionAuth.setAuth(context, true);
    }
}


```

## Verify Push Results

- After integration is complete, if the following log is output, it means you have successfully integrated.

```
D/JIGUANG-JPush: [ActionHelper] doAction:init
......
I/JIGUANG-JCore: [ConnectingHelper] Register succeed - juid:58446897155, registrationId:1104a89792620fb0b02, deviceId:null
```

- Get the registrationId from the log and [create a push](/jpush/quickstart/creat_push) in the JiGuang Console to experience the push service.
- After the push is completed, you can view detailed data such as push status, push channel, and delivery rate in [Push History](/jpush/quickstart/push_record).
