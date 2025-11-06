# HarmonyOS Quick Integration

This document aims to guide users to quickly integrate push services. For detailed integration steps, please refer to [SDK Integration Guide](/jpush/client/HarmonyOS/hmos_guide) and [Vendor Parameter Application Guide](/jpush/client/HarmonyOS/hmos_3rd_param).
> For SDK downloads, please see [Resource Downloads](https://docs.jiguang.cn/jpush/resources).

## Add Project Configuration

### Configure har

Configure oh-package.json5 under the entry module

**Note**: Associate jpush-hmos-x.x.x-release.har. For example, if you copy the har to the entry/hars/ directory, then add the following to the oh-package.json5 file under the entry module

```
"dependencies": {
    "jg_harmony_har": "./hars/jpush-hmos-x.x.x-release.har" //This path is where you store jpush-hmos-x.x.x-release.har
}
```

### client_id Configuration

Configure the module.json5 file under the entry module.

> Note:
>
> Configure client_id in the local project, add to the module.json5 file under the entry module

```
"module": {
    "metadata": [
        {
            "name": "client_id",
            "value": "Your id"
        }
    ]
}
```
### Signature Configuration

Configure signature in the local project, as shown in the figure
![](https://img.jiguang.cn/docs/2024/jpush/quickstart/assets/quickstart_hmos.png)

### Package Name Configuration

Add to the app.json5 file under the AppScope project

```
{
  "app": {
    "bundleName": "Your package name",
  }
}
```

### appKey Configuration

appKey needs to be configured in code, it needs to be configured within AbilityStage, and must be configured before init.

```
export default class MyAbilityStage extends AbilityStage {
  onCreate() {
    JPushInterface.setAppKey("Your appKey") //Call before init
  }
}
```

### Notification Jump Page Configuration

Configure the module.json5 file under the entry module.

```
      {
      ...
        "exported": true,
        "skills": [
          {
            "actions": [""], //actions must be configured, if there is none, configure an empty string
            "uris": [
              {
                "scheme": "Your scheme",
                "host": "Your host",
                "port": "Your port",
                "path": "Your path"
              }
            ]
          }
        ]
      }
```

### Request Notification Permission

Request on the home page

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

## Initialize Push Service

- Set appKey before init
- Set callback message class before init

```
export default class MyAbilityStage extends AbilityStage {
  onCreate() {
    JPushInterface.setCallBackMsg(Entity class that inherits CallBackMsg)//Receive callback information//Call before init
    JPushInterface.setAppKey("Your appKey")//Call before init
    JPushInterface.init(this.context.getApplicationContext())
  }
}
```

### Configure Permissions (Optional)

Optional, for more precise push, call the init initialization interface after the application is completed

#### Configure File Permission Declaration

Configure file permission declaration, add to the src/main/module.json5 file under the entry module

```
{
  "module": {
    "requestPermissions": [
      {
        "name": "ohos.permission.APP_TRACKING_CONSENT",
        "reason": "$string:reason",
        "usedScene": {
          "abilities": [
            "EntryAbility" //Generally need to use the home page
          ],
          "when": "always"
        }
      }
    ]
  }
}
```

#### Request Authorization from User

Request authorization from user, apply in the home page EntryAbility, then initialize, for example:

```
const permissions: Array<Permissions> = ['ohos.permission.APP_TRACKING_CONSENT'];
export default class EntryAbility extends UIAbility {
  onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
    let context:Context = this.context;
    let atManager:abilityAccessCtrl.AtManager = abilityAccessCtrl.createAtManager();
    atManager.requestPermissionsFromUser(context, permissions).then((data: PermissionRequestResult) => {
      // Authorization successful //Then initialize
      JPushInterface.init(this.context.getApplicationContext())
    }).catch((err: BusinessError) => {
      //Then initialize
      JPushInterface.init(this.context.getApplicationContext())
    })
}
```

- Get the registrationId from the log and [create a push](/jpush/quickstart/creat_push) in the JiGuang Console to experience the push service.
- After the push is completed, you can view detailed data such as push status, push channel, and delivery rate in [Push History](/jpush/quickstart/push_record).
