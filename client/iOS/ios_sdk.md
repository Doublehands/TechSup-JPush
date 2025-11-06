# iOS SDK Overview

- [iOS FAQ](ios_faq)
- [iOS Client SDK Download](/jpush/resources)

## JPush iOS

![jpush_ios](https://img.jiguang.cn/docs/2021/jpush/client/image/jpush_ios.png)

As shown in the figure above, JPush iOS Push includes 2 parts: APNs push (proxy) and JPush in-app messaging.

The red part is APNs push. JPush acts as a proxy for developer's application (requires application certificate provided by developer) to push to Apple APNs server, which then pushes to iOS devices.

The blue part is JPush in-app push part. When App starts, the embedded JPush SDK will establish a long connection to JPush Server, so JPush Server can push messages to the App.

### APNs Notification

APNs notification: Refers to push notifications sent through Apple APNs server to iOS devices, displayed by iOS system. Users can configure through iOS system "Settings" >> "Notifications" to enable or disable push capability for a certain App.

JPush iOS SDK is not responsible for displaying APNs notifications, but only uploads Device Token information to JPush server. JPush server acts as proxy for developers to push notifications to Apple APNs.

[Get APNs Push Content](ios_api#get-apns-notification-push-content)

### In-App Message

In-app message: In-app message function provided by JPush iOS SDK allows App to receive pushed messages when in foreground. App can use this function to perform message delivery actions.

This message does not go through APNs server and is completely supported by JPush.

[Get In-App Message Push Content](ios_api#get-custom-message-push-content)

### APNs Notification vs In-App Message Comparison

If you only need to send notifications, you can ignore in-app message handling. Code handling for both types of messages can refer to the API section description.

JPush API v3 supports pushing both APNs notifications and JPush in-app messages in one call simultaneously. This is meaningful in certain application scenarios.

<div class="table-d" align="center" >
  <table border="1" width = "100%">
    <tr  bgcolor="#D3D3D3" >
      <th ></th>
      <th >APNS</th>
      <th >In-App Message</th>
    </tr>
    <tr >
      <td>Push Principle</td>
      <td>Sent by JPush server to APNS server, then delivered to phone.</td>
      <td>Delivered directly by JPush, each push attempts to send, if user is online then receive immediately. Otherwise save as offline.</td>
    </tr>
    <tr >
      <td>Offline Message</td>
      <td>Offline messages are cached by APNS server and handled according to Apple's logic.</td>
      <td>When user is offline, JPush server saves offline messages, default retention is one day. 5 offline messages are retained.</td>
    </tr>
    <tr >
      <td>Push and Certificate Environment</td>
      <td>Can only receive if application certificate matches iOS environment specified for push.</td>
      <td>Custom message is independent of APNS certificate environment.</td>
    </tr>
    <tr >
      <td>Receiving Method</td>
      <td>Can receive APNS when application is quit, in background or open state.</td>
      <td>Requires application to be open and establish connection with JPush to receive.</td>
    </tr>
    <tr >
      <td>Display Effect</td>
      <td>If application is in background or quit, there will be system APNS alert.<p>If application is open, it will not display. Starting from iOS 10, foreground display can be implemented.</p></td>
      <td>Not APNS, no default display. Can be coded and handled by obtaining interface.</td>
    </tr>
    <tr >
      <td>Handler Function</td>
      <td>Interface provided by Apple: <a href="ios_api#get-apns-notification-push-content">didReceiveRemoteNotification</a></td>
      <td>Interface provided by JPush: <a href="ios_api#get-custom-message-push-content">networkDidReceiveMessage</a></td>
    </tr>
  </table>
</div>

## iOS SDK Integration

Please refer to the following documents and tutorials to integrate iOS SDK.

- [iOS Integration Guide](ios_guide_new)

## iOS SDK Description

### iOS Version Support

- Supported iOS version is 6.0 and above.
- When supporting iOS version 10.0 and above, please note:
  - When configuring Notification Service Extension certificate, BundleID cannot be the same as Main Target, certificate needs to be configured separately.
  - Please set Deployment Target in Notification Service Extension to 10.0.
  - Delete the Target corresponding to Notification Service Extension in XCode 7 or lower versions.
  - In XCode 7 or lower versions, please delete the imported 'UserNotifications.framework'.
  - JiGuang no longer supports armv7 and armv7s architectures starting from JPush iOS SDK v4.9.0 and JCore iOS SDK v4.1.0.
  - JPush SDK v4.9.0 and JCore SDK v4.1.0 support iOS system version 11.0 and above.

### Composition

- [Please refer to iOS SDK Resource File Description](https://docs.jiguang.cn/jpush/client/iOS/ios_guide_new#resource-files)

### Precautions

- [Please refer to iOS FAQ](ios_faq)

## Significance of JPush APNs Notification

On iOS platform, only the official channel APNs can push notifications that can be delivered at any time. Generally developers deploy their own application servers to push to APNs Server.

What are the advantages of JPush iOS push compared to pushing directly to APNs?

- Reduce development and maintenance costs:
  - Application developers do not need to develop and maintain their own push server to interface with APNs.
  - After integrating JPush iOS SDK, no need to maintain and update device token yourself.
  - Push directly through JPush Web Portal, or call JPush HTTP protocol API to complete, greatly reducing development workload.
- Reduce operational costs:
  - JiGuang Push supports one push to both Android and iOS platforms simultaneously. Supports unified API and push interface.
  - JiGuang Push provides tag and alias binding mechanism, and provides very detailed user segmentation methods, making operation very simple and intuitive.
- Provide in-app push:
  - In addition to making APNs push simpler, also provides in-app message push. This is very necessary in scenarios like chat.

## JPush APNs Implementation

JPush APNs implementation can refer to an article in JiGuang community: [APNs Push Principle and Issues](https://community.jiguang.cn/article/464570)
