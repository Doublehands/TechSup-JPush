# Vendor Channel Parameter Application Guide

This document aims to guide users to obtain vendor channel push parameters and complete vendor parameter configuration on JiGuang Console.


## HarmonyOS Parameter Acquisition
### Register Huawei Developer Account
Enter [Huawei Developer Alliance](https://developer.huawei.com/consumer/cn/), register Huawei developer account, details refer to [Register Account](https://developer.huawei.com/consumer/cn/doc/start/registration-and-verification-0000001053628148).

### Create Project
> Whether to create new project, developers need to choose according to actual business situation. If no need to create new project, directly view subsequent steps.<br>

![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm1.png)
> As shown above, if you don't have "PUSH" entrance, you can also directly select【Launch and Promotion Services】-【AppGallery Connect】to enter Huawei AGC console, then select【My Projects】-【Add Project】.<br/>

![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm2.png)
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm3.png)
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm4.png)
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm5.png)

### Enable Push API Service
Enter [Huawei Developer Alliance - Management Center Homepage](https://developer.huawei.com/consumer/cn/console/overview), select【API Services】-【My API】- select just created project -【Apply for New HMS API Service】- select【Push Service】-【Enable】service
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm6.png)
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm7.png)
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm8.png)

### Get Service Key
Enter [Huawei Developer Alliance - Management Center Homepage](https://developer.huawei.com/consumer/cn/console/overview), select【Credentials】- create【Service Account Key】-【Download and Save】service account key JSON file
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm9.png)
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm010.png)

### Create HarmonyOS Application Under Project
> If you haven't created project on Huawei official website yet, please create project first, refer to [Create Project](#create-project).<br>

Enter [Huawei Developer Alliance - Management Center Homepage](https://developer.huawei.com/consumer/cn/console/overview), select【Ecosystem Services】-【Application Services】-【Development Services】-【Push】, then【Enable】push service.
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm00.png)
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm04.jpg)
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm05.png)
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm06.png)

> Special attention, after HarmonyOS application is created, you must remember to configure application "SHA256 Certificate/Public Key Fingerprint": click "Add Public Key Fingerprint (HarmonyOS API 9 and above)" after "SHA256 Certificate/Public Key Fingerprint", [select certificate file corresponding to "Configure Signing" when integrating SDK](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_guide#integration-method).<br>

![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm11.png)

## JiGuang Platform HarmonyOS Configuration
Enter【JiGuang Console】-【Message Push】-【Push Settings】-【Integration Settings】page, select【HarmonyOS】platform, fill in package name, upload service key JSON file, save configuration.
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hmos08.png)

## JiGuang Platform Enable HarmonyOS Channel
Enter【JiGuang Console】-【Message Push】-【Push Settings】-【Integration Settings】page, select【HarmonyOS】platform, "Enable" HarmonyOS channel.
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hmos09.png)


## HarmonyOS Channel Receipt Configuration Guide

After completing HarmonyOS vendor channel SDK integration, developers need to enable and configure message receipt on Huawei Open Platform, so that HarmonyOS's delivery statistics and other data can be called back to JiGuang platform. Specific operations are as follows:

1. Log in to Huawei [AppGallery Connect website](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html).

2. Click "My Projects", find your project in project list, navigate to "Configuration" tab through **Growth**-**Push Service**-**Configuration**.

3. On this page you can choose to configure project-level receipt or application-level receipt. Note that project-level receipt message receiving URL address takes effect for all applications under this project. If you configure both project-level receipt and application-level receipt addresses, application-level receipt address information will be obtained first.

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16704812651554.jpg)<br/>
4. Here take application-level receipt as example, select application that needs to configure receipt, click "Enable" application receipt status.<br/>
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16704812993634.jpg)<br/>
5. Enter receipt parameter configuration, create new receipt.<br/>
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16704816216665.jpg)<br/>
  
6. After clicking "Create New Receipt", need to configure following parameters.<br/>
- Receipt Name: Fill in custom name.
- Callback Address: `https://xpnscb.jpush.cn/v3/hmpnsreport`
- **Supported Version: Must select Huawei V2 version.**

![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hmhz.png)<br/>

7. Click "Test Receipt" to perform function test on receipt address, click "Submit" to complete receipt creation.
  
