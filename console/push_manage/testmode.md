# Test Mode
To solve developers' challenge of distinguishing test users from production users in push functions, we launched new test module function. This function ensures each push only reaches test users, without manual marking or creating multiple applications, simplifying operational process, improving push efficiency, making testing more accurate and efficient.

## Usage Steps
1. Add「Test Devices」:
Supports adding/deleting/modifying devices through JiGuang WebPortal, also supports adding/deleting/modifying devices through Reset API interface, see details below.
<br/>
2. Specify**「Test Mode」**to deliver push:
Supports sending through JiGuang WebPortal, also supports sending through Reset API interface, see details below.
<br/>
3. View「Test Records」:
Only supports viewing through JiGuang WebPortal.

## WebPortal

### Test Devices
On【Push Management】-【Test Mode】-【Test Devices】page add test devices. Subsequent test messages will only be sent to target users in test device list.<br />
![](https://img.jiguang.cn/docs/2025/jpush/console/push_manage/assets/test_mode_01.png)

### Test Messages
On【Push Management】-【Test Mode】-【Test Messages】page can create test mode push messages, supports several types:「Notification Message」,「Custom Message」,「In-App Message」,「Real-Time Activity Message」. Its functional logic, operations and usage methods are same as <a href="https://docs.jiguang.cn/jpush/console/push_manage/creat">formal create push</a>, difference is target population here only targets test devices.<br />
![](https://img.jiguang.cn/docs/2025/jpush/console/push_manage/assets/test_mode_02.png)

### Test Records
After test message is sent, can view sending records through dedicated【Push Management】-【Test Mode】-【Test Records】page. Its functional logic, operations and usage methods are same as <a href="https://docs.jiguang.cn/jpush/console/push_manage/record">formal push records</a>, difference is this page only displays test records.<br />
![](https://img.jiguang.cn/docs/2025/jpush/console/push_manage/assets/test_mode_03.png)


## API

### Test Device Management API
Supports adding, deleting, querying, modifying test devices through Rest API interface. This part of interface can refer to document: <a href="https://docs.jiguang.cn/jpush/server/push/rest_api_v3_device#test-device-management-vip">Test Device Management</a>.<br />

### Create Test Mode Message API
When interfacing using Push API interface, [options.test_model](https://docs.jiguang.cn/jpush/server/push/rest_api_v3_push#test-mode-description) field in protocol indicates whether test mode message:
- false: Formal mode message (default value)
- true: Test mode message
According to actual business scenario, specify options.test_model field as corresponding value to push.
