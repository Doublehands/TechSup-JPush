# Vendor Channel Callback Configuration Guide

To help customers track and analyze push effectiveness and continuously improve and optimize push strategies, JiGuang Push provides data statistics and display functions for delivery, display, click, and other stages of vendor channels. However, different vendor channels have different levels of support for delivery, display, and click data callbacks. **Huawei**, **Meizu**, and **Honor** vendor channel delivery data cannot be obtained directly and requires developers to configure accordingly.
>Note: Currently, JiGuang SDK already supports statistics for vendor click data. It is recommended to integrate SDK version 4.2.2 and above to support click event reporting and statistics for notification messages.

| Vendor Channel  | Delivery Support | Display Support | Click Support | Configuration Required |
|:-------- | :---------- | :---------- | :---------- | :----------|
| Huawei Channel  |      Yes      |      No      |      No      |    **Yes**    |
| Meizu Channel  |      Yes      |      No      |      Yes      |    **Yes**    |
| Honor Channel  |      Yes      |      No      |      No      |    **Yes**    |
| Xiaomi Channel  |      Yes      |      Yes      |      Yes      |      No      |
| OPPO Channel |      Yes      |      No      |      No      |      No      |
| vivo Channel (Old Callback) |      Yes      |      No      |      No      |      No      |
| vivo Channel (New Callback) |      Yes      |      Yes      |      No      |      **Yes**      |
| FCM Channel  |      Yes      |      No      |      No      |      No      |
| ASUS Channel  |      Yes      |      Yes      |      Yes      |      No      |

>- OPPO Channel: Delivery callback only available for single push.
>- FCM Channel: Delivery callback only available when device is active in foreground.
>- vivo Channel: The official currently provides new callback functionality (the old callback functionality on the official website is still available but may be discontinued in the future). If developers do not configure on the JiGuang platform, the old callback is used by default; it is recommended to switch to the new callback functionality as soon as possible. Note: After using the new callback, the old callback functionality will become invalid. If you need to use the new callback, please refer to the following text to complete the JiGuang platform side configuration.

## Huawei Channel Delivery Callback Configuration Guide

After completing Huawei vendor channel SDK integration, developers need to enable and configure message callbacks on the Huawei Open Platform to send Huawei's delivery statistics and other data back to the JiGuang platform. The specific steps are as follows:

1. Log in to Huawei [AppGallery Connect Website](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html).

2. Click "My Projects", find your project in the project list, and navigate to the "Configuration" tab through **Growing** - **Push Service** - **Configuration**.

3. On this page, you can choose to configure project-level callback or application-level callback. Note that the project-level callback message receiving URL address takes effect for all applications under the project. If you configure both project-level callback and application-level callback addresses, the application-level callback address information will be obtained first.

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16704812651554.jpg)<br/>
4. Here, taking application-level callback as an example, select the application that needs callback configuration and click "Enable" application callback status.<br/>
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16704812993634.jpg)<br/>
5. Enter callback parameter configuration and create a new callback.<br/>
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16704816216665.jpg)<br/>
  
6. After clicking "New Callback", you need to configure the following parameters.<br/>
- Callback Name: Fill in a custom name.
- Callback Address: `https://xpnscb.jpush.cn/v3/hpnsreport`
- **Supported Versions: Huawei V1 and V2 versions are both adapted by JiGuang. Whether V1 or V2 version, developers can configure according to the above information.**

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16704817259490.jpg)<br/>

7. Click "Test Callback" to functionally test the callback address, and click "Submit" to complete the creation of the callback.
  

## Meizu Channel Delivery Callback Guide

After completing Meizu vendor channel SDK integration, developers need to enable and configure message callbacks on the Flyme Push platform to send Meizu's delivery statistics and other data back to the JiGuang platform. The specific steps are as follows:

1. Log in to [Meizu Flyme Push Platform](http://push.meizu.com/), select the application that needs push service enabled, and click `Open Application`.

![jpush_android_3m](https://img.jiguang.cn/docs/2021/jpush/client/image/mzhelp-1.png)

2. In the image, select **Open Application** - **Configuration Management** - **Callback Management** to enter the callback management page.

  ![jpush_android_3m](https://img.jiguang.cn/docs/2021/jpush/client/image/mzhelp-2.png)

4. Fill in the callback address: `https://xpnscb.jpush.cn/v3/mzpnsreport` 

5. Activate callback: **Must** contact JiGuang technical support at support@jiguang.cn via email to activate the callback function after completing the above steps.
> Note:
>
> Meizu channel callback activation can only be performed after configuring the callback address in the Flyme Push backend, so developers need to contact JiGuang official technical support via email for backend activation after completing callback settings. Email should note:<br/>
> appkey: Your JiGuang appkey, Application: Activate Meizu Callback, Screenshot of completed configuration on Meizu official website.

## Honor Channel Delivery Callback Configuration Guide

After completing Honor vendor channel SDK integration, developers need to enable and configure message callbacks on the Honor Developer Service Platform to send Honor's delivery statistics data back to the JiGuang platform. The specific steps are as follows:<br/>
1. Log in to [Honor Developer Service Platform](https://developer.hihonor.com/cn).<br/>
2. Select **Open Capabilities** - **Push Service** to enter the push service page.<br/>
3. Select the application that needs callback configuration, click "Application Callback" to enter the application callback page.<br/>
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16678139962075.jpg)


4. Click "Add Callback" to enter the callback configuration page.<br/>
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16678140259095.jpg)




5. After entering the callback configuration page, you need to fill in the callback name and callback address.<br/>
- Callback Name: Fill in a custom name.<br/>

- Callback Address: `https://xpnscb.jpush.cn/v3/honorreport`<br/>

- Callback Scope: Check both "Delivery Callback" and "Click Callback"<br/>


![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16678140414758.jpg)



## vivo Channel Delivery Callback Configuration Guide

vivo vendor provides new callback functionality interface. Compared to the old interface, callback data is richer and can collect more data indicators. It is recommended to upgrade to the new callback functionality as soon as possible;<br/>
After using the new callback, the old callback functionality will become invalid. Refer to [vivo Message Callback Description](https://dev.vivo.com.cn/documentCenter/doc/681);<br/>
The new callback functionality requires developers to enable and configure message callbacks on the vivo Open Platform (old interface does not require this) to send vivo vendor callback delivery statistics and other data back to the JiGuang platform. The specific steps are as follows:

1. Log in to vivo [vivo Open Platform](https://vpush.vivo.com.cn).

2. Find your application in the "All Applications" list, through **Application Management** - **Application Information** - **APP Callback Address**, select "Enable" APP callback function. You need to configure the following parameters.<br/>
- Callback Address: `https://xpnscb.jpush.cn/v3/vpnsreport`

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/vivo_callback_step.png)<br/>


3. **「Important Step」** After completing all the above configuration steps, you must also remember that when delivering push notifications, you must specify the vivo callback ID value, which is the ID value marked in the screenshot of "Step 2" above (fill in according to your actual value).<br/>

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/vivo_callback_step_03.png)<br/>

**When pushing through webPortal console, be sure to fill in the vivo callback_id value, otherwise vendor callback data cannot be obtained.**<br/>
- Corresponds to the options.third_party_channel.vivo.callback_id field in JiGuang Push API.

| Keyword | Type | Option | Meaning | Description |
| --- | --- | --- | --- | --- |
| callback_id | string | Optional | vivo callback ID | <li>Only valid for vivo channel.<li>Enter a unique callback ID to specify the callback address and configuration for this downstream message. This callback ID can be viewed in <a href="https://dev.vivo.com.cn/documentCenter/doc/681#w2-33657032">vivo callback parameter configuration</a>. |

Example as follows:
```java
{
  "options":{
    "third_party_channel":{
      "vivo":{
        "callback_id":"Callback ID value generated by vivo push platform"
      }
    }
  }
}

```

