# User Segmentation
This document aims to guide users on how to use user segmentation function on JiGuang console.
## Create User Segmentation
Enter【JiGuang Console】-【Message Push】-【Configuration Management】-【User Segmentation】page, click "Create User Segmentation".<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431938526040.jpg)
<br />On【Create User Segmentation】page need to fill in group name and configure at least one segmentation dimension.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431938602158.jpg)

### Tag Filtering
Same as tags when pushing, tag setting is done through client API.
>- Meet Any One: Union relationship between tags.
>- Meet All Simultaneously: Intersection relationship between tags.

![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431938737208.jpg)

### Geographic Location
Add user belonging city and province, can also refine results by adding excluded areas. Example: If select Guangdong Province and exclude Shenzhen City, will push to all non-Shenzhen Guangdong users.![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431938806802.jpg)

### Active Users
Users who opened APP within statistical time range are recorded as "Active Users". Example: Active within 3 days means users opened application in last 3 days.![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431938890331.jpg)

### System Version
iOS version filtering: Can filter by iOS system version condition. System version refers to operating system version, such as: iOS 7.1.<br />Android version filtering: Can filter by Android system version condition. System version refers to operating system version, such as: Android 4.2.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431938958586.jpg)

### Application Version
Application APP's version number, such as: APP iOS version 1.0, APP Android version 2.0.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431939036276.jpg)

### Release Channel
Application's channel number for listing on specified app markets.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431939105025.jpg)

### Smart Tags
Different from push tag concept, smart tags are property tags dynamically applied to clients by JiGuang through big data analysis.
> - Can add multiple properties. Intersection relationship between properties.
> - Can select multiple values after one property. Union relationship between values.

![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431939173910.jpg)

### Online Users
Users who had connection with JPush server within statistical time range are recorded as "Online Users". Example: For Android applications, even if user did not open but if online in background also counts as online user. For iOS applications "online" is same as "active".<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431939237448.jpg)

### Registered Users
Users who open APP for first time will initiate registration to JPush server, as registered users (also new users).<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431939312703.jpg)

## Edit User Segmentation
On【User Segmentation】page, click "Edit" to modify already created "User Segmentation".<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431939429069.jpg)

## Quick Create
On【User Segmentation】page, click "Quick Create". This operation will jump to create user segmentation page and copy and fill existing application user segmentation conditions into creation page, convenient for you to quickly create a new user segmentation.![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431939501611.jpg)

## Delete User Segmentation
On【User Segmentation】page, click "Delete", after secondary confirmation can delete this user segmentation.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431939693340.jpg)

## Use User Segmentation
On【Create Push】page, after configuring push parameters, target population select "User Segmentation Push" - already created user segmentation, can push to users of this user segmentation.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/config_manage/assets/16431939769223.jpg)
