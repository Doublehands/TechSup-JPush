# Android 快速接入

本文旨要引导用户快速集成推送服务，详细集成步骤参考 [SDK 集成指南](/jpush/client/Android/android_guide) 和 [厂商通道 SDK 集成指南](/jpush/client/Android/android_3rd_guide)。
> SDK 下载详见 [资源下载](https://docs.jiguang.cn/jpush/resources)。

## 添加工程配置

### Project 根目录的主 gradle 配置

确认 Android Studio 的 Project 根目录的主 gradle 中配置了 mavenCentral 支持（新建 Project 默认配置就支持），配置华为和 FCM Maven 代码库，可根据华为和 FCM 发布的版本更新选择最新版本：

```java
buildscript {
                repositories {
                    google()
                    mavenCentral()
                    // hms， 若不集成华为厂商通道，可直接跳过
                    maven { url 'https://developer.huawei.com/repo/'}
                    // fcm， 若不集成 FCM 通道，可直接跳过
                    maven { url "https://maven.google.com" }
                  }

                 dependencies {
                    // fcm，若不集成 FCM 通道，可直接跳过
                    classpath 'com.google.gms:google-services:4.3.8'
                    // hms，若不集成华为厂商通道，可直接跳过
                    classpath 'com.huawei.agconnect:agcp:1.6.0.300'
                 }
             }

            allprojects {
                  repositories {
                    google()
                    mavenCentral()
                    //hms，若不集成华为厂商通道，可直接跳过
                    maven {url 'https://developer.huawei.com/repo/'}
                    //fcm，若不集成 FCM 通道，可直接跳过
                    maven { url "https://maven.google.com" }
                  }
              }
```

### Module 的 gradle 配置

在 Module 的 gradle 中添加依赖和 AndroidManifest 的替换变量，集成极光推送 SDK 和厂商通道 SDK，其中厂商组合选择所需的通道即可。

```java
android {
                ......
                defaultConfig {
                    applicationId "com.xxx.xxx" //JPush 上注册的包名.
                    ......

                    ndk {
                        //选择要添加的对应 cpu 类型的 .so 库。
                        abiFilters 'armeabi', 'armeabi-v7a', 'arm64-v8a'
                        // 还可以添加 'x86', 'x86_64', 'mips', 'mips64'
                    }

                    manifestPlaceholders = [
                        JPUSH_PKGNAME : applicationId,
                        //JPush 上注册的包名对应的 Appkey.
                        JPUSH_APPKEY : "你的 Appkey ", 
                        //暂时填写默认值即可.
                        JPUSH_CHANNEL : "developer-default",

                        //若不集成厂商通道，可直接跳过以下配置
                        MEIZU_APPKEY : "MZ-魅族的APPKEY",
                        MEIZU_APPID : "MZ-魅族的APPID",
                        XIAOMI_APPID : "MI-小米的APPID",
                        XIAOMI_APPKEY : "MI-小米的APPKEY",
                        OPPO_APPKEY : "OP-oppo的APPKEY",
                        OPPO_APPID : "OP-oppo的APPID",
                        OPPO_APPSECRET : "OP-oppo的APPSECRET",
                        VIVO_APPKEY : "vivo的APPKEY",
                        VIVO_APPID : "vivo的APPID",
                        HONOR_APPID : "Honor的APP ID", 
                        NIO_APPID : "蔚来的APP ID", 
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
                // 此处以JPush 5.6.0 版本为例，注意：从 5.0.0 版本开始可以自动拉取 JCore 包，无需另外配置
                implementation 'cn.jiguang.sdk:jpush:5.6.0'  
                
                //若不集成厂商通道，可直接跳过以下依赖
                // 极光厂商插件版本与接入 JPush 版本保持一致，下同
                // 接入华为厂商
                implementation 'com.huawei.hms:push:6.13.0.300'
                implementation 'cn.jiguang.sdk.plugin:huawei:5.6.0'
                
                // 接入 FCM 厂商
                implementation 'com.google.firebase:firebase-messaging:24.1.0'
                implementation 'cn.jiguang.sdk.plugin:fcm:5.6.0'
                
                // 接入魅族厂商
                implementation 'cn.jiguang.sdk.plugin:meizu:5.6.0'
                 // JPush Android SDK v5.2.3 开始，需要单独引入 魅族 厂商 aar ，请下载官网 SDK 包并把 jpush-android-xxx-release/third-push/meizu/libs 下的 aar 文件单独拷贝一份到应用 module/libs 下
                implementation(name: 'push-internal-5.0.3', ext: 'aar')
                
                // 接入 VIVO 厂商
                implementation 'cn.jiguang.sdk.plugin:vivo:5.6.0'
                
                
                // 接入小米厂商
                implementation 'cn.jiguang.sdk.plugin:xiaomi:5.6.0'
                
                // 接入 OPPO 厂商
                implementation 'cn.jiguang.sdk.plugin:oppo:5.6.0'
                // JPush Android SDK v4.6.0 开始，需要单独引入 oppo 厂商 aar ，请下载官网 SDK 包并把 jpush-android-xxx-release/third-push/oppo/libs 下的 aar 文件单独拷贝一份到应用 module/libs 下
                implementation(name: 'com.heytap.msp_3.5.3', ext: 'aar')
                //以下为 OPPO 3.1.0 aar需要依赖
                implementation 'com.google.code.gson:gson:2.10.1'
                implementation 'commons-codec:commons-codec:1.6'
                implementation 'androidx.annotation:annotation:1.1.0'
                
                // 接入荣耀厂商
                implementation 'cn.jiguang.sdk.plugin:honor:5.6.0' 
                //需要单独引入荣耀厂商 aar ，请下载官网 SDK 包并把 jpush-android-xxx-release/third-push/honor/libs 下的 aar 文件单独拷贝一份到应用 module/libs 下
                implementation(name: 'HiPushSDK-8.0.12.307', ext: 'aar')
                
                // 接入蔚来厂商
                implementation 'cn.jiguang.sdk.plugin:nio:5.6.0' 
                //JPush Android SDK v5.6.0 开始需要单独引入蔚来厂商 aar ，请下载官网 SDK 包并把 jpush-android-xxx-release/third-push/nio/libs 下的 aar 文件单独拷贝一份到应用 module/libs 下
                implementation(name: 'niopush-sdk-v1.0', ext: 'aar')
                ......
            }

            apply plugin: 'com.google.gms.google-services'
            apply plugin: 'com.huawei.agconnect'
```

### 应用 Module 配置

如果选择的厂商通道包含了 Huawei 厂商通道和 FCM 厂商通道，则需要额外执行以下操作，若未选择可忽略本步骤。<br />FCM：在 [Firebase](https://firebase.google.com/) 上创建和 JPush 上同包名的待发布应用，创建完成后下载该应用的 `google-services.json` 配置文件并添加到应用的 module 目录下。<br />Huawei：在 [Huawei](https://developer.huawei.com/) 上创建和 JPush 上同包名的待发布应用，创建完成后下载该应用的 `agconnect-services.json` 配置文件并添加到应用的 module 目录下。

## 配置推送必须组件

在 AndroidManifest 中配置一个 Service 和 Receiver，以在更多手机平台上获得更稳定的支持，示例如下：

```java
<!-- Since JCore2.0.0 Required SDK核心功能-->
<!-- 可配置android:process参数将Service放在其他进程中；android:enabled属性不能是false -->
<!-- 这个是自定义Service，要继承极光JCommonService，可以在更多手机平台上使得推送通道保持的更稳定 -->
<service android:name="xx.xx.XService"
        android:enabled="true"
        android:exported="false"
        android:process=":pushcore">
        <intent-filter>
            <action android:name="cn.jiguang.user.service.action" />
        </intent-filter>
</service>

<!-- 新的 tag/alias 接口结果返回需要开发者配置一个自定义的Receiver -->
<!-- 该广播需要继承 JPush 提供的 JPushMessageReceiver 类, 并如下新增一个 Intent-Filter -->
<receiver
    android:name="自定义 Receiver"
    android:enabled="true"
    android:exported="false" >
    <intent-filter>
            <action android:name="cn.jpush.android.intent.RECEIVER_MESSAGE" />
            <category android:name="您应用的包名" />
    </intent-filter>
</receiver>
```

- mavenCentral 集成其他注意事项，[查看解决方案](/jpush/client/Android/android_guide#mavencentral-自动集成步骤)。
- 若需手动集成，[查看集成教程](/jpush/client/Android/android_guide#手动集成步骤)。

## 初始化推送服务

JPush SDK 提供的 API 接口，都主要集中在`cn.jpush.android.api.JPushInterface`类里。


```java
public class ExampleApplication extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
        JPushInterface.setDebugMode(true);

      // 调整点一：调用启用推送业务功能代码前增加setAuth调用
      boolean isPrivacyReady; // app根据是否已弹窗获取隐私授权来赋值
      if(!isPrivacyReady){
        // JCore 5.0.4之前版本需要显式设置false
        if (JCoreInterface.getJCoreSDKVersionInt() < 504) { // 5.0.4版本号对应504
          JCollectionAuth.setAuth(context, false);
        }
        // 所有版本在未授权时都不应初始化SDK
        return;
      }
      JPushInterface.init();

      // 调整点二：App用户同意了隐私政策授权，并且开发者确定要开启推送服务后调用
      // JCore 5.0.4+会自动处理授权状态，可不需要显式设置true
      JCollectionAuth.setAuth(context, true);
    }
}


```

## 验证推送结果

- 集成完成后，如果输出以下日志则代表您已经集成成功。

```
D/JIGUANG-JPush: [ActionHelper] doAction:init
......
I/JIGUANG-JCore: [ConnectingHelper] Register succeed - juid:58446897155, registrationId:1104a89792620fb0b02, deviceId:null
```

- 获取日志中的 registrationId，并在极光控制台 [创建推送](/jpush/quickstart/creat_push) 体验推送服务。
- 推送完成后，你可以在 [推送历史](/jpush/quickstart/push_record) 中查看推送状态、推送通道、送达率等详细数据。
