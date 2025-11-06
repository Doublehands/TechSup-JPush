# HarmonyOS SDK API


## Set Debug Mode API (setDebug)
Supported from: JPush HarmonyOS SDK v1.0.0

### Functional Description

> * Please call in AbilityStage(#onCreate)
> * Please call before [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89)
> * Optional interface

### Interface Definition

```ts
    /**
     * Debug log setting, default false
     *
     * @param debug true for debug, false for non-debug
     */
    setDebug(debug: boolean)
```

### Code Example

```ts
JPushInterface.setDebug(true)//Enable debug
```

### Parameter Description

- debug: when true, debug level logs will be printed; when false, only warning level and above logs will be printed

## Configure JiGuang Appkey (setAppKey)
Supported from: JPush HarmonyOS SDK v1.0.0

### Functional Description

> * Please call in AbilityStage(#onCreate)
> * Please call before [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89)
> * Required interface

### Interface Definition

```ts
    /**
     * Set appkey
     *
     * @param appKey The appkey from the platform
     */
    setAppKey(appKey: string)
```

### Code Example

```ts
JPushInterface.setAppKey("your appKey")
```

### Parameter Description

- appKey: needs to be obtained from the JiGuang Console.

## Configure Download Channel (setChannel)
Supported from: JPush HarmonyOS SDK v1.0.0

### Functional Description
Dynamically configure channel (application package download channel)
- channel indicates the download channel of the application package, for convenient channel statistics, the specific value is defined by you, such as Huawei App Market, etc.
- Supported from JPush HarmonyOS SDK v1.1.0 and above.

> * Please call in AbilityStage(#onCreate)
> * Please call before [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89)
> * Required interface

### Interface Definition

```
    /**
     * Configure channel
     *
     * @param channel Channel name
     */
    setChannel(channel: string)
```

### Code Example

```
JPushInterface.setChannel("channel name")
```

### Parameter Description

- channel: customized by user's business needs.

## Configure Custom Message Max Cache Count (setCustomMessageMaxCacheCount)
Supported from: JPush HarmonyOS SDK v1.2.0

### Functional Description
This interface is used to push JiGuang custom messages (not applicable to notification messages), for specific APP business scenarios; for example: when your server sends 100 custom messages to a user, based on business characteristics or your own business processing performance considerations, you only want to process and save the latest 10 messages, then you can use this interface.

> * Please call in AbilityStage(#onCreate)
> * Please call before [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89)

### Interface Definition

```
    /**
     * Configure background custom message cache count
     *
     * @param maxCacheCount Cache count
     */
    setCustomMessageMaxCacheCount(maxCacheCount: number)
```

### Code Example

```
JPushInterface.setCustomMessageMaxCacheCount(2)
```

### Parameter Description

- maxCacheCount: cache count

## Control Notification Permission Request Method (setUserRequestNotificationPermission)

Supported from: JPush HarmonyOS SDK v1.3.0

### Functional Description
Set whether the developer calls the notification permission request themselves. When set to true, the JiGuang SDK will not actively request notification permission, and developers need to manually request notification permission in their own code; when set to false, the JiGuang SDK will automatically request notification permission during initialization.

> * Please call in AbilityStage(#onCreate)
> * Please call before [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89)
> * Optional interface

### Interface Definition

```ts
    /**
     * Set whether the user calls notification permission request themselves
     * @param applicationContext Application context
     * @param enable true: user calls notification permission request themselves, false: SDK calls notification permission request (default)
     */
    setUserRequestNotificationPermission(applicationContext: common.ApplicationContext, enable: boolean)
```

### Code Example

```ts
// Set user to call notification permission request themselves
JPushInterface.setUserRequestNotificationPermission(this.context.getApplicationContext(), true)

// Set SDK to call notification permission request (default)
JPushInterface.setUserRequestNotificationPermission(this.context.getApplicationContext(), false)
```

### Parameter Description

- enable: when true, indicates developers request notification permission themselves; when false, indicates JiGuang SDK requests notification permission (default)



## Enable Push Business Function API (init)
Supported from: JPush HarmonyOS SDK v1.0.0

### Functional Description
JiGuang Push Service, after calling this API, JPush push service will be enabled, and will start collecting and reporting user personal information necessary for SDK business functions.

> * Call on startup

### Interface Definition
```ts
   /**
   * Enable push business function
   * @param context Context
   */
    init(context: common.UIAbilityContext | common.AbilityStageContext)
```

### Code Example

```ts
JPushInterface.init(this.context)
```

### Parameter Description

* context: pass common.AbilityStageContext in AbilityStage, pass common.UIAbilityContext in UIAbility

### Interface Usage Description

- If developers actively call the init method, JPush push service will be enabled.
- Considering APP online compliance, developers must call the interface to enable push business function and use JiGuang service after APP users have agreed to the privacy policy and developers have confirmed to start providing push service for App users.
- For APP privacy policy suggestions and explanations, please refer to [How to Draft a Compliant Privacy Policy](/compliance_guide/app_compliance_guide/app_compliance_guide1).


## Get RegistrationID (getRegistrationId)
Supported from: JPush HarmonyOS SDK v1.0.0

### Functional Description

> * Please [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89) first, otherwise the call is invalid

### Interface Definition
```ts
    /**
     * Return registered rid
     *
     */
    getRegistrationId(): string
```

### Code Example

```
let rid = JPushInterface.getRegistrationId()
```

### Parameter Description

- None


## Set Callback Interface (setCallBackMsg)
Supported from: JPush HarmonyOS SDK v1.0.0

### Functional Description
This interface is used to receive SDK data. Such as: registration results, login results, notification click results, tag/alias operation results, etc.
The receiving class needs to implement the CallBackMsg interface. See code example for CallBackMsg functionality.

> * Please call in AbilityStage(#onCreate)
> * Please call before [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89)
> * Required interface

### Interface Definition

```ts
    /**
     * Listen to callback events and data
     *
     * @param callBackMsg 
     */
    setCallBackMsg(callBackMsg: CallBackMsg)
```

### Code Example

```ts
class MyCallBackMsg extends CallBackMsg {
  context: common.ApplicationContext

  constructor(co: common.ApplicationContext) {
    super();
    this.context = co
  }

  /**
   * Callback rid after successful registration
   * @param registrationId Callback rid after successful registration
   */
  onRegister(registrationId: string): void {
    hilog.info(0x0000, 'testTag', '%{public}s', 'onRegister registrationId:' + registrationId);
    this.context.eventHub.emit('jPush_event', "registrationId:" + registrationId);
  }

  /**
   * Long connection login callback
   * @param isConnected true: success, false: failure
   */
  onConnected(isConnected: boolean): void {
    hilog.info(0x0000, 'testTag', '%{public}s', 'onConnected isConnected:' + isConnected);
    this.context.eventHub.emit('jPush_event', "isConnected:" + isConnected);
  }

  /**
   * Tag operation interface callback
   * @param jTagMessage
   * export class JTagMessage {
   * sequence?: number //Corresponding operation id, should not be duplicated globally
   * code?: number //0 success, JTagMessage.CODE_TIME_OUT timeout
   * op?: string
   * tags?: string[] //Corresponding data
   * curr?: number //Current page number of data, page number starts from 1
   * total?: number //Total page number of data
   * msg?: string
   * validated?:boolean //checkTagBindState query if tag exists
   * }
   */
  onTagOperatorResult(jTagMessage: JTagMessage): void {
    hilog.info(0x0000, 'testTag', '%{public}s', 'onTagOperatorResult JTagMessage:' + JSON.stringify(jTagMessage));
    this.context.eventHub.emit('jPush_event', "onTagOperatorResult:" + JSON.stringify(jTagMessage));
  }

  /**
   * Alias operation interface callback
   * @param jAliasMessage
   * export class JAliasMessage {
   * sequence?: number //Corresponding operation id, should not be duplicated globally
   * code?: number //0 success, JAliasMessage.CODE_TIME_OUT timeout
   * op?: string
   * alias?: string //Corresponding data
   * curr?: number 
   * total?: number 
   * msg?: string
   * }
   */
  onAliasOperatorResult(jAliasMessage: JAliasMessage): void {
    hilog.info(0x0000, 'testTag', '%{public}s', 'onAliasOperatorResult jAliasMessage:' + JSON.stringify(jAliasMessage));
    this.context.eventHub.emit('jPush_event', "onAliasOperatorResult:" + JSON.stringify(jAliasMessage));
  }

  /**
   * Notification click event callback
   * @param jMessage
   *
   * export class JMessage {
   * msgId?: string //Notification id
   * title?: string //Notification title
   * content?: string//Notification content
   * extras?: Record<string, Object>//Custom data
   * channel?: number //Data source channel 0: vendor channel 1: JiGuang channel (Supported from: JPush HarmonyOS SDK v1.3.0)
   * }
   */
  onClickMessage(jMessage: JMessage) {
    hilog.info(0x0000, 'testTag', '%{public}s', 'onClickMessage jMessage:' + JSON.stringify(jMessage));
    this.context.eventHub.emit('jPush_event', "onClickMessage:" + JSON.stringify(jMessage));
  }
  
  /**
   * Notification arrival event callback (Only notifications delivered through JiGuang channel will trigger this function. Notifications delivered through HarmonyOS system channel are handled by the device system, callback is not supported currently)
   * Supported from: JPush HarmonyOS SDK v1.3.0
   * @param jMessage
   *
   * export class JMessage {
   * msgId?: string //Notification id
   * title?: string //Notification title
   * content?: string//Notification content
   * extras?: Record<string, Object>//Custom data
   * channel?: number //Data source channel 0: vendor channel 1: JiGuang channel (In actual situation, the value obtained here can only be 1)
   * }
   */
  onArrivedMessage(jMessage: JMessage) {
    hilog.info(0x0000, 'testTag', '%{public}s', 'onArrivedMessage jMessage:' + JSON.stringify(jMessage));
    this.context.eventHub.emit('jPush_event', "onArrivedMessage:" + JSON.stringify(jMessage));
  }
  
  /**
   * Event callback triggered when notification not displayed in foreground function takes effect
   * Supported from: JPush HarmonyOS SDK v1.3.0
   * @param jMessage
   *
   * export class JMessage {
   * msgId?: string //Notification id
   * title?: string //Notification title
   * content?: string//Notification content
   * extras?: Record<string, Object>//Custom data
   * channel?: number //Data source channel 0: vendor channel 1: JiGuang channel
   * }
   */
  onUnShowMessage(jMessage: JMessage) {
    hilog.info(0x0000, 'testTag', '%{public}s', 'onUnShowMessage jMessage:' + JSON.stringify(jMessage));
    this.context.eventHub.emit('jPush_event', "onUnShowMessage:" + JSON.stringify(jMessage));
  }
  
   /**
   * Custom message callback
   *  Callback 1: After cold start call SDK initialization, callback information that has not been called back before
   *  Callback 2: When the app is alive, the information will be directly called back
   *  To trigger custom message delivered via vendor channel callback, please pay attention to the interface "customMessageBackgroundData" description, or check the "Configure Custom Message" description in the integration guide.
   * @param jCustomMessage
   *
   * export class JCustomMessage {
   *  msgId?: string //Notification id
   *  title?: string //Notification title
   *  content?: string //Notification content
   *  contentType?: string //Notification content type
   *  extras?: Record<string, Object> //Notification custom key-value pairs
   *  ttl?: number //Information expiration time issued by backend, in seconds
   *  stime?: number //Backend delivery time, in milliseconds
   *  channel?: number //Data source channel 0: vendor channel 1: JiGuang channel (Supported from: JPush HarmonyOS SDK v1.3.0)
   * }
   */
  onCustomMessage(jCustomMessage: JCustomMessage) {
    hilog.info(0x0000, TAG, '%{public}s', 'onCustomMessage jCustomMessage:' + JSON.stringify(jCustomMessage));
    this.context.eventHub.emit('jPush_event', "onCustomMessage:" + JSON.stringify(jCustomMessage));
  }
  
  /**
   * Notification extension message callback
   * To trigger notification extension message delivered via vendor channel callback, please pay attention to the interface "extraMessageBackgroundData", "receiveExtraDataMessage" description, or check the "Configure Notification Extension Message" description in the integration guide.
   * 
   * @param jMessageExtra
   *
   * export class JMessageExtra {
   * msgId?: string //Notification id
   * title?: string //Notification title
   * content?: string//Notification content
   * extras?: Record<string, Object>//Custom data
   * extraData?: string//Custom data of notification extension message
   * }
   */
  onJMessageExtra(jme: JMessageExtra) {
    hilog.info(0x0000, TAG, '%{public}s', 'onJMessageExtra jme:' + JSON.stringify(jme));
    this.context.eventHub.emit('jPush_event', "onJMessageExtra:" + JSON.stringify(jme));
  }
  
  /**
   * VoIP call message callback
   * To trigger VoIP call message delivered via vendor channel callback, please pay attention to the interface "voIPMessageBackgroundData" description, or check the "Configure Push VoIP Call Message" description in the integration guide.
   * 
   * export class JMessageVoIP {
   * msgId?: string //Notification id
   * extraData?: string //VoIP custom data
   }
   * @param jmVoIP
   */
  onJMessageVoIP(jmVoIP: JMessageVoIP) {
    hilog.info(0x0000, TAG, '%{public}s', 'JMessageVoIP jmVoIP:' + JSON.stringify(jmVoIP));
    this.context.eventHub.emit('jPush_event', "JMessageVoIP:" + JSON.stringify(jmVoIP));
  }
  
  /**
   * Mobile number operation result callback
   * @param jMobileNumberMessage
   *
   * export class JMobileNumberMessage {
   * sequence?: number //Corresponding operation id, should not be duplicated globally
   * code?: number //0 success
   * }
   */
  onMobileNumberOperatorResult(jMobileNumberMessage: JMobileNumberMessage) {
    hilog.info(0x0000, 'testTag', '%{public}s', 'onMobileNumberOperatorResult jMobileNumberMessage:' + JSON.stringify(jMobileNumberMessage));
    this.context.eventHub.emit('jPush_event', "onMobileNumberOperatorResult:" + JSON.stringify(jMobileNumberMessage));
  }
  
   /**
   * export class JCmdMessage {
   * public static CMD_PUSH_STOP = 2007 //Notification stop setting callback
   * public static CMD_PUSH_RESUME = 2006 //Notification resume setting callback
   * cmd?: number //Operation type
   * errorCode?: number //Status code
   * msg?: string //Content
   * extra?: Record<string, Object>
   * }
   * @param cmdMessage
   */
  onCommandResult(cmdMessage: JCmdMessage) {
    hilog.info(0x0000, TAG, '%{public}s', 'onCommandResult cmdMessage:' + JSON.stringify(cmdMessage));
    this.context.eventHub.emit('jPush_event', "onCommandResult:" + JSON.stringify(cmdMessage));
  }
}


JPushInterface.setCallBackMsg(new MyCallBackMsg(this.context))
```

### Parameter Description

- callBackMsg: class for receiving SDK data callback, needs to extend CallBackMsg interface


### Callback Method Details

#### Registration Result Callback (onRegister)
Registration result callback

##### Interface Definition
```ts
    /**
     * Registration result callback
     *
     * @param registrationId  rid   
     */		
	onRegister(registrationId: string)
```

#### Long Connection Status Callback (isConnected)
Supported from: JPush HarmonyOS SDK v1.0.0

##### Interface Definition

```ts
    /**
     * Whether long connection is successful
     *
     * After enabling push business function, long connection will be established, this method will be called back on connection success/failure
     *
     * @param isConnected  Whether long connection is successful, true for success; false for failure   
     */		
	onConnected(isConnected: boolean)
```

#### Notification Click Event Callback (onClickMessage)
Supported from: JPush HarmonyOS SDK v1.0.0

##### Interface Definition

```ts
    /**
     * Notification click event callback
       export class JMessage {
       msgId?: string //Notification id
       title?: string //Notification title
       content?: string //Notification content
       extras?: Record<string, Object> //Custom data
       channel?: number //Data source channel 0: vendor channel 1: JiGuang channel (Supported from: JPush HarmonyOS SDK v1.3.0)
       }
     *
     * @param jMessage  
     */		
	onClickMessage(jMessage: JMessage)
```

#### Notification Arrival Event Callback (onArrivedMessage)
Supported from: JPush HarmonyOS SDK v1.3.0
Note: Only notifications delivered through JiGuang channel will trigger this function. Notifications delivered through HarmonyOS system channel are handled by the device system, callback is not supported currently

##### Interface Definition

```ts
    /**
     * Notification arrival event callback
       export class JMessage {
       msgId?: string //Notification id
       title?: string //Notification title
       content?: string //Notification content
       extras?: Record<string, Object> //Custom data
       channel?: number //Data source channel 0: vendor channel 1: JiGuang channel (In actual situation, the value obtained here can only be 1)
       }
     *
     * @param jMessage  
     */		
	onArrivedMessage(jMessage: JMessage)
```

#### Notification Not Displayed in Foreground Function Callback (onUnShowMessage)
Supported from: JPush HarmonyOS SDK v1.3.0

##### Interface Definition

```ts
    /**
     * Event callback triggered when notification not displayed in foreground function takes effect
       export class JMessage {
       msgId?: string //Notification id
       title?: string //Notification title
       content?: string //Notification content
       extras?: Record<string, Object> //Custom data
       channel?: number //Data source channel 0: vendor channel 1: JiGuang channel
       }
     *
     * @param jMessage  
     */		
	onUnShowMessage(jMessage: JMessage)
```

#### Interaction Event Callback (onCommandResult)

##### Interface Definition

```
  /**
   * Interaction event callback
   * @param cmdMessage
   * export class JCmdMessage {
   * public static CMD_PUSH_STOP = 2007 //Notification stop setting callback
   * public static CMD_PUSH_RESUME = 2006 //Notification resume setting callback
   * public static readonly CMD_TOKEN = 10000 //Token registration callback (Supported from: JPush HarmonyOS SDK v1.3.0)
   *
   * cmd?: number  //Operation event, 2007 notification stop, 2006 resume notification
   * errorCode?: number //0 indicates success, others are errors
   * msg?: string //Content information
   * extra?: Record<string, Object>
   * }
   */
  onCommandResult(cmdMessage: JCmdMessage);
```

<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th >cmd</th>
            <th >errorCode</th>
            <th>msg</th>
            <th>DESCRIPTION</th>
        </tr>
        <tr >
            <th >0</th>
            <th >Failure code</th>
            <th>Failure information</th>
            <th>Registration failed</th>
        </tr>
        <tr >
            <th >2006</th>
            <th >0</th>
            <th>success</th>
            <th>onResume setting callback</th>
        </tr>
        <tr >
            <th >2007</th>
            <th >0</th>
            <th>success</th>
            <th>onStop setting callback</th>
        </tr>
        <tr >
            <th >1000</th>
            <th >0/1</th>
            <th>success/fail</th>
            <th>Get token, 0: success, 1: failure</th>
        </tr>
    </table>
</div>

#### Backend Custom Message Callback (onCustomMessage)
Supported from: JPush HarmonyOS SDK v1.1.0

##### Interface Definition

```
  /**
   * Custom message notification callback
   *  Callback 1: After cold start call SDK initialization, callback information that has not been called back before
   *  Callback 2: When the app is alive, the information will be directly called back
   *  To have custom message callback, please also check the integration guide's custom message integration configuration method
   * @param jCustomMessage
   *
   * export class JCustomMessage {

   *  msgId?: string //Notification id
   *  title?: string //Notification title
   *  content?: string //Notification content
   *  contentType?: string //Notification content type
   *  extras?: Record<string, Object> //Notification custom key-value pairs
   *  ttl?: number //Information expiration time issued by backend, in seconds
   *  stime?: number //Backend delivery time, in milliseconds
   *  channel?: number //Data source channel 0: vendor channel 1: JiGuang channel (Supported from: JPush HarmonyOS SDK v1.3.0)
   * }
   */
  onCustomMessage(jCustomMessage: JCustomMessage);
```

#### Notification Extension Message Callback (onJMessageExtra)
Supported from: JPush HarmonyOS SDK v1.1.0

##### Interface Definition

```
  /**
   * Notification extension message callback
   * @param jMessageExtra
   *
   * export class JMessageExtra {
   * msgId?: string //Notification id
   * title?: string //Notification title
   * content?: string//Notification content
   * extras?: Record<string, Object>//Custom data
   * extraData?: string//Custom data of notification extension message
   * }
   */
  onJMessageExtra(jme: JMessageExtra);
```

#### VoIP Call Message Callback (onJMessageVoIP)
Supported from: JPush HarmonyOS SDK v1.1.0

##### Interface Definition

```
   /**
   * VoIP call message callback
   * export class JMessageVoIP {
   * msgId?: string //Notification id
   * extraData?: string //VoIP custom data
   }
   * @param jmVoIP
   */
  onJMessageVoIP(jmVoIP: JMessageVoIP);
```

#### Tag Operation Interface Callback (onTagOperatorResult)

##### Interface Definition

```ts
   /**
    * Tag operation interface callback
      export class JTagMessage {
      sequence?: number //Corresponding operation id, should not be duplicated globally
      code?: number //0 success, JTagMessage.CODE_TIME_OUT timeout
      op?: string
      tags?: string[] //Corresponding data
      curr?: number //Current page number of data, page number starts from 1
      total?: number //Total page number of data
      msg?: string
      }
    *
    * @param jTagMessage
   */
  onTagOperatorResult(jTagMessage: JTagMessage)
```

#### Alias Operation Interface Callback (onAliasOperatorResult)
Supported from: JPush HarmonyOS SDK v1.0.0

##### Interface Definition

```ts
  /**
   * Alias operation interface callback
     export class JAliasMessage {
      sequence?: number //Corresponding operation id, should not be duplicated globally
      code?: number //0 success, JAliasMessage.CODE_TIME_OUT timeout
      op?: string
      alias?: string //Corresponding data
      curr?: number
      total?: number
      msg?: string
     }
   *
   * @param jAliasMessage
   */
  onAliasOperatorResult(jAliasMessage: JAliasMessage)
```

#### Mobile Number Operation Interface Callback (onMobileNumberOperatorResult)
Supported from: JPush HarmonyOS SDK v1.1.1

##### Interface Definition

```ts
  /**
   * Mobile number operation interface callback
     export class JMobileNumberMessage {
      sequence?: number //Corresponding operation id, should not be duplicated globally
      code?: number //0 success
     }
   *
   * @param jMobileNumberMessage
   */
  onMobileNumberOperatorResult(jMobileNumberMessage: JMobileNumberMessage)
```

## Notification Jump Data Receiving (setClickWant)
Supported from: JPush HarmonyOS SDK v1.0.0

### Functional Description
To receive corresponding data after notification click
Call in UIAbility's onCreate and onNewWant for notification jump page: pass in want
Then it will callback through the onClickMessage method in the CallBackMsg class set above


> * Please [setAppKey](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E9%85%8D%E7%BD%AE%E6%9E%81%E5%85%89-appkey%EF%BC%88setappkey%EF%BC%89) first, otherwise the call is invalid

### Interface Definition

```ts
   /**
   * Call in UIAbility's onCreate and onNewWant for notification jump page: pass in want, callback custom data through the onClickMessage interface above
   *
   * @param want
   */
    setClickWant(want: Want): Promise<JMessage | undefined>
```

### Code Example

```ts
onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
    this.setClickWant(want)
}

onNewWant(want: Want, launchParam: AbilityConstant.LaunchParam): void {
  super.onNewWant(want,launchParam)
  this.setClickWant(want)
}

private async setClickWant(want: Want) {
    let j:JMessage|undefined = await JPushInterface.setClickWant(want);
    hilog.info(0x0000, TAG, '%{public}s', 'setClickWant: '+JSON.stringify(j));
}
```

### Parameter Description

- want: the want in UIAbility

- return
  - Return data, JMessage indicates correctly processed and returned data object, undefined indicates no data or not JiGuang data or exception error


## Stop Notification (stopPush)
Supported from: JPush HarmonyOS SDK v1.1.0

### Functional Description

> * Please [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89) first, otherwise the call is invalid
> * Result is in onCommandResult(cmdMessage: JCmdMessage) callback

### Interface Definition

```
    /**
     * Stop notification
     *
     */
    stopPush()
```

### Code Example

```
JPushInterface.stopPush()
```

### Parameter Description

- None

## Resume Notification (resumePush)
Supported from: JPush HarmonyOS SDK v1.1.0

### Functional Description

> * Please [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89) first, otherwise the call is invalid
> * Result is in onCommandResult(cmdMessage: JCmdMessage) callback

### Interface Definition

```
    /**
     * Resume notification
     *
     */
    resumePush()
```

### Code Example

```
JPushInterface.resumePush()
```

### Parameter Description

- None

## Notification Status Query (isPushStopped)
Supported from: JPush HarmonyOS SDK v1.1.0

### Functional Description

> * Please [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89) first, otherwise the call is invalid

### Interface Definition

```
    /**
     * Notification status query
     *
     */
    isPushStopped(): boolean | undefined
```

### Code Example

```
let isPushStopped = JPushInterface.isPushStopped()
```

### Parameter Description

- Return value: true for stopped, false for normal, undefined for uninitialized or other abnormal conditions

## Tag and Alias APIs

### Add Tags (addTags)

#### Functional Description

> * Please [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89) first, otherwise the call is invalid
> * If the environment is fine, [onTagOperatorResult](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E8%AE%BE%E7%BD%AE%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3%EF%BC%88setcallbackmsg%EF%BC%89) will callback the result

#### Interface Definition

```ts
    /**
     * Add specified tags, accumulative logic, previously set tags still exist
     *
     * @param sequence User-defined operation sequence number, returned together with operation result, used to identify the uniqueness of an operation
     * @param tags     Tag array, each tag name length is limited to 40 bytes, up to 1000 tags can be set, and the total length of a single operation must not exceed 5000 bytes
     */
    addTags(sequence: number, tags: string[])
```

#### Code Example

```ts
JPushInterface.addTags(this.sequence++, ["ccc", "ddddd"])
```

#### Parameter Description

- sequence
  - User-defined operation sequence number, returned together with operation result, used to identify the uniqueness of an operation.
- tags
  - Add at least one tag per call.
  - Valid tag composition: letters (case-sensitive), numbers, underscores, Chinese characters, special characters @!#$&*+=.|.
  - Limit: Each tag name length is limited to 40 bytes, up to 1000 tags can be set, and the total length of a single operation must not exceed 5000 bytes. (Length judgment needs UTF-8 encoding)
Single device supports up to 1000 tags. App global tag count is unlimited.


### Delete Tags (deleteTags)
Supported from: JPush HarmonyOS SDK v1.0.0

#### Functional Description

> * Please [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89) first, otherwise the call is invalid
> * If the environment is fine, [onTagOperatorResult](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E8%AE%BE%E7%BD%AE%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3%EF%BC%88setcallbackmsg%EF%BC%89) will callback the result

#### Interface Definition

```ts
    /**
     * Delete specified tags, delete logic, will delete specified tags
     *
     * @param sequence User-defined operation sequence number, returned together with operation result, used to identify the uniqueness of an operation
     * @param tags     Tag array, each tag name length is limited to 40 bytes, up to 1000 tags can be set, and the total length of a single operation must not exceed 5000 bytes
     */
    deleteTags(sequence: number, tags: string[])
```

#### Code Example
```ts
  JPushInterface.deleteTags(this.sequence++, ["ccc"])
```

#### Parameter Description

- sequence
  - User-defined operation sequence number, returned together with operation result, used to identify the uniqueness of an operation.
- tags
  - Delete at least one tag per call.
  - Valid tag composition: letters (case-sensitive), numbers, underscores, Chinese characters, special characters @!#$&*+=.|.
  - Limit: Each tag name length is limited to 40 bytes, up to 1000 tags can be set, and the total length of a single operation must not exceed 5000 bytes. (Length judgment needs UTF-8 encoding)
Single device supports up to 1000 tags. App global tag count is unlimited.



### Set Tags (setTags)
Supported from: JPush HarmonyOS SDK v1.0.0

#### Functional Description

> * Please [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89) first, otherwise the call is invalid
> * If the environment is fine, [onTagOperatorResult](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E8%AE%BE%E7%BD%AE%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3%EF%BC%88setcallbackmsg%EF%BC%89) will callback the result

#### Interface Definition

```ts
    /**
     * Update specified tags, override logic, previously added tags will be cleared
     *
     * @param sequence User-defined operation sequence number, returned together with operation result, used to identify the uniqueness of an operation
     * @param tags     Tag array, each tag name length is limited to 40 bytes, up to 1000 tags can be set, and the total length of a single operation must not exceed 5000 bytes
     */
    setTags(sequence: number, tags: string[])
```

#### Code Example
```ts
JPushInterface.setTags(this.sequence++, ["xxx", "yyy"])
```

#### Parameter Description

- sequence
  - User-defined operation sequence number, returned together with operation result, used to identify the uniqueness of an operation.
- tags
  - Add at least one tag per call.
  - Valid tag composition: letters (case-sensitive), numbers, underscores, Chinese characters, special characters @!#$&*+=.|.
  - Limit: Each tag name length is limited to 40 bytes, up to 1000 tags can be set, and the total length of a single operation must not exceed 5000 bytes. (Length judgment needs UTF-8 encoding)
Single device supports up to 1000 tags. App global tag count is unlimited.




### Check Tag Bind State (checkTagBindState)
Supported from: JPush HarmonyOS SDK v1.0.0

#### Functional Description

> * Please [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89) first, otherwise the call is invalid
> * If the environment is fine, [onTagOperatorResult](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E8%AE%BE%E7%BD%AE%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3%EF%BC%88setcallbackmsg%EF%BC%89) will callback the result

#### Interface Definition

```ts
    /**
     * Query specified tag
     * 
     * @param sequence User-defined operation sequence number, returned together with operation result, used to identify the uniqueness of an operation
     * @param tag      Tag, each tag name length is limited to 40 bytes
     */
    checkTagBindState(sequence: number, tag: string) 
```

#### Code Example

```ts
 JPushInterface.checkTagBindState(this.sequence++, "ccc")
```

#### Parameter Description

- sequence
  - User-defined operation sequence number, returned together with operation result, used to identify the uniqueness of an operation.
- tags
  - The tag being queried


### Clean All Tags (cleanTags)
Supported from: JPush HarmonyOS SDK v1.0.0

#### Functional Description

> * Please [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89) first, otherwise the call is invalid
> * If the environment is fine, [onTagOperatorResult](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E8%AE%BE%E7%BD%AE%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3%EF%BC%88setcallbackmsg%EF%BC%89) will callback the result

#### Interface Definition

```ts
    /**
     * Delete all tags, clear logic, will delete all tags
     *
     * @param sequence User-defined operation sequence number, returned together with operation result, used to identify the uniqueness of an operation
     */
    cleanTags(sequence: number)
```

#### Code Example

```ts
JPushInterface.cleanTags(this.sequence++)
```

#### Parameter Description

- sequence
  - User-defined operation sequence number, returned together with operation result, used to identify the uniqueness of an operation.


### Get All Tags (getTags)
Supported from: JPush HarmonyOS SDK v1.0.0

#### Functional Description

> * Please [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89) first, otherwise the call is invalid
> * If the environment is fine, [onTagOperatorResult](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E8%AE%BE%E7%BD%AE%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3%EF%BC%88setcallbackmsg%EF%BC%89ge) will callback the result

#### Interface Definition

```ts
    /**
     * Query all tags, get logic, will get all tags
     *
     * @param sequence User-defined operation sequence number, returned together with operation result, used to identify the uniqueness of an operation
     * @param curr  Get current page number, starting page number is 1
     */
    getTags(sequence: number, curr: number)
```

#### Code Example

```ts
JPushInterface.getTags(this.sequence++, 1)
```

#### Parameter Description

- sequence
  - User-defined operation sequence number, returned together with operation result, used to identify the uniqueness of an operation.



### Set Alias (setAlias)
Supported from: JPush HarmonyOS SDK v1.0.0

#### Functional Description

> * Please [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89) first, otherwise the call is invalid
> * If the environment is fine, [onAliasOperatorResult](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E8%AE%BE%E7%BD%AE%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3%EF%BC%88setcallbackmsg%EF%BC%89) will callback the result

#### Interface Definition

```ts
    /**
     * Set alias
     * 
     * Within the same application, it is recommended to use different aliases for different users. This way, users can be uniquely identified by alias as much as possible
     * 
     * There is no limit that one alias can only designate one user
     *
     * @param sequence User-defined operation sequence number, returned together with operation result, used to identify the uniqueness of an operation
     * @param alias    Valid alias composition: letters (case-sensitive), numbers, underscores, Chinese characters, special characters@!#$&*+=.|. Limit: alias name length is limited to 40 bytes (length judgment needs UTF-8 encoding)
     *                             
     */
    setAlias(sequence: number, alias: string)
```

#### Code Example

```ts
 JPushInterface.setAlias(this.sequence++, "gggdd")
```

#### Parameter Description

- sequence
  - User-defined operation sequence number, returned together with operation result, used to identify the uniqueness of an operation, it is recommended to use a different number sequence each time.
- alias
  - Set a valid alias each time, overwriting the previous setting.
  - Valid alias composition: letters (case-sensitive), numbers, underscores, Chinese characters, special characters @!#$&*+=.|.
  - Limit: alias name length is limited to 40 bytes. (Length judgment needs UTF-8 encoding)



### Get Alias (getAlias)
Supported from: JPush HarmonyOS SDK v1.0.0

#### Functional Description

> * Please [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89) first, otherwise the call is invalid
> * If the environment is fine, [onAliasOperatorResult](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E8%AE%BE%E7%BD%AE%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3%EF%BC%88setcallbackmsg%EF%BC%89) will callback the result

#### Interface Definition

```ts
    /**
     * Get alias
     * 
     * Within the same application, it is recommended to use different aliases for different users. This way, users can be uniquely identified by alias as much as possible
     * 
     * There is no limit that one alias can only designate one user
     *
     * @param sequence User-defined operation sequence number, returned together with operation result, used to identify the uniqueness of an operation
     */
    getAlias(sequence: number)
```

#### Code Example

```ts
JPushInterface.getAlias(this.sequence++)
```

#### Parameter Description

- sequence
  - User-defined operation sequence number, returned together with operation result, used to identify the uniqueness of an operation, it is recommended to use a different number sequence each time.



### Delete Alias (deleteAlias)
Supported from: JPush HarmonyOS SDK v1.0.0

#### Functional Description

> * Please [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89) first, otherwise the call is invalid
> * If the environment is fine, [onAliasOperatorResult](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E8%AE%BE%E7%BD%AE%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3%EF%BC%88setcallbackmsg%EF%BC%89) will callback the result

#### Interface Definition

```ts
    /**
     * Clear alias
     *
     * Within the same application, it is recommended to use different aliases for different users. This way, users can be uniquely identified by alias as much as possible
     * 
     * There is no limit that one alias can only designate one user
     *
     * @param sequence User-defined operation sequence number, returned together with operation result, used to identify the uniqueness of an operation
     */
    deleteAlias(sequence: number)
```

#### Code Example

```ts
JPushInterface.deleteAlias(this.sequence++)
```

#### Parameter Description

- sequence
  - User-defined operation sequence number, returned together with operation result, used to identify the uniqueness of an operation, it is recommended to use a different number sequence each time.

## Set Mobile Number (setMobileNumber)
Supported from: JPush HarmonyOS SDK v1.1.1

### Functional Description

> * Please [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89) first, otherwise the call is invalid

### Interface Definition

```
    /**
     * Set mobile number
     *
     * @param sequence User-defined operation sequence number, returned together with operation result, used to identify the uniqueness of an operation, it is recommended to use a different number sequence each time.
     * @param mobileNumber Mobile number
     */
    setMobileNumber(sequence: number, mobileNumber: string)
```

### Code Example

```
  JPushInterface.setMobileNumber(this.sequence++,"155xxxxxxxx)
```

### Parameter Description

- sequence
    - User-defined operation sequence number, returned together with operation result, used to identify the uniqueness of an operation, it is recommended to use a different number sequence each time.
- mobileNumber
    - Mobile number

## Set Badge Number (setBadgeNumber)
Supported from: JPush HarmonyOS SDK v1.1.0

### Functional Description

> * Please [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89) first, otherwise the call is invalid

### Interface Definition

```
    /**
     * Set badge number
     *
     * @param badgeNumber Badge value
     */
    setBadgeNumber(badgeNumber: number)
```

### Code Example

```
  JPushInterface.setBadgeNumber(0)
```

### Parameter Description

- badgeNumber
    - Badge value


## Custom Message Receiving (customMessageBackgroundData)
Supported from: JPush HarmonyOS SDK v1.1.0

### Functional Description
> * This function only handles the scenario where custom messages are delivered via HarmonyOS. If your business uses custom messages, please follow the operations in the integration guide document: [Configure Custom Messages](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_guide#配置自定义信息)

### Interface Definition

```
    /**
     * Custom message integration use
     * Backend custom message receiving
     * @param data BACKGROUND message
     */
    customMessageBackgroundData(data: pushCommon.PushPayload): Promise<boolean>
```

### Code Example

```
import { UIAbility } from '@kit.AbilityKit';
import { JPushInterface } from '@jg/push';
import { pushCommon, pushService } from '@kit.PushKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const TAG: string = 'JPUSH-JLog-PushMessageAbility'
export default class PushMessageAbility extends UIAbility {
  onCreate(): void {
    try { // The parameter in receiveMessage is fixed as BACKGROUND-------Backend custom message receiving
      pushService.receiveMessage('BACKGROUND', this, async (data: pushCommon.PushPayload) => {
        let jg = await JPushInterface.customMessageBackgroundData(data)
        if (jg) { //If true, it has been processed
          return
        }
      });
    } catch (e) {
      hilog.info(0x0000, TAG, '%{public}s', 'BACKGROUND fail:'+JSON.stringify(e));
    }
}
```

### Parameter Description

- data
    - The parameter in receiveMessage is fixed as BACKGROUND data, i.e. backend data
- return
    - Return data, true indicates correctly processed, false indicates not JiGuang data or exception error

## VoIP Call Message Receiving (voIPMessageBackgroundData)
Supported from: JPush HarmonyOS SDK v1.1.0

### Functional Description

> * This function only handles the scenario where VoIP call messages are delivered via HarmonyOS. If your business uses VoIP call messages, please follow the operations in the integration guide document: [Configure Push VoIP Call Messages](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_guide#配置推送voip呼叫消息)

### Interface Definition

```
    /**
     * VoIP call message integration use
     * VoIP call message receiving
     * @param data VoIP message
     */
    voIPMessageBackgroundData(data: pushCommon.PushPayload): Promise<boolean>
```

### Code Example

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
        if (jg) { //If true, it has been processed
          return
        }
      });
    } catch (e) {
      hilog.info(0x0000, TAG, '%{public}s', 'VoIP fail:'+JSON.stringify(e));
    }
  }


}
```

### Parameter Description

- data
    - The parameter in receiveMessage is fixed as VoIP data, i.e. VoIP call message
- return
    - Return data, true indicates correctly processed, false indicates not JiGuang data or exception error

## Notification Extension Message Receiving--Process Alive (extraMessageBackgroundData)
Supported from: JPush HarmonyOS SDK v1.1.0

### Functional Description

> * This function only handles the scenario where notification extension messages are delivered via HarmonyOS. If your business uses notification extension messages, please follow the operations in the integration guide document: [Configure Notification Extension Messages](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_guide#配置通知扩展消息)

### Interface Definition

```
    /**
     * Notification extension message integration use
     * Notification extension message receiving
     * @param data IM message
     */
    extraMessageBackgroundData(data: pushCommon.PushPayload): Promise<boolean>
```

### Code Example

```
import { UIAbility } from '@kit.AbilityKit';
import { JPushInterface } from '@jg/push';
import { pushCommon, pushService } from '@kit.PushKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const TAG: string = 'JPUSH-JLog-PushMessageAbility'
export default class PushMessageAbility extends UIAbility {
  onCreate(): void {
    try { // The parameter in receiveMessage is fixed as IM-------Extension notification receiving
      pushService.receiveMessage('IM', this, async (data) => {
        let jg = await JPushInterface.extraMessageBackgroundData(data)
        if (jg) { //If true, it has been processed
          return
        }
      });
    } catch (e) {
      hilog.info(0x0000, TAG, '%{public}s', 'IM fail:'+JSON.stringify(e));
    }
}
```

### Parameter Description

- data
    - The parameter in receiveMessage is fixed as IM data, i.e. notification extension message
- return
    - Return data, true indicates correctly processed, false indicates not JiGuang data or exception error

## Notification Extension Message Receiving--Process Not Exist (receiveExtraDataMessage)
Supported from: JPush HarmonyOS SDK v1.1.0

### Functional Description

> * This function only handles the scenario where notification extension messages are delivered via HarmonyOS. If your business uses notification extension messages, please follow the operations in the integration guide document: [Configure Notification Extension Messages](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_guide#配置通知扩展消息)

### Interface Definition

```
    /**
     * Notification extension message integration use
     * Notification extension message receiving
     * @param rNEAbility Corresponding RemoteNotificationExtensionAbility
     * @param data onReceiveMessage data
     */
    receiveExtraDataMessage(rNEAbility: RemoteNotificationExtensionAbility, remoteNotificationInfo: pushCommon.RemoteNotificationInfo): Promise<JMessageExtra | undefined>
```

### Code Example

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
    // Return the replaced message content.
    return {}//If you want to modify the notification, you can return data notification
  }

  onDestroy(): void {
    hilog.info(0x0000, TAG, 'RemoteNotificationExtAbility onDestroy.');
  }
}

```

### Parameter Description

- rNEAbility
    - Corresponding RemoteNotificationExtensionAbility
- data
    - The parameter data of onReceiveMessage callback, i.e. notification extension message
- return
    - Return data, JMessageExtra indicates correctly processed and returned data object, undefined indicates not JiGuang data or exception error


## Foreground Not Display Function Processing Function (defaultMessageBackgroundData)
Supported from: JPush HarmonyOS SDK v1.3.0

### Functional Description

> * If you use the foreground not display function, please integrate this function, otherwise push delivered via HarmonyOS channel cannot trigger the notification not displayed in foreground function callback (onUnShowMessage), please check the integration guide document: [Foreground Not Display Function](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_guide#配置「前台不展示功能」) for operations


### Interface Definition

```
    /**
     * "Foreground Not Display Function" integration use
     * "Foreground Not Display Function" data receiving
     * @param data "Foreground Not Display Function" message data
     */
    defaultMessageBackgroundData(data: pushCommon.PushPayload): Promise<boolean>
```

### Code Example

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
        if (jg) { //If true, it has been processed
          return
        }
      });
    } catch (e) {
      hilog.info(0x0000, TAG, '%{public}s', 'DEFAULT fail:'+JSON.stringify(e));
    }
  }
}
```

### Parameter Description

- data
    - The parameter in receiveMessage is fixed as DEFAULT data, i.e. "Foreground Not Display" message data
- return
    - Return data, true indicates correctly processed, false indicates not JiGuang data or exception error



## Clear Notification By Message ID (clearNotificationByMsgId)
Supported from: JPush HarmonyOS SDK v1.3.0

### Functional Description

> * Clear specified notification by message ID
> * Can only clear notifications that have already been displayed

### Interface Definition

```
    /**
     * Clear notification by message ID
     * @param msgId Message ID
     */
    clearNotificationByMsgId(msgId: string)
```

### Code Example

```
JPushInterface.clearNotificationByMsgId("your_message_id")
```

### Parameter Description

- msgId: Message ID, used to specify the notification to be cleared


## Clear All Notifications (clearNotificationAll)
Supported from: JPush HarmonyOS SDK v1.3.0

### Functional Description

> * Clear all notifications displayed by JiGuang

### Interface Definition

```
    /**
     * Clear all notifications
     */
    clearNotificationAll()
```

### Code Example

```
JPushInterface.clearNotificationAll()
```

### Parameter Description

- None


## Message Status Reporting API
Supported from: JPush HarmonyOS SDK v1.3.0

### Report Custom Message Display (reportCustomDisplay)

#### Functional Description

> * Please [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89) first, otherwise the call is invalid

#### Interface Definition

```
    /**
     * Report custom message display
     * @param channel Data source channel 0: vendor channel 1: JiGuang channel
     * @param msgId Message ID
     */
    reportCustomDisplay(channel: number, msgId: string)
```

#### Code Example

```
JPushInterface.reportCustomDisplay(jCustomMessage.channel, jCustomMessage.msgId as string)
```

#### Parameter Description

- **channel**: Data source channel
  - `0`: Vendor channel
  - `1`: JiGuang channel
- **msgId**: Message ID


### Report Custom Message Click (reportCustomClick)
Supported from: JPush HarmonyOS SDK v1.3.0

#### Functional Description

> * Please [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89) first, otherwise the call is invalid

#### Interface Definition

```
    /**
     * Report custom message click
     * @param channel Data source channel 0: vendor channel 1: JiGuang channel
     * @param msgId Message ID
     */
    reportCustomClick(channel: number, msgId: string)
```

#### Code Example

```
JPushInterface.reportCustomClick(jCustomMessage.channel, jCustomMessage.msgId as string)
```

#### Parameter Description

- **channel**: Data source channel
  - `0`: Vendor channel
  - `1`: JiGuang channel
- **msgId**: Message ID


### Report Notification Display (reportNotificationDisplay)
Supported from: JPush HarmonyOS SDK v1.3.0

#### Functional Description

> * Please [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89) first, otherwise the call is invalid

#### Interface Definition

```
    /**
     * Report notification display
     * @param channel Data source channel 0: vendor channel 1: JiGuang channel
     * @param msgId Message ID
     */
    reportNotificationDisplay(channel: number, msgId: string)
```

#### Code Example

```
JPushInterface.reportNotificationDisplay(jMessage.channel, jMessage.msgId as string)
```

#### Parameter Description

- **channel**: Data source channel
  - `0`: Vendor channel
  - `1`: JiGuang channel
- **msgId**: Message ID


### Report Notification Click (reportNotificationClick)
Supported from: JPush HarmonyOS SDK v1.3.0

#### Functional Description

> * Please [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89) first, otherwise the call is invalid

#### Interface Definition

```
    /**
     * Report notification click
     * @param channel Data source channel 0: vendor channel 1: JiGuang channel
     * @param msgId Message ID
     */
    reportNotificationClick(channel: number, msgId: string)
```

#### Code Example

```
JPushInterface.reportNotificationClick(jMessage.channel, jMessage.msgId as string)
```

#### Parameter Description

- **channel**: Data source channel
  - `0`: Vendor channel
  - `1`: JiGuang channel
- **msgId**: Message ID


## App Active Duration Statistics Switch (setEnableAppTerminate)

### Functional Description

> * Please [setAppKey](#setAppKey) first, otherwise the call is invalid

### Interface Definition

```
    /**
     * @param applicationContext Context
     * @param enable Default is true, false-not allowed to collect statistics
     *
     */
    setEnableAppTerminate(applicationContext: common.ApplicationContext, enable: boolean)
```

### Code Example

```
JCollectControl.setEnableAppTerminate(this.context.getApplicationContext(), false)
```

### Parameter Description

- applicationContext
  - Context
- enable
  -  Default is true, false-not allowed to collect statistics


## Extended Business Related Settings

### WiFi List Collection Switch (setListWifi)

#### Functional Description

> * Please [setAppKey](#setAppKey) first, otherwise the call is invalid

#### Interface Definition

```
    /**
     * @param applicationContext Context
     * @param enable Default is true, false-not allowed to collect
     *
     */
    setListWifi(applicationContext: common.ApplicationContext, enable: boolean)
```

#### Code Example

```
JCollectControl.setListWifi(this.context.getApplicationContext(), false)
```

#### Parameter Description

- applicationContext
  - Context
- enable
  -  Default is true, false-not allowed to collect

### Set User Group Push Switch (setSmartPushEnable)
Supported from: JPush HarmonyOS SDK v1.3.0

#### Functional Description
Control the switch for user group push function. User group push is a function for precise push based on user behavior, geographic location and other dimensions.

> * Please call in AbilityStage(#onCreate)
> * Please call before [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89)
> * Optional interface

#### Interface Definition

```ts
    /**
     * Set user group push switch
     * @param applicationContext Application context
     * @param enable true: enable user group push function, false: disable user group push function
     */
    setSmartPushEnable(applicationContext: common.ApplicationContext, enable: boolean)
```

#### Code Example

```ts
// Enable user group push function
JPushInterface.setSmartPushEnable(this.context.getApplicationContext(), true)

// Disable user group push function
JPushInterface.setSmartPushEnable(this.context.getApplicationContext(), false)
```

#### Parameter Description

- **applicationContext**: Application context, used for SDK initialization
- **enable**: 
  - `true`: Enable user group push function
  - `false`: Disable user group push function

#### Usage Description

- User group push function can help developers perform precise push based on user characteristics
- It is recommended to enable this function after users agree to the privacy policy
- This function is enabled by default


### Set Data Insights Switch (setDataInsightsEnable)
Supported from: JPush HarmonyOS SDK v1.3.0

#### Functional Description
Control the switch for user behavior data collection function. The data insights function is used to analyze user behavior patterns and provide data support for push strategies.

> * Please call in AbilityStage(#onCreate)
> * Please call before [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89)
> * Optional interface

#### Interface Definition

```ts
    /**
     * Set data insights switch
     * @param applicationContext Application context
     * @param enable true: allow collecting user behavior data for data insights, false: not allow collecting user behavior data
     */
    setDataInsightsEnable(applicationContext: common.ApplicationContext, enable: boolean)
```

#### Code Example

```ts
// Enable data insights function
JPushInterface.setDataInsightsEnable(this.context.getApplicationContext(), true)

// Disable data insights function
JPushInterface.setDataInsightsEnable(this.context.getApplicationContext(), false)
```

#### Parameter Description

- **applicationContext**: Application context, used for SDK initialization
- **enable**: 
  - `true`: Allow collecting user behavior data for data insights
  - `false`: Not allow collecting user behavior data

#### Usage Description

- The data insights function will collect user usage behavior data to optimize push effectiveness
- It is recommended to enable this function after users agree to the privacy policy
- This function is enabled by default
- This function is independent of the user group push function and can be controlled separately


### GPS Collection Switch (setGPS)--(Deprecated in version 1.3.0)

#### Functional Description

> * Please [setAppKey](#setAppKey) first, otherwise the call is invalid

#### Interface Definition

```
    /**
     * @param applicationContext Context
     * @param enable Default is true, false-not allowed to collect
     *
     */
    setGPS(applicationContext: common.ApplicationContext, enable: boolean)
```

#### Code Example

```
JCollectControl.setGPS(this.context.getApplicationContext(), false)
```

#### Parameter Description

- applicationContext
  - Context
- enable
  -  Default is true, false-not allowed to collect


