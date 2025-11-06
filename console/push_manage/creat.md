# Create Push

This document aims to guide users on how to create notification messages, custom messages, in-app messages (rich media messages), real-time activity messages, A/B tests and other push tasks on JiGuang console.<br/>
And how to use AIGC to generate smart copy function.

## AI Smart Copy

- AIGC generated smart copy is a paid function. Currently in free trial period. During free trial period all applications can have up to 100 free smart copy generation opportunities daily. If wish to increase limit please [contact sales for consultation](https://www.jiguang.cn/accounts/business_contact?fromPage=push).
- Currently only supports using this function through JiGuang WebPortal console. Usage entrance pages are mainly「Notification Message」,「Custom Message」. Specific usage guide see below.

### Application Scenarios
Generating copy through AIGC can significantly improve operational personnel work efficiency and message click-through rate. Its application scenarios mainly include:
+ Intelligently Extract Key Information
  + Taking news and information APP as example, AIGC technology can accurately refine news core. Input original news text or fragment to quickly generate push content including title, summary and key information.
  + For novel reading industry, can input novel original text or outline. Through AIGC extract notification content title and content.

+ Optimize Existing Message Title Content
  + For e-commerce shopping APP, operators provide product details copy. AIGC will generate multiple attractive titles and descriptions based on keywords to help product promotion.
  + For learning tutoring APP, AI can optimize course introduction copy. Input original copy to generate title and content that more accurately matches user needs, promoting course registration.

### Usage Guide
On【Message Push】-【Push Management】-【Create Push】-【Notification Message】page or【Message Push】-【Push Management】-【Create Push】-【Custom Message】page, title and content section, previously only operational personnel could input title and content. Now supports AIGC generating title and notification content.
![](https://img.jiguang.cn/docs/2025/jpush/console/push_manage/assets/ai_content_01.png)

Click【AI Create Copy】button to enter content generation page. Requires operational personnel to input necessary information for automatic content generation.
![](https://img.jiguang.cn/docs/2025/jpush/console/push_manage/assets/ai_content_02.png)

Supports selecting different industries to generate relevant content符合industry characteristics. Usage instructions as follows:<br/>

#### All Industries - General Scenario
+ Generate Copy
  + Industry Background: Please select primary industry your application is in
  + Scenario Subdivision: Except book reading and e-commerce industries, other industries only have default general scenario. Book reading industry supports novel recommendation scenario and general scenario. E-commerce industry supports e-commerce marketing scenario and general scenario. If you希望have new subdivision scenarios, please [contact JiGuang](https://www.jiguang.cn/accounts/business_contact?fromPage=push).
  + Message Keywords/Description/Detailed Content: Different parameters separated by commas, such as describing product details, discount details, product selling points etc.
  + Tone Style: Different industries, different application scenarios and occasions, can use different tones to generate copy to make copy more vivid
  + Message Title Length Limit: Required, message title length limit, input range between 1~20
  + Message Body Length Limit: Required, message content length limit, input range between 1~50
  + Generate Plan Quantity: Default generates and returns 5 plans each time
  ![](https://img.jiguang.cn/docs/2025/jpush/console/push_manage/assets/ai_content_03.png)

+ Use Copy
  + Based on generated results, select copy you think is highest quality. Mouse hover click【Use】button on right side. AIGC generated copy will automatically fill into create push page title content input box
  ![](https://img.jiguang.cn/docs/2025/jpush/console/push_manage/assets/ai_content_04.png)

#### Book Reading - Novel Recommendation Scenario
If your application industry is book reading and scenario selected【Novel Recommendation】, then input content has slight changes compared to general scenario
+ Generate Copy
  + Industry Background: Please select primary industry your application is in
  + Scenario Subdivision: Book reading industry supports novel recommendation scenario and general scenario. If you希望have new subdivision scenarios, please [contact JiGuang](https://www.jiguang.cn/accounts/business_contact?fromPage=push).
  + Novel Introduction/Original Text/Title: Required, can fill in novel's simple introduction, novel essence original text fragment, novel main selling point information etc.
  + Novel Classification: Optional, can select multiple, input this novel's classification, such as sweet romance, enjoyable text, romance etc.
  + Tone Style: Can use different tones to generate copy to make copy more vivid
  + Message Title Length Limit: Required, message title length limit, input range between 1~20
  + Message Body Length Limit: Required, message content length limit, input range between 1~50
  + Generate Plan Quantity: Default generates and returns 5 plans each time
  ![](https://img.jiguang.cn/docs/2025/jpush/console/push_manage/assets/ai_content_05.png)

+ Use Copy
  + Output results and usage method same as general scenario

#### E-commerce Industry - E-commerce Marketing Scenario
If your application industry is e-commerce and scenario selected【E-commerce Marketing】, then input content has slight changes compared to general scenario
+ Generate Copy
  + Industry Background: Please select primary industry your application is in
  + Scenario Subdivision: E-commerce industry supports e-commerce marketing scenario and general scenario. If you希望have new subdivision scenarios, please [contact JiGuang](https://www.jiguang.cn/accounts/business_contact?fromPage=push).
  + Message Keywords/Product Description/Detailed Selling Points: Required, can fill in this product's detailed description, selling point information etc. Different keywords/product descriptions/detailed selling points separated by commas. For example: 299 yuan!, Noise-canceling headphones, Brand ProX, Bluetooth 5.3, 30-hour battery life
  + Product Name: Optional, input brand name + specific product name
  + Target Audience Characteristics: Optional, describe your target audience characteristics. Different audience characteristics separated by commas. For example: Commuters, Music enthusiasts, Frequent travelers
  + Tone Style: Can use different tones to generate copy to make copy more vivid
  + Message Title Length Limit: Required, message title length limit, input range between 1~20
  + Message Body Length Limit: Required, message content length limit, input range between 1~50
  + Generate Plan Quantity: Default generates and returns 5 plans each time
  ![](https://img.jiguang.cn/docs/2025/jpush/console/push_manage/assets/ai_content_06.png)

+ Use Copy
  + Output results and usage method same as general scenario


## Create Notification Message

Enter【Message Push】-【Push Management】-【Create Push】-【Notification Message】page to create push task. Parameter configuration instructions as follows:

### Basic Settings

- Target Platform: Select platform that needs push based on platform integrated SDK.
  - Before selecting platform need to set corresponding platform in【Push Settings】. <br /> 
  - Sub-accounts only support selecting platforms authorized by main account.

- Notification Title: Title of push message. Please try to avoid meaningless content like "test, testing, pure numbers" otherwise may be intercepted by vendors and unable to receive notification messages.
- Notification Content: Content of push message. Please try to avoid meaningless content like "test, testing, pure numbers" otherwise may be intercepted by vendors and unable to receive notification messages.
- Send Time: Select time to send
  - Immediately: Deliver message immediately.<br />
  - Scheduled: Send time can only be set to time 3 minutes after current time, and scheduled task cannot exceed one year.<br /> 
- Paced Push: Complete push within set time to reduce server pressure.
- Click Open Notification: Action after clicking notification. Details refer to [Android Notification Click Jump](/jpush/practice/intent).
![](https://img.jiguang.cn/docs/2024/jpush/console/push_manage/assets/create_push_01.png)
<br />![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16427589697287.jpg)

### Advanced Settings

- Message Type: JiGuang will automatically adapt each vendor channel's message classification field based on message type specified by developer, avoiding messages being restricted from sending and wasting vendor message quota.
    - System Message: Corresponds to service notification messages of each vendor channel (Huawei / Honor: Service and Communication, Xiaomi /OPPO: Private message, vivo: System message). Usually vendors do not restrict sending quantity.
    - Operational Message: Corresponds to marketing operational messages of each vendor channel (Huawei / Honor: Marketing Information, Xiaomi /OPPO: Public信, vivo: Operational message). Usually vendors strictly restrict sending quantity.
- Offline Message Retention Duration: Can specify offline message duration through this value. If this user is currently not online, will be saved as offline message. When this user comes online next time will continue to push to him. That is within this duration range if user comes online will continue to receive push, otherwise expired.
  - Default duration is 1 day.<br />
  - Set to 0 means do not retain offline messages, that is only currently online users can receive. All offline users will not receive.
- Geofence: Freely circle geographic area, business district, perform accurate push to people within area.
- Additional Fields: Client obtains additional field content for custom event processing.
- In-App Reminder: For users whose application notification permission is closed and cannot be reached, use in-app messages to reach. Android SDK ≥3.9.0, iOS SDK ≥3.4.0 can support this function.

![](./assets/create_push_02.jpg)

#### Android

- Vendor Channel Status: After completing corresponding vendor channel integration and configuration, corresponding channel's vendor channel status will be highlighted.
- Notification Delivery Strategy: Can specify priority delivery strategy for vendor channels and JiGuang channel. When selecting vendor strategy, need to ensure vendor channel is configured successfully. Details refer to [Notification Delivery Strategy Document](/jpush/practice/push_strategy).
- Vendor Quota Strategy: This strategy only indicates whether to ignore and skip quota judgment and deduction logic on JiGuang system side. Actually still follows and is constrained by vendor related quota mechanisms. Currently only effective for Xiaomi, OPPO vendors. Xiaomi notification messages, OPPO private messages can choose "Ignore", other types of push messages suggest "Not ignore".
- Notification Bar Style: Different from notification bar styles built into JPush SDK, notification bar styles here are three common styles built with system api. Details click "?" to view instructions. Supported in JPush Android SDK 3.0.1 and later versions.
    - Custom Notification Bar Style: Multiple sets of styles can be set on client specifying different numbers. When pushing on server side specify number to use previously set style during display. This value defaults to 0, that is use default style. For notification bar style definition refer to [Custom Notification Bar Style](/jpush/client/Android/android_api#notification-bar-style-customization-api) document.
- Notification Bar Icon: Icon on right side of notification bar.
  - Default logo: Notification bar displays application's default icon.<br /> 
  - Specify icon path: Notification bar displays icon at specified path. Image can be network resource starting with http or https, or drawable resource folder path.<br /> 
  - Upload icon: Notification bar displays uploaded icon.
- Notification Message Template: Can set notification reminder priority to avoid frequently disturbing customers. Default select "Regular Reminder Template". Template includes template name, channel name, channel ID, notification priority, notification category, notification reminder type, alert sound settings.
    - Regular Reminder Template: Notification priority is "PRIORITY_DEFAULT", notification reminder type is "Alert sound | Vibration | Indicator light".
    - Imperceptible Reminder Template: Notification priority is "PRIORITY_LOW", notification reminder type is "Indicator light".
    - Strong Reminder Template: Notification priority is "PRIORITY_HIGH", notification reminder type is "Alert sound | Vibration | Indicator light".
    - Click "Create New Message Reminder Template" to customize reminder template.
        -  channel_id: For Android 8.0 and later system notification channel feature function, push needs to specify notification channel ID.
        - Notification Priority: This priority only takes effect for JiGuang channel. Default priority attribute set to PRIORITY_DEFAULT. Official description see [Developer Documentation](https://developer.android.com/reference/android/app/Notification.html#priority). Takes effect in JPush Android SDK 3.0.1 and later versions.
        - Notification Category: System may use notification's category attribute to do sorting or filtering in notification bar. Takes effect in JPush Android SDK 3.0.1 and later versions. Official description see [Developer Documentation](https://developer.android.com/reference/android/app/Notification.html#category).
        - Notification Reminder Type: Developers can check corresponding items to specify reminder type on phone when notification is delivered, but cannot exceed system restrictions, such as phone's sound must be on, vibration is allowed, has LED indicator light and is in openable state. Takes effect in JPush Android SDK 3.0.3 and later versions.

- Badge Number: Badge on upper right corner of application icon. Details refer to [Badge Number Related Instructions](/jpush/practice/set_badge).
  - This attribute currently only takes effect for Huawei EMUI 8.0 and above, Xiaomi MIUI 6 and above devices. Supported in JPush Android SDK 3.3.6 and later versions.<br /> 
  - If this field is not filled, means do not change badge number (Due to system control on Xiaomi devices, whether push is delivered through JiGuang channel or vendor channel, even if not passed still defaults to +1 effect.). Otherwise badge_add_num data configured in next notification bar message will be added to previous badge quantity. Suggest badge_add_num configured as 1. Example: badge_add_num configured 1, application previous badge number is 2. After sending this badge message, application badge number displays as 3.<br />
- Vendor Special Settings: Fields set here, if overlap with fields set in above "Notification Reminder Template", take settings here as准. Vendors not listed here temporarily do not involve special personalized settings.
    - Xiaomi channel_id: Xiaomi notification category identifier; corresponds to Push API's options.third_party_channel.xiaomi.channel_id field. Usage details refer to [Xiaomi Message Classification Usage Guide](/jpush/client/Android/android_channel_id#xiaomi-message-classification-usage-guide).
    - Huawei: importance, category, target_user_type usage details refer to [REST API Documentation](/jpush/server/push/rest_api_v3_push#third_party_channel-description).
        - Huawei channel_id: Huawei custom notification channel identifier; corresponds to Push API's options.third_party_channel.huawei.channel_id field. Usage details refer to [Huawei Channel Notification Implementation](/jpush/practice/custom_ringtone#huawei-channel-notification-implementation).
        - Huawei importance: Huawei vendor message reminder level; corresponds to Push API's options.third_party_channel.huawei.importance field.
        - Huawei category: Huawei vendor's message type identifier. Needs to apply for Huawei self-classification privileges; corresponds to Push API's options.third_party_channel.huawei.category field.
        - Huawei target_user_type: Huawei vendor regular message / test message identifier; corresponds to Push API's options.third_party_channel.huawei.target_user_type field.
    - Honor importance: Honor vendor message classification; corresponds to Push API's options.third_party_channel.honor.importance field. Usage details refer to [Honor Message Classification Usage Guide](/jpush/client/Android/android_channel_id#honor-message-classification-usage-guide).
    - OPPO channel_id: OPPO notification bar channel identifier; corresponds to Push API's options.third_party_channel.oppo.channel_id field. Usage details refer to [OPPO Message Classification Usage Guide](/jpush/client/Android/android_channel_id#oppo-message-classification-usage-guide).
    - vivo:
        - vivo pushMode: vivo vendor push mode; corresponds to Push API's options.third_party_channel.vivo.push_mode field.
        - vivo category: vivo vendor's message secondary classification identifier; corresponds to Push API's options.third_party_channel.vivo.category field. Usage details refer to [vivo Message Classification Usage Guide](/jpush/client/Android/android_channel_id#vivo-message-classification-usage-guide).

![](./assets/create_push_03.jpg)

#### iOS
- silent_push: content-available: 1, does not carry any badge, sound and message content等parameters. Can update content without disturbing users. Refer to "[Silent Remote Notifications](/jpush/client/iOS/ios_new_fetures#ios-7-background-remote-notification)".
- Notification Subtitle: This field only for iOS 10 and above system versions. Android platform and iOS other system versions not affected by this field content.
- content-available (Push Wakeup): New feature starting iOS 7. Enabling here indicates is Background Remote Notification. If not enabled is regular Remote Notification. Details refer to: [Background Remote Notification](/jpush/client/iOS/ios_new_fetures#ios-7-background-remote-notification)".
- mutable-content: New feature starting iOS 10. Enabling here indicates supports iOS 10's UNNotificationServiceExtension feature. If not enabled is regular Remote Notification. Details refer to: [UNNotificationServiceExtension](/jpush/client/iOS/ios_new_fetures#ios-10-new-features)".
- collapse id: Notification carries collapse id parameter, will override notifications in notification center carrying same collapse id. collapse id value cannot exceed 64 bytes. For detailed introduction of this field refer to [APNs Guide](https://developer.apple.com/library/archive/documentation/NetworkingInternet/Conceptual/RemoteNotificationsPG/CommunicatingwithAPNs.html#//apple_ref/doc/uid/TP40008194-CH11-SW1).
- Notification Message Template: Can set notification reminder priority to avoid frequently disturbing customers. Default select "Regular Reminder Template". Template includes template name, notification type, sound, volume, critical, category, thread-id, interruption-level.
    - Regular Reminder Template: Notification type is "Notification Type", sound is "Default Notification", interruption-level is "active".
    - Imperceptible Reminder Template: Notification type is "Notification Type", sound is "Silent", interruption-level is "passive".
    - Click "Create New Message Reminder Template" to customize reminder template.
        - Regular Notification: Specify sound through sound field. Default is default, that is system default sound. If set to empty value, is silent. If set to special name, needs your App to have configured this sound to be normal.
        - Alert Notification: Applications needing to push alert notifications need to go to [Apple Developer Official Website](https://developer.apple.com/contact/request/notifications-critical-alerts-entitlement) to apply for permission.
        - category: iOS classification. Only iOS 8 and above systems support this parameter push.
        - thread-id: Application-specific identifier for grouping notifications. Notifications with same thread-id grouped together.
        - interruption-level: Interruption level used to define notification priority and delivery time. Details view [interruption-level](/jpush/server/push/rest_api_v3_push#ios) field.
- badge: Can specify APNs push notification's badge, directly displayed on upper right corner of desktop application icon. Meaning is application's unread message count. Can also perform badge +N/-N. Example: Recipients A, B's badges are 1 and 2 respectively. After pushing +2, A's badge becomes 3, B's badge becomes 4. System default value is 1. Details refer to [Badge Number Related Instructions](/jpush/practice/set_badge).<br />
  ![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16535514440391.jpg)

#### HarmonyOS

- Notification Bar Style: Currently only supports system default style.
- Notification Bar Icon: Currently only supports displaying application default icon.
- Badge Number: Default +1 effect.<br />
- Vendor Special Settings:
    - category: HarmonyOS vendor's message type identifier. Needs to apply for HarmonyOS self-classification privileges; corresponds to Push API's notification.hmos.category field.
    - test_message: HarmonyOS vendor regular message/test message identifier; corresponds to Push API's notification.hmos.test_message field.
    - receipt_id: HarmonyOS vendor push data receipt address identifier; corresponds to Push API's notification.hmos.receipt_id field.


![](./assets/create_push_04.jpg)

### Target Population

Select target: Target population that needs push. Suggest using registrationID obtained in registration logs for testing.
- tag: Maximum 20 per push.
- alias: Maximum 1000 per push.
- registrationID: Maximum 1000 per push.

### Send Preview

After configuring push parameters, click send preview to view configured push parameters and estimated push count.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16427613045482.png)
<br /> Confirm estimated count >0, click confirm to successfully create push task.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16427613136164.jpg)
<br /> If estimated count is 0, push cannot send and will return following error:<br />![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16427613280018.jpg)

## Create Custom Message
Enter【Message Push】-【Push Management】-【Create Push】-【Custom Message】page to create push task. Parameter configuration instructions refer to [Create Notification Message](#create-notification-message).<br />![](./assets/16427613396398.jpg)

> Special note: HarmonyOS platform temporarily does not support pushing custom messages.

## Create Real-Time Activity Message

Enter【Message Push】-【Create Push】-【Real-Time Activity Message】page to create push task. Parameter configuration instructions as follows:

### Basic Settings

- Select Platform: Select platform that needs push based on platform integrated SDK.
  - Before selecting platform need to set corresponding platform in【Push Settings】. <br /> 
  - Sub-accounts only support selecting platforms authorized by main account. <br /> 
  - Real-time activity currently temporarily supports iOS platform.

- Message Content: Content body of real-time activity message.
  - Event Type: Update, End; When selecting "End" event can choose to specify activity disappear time. <br /> 
  - Activity Content: key-value form, key needs to match key set by SDK. 

- Send Timing: Select time to send
  - Immediately: Deliver message immediately.<br />

### Target Population

Live Activity: Real-time activity identifier that needs push. Corresponds to iOS SDK liveActivityId value. Refer to client: registerLiveActivity.

### Advanced Settings

- Prompt Copy: Copy displays on Apple Watch. Mobile terminal will have different effects in bright screen, sound reminder, Dynamic Island style performance based on different App running situations and device usage situations.
- sound: Watch custom alert sound.

### Send Preview

After configuring push parameters, click send preview to view configured push parameters and estimated push count.
![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/创建实时活动消息.png)

## Create In-App Message
In-app message is a type of message displayed within application, used to convey information, promotional activities or remind users to perform certain operations.
>- In-app messages only delivered through JiGuang channel. Only support Android, iOS platforms.
>- In-app messages only support sending through console. Temporarily do not provide API sending interface.

### Supported Message Types
Our in-app message system supports three types: interstitial, banner, full screen. Detailed display as follows:

#### Interstitial
Interstitial is a half-screen in-app message, usually displayed at key points in application to attract user attention.![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16800003284367.jpg)

#### Banner

![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16800000821129.jpg)
#### Full Screen
![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16800002179378.jpg)

### Basic Settings
Enter【Message Push】-【Create Push】-【In-App Message】page to create push task. Here taking「Interstitial」-「Image + Title + Content + Action Button」as example. Parameter configuration instructions as follows:
- Task Description: Basic description of this push task.
- Target Platform: Select platform that needs push based on platform integrated SDK.
    - Before selecting platform need to set corresponding platform in【Push Settings】.
    - Sub-accounts only support selecting platforms authorized by main account.
    - Message Pop-up Page:
      - No Page Restriction: Indicates this in-app message can display on any page (One message only pops up 1 time).
      - Specify Specific Page Path: Indicates this in-app message only pops up on App specified page (One message only pops up 1 time).

![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16800054225079.jpg)

- Message Content:
    - Message Image:
        - Image Address: Supports network images and local images.
        - Image Action: Use network link or deep link to guide your users to external page or specific page in your application. Supports selecting jump URL, open Deeplink, no action. Details refer to in-app message callback ([Android](/jpush/client/Android/android_api#in-app-message-click-callback), [iOS](/jpush/client/iOS/ios_api#get-in-app-message-push-content)).
    - Copy Title:
        - Message Title: Supports setting bold, font size, position and font color.
    - Copy Content:
        - Message Content: Supports setting bold, font size, position and font color.
    - Action Buttons: If sending marketing promotional information, advertisements, please ensure page has obvious one-click close function.
        - Supports setting primary button and secondary button.
        - Can customize button name and button action. Button action usage refer to above image action.
    - Close Button: Click to close current page. Supports setting at bottom center or upper right corner.

![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16800055052653.jpg)
    

### Target Population

Select target: Target population that needs push. Suggest using registrationID obtained in registration logs for testing.
- tag: Maximum 20 per push.
- alias: Maximum 1000 per push.
- registrationID: Maximum 1000 per push.

### Advanced Settings
- Display Deadline Time: That is within this duration range if user comes online and enters display page can normally display message, otherwise expired.
    - For a push to某user, if this user currently not online, before "Display Deadline Time", will be saved as offline message. When this user comes online next time will continue pushing to him.
    - Message already delivered to App, but terminal user never entered specified page. After exceeding "Display Deadline Time" when entering page again, in-app message also will not display.
- Additional Parameters: Used for client custom event processing. Details refer to client obtain parameters ([Android](/jpush/practice/intent#client-obtain-extras-additional-parameters), [iOS](/jpush/practice/intent_ios#client-obtain-parameters)).

![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16800057543128.jpg)


## Create A/B Test
### A/B Test Settings
Set target platform, user ratio, send time and other parameters. Parameter configuration instructions refer to [Create Notification Message](#create-notification-message).
> User Ratio: Set user ratio is percentage of users meeting above conditions.
> - User ratios of groups A, B participating in test are equal.
> - For example user ratio is 40%, then user ratios of groups A, B are 20% respectively. If target platforms are iOS and Android, taking group A as example, iOS users participating in test in group A account for 20% of iOS platform users, Android users participating in test in group A account for 20% of Android platform users.

![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16427614218416.jpg)

### Set Notification Content
Click "Next Step" to enter notification content editing page. Parameter configuration instructions refer to [Create Notification Message](#create-notification-message).

![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16427614302437.jpg)

### Select Target Population
Push target must be at least 2 people. If target count participating in A/B Test is less than 2 people, push will fail.
> Final result of count calculation rounds to integer, discards decimal.

![](https://img.jiguang.cn/docs/2023/jpush/console/push_manage/assets/16427614378954.jpg)
