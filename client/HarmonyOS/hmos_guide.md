# HarmonyOS SDK Integration Guide

## Usage Tips

This document is a standard integration guide for JPush HarmonyOS SDK. Used to guide SDK usage methods, assumes readers are already familiar with basic usage of DevEco Studio, and have certain HarmonyOS programming knowledge foundation.

This guide matches JPush HarmonyOS SDK version: 1.1.0 and later versions.

- Currently supports HarmonyOS API 12 and above versions.

- On JiGuang Push [Documentation Website](http://docs.jiguang.cn/), there are all guides, APIs, tutorials and all documents related to JiGuang Push. Including updated versions of this document, all will be timely published to this website.

## Product Function Description

JiGuang Push (JPush) is an end-to-end push service that enables server-side messages to be timely pushed to end-user mobile phones, allowing developers to actively maintain connection with users, thereby improving user activity and application retention rate. JiGuang Push client supports multiple platforms including Android, iOS, HarmonyOS, QuickApp.

This HarmonyOS SDK facilitates developers to quickly add push functionality to HarmonyOS Apps based on JPush.

### Main Functions

- Maintain long connection with server so messages can instantly reach client
- Receive notifications and pass related information to developer App

### Main Features

- Client maintains connection with low resource consumption and power consumption
- SDK rich interfaces, can customize notification bar prompt style
- Server large capacity, stable


## Integration Method

### Automatic Integration

#### har Dependency

**Note**: Add in oh-package.json5 file under entry module
```
"dependencies": {
    "@jg/push": "x.x.x"//Fill in corresponding version number, such as: "@jg/push": "1.3.0"
}
```
**Note 2**: Now har is bytecode, need to upgrade ide to 5.0.3.500 or above, and configure "useNormalizedOHMUrl": true in project-level (outermost) build-profile.json5
```
    "products": [
      {
        "buildOption": {
          "strictMode": {
            "useNormalizedOHMUrl": true//Turn on
          }
        },
        "name": "default",
        "signingConfig": "default",
        "compileSdkVersion": "5.0.0(12)",
        "compatibleSdkVersion": "5.0.0(12)",
        "runtimeOS": "HarmonyOS"
      }
    ]
```
### Manual Integration
Integration package download link: [Go to Download](/jpush/resources), Integration package contents

#### jpush-hmos-x.x.x-release.zip Integration Package Contents

- jpush-hmos-x.x.x-release.har
  - Core package of JiGuang developer service.
  
- doc
  - Documentation
- entry
  - Is a hmos demo project code, demonstrates basic usage of JPush SDK, can be used as reference.

#### har File Integration

- Unzip jpush-hmos-x.x.x-release.zip integration package.
- Copy jpush-hmos-x.x.x-release.har to your project's entry/hars/ directory. (hars directory can be customized)

**Note**: Associate jpush-hmos-x.x.x-release.har, for example, if you copy har to entry/hars/ directory, then add in oh-package.json5 file under entry module
```
"dependencies": {
    "jg_harmony_har": "./hars/jpush-hmos-x.x.x-release.har" //Path here is where you store jpush-hmos-x.x.x-release.har
}
```
**Note 2**: Now har is bytecode, need to upgrade ide to 5.0.3.500 or above, and configure "useNormalizedOHMUrl": true in project-level (outermost) build-profile.json5
```
    "products": [
      {
        "buildOption": {
          "strictMode": {
            "useNormalizedOHMUrl": true//Turn on
          }
        },
        "name": "default",
        "signingConfig": "default",
        "compileSdkVersion": "5.0.0(12)",
        "compatibleSdkVersion": "5.0.0(12)",
        "runtimeOS": "HarmonyOS"
      }
    ]
```

### Configure hmos Platform Information

To use push functionality, need to configure HarmonyOS platform information

Main steps are:

- Obtain client_id corresponding to application under project on hmos platform (note not project's client_id)
![](https://img.jiguang.cn/docs/2024/jpush/client/HarmonyOS/assets/clientid_app.png)
  > Special attention, after HarmonyOS application is created, you must remember to configure application "SHA256 Certificate/Public Key Fingerprint": click "Add Public Key Fingerprint (HarmonyOS API 9 and above)" after "SHA256 Certificate/Public Key Fingerprint", according to following description ["Configure Signing"](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_guide#integration-method).<br>

- Enable push service on hmos platform
- Configure application client_id in local project
  > Note:
  >
  > To configure application client_id in local project, add in module.json5 file under entry module
  ```
  "module": {
      "metadata": [
          {
              "name": "client_id",
              "value": "your id"
          }
      ]
  }
  ```
- Configure Signing
  > Step 1: Prepare signing file
  >
  > https://developer.huawei.com/consumer/cn/doc/harmonyos-guides-V5/ide-publish-app-0000001053223745-V5#section793484619307

  > Step 2: Apply for release certificate
  >
  > https://developer.huawei.com/consumer/cn/doc/app/agc-help-add-releasecert-0000001946273961

  > Step 3: Apply for release Profile, Profile format is .p7b
  > 
  > https://developer.huawei.com/consumer/cn/doc/app/agc-help-add-releaseprofile-0000001914714796

  > Step 4: Configure signing in local project, as shown in figure
  > 
  ![](https://img.jiguang.cn/docs/2024/jpush/quickstart/assets/quickstart_hmos.png)


### Configure JiGuang Platform Information

After completing above steps, also need to configure JiGuang platform information

Main steps are:

- Create application on JiGuang platform, and ensure following two pieces of information: package name and appKey, consistent with JiGuang platform.
> Note 1:
>
> To configure package name in local project, method: add in app.json5 file under AppScope project
```
{
  "app": {
    "bundleName": "your package name",
  }
}
```
> Note 2:
>
> Configure JiGuang appKey in local project (application identifier automatically generated after creating application on JiGuang console), code configuration example:
```
export default class MyAbilityStage extends AbilityStage {
  onCreate() {
    JPushInterface.setAppKey("your appKey")   //Call before init
  }
}
```
> Note 3:
>
> Configure receiving callback information in local project, code configuration example:
```
export default class MyAbilityStage extends AbilityStage {
  onCreate() {
    JPushInterface.setCallBackMsg(entity class inheriting CallBackMsg)  //Receive callback information, call before init
  }
}
```


### Configure Notification Jump Page

Notification supports jumping to specified page

Match page through uris:

- uris, match page through uri, when pushing url=your scheme://your host:your port/your path
- Note: For uris method, actions must be configured as empty string

```
      {
        "exported": true,
        "skills": [
          {
            "actions": [""], //actions must be configured as empty string
            "uris": [
              {
                "scheme": "your scheme",
                "host": "your host",
                "port": "your port",
                "path": "your path"
              }
            ]
          }
        ]
      }
```

Match page through actions:
- actions Match page through actions, fill in actions with your corresponding value, when pushing actions=your actions

```
      {
        "exported": true,
        "skills": [
          {
            "actions": ["your actions"], 
          }
        ]
      }
```

### Apply to Open Notification Switch

If notification switch is not opened, will not receive notifications

Main steps are:

- Apply on homepage

```
export default class EntryAbility extends UIAbility {
  onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
    notificationManager.requestEnableNotification().then(() => {
      hilog.info(0x0000, TAG, '%{public}s', `requestEnableNotification success`);
    }).catch((err: Base.BusinessError) => {
      hilog.error(0x0000, TAG, '%{public}s', `requestEnableNotification failed, code is ${err.code}, message is ${err.message}`);
    });
  }
}
```

### Configure Custom Information

If need to handle custom messages delivered through HarmonyOS channel, configure as follows:

#### Step 1

- Create PushMessage.json file in src/main/resources/base/profile/ under project module-level directory, file content as follows:

```
{
  "path": "pushmessage/t_push_message",
  "type": "rdb",
  "scope": "application"
}

```

- path: Fixed value is pushmessage/t_push_message, represents database and table name.
- type: Fixed value is rdb, represents relational database.
- scope: Represents database range, can fill application (application-level) or module (hap module-level).

- And, add proxyData configuration in src/main/module.json5 file under project module-level directory as follows:

```
{
  "module": {
    "proxyData":[{
      "uri": "datashareproxy://{bundleName}/PushMessage",
      "requiredWritePermission": "ohos.permission.WRITE_PRIVACY_PUSH_DATA",
      "metadata":{
        "name": "dataProperties",
        "resource": "$profile:PushMessage"
      }
    }]
  }
}
```

- uri: Fixed format is datashareproxy://{bundleName}/PushMessage, please replace {bundleName} with your application's bundleName, PushMessage is fixed name, do not change arbitrarily.
- requiredWritePermission: Fixed value is ohos.permission.WRITE_PRIVACY_PUSH_DATA, push service needs this permission to write BACKGROUND message data to database.
- metadata: Extended configuration, name fixed value is dataProperties, resource fixed format is $profile:filename, filename fixed is PushMessage.

#### Step 2

- Import push module in your project's ability (using PushMessageAbility as example below),
- Note, you can only use UIAbility to receive BACKGROUND messages.

```
import { UIAbility } from '@kit.AbilityKit';
import { JPushInterface } from '@jg/push';
import { pushCommon, pushService } from '@kit.PushKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const TAG: string = 'JPUSH-JLog-PushMessageAbility'
export default class PushMessageAbility extends UIAbility {
  onCreate(): void {
    try { // Parameter in receiveMessage fixed as BACKGROUND-------Background custom message reception
      pushService.receiveMessage('BACKGROUND', this, async (data: pushCommon.PushPayload) => {
        let jg = await JPushInterface.customMessageBackgroundData(data)
        if (jg) { //If true means already processed
          return
        }
      });
    } catch (e) {
      hilog.info(0x0000, TAG, '%{public}s', 'BACKGROUND fail:'+JSON.stringify(e));
    }
}
```

- And, configure actions content in skills in abilities module in src/main/module.json5 file of project as action.ohos.push.listener (only one ability can define this action, if uris parameter is added simultaneously, uris content needs to be empty).

```
"abilities": [
      {
        "name": "PushMessageAbility",
        "srcEntry": "./ets/entryability/PushMessageAbility.ets",
        "launchType": "singleton",
        "startWindowIcon": "$media:icon",
        "startWindowBackground": "$color:start_window_background",
        "skills": [
          {
            "actions": [
              "action.ohos.push.listener"
            ]
          }
        ]
      }
]

```

### Configure Notification Extension Message

If have notification extension message requirement, need following configuration

Main steps are:

#### Step 1

- When process does not exist will go through this flow (notification extension process), you complete voice broadcast business processing in this process, and return specific message content (such as title, body, etc.) to override current message content, then Push Kit will pop up notification reminder.
- Create an ExtensionAbility type component in your project and inherit RemoteNotificationExtensionAbility, complete override of onReceiveMessage() method, call JPushInterface.receiveExtraDataMessage method to get data, code example as follows:

```
import { pushCommon, RemoteNotificationExtensionAbility } from '@kit.PushKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { JPushInterface } from '@jg/push';

const TAG: string = 'JPUSH-JLog-RemoteNotificationExtAbility'

export default class RemoteNotificationExtAbility extends RemoteNotificationExtensionAbility {
  async onReceiveMessage(remoteNotificationInfo: pushCommon.RemoteNotificationInfo): Promise<pushCommon.RemoteNotificationContent> {
    hilog.info(0x0000, TAG, 'onReceiveMessage, remoteNotificationInfo: %{public}s',
      JSON.stringify(remoteNotificationInfo));
    let jMessageExtra = await JPushInterface.receiveExtraDataMessage(this, remoteNotificationInfo);
    hilog.info(0x0000, TAG, 'onReceiveMessage jMessageExtra:' + JSON.stringify(jMessageExtra));
    return {}//If want to modify notification can return notification with data
  }

  onDestroy(): void {
    hilog.info(0x0000, TAG, 'RemoteNotificationExtAbility onDestroy.');
  }
}

```

-

And, configure RemoteNotificationExtAbility's type and actions information in extensionAbilities module in src/main/module.json5 file of project (only one ExtensionAbility, configure as follows, if uris parameter is added simultaneously, uris content needs to be empty):

```
"extensionAbilities": [
  {
    "name": "RemoteNotificationExtAbility",
    "type": "remoteNotification",
    "srcEntry": "./ets/entryability/RemoteNotificationExtAbility.ets",
    "description": "RemoteNotificationExtAbility test",
    "exported": false,
    "skills": [
      {
        "actions": ["action.hms.push.extension.remotenotification"]
      }
    ]
  }
]

```

- type: Fixed value is remoteNotification, represents ExtensionAbility type of notification extension.
- actions: Fixed value is action.hms.push.extension.remotenotification, used to receive notification extension messages.

#### Step 2

- When process exists will go through this flow, if your application process exists, whether application is in foreground or background will not pop up notification reminder
- You can get notification extension message data in real-time through receiveMessage() method, example code as follows:

```
import { UIAbility } from '@kit.AbilityKit';
import { JPushInterface } from '@jg/push';
import { pushCommon, pushService } from '@kit.PushKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const TAG: string = 'JPUSH-JLog-PushMessageAbility'
export default class PushMessageAbility extends UIAbility {
  onCreate(): void {
    try { // Parameter in receiveMessage fixed as IM-------Extension notification reception
      pushService.receiveMessage('IM', this, async (data) => {
        let jg = await JPushInterface.extraMessageBackgroundData(data)
        if (jg) { //If true means already processed
          return
        }
      });
    } catch (e) {
      hilog.info(0x0000, TAG, '%{public}s', 'IM fail:'+JSON.stringify(e));
    }
}

```

- And configure actions content in skills in src/main/module.json5 of project module as action.ohos.push.listener (only one ability can define this action, if uris parameter is added simultaneously, uris content needs to be empty):

```
"abilities": [
      {
        "name": "PushMessageAbility",
        "srcEntry": "./ets/entryability/PushMessageAbility.ets",
        "launchType": "singleton",
        "startWindowIcon": "$media:icon",
        "startWindowBackground": "$color:start_window_background",
        "skills": [
          {
            "actions": [
              "action.ohos.push.listener"
            ]
          }
        ]
      }
]

```

### Configure Push VoIP Call Message

If have push VoIP call message requirement, need following configuration

Main steps are:

#### Step 1

- Create a UIAbility type component in your project, such as PushMessageAbility.ets (in src/main/ets/entryability directory of project), responsible for handling VoIP call message reception, code example as follows:

```
import { UIAbility } from '@kit.AbilityKit';
import { JPushInterface } from '@jg/push';
import { pushCommon, pushService } from '@kit.PushKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const TAG: string = 'JPUSH-JLog-PushMessageAbility'
export default class PushMessageAbility extends UIAbility {
  onCreate(): void {
    try {
      pushService.receiveMessage('VoIP', this, async (data) => {
        let jg = await JPushInterface.voIPMessageBackgroundData(data)
        if (jg) { //If true means already processed
          return
        }
      });
    } catch (e) {
      hilog.info(0x0000, TAG, '%{public}s', 'VoIP fail:'+JSON.stringify(e));
    }
  }
}
```

-

And, configure PushMessageAbility's actions information in abilities module in src/main/module.json5 file of project.

```
"abilities": [ 
  { 
    "name": "PushMessageAbility", 
    "srcEntry": "./ets/entryability/PushMessageAbility.ets", 
    "launchType": "singleton",
    "description": "PushMessageAbility test", 
    "startWindowIcon": "$media:startIcon",
    "startWindowBackground": "$color:start_window_background",
    "exported": false, 
    "skills": [ 
      { 
        "actions": ["action.ohos.push.listener"]
      }
    ]
  } 
]
```

- actions: Content is action.ohos.push.listener, only one ability can define this action, if uris parameter is added simultaneously, uris content needs to be empty.



### Configure "Foreground No Display Function"

If have "Foreground No Display" function requirement, need following configuration

Main steps are:

#### Step 1

- Create a UIAbility type component in your project, such as PushMessageAbility.ets (in src/main/ets/entryability directory of project), responsible for handling VoIP call message reception, code example as follows:

```
import { UIAbility } from '@kit.AbilityKit';
import { JPushInterface } from '@jg/push';
import { pushCommon, pushService } from '@kit.PushKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const TAG: string = 'JPUSH-JLog-PushMessageAbility'
export default class PushMessageAbility extends UIAbility {
  onCreate(): void {
    try {
      pushService.receiveMessage('DEFAULT', this, async (data: pushCommon.PushPayload) => {
        let jg = await JPushInterface.defaultMessageBackgroundData(data)
        if (jg) { //If true means already processed
          return
        }
      });
    } catch (e) {
      hilog.info(0x0000, TAG, '%{public}s', 'DEFAULT fail:'+JSON.stringify(e));
    }
  }
}
```

-

And, configure PushMessageAbility's actions information in abilities module in src/main/module.json5 file of project.

```
"abilities": [ 
  { 
    "name": "PushMessageAbility", 
    "srcEntry": "./ets/entryability/PushMessageAbility.ets", 
    "launchType": "singleton",
    "description": "PushMessageAbility test", 
    "startWindowIcon": "$media:startIcon",
    "startWindowBackground": "$color:start_window_background",
    "exported": false, 
    "skills": [ 
      { 
        "actions": ["action.ohos.push.listener"]
      }
    ]
  } 
]
```

- actions: Content is action.ohos.push.listener, only one ability can define this action, if uris parameter is added simultaneously, uris content needs to be empty.



### Enable Push Business Function

Main steps are:

- Must set appKey before init
- Must set receiving callback information class before init

```
export default class MyAbilityStage extends AbilityStage {
  onCreate() {
    JPushInterface.setCallBackMsg(entity class inheriting CallBackMsg)//Receive callback information//Call before init
    JPushInterface.setAppKey("your appKey")//Call before init
    JPushInterface.init(this.context.getApplicationContext())
  }
}
```



### Configure Permissions

- Required permissions, for more accurate push, call init enable push business function interface after application is complete.
- Starting from v1.1.1 version, developers do not need to configure manually, SDK has built-in.

Main steps are:

- Configuration file permission declaration
- Apply to user for authorization, call init enable push business function interface after application is complete
> Note 1:
>
> Configuration file permission declaration, add in src/main/module.json5 file under entry module
```
{
  "module": {
    "requestPermissions": [
      {
        "name": "ohos.permission.APP_TRACKING_CONSENT",
        "reason": "$string:reason",
        "usedScene": {
          "abilities": [
            "EntryAbility" //Generally need to use homepage
          ],
          "when": "always"
        }
      }
    ]
  }
}
```
> Note 2:
>
> Apply to user for authorization, apply in homepage EntryAbility, then enable push business function, example:
```
const permissions: Array<Permissions> = ['ohos.permission.APP_TRACKING_CONSENT'];
export default class EntryAbility extends UIAbility {
  onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
    let context:Context = this.context;
    let atManager:abilityAccessCtrl.AtManager = abilityAccessCtrl.createAtManager();
    atManager.requestPermissionsFromUser(context, permissions).then((data: PermissionRequestResult) => {
      // Authorization successful //Then enable push business function
      JPushInterface.init(this.context.getApplicationContext())
    }).catch((err: BusinessError) => {
      //Then enable push business function
      JPushInterface.init(this.context.getApplicationContext())
    })
}
```


## Advanced Features

### Get Registration ID Suggestion

Since all forms of JiGuang Push will eventually be converted to push to Registration ID, Registration ID needs to be provided when troubleshooting customer issues. To facilitate online customers to provide information accurately and reduce communication costs, we suggest that after completing SDK integration, display customer's Registration ID in relatively less frequently used UI such as【About】,【Feedback】,【My】in App.

Example code:

```
JPushInterface.getRegistrationID();
```

### Other Features

Please refer to:

[API: HarmonyOS SDK](/jpush/client/HarmonyOS/hmos_api)


## Technical Support

When issues occur:

- You can search similar issues on JiGuang community
- Send email to our support [support@jiguang.cn](mailto:support@jiguang.cn)

To resolve issues more quickly, please provide following information when seeking help:

- Product you need to consult is JPush, whether also using other JiGuang products simultaneously
- What API you are calling, parameters passed, complete error message, time point when exception occurred
- If cannot receive messages, provide application's Appkey, message's Message ID, device's registration ID information
- If SDK issue please provide corresponding SDK version and complete log records, log information please upload using TXT file
- Device with exception is HarmonyOS, list specific model and system
