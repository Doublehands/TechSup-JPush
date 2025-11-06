# Vendor Channel Parameter Application Guide

This document aims to guide users to obtain vendor channel push parameters and complete vendor parameter configuration on the JiGuang Console.
## Market Release Requirements
Some vendors require applications to be released on the app market before push services can be used normally. For details, refer to the table below:

| Vendor Channel | Market Release Required | Description |
|:---|:---|:---|
| Xiaomi | **Yes** | Need to register enterprise developer account, see [Xiaomi Parameter Acquisition](/jpush/client/Android/android_3rd_param#小米参数获取).|
| Huawei | No | Individual developer account is sufficient, see [Huawei Parameter Acquisition](/jpush/client/Android/android_3rd_param#华为参数获取). |
| Meizu | No | Individual developer account is sufficient, see [Meizu Parameter Acquisition](/jpush/client/Android/android_3rd_param#魅族参数获取). |
| vivo | **Yes** | Need to register enterprise developer account, see [vivo Parameter Acquisition](/jpush/client/Android/android_3rd_param#vivo-参数获取). |
| OPPO | **Yes** | Need to register enterprise developer account, see [OPPO Parameter Acquisition](/jpush/client/Android/android_3rd_param#oppo-参数获取). |
| FCM | No | Individual developer account is sufficient, see [FCM Parameter Acquisition](/jpush/client/Android/android_3rd_param#fcm-参数获取). |
| Honor| No | Need to register enterprise developer account, see [Honor Parameter Acquisition](/jpush/client/Android/android_3rd_param#荣耀参数获取).|



## Xiaomi Parameter Acquisition

### Register Xiaomi Developer Account

Go to [Xiaomi Open Platform](https://dev.mi.com/console/) to register a Xiaomi developer account. For details, refer to [Developer Account Registration and Authentication Operation Guide](https://dev.mi.com/xiaomihyperos/documentation/detail?pId=1145).

### Create Application

1. Go to [Management Console] and select Message Push.

> If logged in with a personal account, it will display "Sorry, you currently do not have push/review permissions."

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424086180664.png)
2. Create application.<br />![](https://img.jiguang.cn/docs/2025/jpush/client/Android/assets/xm_add_app01.png)


3. Fill in application information and click Create.
> Application package name must match the package name you filled in on JiGuang's official website.

![](https://img.jiguang.cn/docs/2025/jpush/client/Android/assets/xm_add_app02.png)


4. On the Complete Application Information page, directly click Save.
### Enable Push Service

1. Go to [Push Operation Platform] - [Application List] page, click "Enable Push" for the corresponding application name.![](https://img.jiguang.cn/docs/2025/jpush/client/Android/assets/xm_add_app03.png)

2. Check the Xiaomi Push access cooperation agreement and click "Enable".![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424087292248.jpg)
  
### Obtain Application Information
Go to [Push Operation Platform] - [Application Information] page to view application information.<br />![](https://img.jiguang.cn/docs/2025/jpush/client/Android/assets/xm_add_app04.png)
<br />![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424098060082.jpg)

## Xiaomi Channel Parameter Configuration
Go to [JiGuang Console] - [Push Notification] - [Push Settings] - [Integration Settings] page, fill in parameters: AppKey, AppID, AppSecret, DefaultTitle, and click "Enable".
> DefaultTitle default title is customizable, it is recommended to use the application name.

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424098176810.jpg)
<br />

## Huawei Parameter Acquisition
### Register Huawei Developer Account
Go to [Huawei Developer Alliance](https://developer.huawei.com/consumer/cn/) to register a Huawei developer account. For details, refer to [Register Account](https://developer.huawei.com/consumer/cn/doc/start/registration-and-verification-0000001053628148).
### Create Project
> Whether to create a new project, developers need to choose based on actual business situation. If you don't need to create a new project, directly refer to the following steps.<br/>

1. Click "Management Center" to enter the [Management Center] page.
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424098290165.jpg)

2. Select [Development Services] - [PUSH].
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424098602852.jpg)

> As shown above, if you don't have a "PUSH" entry, you can also directly select [Release and Promotion Services] - [AppGallery Connect] to enter Huawei AGC console, then select [My Projects] - [Add Project].<br/>

3. Add a new project and fill in the project name.
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424098709140.jpg)


### Enable Push Service

1. On [Project Settings] - [Push Service] page, click Enable Now.![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424100356925.jpg)
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424100451491.jpg)

2. Select data storage location![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424110806480.jpg)
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424111239847.jpg)

3. Go to [Project Settings] - [API Management] page and enable push service permissions.![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424111405233.jpg)

4. Go to [Project Settings] - [General] page and click Add Application.
> Application package name must match the package name you filled in on JiGuang's official website.

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424111546117.jpg)
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424111643479.jpg)
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424111800976.jpg)

### Obtain Application Information
Go to [Project Settings] - [General] page to view application information.
- The General page contains project and application Client ID and Client Secret. The corresponding parameters are different, please scroll down to the bottom of the page to obtain the application's Client ID and Client Secret.
- Need to add [SHA256 certificate fingerprint](https://www.jianshu.com/p/81c6c7d3390a) for packaging. SHA256 certificate fingerprint must be consistent with your own packaging certificate.
- Download agconnect-services.json file, which needs to be configured in the app directory during SDK integration.
- If you modify project, application information, or development service settings, you need to re-download and configure the agconnect-services.json file.![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424112197516.jpg)

## Huawei Channel Parameter Configuration
Go to [JiGuang Console] - [Push Notification] - [Push Settings] - [Integration Settings] page, fill in parameters: AppID, AppSecret, DefaultTitle, and click "Enable".
> DefaultTitle default title is customizable, it is recommended to use the application name.

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424113891462.jpg)

## Meizu Parameter Acquisition
### Register Meizu Developer Account
Go to [Flyme Push Platform](https://open.flyme.cn/service?type=push) to register a Meizu developer account. For details, refer to [Developer Registration](https://open.flyme.cn/docs?id=168).
### Create Application

1. Go to [Console] - [Flyme Push] page.
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424114050720.jpg)

2. Create new application.
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424114169641.jpg)

3. Fill in application information and click Create.
> Application package name must match the package name you filled in on JiGuang's official website.

​![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424114426013.jpg)

### Obtain Application Information

1. Select "Open Application" in the application list.![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424114553385.jpg)

2. Go to [Configuration Management] page to view application information.
> Meizu's AppID consists of 6 digits, please obtain parameters correctly.

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424114645491.jpg)
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424114733790.jpg)

## Meizu Channel Parameter Configuration
Go to [JiGuang Console] - [Push Notification] - [Push Settings] - [Integration Settings] page, fill in parameters: AppKey, AppID, AppSecret, DefaultTitle, and click "Enable".
> DefaultTitle default title is customizable, it is recommended to use the application name.

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424114842075.jpg)
<br />

## vivo Parameter Acquisition
### Register vivo Developer Account
Go to [vivo Developer Platform](https://dev.vivo.com.cn/openAbility/pushNews) to register a vivo developer account. For details, refer to [Enterprise Developer Registration](https://dev.vivo.com.cn/documentCenter/doc/2).
### Create Application

1. Go to [Management Center] - [Apps & Games] page and click [Create Application].![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424114949204.jpg)

2. Fill in application information and click Create.
> If the application is not released on the app market, push permissions are restricted. You cannot send official messages on vivo's official Web interface and API backend, but you can send test messages to configured test devices on the API backend for testing.

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424115049961.jpg)

### Apply for Push Service

1. Go to [Management Center] - [Message Push] page.![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424115157846.jpg)

2. Click Push Application, select the application name you need to apply for, and submit the application.![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424115235263.jpg)
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424115319772.jpg)


### Obtain Application Information
Go to [Push Operation Platform] - [Application Information] page to view application information.![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424115441079.jpg)
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424115545323.jpg)

## vivo Channel Parameter Configuration
Go to [JiGuang Console] - [Push Notification] - [Push Settings] - [Integration Settings] page, fill in parameters: AppKey, AppID, AppSecret, DefaultTitle, and click "Enable".
> DefaultTitle default title is customizable, it is recommended to use the application name.

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424122223374.jpg)

## OPPO Parameter Acquisition
### Register OPPO Developer Account
Go to [OPPO Open Platform](https://open.oppomobile.com/home/index/management) to register an OPPO developer account. For details, refer to [OPPO Enterprise Developer Account Registration](https://open.oppomobile.com/new/developmentDoc/info?id=10446).
### Create Application

1. Go to [Management Center] - [Application Service Platform] page.![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424122331586.jpg)

2. Click Create Application. For details, please refer to [Application Access Process](https://open.oppomobile.com/wiki/doc#id=10035).![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424122439449.jpg)

### Enable Push Service

1. Go to [Management Center] - [Application Services] - [Mobile Services] - [Push Service] page.![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424122532967.jpg)

2. Click "Apply for Access".![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424122613451.jpg)

3. On the Message Push page, select the application that needs to enable push service and select "Apply to Enable".
> - Push testing permission can only be used for testing, each application has 1000 messages per day.
> - Push official permission requires re-applying for "Notification Bar Push" permission (can only apply after resources are released).

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424122707896.jpg)

4. After approval, the status displays "Enabled".![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424122900974.jpg)

### Obtain Application Information
On the mobile application list page, select the application you want to view to see application details.
> appserversecret is the required Master Secret parameter for JiGuang Console.

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424122980925.jpg)

## OPPO Channel Parameter Configuration
Go to [JiGuang Console] - [Push Notification] - [Push Settings] - [Integration Settings] page, fill in parameters: AppKey, AppID, AppSecret, MasterSecret/AppServerSecret, DefaultTitle, and click "Enable".
> DefaultTitle default title is customizable, it is recommended to use the application name.

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424123064073.jpg)

## FCM Parameter Acquisition

> [Important]: Starting from June 20, 2024, FCM legacy API has been discontinued. Please switch to FCM new API service as soon as possible according to the following configuration.

### Create Project

1. Go to [Firebase](https://firebase.google.com/?hl=zh-cn) and log in to your Google account.<br/>
2. Click "Add Project".![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424123149820.jpg)

3. After creating the project, click the project to enter project details.![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424123221585.jpg)

### Create Application

1. Click the Android application icon to create application.![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424123309699.jpg)

2. Fill in application information.
> Application package name must match the package name you filled in on JiGuang's official website.

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424123399709.jpg)
3. Download google-services.json file, which needs to be configured in the app directory during SDK integration.<br />![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16424123510420.jpg)

### Obtain Application Information
Click to enter [Project Settings] page, select "Cloud Messaging", and enable the new version messaging API rights.
![](https://img.jiguang.cn/docs/2024/jpush/client/Android/assets/fcm.jpeg)
<br />
Obtain the JSON file containing FCM service account key.
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/fcm_setting02.png)

## FCM Channel Parameter Configuration
Go to [JiGuang Console] - [Push Notification] - [Push Settings] - [Integration Settings] page, upload the JSON file containing FCM service account key, and click "Enable".
<br />![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/fcm_setting01.png)

> For how to obtain JSON file containing FCM service account key, refer to: [FCM Service Account Generate Private Key File](https://firebase.google.com/docs/cloud-messaging/migrate-v1?hl=zh&authuser=0#provide-credentials-manually)

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/fcm_setting02.png)


## Honor Parameter Acquisition
### Register Honor Developer Account

- Go to [Honor Developer Service Platform](https://developer.hihonor.com/cn) to register an Honor developer account. For details, refer to [Account Registration Process](https://developer.hihonor.com/cn/doc/guides/100272).
- Complete [Enterprise Developer Certification](https://developer.hihonor.com/cn/doc/guides/100713).

### Create Application
1. Go to [Management Center] page.
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16545926816771.jpg)

2. Click [Push Service] to enter push service list page.
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16545928695074.jpg)

3. Select "Apply for Push Service" to enter application application page.
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16545929186459.jpg)

4. Select application type "Mobile Application" and "Server Application", fill in or select created product, fill in application package name and certificate fingerprint, agree to push service agreement and data processing addendum, and click "Submit" button.
> Need to add [SHA256 certificate fingerprint](https://www.jianshu.com/p/81c6c7d3390a) for packaging. SHA256 certificate fingerprint must be consistent with your own packaging certificate.

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16545932910063.jpg)

5. After submission, you can see the application name in the push list.
### Obtain Application Information
1. Click "View" to enter view push service details page to obtain application information.
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16545941076428.jpg)

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16545940620250.jpg)


## Honor Channel Parameter Configuration
Go to [JiGuang Console] - [Push Notification] - [Push Settings] - [Integration Settings] page, fill in parameters: App ID, Client ID, Client Secrect, App Secret, DefaultTitle, and click "Enable".
> DefaultTitle default title is customizable, it is recommended to use the application name.

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16546583507370.jpg)




## NIO Channel Parameter Acquisition
### Offline Email Application for Permissions
Currently, NIO Push has not launched an open platform. To enable push service, you can only apply via email.<br/>
Permission application email address: [zheng.lin@nio.com](mailto:zheng.lin@nio.com)<br/>
**Applicants need to provide the following information:**<br/>
• Application Name:<br/>
• Application Package Name:<br/>
• AppSign:<br/>
• Receipt Address: https://xpnscb.jpush.cn/v3/niopnsreport (**Please make sure to fill in this address**)<br/>
**After approval, NIO will provide the applicant with the following information via email:**<br/>
• AppId<br/>
• AppSecret<br/>


## NIO Channel Parameter Configuration
Go to [JiGuang Console] - [Push Notification] - [Push Settings] - [Integration Settings] page, fill in parameters: App ID, App Secret, DefaultTitle, and click "Enable".
> DefaultTitle default title is customizable, it is recommended to use the application name.

![](https://img.jiguang.cn/docs/2025/jpush/client/Android/assets/nio_setting.png)


