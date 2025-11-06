# Android SDK Overview

- [Android FAQ](android_faq)
- [Android Client SDK Download](https://www.jiguang.cn/sdk-download?platform=android&service=push)

### JPush Android

![jpush_android](https://img.jiguang.cn/docs/2021/jpush/client/image/jpush_android.png)

Developers integrate JPush Android SDK into their applications, and JPush Android SDK creates a long connection to JPush Cloud, providing long-term online capabilities for the App.
When developers want to push messages to the App in a timely manner, they only need to call the JPush API to push, or use other convenient intelligent push tools to easily communicate with users.<br/>

The red part in the figure shows the contact points between JPush and App developers. On the mobile client side, the App needs to integrate the JPush SDK; on the server side, developers call the JPush REST API to perform push.

### Android SDK Service

JPush Android SDK runs as an Android Service in the background for a long time, thereby creating and maintaining a long connection to provide long-term online capabilities for the App. Of course, it is also subject to the system-level process management mechanism of vendor devices. For details, see [FAQ](https://docs.jiguang.cn/jpush/client/Android/android_faq#第三方系统收不到推送的消息).

#### Multi-platform Support

In addition to the jar package, JPush Android SDK also has a .so file. The .so file needs to be adapted to the CPU platform. Which CPU platform you need to support requires the corresponding .so compilation file for that platform.

In addition to supporting the default ARM CPU platform, JPush SDK also provides SDK versions for x86 and MIPS platform CPUs. Please download separately from the [Resource Downloads](https://www.jiguang.cn/sdk-download?platform=android&service=push) page.

#### Power and Data Consumption

JPush Android SDK uses a custom protocol with an extremely small protocol body, resulting in very low data consumption.

In terms of power consumption, JPush Android SDK has been continuously optimized to reduce unnecessary code execution as much as possible; and through long-term version upgrades and iterations, continuous optimization has been carried out to reduce power consumption while ensuring a certain level of network connection stability.

#### Package Description

The downloadable JPush Android SDK package generally includes the following parts:

- .jar file
- .so file
- AndroidManifest.xml configuration example

The .jar and .so files have version number suffixes and need to match each other. Please remember to check the version number when upgrading and delete the old version.

The AndroidManifest.xml configuration example may change during version upgrades. Please note the [Version Release Notes](/jpush/jpush_changelog/updates_Android).

### Android SDK Integration

Please refer to the following documents and tutorials to integrate the Android SDK.

- [3-Minute Demo Experience (Android)](/jpush/quickstart/3m_demo)
- [Android Integration Guide](/jpush/jpush_changelog/updates_Android)

### Integration with Other Platforms

[Client Integration Plugins](../client_plugins)

[0]: https://img.jiguang.cn/docs/2021/jpush/image/product_android.png
[1]: https://www.jpush.cn/downloads/sdk/android/
[2]: https://www.jpush.cn/downloads/sdk/android-with-x86
[3]: https://www.jpush.cn/downloads/sdk/android-with-mips
[4]: ../../updates
