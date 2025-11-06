# 3-Minute Demo Experience

This guide aims to help developers new to JiGuang Push get the push service up and running in just a few minutes:

- Install the Demo on the client.
- Create a push notification in the Portal.
- Receive the push notification on the client and display it in the status bar.

## Create a JiGuang Developer Account

To create a JiGuang developer account, please visit the [JiGuang Push Official Website](https://www.jiguang.cn/push).<br />![](https://img.jiguang.cn/docs/2023/jpush/quickstart/assets/16415506239090.png)

## Create an Application

After completing the JiGuang developer account registration, enter the JiGuang Console, click the "Create Application" button, and fill in the application name to create an application.<br />![](https://img.jiguang.cn/docs/2023/jpush/quickstart/assets/16415506343275.png)

## Configure Push Service

Select the service "Push Notification" and click Next.<br />![](https://img.jiguang.cn/docs/2023/jpush/quickstart/assets/16415506469244.png)

### Android Configuration

In the Android section, fill in your application package name and select the vendor channels you need to integrate, then click Next to complete the push service configuration.<br />![](https://img.jiguang.cn/docs/2024/jpush/quickstart/assets/quickstart_android.png)

### iOS Configuration

After [uploading the iOS push certificate](/jpush/client/iOS/ios_cer_guide), click Next to complete the push service configuration.<br />![](https://img.jiguang.cn/docs/2024/jpush/quickstart/assets/quickstart_ios.png)

## Download Push Demo

### Android Platform

Click "Download Push Demo to experience receiving messages on mobile without integration", scan the code to download the Push Demo. This Demo is a sample application that has already been configured with the current application package name and AppKey, and can be directly installed on your phone to receive push notifications.<br />
<br />![](https://img.jiguang.cn/docs/2024/jpush/quickstart/assets/get_android_demo.png)

### iOS Platform

Click "Download SDK" and use Xcode to run the application on your phone.<br />![](https://img.jiguang.cn/docs/2024/jpush/quickstart/assets/get_ios_demo.png)

## Quick Push Test

Install and open the sample application, obtain the device's Registration ID on the application homepage, as shown in the figure below.

![](https://img.jiguang.cn/docs/2023/jpush/quickstart/assets/16415507554992.png)

Keep the sample application active in the foreground and connected to the internet. At the bottom of the Push Demo download page, enter the Registration ID to send a test message (Android platform only). If you want to experience more message styles and push types, please refer to the following section: Creating Push in Portal.<br />![](https://img.jiguang.cn/docs/2023/jpush/quickstart/assets/16415507694321.png)

## Create Push in Portal

Go to [JiGuang Console] - [Push Notification] - [Create Push] - [Notification Message] to test more message styles and push types. For details, please see [Create Push](/jpush/console/push_manage/creat).<br />![](https://img.jiguang.cn/docs/2024/jpush/quickstart/assets/create_push01.png)

## Receive Push on Client

On the phone where you installed the Push Demo in the above steps, you should now be able to receive push notifications. <br />![](https://img.jiguang.cn/docs/2023/jpush/quickstart/assets/16420413252188.jpg)
