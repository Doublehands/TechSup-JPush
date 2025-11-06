# SDK 概述

## JPush Quick App SDK

针对 Android 快应用平台开发的推送 SDK，集成快速且简易，有效降低开发者的接入成本。

**注：JPush Quick App SDK 目前主要是基于 [快应用](https://doc.quickapp.cn/)推送协议实现，也同步支持小米、华为、OPPO 官方快应用推送平台。**

### 模块化的极光开发者 SDK

极光开发者服务 SDK 采用了模块化的使用模式，即一个核心（JCore）+N 种服务（JPush，JAnalytics，...）的使用方式，方便开发者使用某一项服务或多项服务，极大的优化了多模块同时使用时功能模块重复的问题。如下图：<br/>
![jiguang](https://img.jiguang.cn/docs/2021/jpush/client/image/sdk_model.png)

## 压缩包说明

供下载的 [JPush Quick App SDK](https://www.jiguang.cn/downloads/sdk/quickapp) 压缩包，包含以下部分：

- libs/jcore-quickapp-1.x.x.js
  - SDK core 开发包
- libs/jpush-quickapp-1.x.x.js
  - SDK push 开发包
- example
  - 是一个完整的 Quick App 项目，通过这个演示了 JPush SDK 的基本用法，可以用来做参考。

## 集成方式

参考：[快应用推送 SDK 集成指南](./quick_push_guide)

## 接口说明

参考：[快应用推送 SDK API](./quick_push_api)

## 技术支持

当出现问题时：

- 请仔细阅读文档，查看是否有遗漏。
- 给我们的 support 发邮件：[support&#64;jiguang.cn](mailto:support@jiguang.cn)

为了更快速的解决问题，在寻求帮助时，请提供下列信息：

- 提供 appKey
- 如果是 SDK 问题请提供对应的 SDK 版本和完整的日志记录
