# 厂商通道参数申请指南

本文旨在指导用户获取厂商通道的推送参数，并完成极光控制台上的厂商参数配置。


## 鸿蒙参数获取
### 注册华为开发者账号
进入 [华为开发者联盟](https://developer.huawei.com/consumer/cn/)，注册华为开发者账号，详情参考 [注册账号](https://developer.huawei.com/consumer/cn/doc/start/registration-and-verification-0000001053628148)。

### 创建项目
> 是否新建项目，开发者需根据实际业务情况，酌情选择。如果不需要新建项目，则直接查看后续步骤。<br>

![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm1.png)
> 如上图，如果您没有「PUSH」入口，也可以直接选择【上架及推广服务】-【AppGallery Connect】 进入华为AGC控制台，然后选择【我的项目】-【添加项目】。<br/>

![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm2.png)
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm3.png)
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm4.png)
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm5.png)

### 启用推送API服务
进入 [华为开发者联盟-管理中心首页](https://developer.huawei.com/consumer/cn/console/overview)，选择【API服务】-【我的API】-选择刚创建的项目-【申请新的 HMS API 服务】- 选择【推送服务】-【启用】服务
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm6.png)
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm7.png)
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm8.png)

### 获取服务密钥
进入 [华为开发者联盟-管理中心首页](https://developer.huawei.com/consumer/cn/console/overview)，选择【凭证】- 创建【服务账号密钥】- 【下载保存】服务账号密钥JSON文件
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm9.png)
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm010.png)

### 项目下创建鸿蒙应用
> 如果您在华为官网还未创建项目，请先创建项目，参考 [创建项目](#创建项目)。<br>

进入 [华为开发者联盟-管理中心首页](https://developer.huawei.com/consumer/cn/console/overview)，选择【生态服务】-【应用服务】-【开发服务】-【Push】,然后【开通】推送服务。
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm00.png)
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm04.jpg)
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm05.png)
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm06.png)

> 特别注意，鸿蒙应用创建完成后，您一定要记得配置应用「SHA256证书/公钥指纹」：点击“SHA256证书/公钥指纹”后的“添加公钥指纹（HarmonyOS API 9及以上）”，[选择您集成 SDK 时「配置签署」对应的证书文件](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_guide#集成方式)。<br>

![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hm11.png)

## 极光平台鸿蒙配置
进入【极光控制台】-【消息推送】-【推送设置】-【集成设置】页面，选择【HarmonyOS】平台，填写包名、上传 服务密钥JSON文件，保存配置即可。
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hmos08.png)

## 极光平台启用鸿蒙通道
进入【极光控制台】-【消息推送】-【推送设置】-【集成设置】页面，选择【HarmonyOS】平台，「启用」鸿蒙通道。
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hmos09.png)


## 鸿蒙通道回执配置指南

完成鸿蒙厂商通道 SDK 集成后，需要开发者在华为开放平台开通并配置消息回执，方可把鸿蒙的送达统计等数据回调到极光平台，具体操作如下：

1.登录华为 [AppGallery Connect网站](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)。

2.点击“我的项目”，在项目列表中找到您的项目，通过**增长**-**推送服务**-**配置**导航到“配置”页签。

3.在该页面可以选择配置项目级回执或者应用级回执，需要注意的是项目级回执消息接收 URL 地址，对该项目下所有应用生效。如果您同时配置了项目级回执和应用级回执地址，则优先获取应用级回执地址信息。

![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16704812651554.jpg)<br/>
4.这里以应用级回执举例，选择需要配置回执的应用，点击“开通”应用回执状态。<br/>
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16704812993634.jpg)<br/>
5.进入回执参数配置，新建回执。<br/>
![](https://img.jiguang.cn/docs/2023/jpush/client/Android/assets/16704816216665.jpg)<br/>
  
6.点击“新建回执”后，需要配置如下参数。<br/>
- 回执名称：填写自定义名称。
- 回调地址： `https://xpnscb.jpush.cn/v3/hmpnsreport`
- **支持版本：请一定选择华为 V2 版本。**

![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/hmhz.png)<br/>

7.点击“测试回执”可以对回执地址进行功能测试，点击“提交”完成回执的创建。
  
