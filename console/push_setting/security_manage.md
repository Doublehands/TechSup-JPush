# Security Management
To prevent push accidents, JiGuang console provides security management settings. This document aims to guide users on how to set up security management on JiGuang console.
## IP Whitelist
### Description
Not filling this item means API calls have no IP restrictions. Once filled, means this AppKey only accepts push requests from specified IPs.
### Settings
Enter【Message Push】-【Push Settings】-【Security Management】-【IP Whitelist】page, fill in IP addresses that can be called and click save.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/16433640419938.jpg)

## Push Audit
### Description
After creating push, need audit personnel to audit and pass before delivering messages.
> Even if you have audit permission for this application, you cannot audit push requests sent from your own account.

**Audit Personnel**

- You can select any account with audit permission to perform audit operations.
- By default administrator has audit permission. You can also select sub-accounts under administrator to perform audit operations on pushes for this application.
- If there are no other sub-accounts, can contact administrator to add sub-accounts and assign this application's push audit permission to sub-accounts.

**Audit Target**

- Currently only supports auditing push requests sent from JiGuang official website pages.

### Settings
1. Click to enable "Enable Push Audit".<br />2. Select audit personnel, click save.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/16433640514335.jpg)

## Blacklist Word Management
### Description
After enabling, message content will be checked for blacklist words when sending messages. Maximum 100 blacklist words can be added.
### Settings
1. Click to enable "Perform push content blacklist word detection".<br />2. Add blacklist words, select enable/disable.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/16433640603518.jpg)
<br />![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/16433640684890.jpg)

## Avoid Duplicate Sending
### Description
After enabling, absolutely avoids same message being repeatedly sent to single user on same day from technical level.
### Settings
Click to enable "Avoid Duplicate Sending".![](https://img.jiguang.cn/docs/2023/jpush/console/push_setting/assets/16433640763358.jpg)	
