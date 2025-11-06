# Geofence
This document aims to guide users on how to use geofence function on JiGuang console.
## Geofence Description
Geofence is using a virtual fence to enclose a virtual geographic boundary. When users enter, leave or are inside this area, phones can receive automatic notifications. Achieves accurate message push, pushing useful information to right people in right places. Currently geofence only supports pushing through JiGuang console.
## Create Geofence
1. Enter【Message Push】-【Configuration Management】-【Geofence】page, click "Create Geofence".<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16432674591709.jpg)
<br />2. Input address that needs to be located in search box, click address on map to create geofence.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16432674682936.jpg)
<br />3. Fill in fence name and fence radius.
### Fence Settings

- Repeat Reminder: Can set frequency for weekly, daily, per push. If frequency not set during creation, default trigger frequency is: 60 minutes. Display frequency minimum per message is 3 minutes, increments every 3 minutes. For example: setting per message frequency to 100 seconds, trigger frequency is 3 minutes; setting per message frequency to 300 seconds, trigger frequency is 6 minutes.
- Status Setting: Represents trigger condition is enter, leave, inside circle.
- End Time: Time when geofence expires.
- Fence Type:
    - Trigger Display: After SDK client triggers geofence condition, push message displays directly.<br /> 
    - Trigger Callback (only provided for VIP applications): After SDK client triggers geofence condition, will callback information such as client registration_id that meets conditions and geofence ID value to user, to meet personalized push scenarios.
  
![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16432675164829.jpg)

## Edit Geofence
On【Geofence】page, click "Edit" to modify already created "Geofence".<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16432675242905.jpg)

## Delete Geofence
On【Geofence】page, click "Delete", after secondary confirmation can delete this geofence.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16432675329130.jpg)

## Use Geofence
On【Create Push】page, in【Advanced Settings】module select geofence that needs to be pushed, can deliver messages to users who trigger conditions.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16432675417478.jpg)

## iOS Precautions
When iOS creates notification messages for geofence delivery, actually delivers geofence information through silent notifications. Due to iOS 14 and later versions, silent notifications have push quantity limits, directly delivering notification messages will often result in not receiving pushes. Therefore recommend creating custom messages for geofence push:<br />1. Create custom message, after client triggers geofence callback, APP processes and displays custom message.<br />2. Paid users can use trigger callback service to complete personalized push.

- When creating geofence, select "Trigger Callback".
- Create custom message. When geofence callback is triggered, SDK will callback information such as registration_id that meets conditions and geofence ID value to user server. Users can complete personalized push based on receipt information. Details [contact sales](https://www.jiguang.cn/accounts/business_contact?fromPage=push).

![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16432675514049.jpg)
