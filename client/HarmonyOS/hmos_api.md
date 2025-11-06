# HarmonyOS SDK API


## 设置调试模式 API（setDebug）
开始支持的版本：JPush HarmonyOS SDK v1.0.0

### 功能说明

> * 请在 AbilityStage(#onCreate) 里面调用
> * 请在 [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89) 之前调用
> * 可选接口

### 接口定义

```ts
    /**
     * debug log 设置，默认false
     *
     * @param debug true 为 debug，false 为非 debug
     */
    setDebug(debug: boolean)
```

### 代码示例

```ts
JPushInterface.setDebug(true)//启用 debug
```

### 参数说明

- debug 为 true 则会打印 debug 级别的日志，false 则只会打印 warning 级别以上的日志

## 配置极光 Appkey（setAppKey）
开始支持的版本：JPush HarmonyOS SDK v1.0.0

### 功能说明

> * 请在 AbilityStage(#onCreate) 里面调用
> * 请在 [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89) 之前调用
> * 必须调用的接口

### 接口定义

```ts
    /**
     * 设置appkey
     *
     * @param appKey 为平台的appkey
     */
    setAppKey(appKey: string)
```

### 代码示例

```ts
JPushInterface.setAppKey("你的appKey")
```

### 参数说明

- appKey 需要从极光控制台获取。

## 配置下载渠道（setChannel）
开始支持的版本：JPush HarmonyOS SDK v1.0.0

### 功能说明
动态配置 channel（程序包下载渠道）
- channel 指明应用程序包的下载渠道，为方便分渠道统计，具体值由你自行定义，如华为应用市场等。
- JPush HarmonyOS SDK v1.1.0 以上版本支持。

> * 请在 AbilityStage(#onCreate) 里面调用
> * 请在 [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89) 之前调用
> * 必须调用的接口

### 接口定义

```
    /**
     * 配置渠道
     *
     * @param channel 渠道名称
     */
    setChannel(channel: string)
```

### 代码示例

```
JPushInterface.setChannel("渠道名称")
```

### 参数说明

- channel 用户业务自定义。

## 配置自定义信息缓存条数（setCustomMessageMaxCacheCount）
开始支持的版本：JPush HarmonyOS SDK v1.2.0

### 功能说明
此接口用于推送极光自定义消息（不适用于通知消息），针对部分 APP 特殊业务场景；如：当您服务端发送了100条自定义消息给到某个用户时，基于业务特性或者您自身业务处理性能考虑，您仅仅希望处理和保存最新的10条，则可以使用此接口。

> * 请在 AbilityStage(#onCreate) 里面调用
> * 请在 [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89) 之前调用

### 接口定义

```
    /**
     * 配置自定义后台信息缓存条数
     *
     * @param maxCacheCount 缓存条数
     */
    setCustomMessageMaxCacheCount(maxCacheCount: number)
```

### 代码示例

```
JPushInterface.setCustomMessageMaxCacheCount(2)
```

### 参数说明

- maxCacheCount 缓存条数

## 控制通知权限申请方式（setUserRequestNotificationPermission）

开始支持的版本：JPush HarmonyOS SDK v1.3.0

### 功能说明
设置是否由开发者自己调用通知申请权限。当设置为true时，极光SDK不会主动申请通知权限，开发者需要在自己的代码中手动申请通知权限；当设置为false时，极光SDK会在初始化时自动申请通知权限。

> * 请在 AbilityStage(#onCreate) 里面调用
> * 请在 [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89) 之前调用
> * 可选接口

### 接口定义

```ts
    /**
     * 设置是否由用户自己调用通知申请权限
     * @param applicationContext 应用上下文
     * @param enable true: 用户自己调用通知申请权限, false: SDK调用通知申请权限（默认）
     */
    setUserRequestNotificationPermission(applicationContext: common.ApplicationContext, enable: boolean)
```

### 代码示例

```ts
// 设置用户自己调用通知申请权限
JPushInterface.setUserRequestNotificationPermission(this.context.getApplicationContext(), true)

// 设置SDK调用通知申请权限（默认）
JPushInterface.setUserRequestNotificationPermission(this.context.getApplicationContext(), false)
```

### 参数说明

- enable 为 true 表示设置开发者自己申请通知权限，为 false 表示极光SDK申请通知权限（默认）



## 开启推送业务功能 API（init）
开始支持的版本：JPush HarmonyOS SDK v1.0.0

### 功能说明
极光推送服务，调用了本 API 后，开启JPush 推送服务，将会开始收集上报SDK业务功能所必要的用户个人信息。

> * 启动时调用

### 接口定义
```ts
   /**
   * 开启推送业务功能
   * @param context 上下文
   */
    init(context: common.UIAbilityContext | common.AbilityStageContext)
```

### 代码示例

```ts
JPushInterface.init(this.context)
```

### 参数说明

* context 在AbilityStage中传 common.AbilityStageContext ，在UIAbility中传 common.UIAbilityContext

### 接口使用说明

- 开发者如果主动调用了 init 方法，会开启JPush推送服务。
- 考虑 APP 上线合规，开发者必须在APP用户同意了隐私政策，并且开发者确定为App用户开始提供推送服务后，再调用启用推送业务功能接口使用极光服务。
- 关于 APP 隐私政策建议和说明，具体可以参考 [如何草拟合规的隐私政策](/compliance_guide/app_compliance_guide/app_compliance_guide1)。


## 获取 RegistrationID（getRegistrationId）
开始支持的版本：JPush HarmonyOS SDK v1.0.0

### 功能说明

> * 请先[init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89)，否则调用无效

### 接口定义
```ts
    /**
     * 反回注册的rid
     *
     */
    getRegistrationId(): string
```

### 代码示例

```
let rid = JPushInterface.getRegistrationId()
```

### 参数说明

- 无


## 设置回调接口（setCallBackMsg）
开始支持的版本：JPush HarmonyOS SDK v1.0.0

### 功能说明
这个接口是用来接收sdk数据的。如：注册结果，登陆结果，通知点击结果，设置标签别名操作结果等的回调。
接收类需要实现CallBackMsg接口，CallBackMsg功能可看代码例子。

> * 请在 AbilityStage(#onCreate) 里面调用
> * 请在 [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89) 之前调用
> * 必须调用的接口

### 接口定义

```ts
    /**
     * 监听回调事件和数据
     *
     * @param callBackMsg 
     */
    setCallBackMsg(callBackMsg: CallBackMsg)
```

### 代码示例

```ts
class MyCallBackMsg extends CallBackMsg {
  context: common.ApplicationContext

  constructor(co: common.ApplicationContext) {
    super();
    this.context = co
  }

  /**
   * 注册成功后回调rid
   * @param registrationId 注册成功后回调rid
   */
  onRegister(registrationId: string): void {
    hilog.info(0x0000, 'testTag', '%{public}s', 'onRegister registrationId:' + registrationId);
    this.context.eventHub.emit('jPush_event', "registrationId:" + registrationId);
  }

  /**
   * 长连接登陆 回调
   * @param isConnected true:成功，false：失败
   */
  onConnected(isConnected: boolean): void {
    hilog.info(0x0000, 'testTag', '%{public}s', 'onConnected isConnected:' + isConnected);
    this.context.eventHub.emit('jPush_event', "isConnected:" + isConnected);
  }

  /**
   * 操作 tag 接口回调
   * @param jTagMessage
   * export class JTagMessage {
   * sequence?: number //对应操作id，全局不要重复
   * code?: number //0成功，JTagMessage.CODE_TIME_OUT超时
   * op?: string
   * tags?: string[] //对应数据
   * curr?: number //数据当前页数，页数从1开始
   * total?: number //数据总页数
   * msg?: string
   * validated?:boolean //checkTagBindState 查询tag是否存在
   * }
   */
  onTagOperatorResult(jTagMessage: JTagMessage): void {
    hilog.info(0x0000, 'testTag', '%{public}s', 'onTagOperatorResult JTagMessage:' + JSON.stringify(jTagMessage));
    this.context.eventHub.emit('jPush_event', "onTagOperatorResult:" + JSON.stringify(jTagMessage));
  }

  /**
   * 操作 Alias 接口回调
   * @param jAliasMessage
   * export class JAliasMessage {
   * sequence?: number //对应操作id，全局不要重复
   * code?: number //0成功，JAliasMessage.CODE_TIME_OUT超时
   * op?: string
   * alias?: string //对应数据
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
   * 通知点击事件回调
   * @param jMessage
   *
   * export class JMessage {
   * msgId?: string //通知id
   * title?: string //通知标题
   * content?: string//通知内容
   * extras?: Record<string, Object>//自定义数据
   * channel?: number //数据来源通道 0:厂商通道 1:极光通道（开始支持的版本：JPush HarmonyOS SDK v1.3.0）
   * }
   */
  onClickMessage(jMessage: JMessage) {
    hilog.info(0x0000, 'testTag', '%{public}s', 'onClickMessage jMessage:' + JSON.stringify(jMessage));
    this.context.eventHub.emit('jPush_event', "onClickMessage:" + JSON.stringify(jMessage));
  }
  
  /**
   * 通知到达事件回调（仅通过极光通道下发通知会触发此函数，通过鸿蒙系统通道下发通知由设备系统处理，暂不支持回调）
   * 开始支持的版本：JPush HarmonyOS SDK v1.3.0
   * @param jMessage
   *
   * export class JMessage {
   * msgId?: string //通知id
   * title?: string //通知标题
   * content?: string//通知内容
   * extras?: Record<string, Object>//自定义数据
   * channel?: number //数据来源通道 0:厂商通道 1:极光通道（实际情况，此处获取到的值只有可能是1）
   * }
   */
  onArrivedMessage(jMessage: JMessage) {
    hilog.info(0x0000, 'testTag', '%{public}s', 'onArrivedMessage jMessage:' + JSON.stringify(jMessage));
    this.context.eventHub.emit('jPush_event', "onArrivedMessage:" + JSON.stringify(jMessage));
  }
  
  /**
   * 通知在前台不展示功能生效时触发的事件回调
   * 开始支持的版本：JPush HarmonyOS SDK v1.3.0
   * @param jMessage
   *
   * export class JMessage {
   * msgId?: string //通知id
   * title?: string //通知标题
   * content?: string//通知内容
   * extras?: Record<string, Object>//自定义数据
   * channel?: number //数据来源通道 0:厂商通道 1:极光通道
   * }
   */
  onUnShowMessage(jMessage: JMessage) {
    hilog.info(0x0000, 'testTag', '%{public}s', 'onUnShowMessage jMessage:' + JSON.stringify(jMessage));
    this.context.eventHub.emit('jPush_event', "onUnShowMessage:" + JSON.stringify(jMessage));
  }
  
   /**
   * 自定义信息回调
   *  回调一：冷启动调用sdk初始化后回调之前还没有回调的信息
   *  回调二：app存活时会直接回调信息
   *  想要触发自定义信息走厂商通道下发时回调，请关注接口「customMessageBackgroundData」说明，或查看集成指南的「配置自定义信息」说明。
   * @param jCustomMessage
   *
   * export class JCustomMessage {
   *  msgId?: string //通知id
   *  title?: string //通知标题
   *  content?: string //通知内容
   *  contentType?: string //通知内容类型
   *  extras?: Record<string, Object> //通知自定义键值对
   *  ttl?: number //后台下发的信息过期时间，单位秒
   *  stime?: number //后台下发时间，毫秒
   *  channel?: number //数据来源通道 0:厂商通道 1:极光通道（开始支持的版本：JPush HarmonyOS SDK v1.3.0）
   * }
   */
  onCustomMessage(jCustomMessage: JCustomMessage) {
    hilog.info(0x0000, TAG, '%{public}s', 'onCustomMessage jCustomMessage:' + JSON.stringify(jCustomMessage));
    this.context.eventHub.emit('jPush_event', "onCustomMessage:" + JSON.stringify(jCustomMessage));
  }
  
  /**
   * 通知扩展消息回调
   * 想要触发通知扩展消息走厂商通道下发时回调，请关注接口「extraMessageBackgroundData」、「receiveExtraDataMessage」说明，或查看集成指南的「配置通知扩展消息」说明。
   * 
   * @param jMessageExtra
   *
   * export class JMessageExtra {
   * msgId?: string //通知id
   * title?: string //通知标题
   * content?: string//通知内容
   * extras?: Record<string, Object>//自定义数据
   * extraData?: string//通知扩展消息的自定义数据
   * }
   */
  onJMessageExtra(jme: JMessageExtra) {
    hilog.info(0x0000, TAG, '%{public}s', 'onJMessageExtra jme:' + JSON.stringify(jme));
    this.context.eventHub.emit('jPush_event', "onJMessageExtra:" + JSON.stringify(jme));
  }
  
  /**
   * VoIP呼叫消息回调
   * 想要触发VoIP呼叫消息走厂商通道下发时回调，请关注接口「voIPMessageBackgroundData」说明，或查看集成指南的「配置推送VoIP呼叫消息」说明。
   * 
   * export class JMessageVoIP {
   * msgId?: string //通知id
   * extraData?: string //VoIP自定义数据
   }
   * @param jmVoIP
   */
  onJMessageVoIP(jmVoIP: JMessageVoIP) {
    hilog.info(0x0000, TAG, '%{public}s', 'JMessageVoIP jmVoIP:' + JSON.stringify(jmVoIP));
    this.context.eventHub.emit('jPush_event', "JMessageVoIP:" + JSON.stringify(jmVoIP));
  }
  
  /**
   * 手机号操作结果回调
   * @param jMobileNumberMessage
   *
   * export class JMobileNumberMessage {
   * sequence?: number //对应操作id，全局不要重复
   * code?: number //0成功
   * }
   */
  onMobileNumberOperatorResult(jMobileNumberMessage: JMobileNumberMessage) {
    hilog.info(0x0000, 'testTag', '%{public}s', 'onMobileNumberOperatorResult jMobileNumberMessage:' + JSON.stringify(jMobileNumberMessage));
    this.context.eventHub.emit('jPush_event', "onMobileNumberOperatorResult:" + JSON.stringify(jMobileNumberMessage));
  }
  
   /**
   * export class JCmdMessage {
   * public static CMD_PUSH_STOP = 2007 //通知停止 设置回调
   * public static CMD_PUSH_RESUME = 2006 //	通知恢复 设置回调
   * cmd?: number //操作类型
   * errorCode?: number //状态码
   * msg?: string //内容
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

### 参数说明

- callBackMsg: 接收sdk数据回调的类，需继承CallBackMsg接口


### 回调方法明细

#### 注册结果回调（onRegister）
注册结果回调

##### 接口定义
```ts
    /**
     * 注册结果回调
     *
     * @param registrationId  rid   
     */		
	onRegister(registrationId: string)
```

#### 长连接状态回调（isConnected）
开始支持的版本：JPush HarmonyOS SDK v1.0.0

##### 接口定义

```ts
    /**
     * 长连接是否连接成功
     *
     * 在开启推送业务功能后会进行长连接，连接成功/失败均会回调此方法
     *
     * @param isConnected  长连接是否连接成功，true为成功；false为失败   
     */		
	onConnected(isConnected: boolean)
```

#### 通知点击事件回调（onClickMessage）
开始支持的版本：JPush HarmonyOS SDK v1.0.0

##### 接口定义

```ts
    /**
     * 通知点击事件回调
       export class JMessage {
       msgId?: string //通知id
       title?: string //通知标题
       content?: string //通知内容
       extras?: Record<string, Object> //自定义数据
       channel?: number //数据来源通道 0:厂商通道 1:极光通道（开始支持的版本：JPush HarmonyOS SDK v1.3.0）
       }
     *
     * @param jMessage  
     */		
	onClickMessage(jMessage: JMessage)
```

#### 通知到达事件回调（onArrivedMessage）
开始支持的版本：JPush HarmonyOS SDK v1.3.0
说明：仅通过极光通道下发通知会触发此函数，通过鸿蒙系统通道下发通知由设备系统处理，暂不支持回调

##### 接口定义

```ts
    /**
     * 通知到达事件回调
       export class JMessage {
       msgId?: string //通知id
       title?: string //通知标题
       content?: string //通知内容
       extras?: Record<string, Object> //自定义数据
       channel?: number //数据来源通道 0:厂商通道 1:极光通道（实际情况，此处获取到的值只有可能是1）
       }
     *
     * @param jMessage  
     */		
	onArrivedMessage(jMessage: JMessage)
```

#### 通知在前台不展示功能回调（onUnShowMessage）
开始支持的版本：JPush HarmonyOS SDK v1.3.0

##### 接口定义

```ts
    /**
     * 通知在前台不展示功能生效时触发的事件回调
       export class JMessage {
       msgId?: string //通知id
       title?: string //通知标题
       content?: string //通知内容
       extras?: Record<string, Object> //自定义数据
       channel?: number //数据来源通道 0:厂商通道 1:极光通道
       }
     *
     * @param jMessage  
     */		
	onUnShowMessage(jMessage: JMessage)
```

#### 交互事件回调（onCommandResult）

##### 接口定义

```
  /**
   * 交互事件回调
   * @param cmdMessage
   * export class JCmdMessage {
   * public static CMD_PUSH_STOP = 2007 //通知停止 设置回调
   * public static CMD_PUSH_RESUME = 2006 //	通知恢复 设置回调
   * public static readonly CMD_TOKEN = 10000 //	token 注册回调（开始支持的版本：JPush HarmonyOS SDK v1.3.0）
   *
   * cmd?: number  //操作事件，2007通知停止，2006恢复通知
   * errorCode?: number //0表示成功，其他为错误
   * msg?: string //内容信息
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
            <th >失败 code</th>
            <th>失败信息</th>
            <th>注册失败</th>
        </tr>
        <tr >
            <th >2006</th>
            <th >0</th>
            <th>success</th>
            <th>onResume 设置回调</th>
        </tr>
        <tr >
            <th >2007</th>
            <th >0</th>
            <th>success</th>
            <th>onStop 设置回调</th>
        </tr>
        <tr >
            <th >1000</th>
            <th >0/1</th>
            <th>success/fail</th>
            <th>获取token，0：成功，1：失败</th>
        </tr>
    </table>
</div>

#### 后台自定义信息回调（onCustomMessage）
开始支持的版本：JPush HarmonyOS SDK v1.1.0

##### 接口定义

```
  /**
   * 自定义信息通知回调
   *  回调一：冷启动调用sdk初始化后回调之前还没有回调的信息
   *  回调二：app存活时会直接回调信息
   *  想要有自定义信息回调，还需查看集成指南的自定义信息集成配置方式
   * @param jCustomMessage
   *
   * export class JCustomMessage {
   *  msgId?: string //通知id
   *  title?: string //通知标题
   *  content?: string //通知内容
   *  contentType?: string //通知内容类型
   *  extras?: Record<string, Object> //通知自定义键值对
   *  ttl?: number //后台下发的信息过期时间，单位秒
   *  stime?: number //后台下发时间，毫秒
   *  channel?: number //数据来源通道 0:厂商通道 1:极光通道（开始支持的版本：JPush HarmonyOS SDK v1.3.0）
   * }
   */
  onCustomMessage(jCustomMessage: JCustomMessage)；
```

#### 通知扩展消息回调（onJMessageExtra）
开始支持的版本：JPush HarmonyOS SDK v1.1.0

##### 接口定义

```
  /**
   * 通知扩展消息回调
   * @param jMessageExtra
   *
   * export class JMessageExtra {
   * msgId?: string //通知id
   * title?: string //通知标题
   * content?: string//通知内容
   * extras?: Record<string, Object>//自定义数据
   * extraData?: string//通知扩展消息的自定义数据
   * }
   */
  onJMessageExtra(jme: JMessageExtra);
```

#### VoIP呼叫消息回调（onJMessageVoIP）
开始支持的版本：JPush HarmonyOS SDK v1.1.0

##### 接口定义

```
   /**
   * VoIP呼叫消息回调
   * export class JMessageVoIP {
   * msgId?: string //通知id
   * extraData?: string //VoIP自定义数据
   }
   * @param jmVoIP
   */
  onJMessageVoIP(jmVoIP: JMessageVoIP)；
```

#### 操作 tag 接口回调（onTagOperatorResult）

##### 接口定义

```ts
   /**
    * 操作 tag 接口回调
      export class JTagMessage {
      sequence?: number //对应操作id，全局不要重复
      code?: number //0成功，JTagMessage.CODE_TIME_OUT超时
      op?: string
      tags?: string[] //对应数据
      curr?: number //数据当前页数，页数从1开始
      total?: number //数据总页数
      msg?: string
      }
    *
    * @param jTagMessage
   */
  onTagOperatorResult(jTagMessage: JTagMessage)
```

#### 操作 Alias 接口回调（onAliasOperatorResult）
开始支持的版本：JPush HarmonyOS SDK v1.0.0

##### 接口定义

```ts
  /**
   * 操作 Alias 接口回调
     export class JAliasMessage {
      sequence?: number //对应操作id，全局不要重复
      code?: number //0成功，JAliasMessage.CODE_TIME_OUT超时
      op?: string
      alias?: string //对应数据
      curr?: number
      total?: number
      msg?: string
     }
   *
   * @param jAliasMessage
   */
  onAliasOperatorResult(jAliasMessage: JAliasMessage)
```

#### 操作手机号接口回调（onMobileNumberOperatorResult）
开始支持的版本：JPush HarmonyOS SDK v1.1.1

##### 接口定义

```ts
  /**
   * 操作手机号接口回调
     export class JMobileNumberMessage {
      sequence?: number //对应操作id，全局不要重复
      code?: number //0成功
     }
   *
   * @param jMobileNumberMessage
   */
  onMobileNumberOperatorResult(jMobileNumberMessage: JMobileNumberMessage)
```

## 通知跳转数据接收（setClickWant）
开始支持的版本：JPush HarmonyOS SDK v1.0.0

### 功能说明
为了能接收到通知点击后回调的对应数据
在通知跳转页面UIAbility的onCreate、onNewWant中调用：传入want
然后会通过上面设置的回调接口CallBackMsg类中的onClickMessage方法回调


> * 请先[setAppKey](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E9%85%8D%E7%BD%AE%E6%9E%81%E5%85%89-appkey%EF%BC%88setappkey%EF%BC%89)，否则调用无效

### 接口定义

```ts
   /**
   * 在通知跳转页面UIAbility的onCreate、onNewWant中调用：传入want，通过上面的onClickMessage接口回调自定义数据
   *
   * @param want
   */
    setClickWant(want: Want): Promise<JMessage | undefined>
```

### 代码示例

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

### 参数说明

- want：为UIAbility中的want

- return
  - 反回数据，JMessage表示正确处理并反回了数据对象，undefined表示没有数据或不是极光的数据或异常出错


## 停止通知（stopPush）
开始支持的版本：JPush HarmonyOS SDK v1.1.0

### 功能说明

> * 请先[init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89)，否则调用无效
> * 结果在onCommandResult(cmdMessage: JCmdMessage)回调

### 接口定义

```
    /**
     * 停止通知
     *
     */
    stopPush()
```

### 代码示例

```
JPushInterface.stopPush()
```

### 参数说明

- 无

## 恢复通知（resumePush）
开始支持的版本：JPush HarmonyOS SDK v1.1.0

### 功能说明

> * 请先[init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89)，否则调用无效
> * 结果在onCommandResult(cmdMessage: JCmdMessage)回调

### 接口定义

```
    /**
     * 恢复通知
     *
     */
    resumePush()
```

### 代码示例

```
JPushInterface.resumePush()
```

### 参数说明

- 无

## 通知状态查询（isPushStopped）
开始支持的版本：JPush HarmonyOS SDK v1.1.0

### 功能说明

> * 请先[init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89)，否则调用无效

### 接口定义

```
    /**
     * 通知状态查询
     *
     */
    isPushStopped(): boolean | undefined
```

### 代码示例

```
let isPushStopped = JPushInterface.isPushStopped()
```

### 参数说明

- 反回值：true停止，false正常，undefined没有初始化等异常情况

## 标签与别名-api

### 新增标签（addTags）

#### 功能说明

> * 请先[init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89)，否则调用无效
> * 如果环境没有问题，[onTagOperatorResult](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E8%AE%BE%E7%BD%AE%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3%EF%BC%88setcallbackmsg%EF%BC%89)会回调结果

#### 接口定义

```ts
    /**
     * 增加指定tag，累加逻辑，之前设置的标签依然存在
     *
     * @param sequence 用户自定义的操作序列号，同操作结果一起返回，用来标识一次操作的唯一性
     * @param tags     标签数组，每个tag命名长度限制为40字节，最多支持设置1000个tag，且单次操作总长度不得超过5000字节
     */
    addTags(sequence: number, tags: string[])
```

#### 代码示例

```ts
JPushInterface.addTags(this.sequence++, ["ccc", "ddddd"])
```

#### 参数说明

- sequence
  - 用户自定义的操作序列号，同操作结果一起返回，用来标识一次操作的唯一性。
- tags
  - 每次调用至少新增一个 tag。
  - 有效的标签组成：字母（区分大小写）、数字、下划线、汉字、特殊字符 @!#$&*+=.|。
  - 限制：每个 tag 命名长度限制为 40 字节，最多支持设置 1000 个 tag，且单次操作总长度不得超过 5000 字节。（判断长度需采用 UTF-8 编码）
单个设备最多支持设置 1000 个 tag。App 全局 tag 数量无限制。


### 删除标签（deleteTags）
开始支持的版本：JPush HarmonyOS SDK v1.0.0

#### 功能说明

> * 请先[init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89)，否则调用无效
> * 如果环境没有问题，[onTagOperatorResult](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E8%AE%BE%E7%BD%AE%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3%EF%BC%88setcallbackmsg%EF%BC%89)会回调结果

#### 接口定义

```ts
    /**
     * 删除指定tag，删除逻辑，会删除指定的标签
     *
     * @param sequence 用户自定义的操作序列号，同操作结果一起返回，用来标识一次操作的唯一性
     * @param tags     标签数组，每个tag命名长度限制为40字节，最多支持设置1000个tag，且单次操作总长度不得超过5000字节
     */
    deleteTags(sequence: number, tags: string[])
```

#### 代码示例
```ts
  JPushInterface.deleteTags(this.sequence++, ["ccc"])
```

#### 参数说明

- sequence
  - 用户自定义的操作序列号，同操作结果一起返回，用来标识一次操作的唯一性。
- tags
  - 每次调用至少删除一个 tag。
  - 有效的标签组成：字母（区分大小写）、数字、下划线、汉字、特殊字符 @!#$&*+=.|。
  - 限制：每个 tag 命名长度限制为 40 字节，最多支持设置 1000 个 tag，且单次操作总长度不得超过 5000 字节。（判断长度需采用 UTF-8 编码）
单个设备最多支持设置 1000 个 tag。App 全局 tag 数量无限制。



### 设置标签（setTags）
开始支持的版本：JPush HarmonyOS SDK v1.0.0

#### 功能说明

> * 请先[init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89)，否则调用无效
> * 如果环境没有问题，[onTagOperatorResult](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E8%AE%BE%E7%BD%AE%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3%EF%BC%88setcallbackmsg%EF%BC%89)会回调结果

#### 接口定义

```ts
    /**
     * 更新指定tag，覆盖逻辑，之前添加的tag会清空
     *
     * @param sequence 用户自定义的操作序列号，同操作结果一起返回，用来标识一次操作的唯一性
     * @param tags     标签数组，每个tag命名长度限制为40字节，最多支持设置1000个tag，且单次操作总长度不得超过5000字节
     */
    setTags(sequence: number, tags: string[])
```

#### 代码示例
```ts
JPushInterface.setTags(this.sequence++, ["xxx", "yyy"])
```

#### 参数说明

- sequence
  - 用户自定义的操作序列号，同操作结果一起返回，用来标识一次操作的唯一性。
- tags
  - 每次调用至少新增一个 tag。
  - 有效的标签组成：字母（区分大小写）、数字、下划线、汉字、特殊字符 @!#$&*+=.|。
  - 限制：每个 tag 命名长度限制为 40 字节，最多支持设置 1000 个 tag，且单次操作总长度不得超过 5000 字节。（判断长度需采用 UTF-8 编码）
单个设备最多支持设置 1000 个 tag。App 全局 tag 数量无限制。




### 查询指定标签的绑定状态（checkTagBindState）
开始支持的版本：JPush HarmonyOS SDK v1.0.0

#### 功能说明

> * 请先[init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89)，否则调用无效
> * 如果环境没有问题，[onTagOperatorResult](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E8%AE%BE%E7%BD%AE%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3%EF%BC%88setcallbackmsg%EF%BC%89)会回调结果

#### 接口定义

```ts
    /**
     * 查询指定tag
     * 
     * @param sequence 用户自定义的操作序列号，同操作结果一起返回，用来标识一次操作的唯一性
     * @param tag      标签，每个tag命名长度限制为40字节
     */
    checkTagBindState(sequence: number, tag: string) 
```

#### 代码示例

```ts
 JPushInterface.checkTagBindState(this.sequence++, "ccc")
```

#### 参数说明

- sequence
  - 用户自定义的操作序列号，同操作结果一起返回，用来标识一次操作的唯一性。
- tags
  - 被查询的 tag


### 清除所有标签（cleanTags）
开始支持的版本：JPush HarmonyOS SDK v1.0.0

#### 功能说明

> * 请先[init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89)，否则调用无效
> * 如果环境没有问题，[onTagOperatorResult](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E8%AE%BE%E7%BD%AE%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3%EF%BC%88setcallbackmsg%EF%BC%89)会回调结果

#### 接口定义

```ts
    /**
     * 删除所有tag，清空逻辑，会删除所有的标签
     *
     * @param sequence 用户自定义的操作序列号，同操作结果一起返回，用来标识一次操作的唯一性
     */
    cleanTags(sequence: number)
```

#### 代码示例

```ts
JPushInterface.cleanTags(this.sequence++)
```

#### 参数说明

- sequence
  - 用户自定义的操作序列号，同操作结果一起返回，用来标识一次操作的唯一性。


### 查询所有标签（getTags）
开始支持的版本：JPush HarmonyOS SDK v1.0.0

#### 功能说明

> * 请先[init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89)，否则调用无效
> * 如果环境没有问题，[onTagOperatorResult](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E8%AE%BE%E7%BD%AE%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3%EF%BC%88setcallbackmsg%EF%BC%89ge)会回调结果

#### 接口定义

```ts
    /**
     * 查询所有tag，获取逻辑，会获取所有标签
     *
     * @param sequence 用户自定义的操作序列号，同操作结果一起返回，用来标识一次操作的唯一性
     * @param curr  获取当前的页数，开始页数值为1
     */
    getTags(sequence: number, curr: number)
```

#### 代码示例

```ts
JPushInterface.getTags(this.sequence++, 1)
```

#### 参数说明

- sequence
  - 用户自定义的操作序列号，同操作结果一起返回，用来标识一次操作的唯一性。



### 设置别名（setAlias）
开始支持的版本：JPush HarmonyOS SDK v1.0.0

#### 功能说明

> * 请先[init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89)，否则调用无效
> * 如果环境没有问题，[onAliasOperatorResult](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E8%AE%BE%E7%BD%AE%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3%EF%BC%88setcallbackmsg%EF%BC%89)会回调结果

#### 接口定义

```ts
    /**
     * 设置alias
     * 
     * 同一个应用程序内，对不同的用户，建议取不同的别名。这样，尽可能根据别名来唯一确定用户
     * 
     * 不限定一个别名只能指定一个用户
     *
     * @param sequence 用户自定义的操作序列号，同操作结果一起返回，用来标识一次操作的唯一性
     * @param alias    有效的别名组成：字母（区分大小写）、数字、下划线、汉字、特殊字符@!#$&*+=.|。限制：alias命名长度限制为 40 字节（判断长度需采用 UTF-8 编码）
     *                             
     */
    setAlias(sequence: number, alias: string)
```

#### 代码示例

```ts
 JPushInterface.setAlias(this.sequence++, "gggdd")
```

#### 参数说明

- sequence
  - 用户自定义的操作序列号，同操作结果一起返回，用来标识一次操作的唯一性，推荐每次都用不同的数字序号。
- alias
  - 每次调用设置有效的别名，覆盖之前的设置。
  - 有效的别名组成：字母（区分大小写）、数字、下划线、汉字、特殊字符 @!#$&*+=.|。
  - 限制：alias 命名长度限制为 40 字节。（判断长度需采用 UTF-8 编码）



### 查询别名（getAlias）
开始支持的版本：JPush HarmonyOS SDK v1.0.0

#### 功能说明

> * 请先[init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89)，否则调用无效
> * 如果环境没有问题，[onAliasOperatorResult](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E8%AE%BE%E7%BD%AE%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3%EF%BC%88setcallbackmsg%EF%BC%89)会回调结果

#### 接口定义

```ts
    /**
     * 获取alias
     * 
     * 同一个应用程序内，对不同的用户，建议取不同的别名。这样，尽可能根据别名来唯一确定用户
     * 
     * 不限定一个别名只能指定一个用户
     *
     * @param sequence 用户自定义的操作序列号，同操作结果一起返回，用来标识一次操作的唯一性
     */
    getAlias(sequence: number)
```

#### 代码示例

```ts
JPushInterface.getAlias(this.sequence++)
```

#### 参数说明

- sequence
  - 用户自定义的操作序列号，同操作结果一起返回，用来标识一次操作的唯一性，推荐每次都用不同的数字序号。



### 删除别名（deleteAlias）
开始支持的版本：JPush HarmonyOS SDK v1.0.0

#### 功能说明

> * 请先[init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89)，否则调用无效
> * 如果环境没有问题，[onAliasOperatorResult](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E8%AE%BE%E7%BD%AE%E5%9B%9E%E8%B0%83%E6%8E%A5%E5%8F%A3%EF%BC%88setcallbackmsg%EF%BC%89)会回调结果

#### 接口定义

```ts
    /**
     * 清除alias
     *
     * 同一个应用程序内，对不同的用户，建议取不同的别名。这样，尽可能根据别名来唯一确定用户
     * 
     * 不限定一个别名只能指定一个用户
     *
     * @param sequence 用户自定义的操作序列号，同操作结果一起返回，用来标识一次操作的唯一性
     */
    deleteAlias(sequence: number)
```

#### 代码示例

```ts
JPushInterface.deleteAlias(this.sequence++)
```

#### 参数说明

- sequence
  - 用户自定义的操作序列号，同操作结果一起返回，用来标识一次操作的唯一性，推荐每次都用不同的数字序号。

## 设置手机号（setMobileNumber）
开始支持的版本：JPush HarmonyOS SDK v1.1.1

### 功能说明

> * 请先[init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89)，否则调用无效

### 接口定义

```
    /**
     * 设置手机号
     *
     * @param sequence 用户自定义的操作序列号，同操作结果一起返回，用来标识一次操作的唯一性，推荐每次都用不同的数字序号。
     * @param mobileNumber 手机号
     */
    setMobileNumber(sequence: number, mobileNumber: string)
```

### 代码示例

```
  JPushInterface.setMobileNumber(this.sequence++,"155xxxxxxxx)
```

### 参数说明

- sequence
    - 用户自定义的操作序列号，同操作结果一起返回，用来标识一次操作的唯一性，推荐每次都用不同的数字序号。
- mobileNumber
    - 手机号

## 设置角标（setBadgeNumber）
开始支持的版本：JPush HarmonyOS SDK v1.1.0

### 功能说明

> * 请先[init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89)，否则调用无效

### 接口定义

```
    /**
     * 设置角标
     *
     * @param badgeNumber 角标值
     */
    setBadgeNumber(badgeNumber: number)
```

### 代码示例

```
  JPushInterface.setBadgeNumber(0)
```

### 参数说明

- badgeNumber
    - 角标值

## 自定义信息接收（customMessageBackgroundData）
开始支持的版本：JPush HarmonyOS SDK v1.1.0

### 功能说明
> * 此函数仅处理自定义消息走鸿蒙下发的场景，如果业务用到自定义消息，请务必按照集成指南文档中：[配置自定义信息](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_guide#配置自定义信息)进行操作

### 接口定义

```
    /**
     * 自定义消息集成使用
     * 后台自定义信息接收
     * @param data BACKGROUND消息
     */
    customMessageBackgroundData(data: pushCommon.PushPayload): Promise<boolean>
```

### 代码示例

```
import { UIAbility } from '@kit.AbilityKit';
import { JPushInterface } from '@jg/push';
import { pushCommon, pushService } from '@kit.PushKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const TAG: string = 'JPUSH-JLog-PushMessageAbility'
export default class PushMessageAbility extends UIAbility {
  onCreate(): void {
    try { // receiveMessage中的参数固定为BACKGROUND-------后台自定义信息接收
      pushService.receiveMessage('BACKGROUND', this, async (data: pushCommon.PushPayload) => {
        let jg = await JPushInterface.customMessageBackgroundData(data)
        if (jg) { //如果是true为已经处理
          return
        }
      });
    } catch (e) {
      hilog.info(0x0000, TAG, '%{public}s', 'BACKGROUND fail:'+JSON.stringify(e));
    }
}
```

### 参数说明

- data
    - receiveMessage中的参数固定为BACKGROUND数据，即后台数据
- return
    - 反回数据，true表示正确处理了，false表示不是极光的数据或异常出错

## VoIP呼叫消息接收（voIPMessageBackgroundData）
开始支持的版本：JPush HarmonyOS SDK v1.1.0

### 功能说明

> * 此函数仅处理VoIP呼叫消息走鸿蒙下发的场景，如果业务用到VoIP呼叫消息，请务必按照集成指南文档中：[配置推送VoIP呼叫消息](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_guide#配置推送voip呼叫消息)进行操作

### 接口定义

```
    /**
     * VoIP呼叫消息集成使用
     * VoIP呼叫消息接收
     * @param data VoIP消息
     */
    voIPMessageBackgroundData(data: pushCommon.PushPayload): Promise<boolean>
```

### 代码示例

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
        if (jg) { //如果是true为已经处理
          return
        }
      });
    } catch (e) {
      hilog.info(0x0000, TAG, '%{public}s', 'VoIP fail:'+JSON.stringify(e));
    }
  }


}
```

### 参数说明

- data
    - receiveMessage中的参数固定为VoIP数据，即通VoIP呼叫消息
- return
    - 反回数据，true表示正确处理了，false表示不是极光的数据或异常出错

## 通知扩展消息接收--进程存活时（extraMessageBackgroundData）
开始支持的版本：JPush HarmonyOS SDK v1.1.0

### 功能说明

> * 此函数仅处理通知扩展消息走鸿蒙下发的场景，如果业务用到通知扩展消息，请务必按照集成指南文档中：[配置通知扩展消息](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_guide#配置通知扩展消息)进行操作

### 接口定义

```
    /**
     * 通知扩展消息集成使用
     * 通知扩展消息接收
     * @param data IM消息
     */
    extraMessageBackgroundData(data: pushCommon.PushPayload): Promise<boolean>
```

### 代码示例

```
import { UIAbility } from '@kit.AbilityKit';
import { JPushInterface } from '@jg/push';
import { pushCommon, pushService } from '@kit.PushKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const TAG: string = 'JPUSH-JLog-PushMessageAbility'
export default class PushMessageAbility extends UIAbility {
  onCreate(): void {
    try { // receiveMessage中的参数固定为IM-------拓展通知接收
      pushService.receiveMessage('IM', this, async (data) => {
        let jg = await JPushInterface.extraMessageBackgroundData(data)
        if (jg) { //如果是true为已经处理
          return
        }
      });
    } catch (e) {
      hilog.info(0x0000, TAG, '%{public}s', 'IM fail:'+JSON.stringify(e));
    }
}
```

### 参数说明

- data
    - receiveMessage中的参数固定为IM数据，即通知扩展消息
- return
    - 反回数据，true表示正确处理了，false表示不是极光的数据或异常出错

## 通知扩展消息接收--进程不存在（receiveExtraDataMessage）
开始支持的版本：JPush HarmonyOS SDK v1.1.0

### 功能说明

> * 此函数仅处理通知扩展消息走鸿蒙下发的场景，如果业务用到通知扩展消息，请务必按照集成指南文档中：[配置通知扩展消息](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_guide#配置通知扩展消息)进行操作

### 接口定义

```
    /**
     * 通知扩展消息集成使用
     * 通知扩展消息接收
     * @param rNEAbility 对应RemoteNotificationExtensionAbility
     * @param data onReceiveMessage数据
     */
    receiveExtraDataMessage(rNEAbility: RemoteNotificationExtensionAbility, remoteNotificationInfo: pushCommon.RemoteNotificationInfo): Promise<JMessageExtra | undefined>
```

### 代码示例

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
    return {}//如果要修改通知可以反回有数据通知
  }

  onDestroy(): void {
    hilog.info(0x0000, TAG, 'RemoteNotificationExtAbility onDestroy.');
  }
}

```

### 参数说明

- rNEAbility
    - 对应RemoteNotificationExtensionAbility
- data
    - onReceiveMessage回调的参数数据，即通知扩展消息
- return
    - 反回数据，JMessageExtra表示正确处理并反回了数据对象，undefined表示不是极光的数据或异常出错


## 前台不展示功能处理函数（defaultMessageBackgroundData）
开始支持的版本：JPush HarmonyOS SDK v1.3.0

### 功能说明

> * 如果使用前台不展示功能，请务必集成此函数，否则推送走鸿蒙通道下发，无法触发通知在前台不展示功能回调（onUnShowMessage），具体查看集成指南文档中：[前台不展示功能](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_guide#配置「前台不展示功能」)进行操作


### 接口定义

```
    /**
     * 「前台不展示功能」集成使用
     * 「前台不展示功能」数据接收
     * @param data 「前台不展示功能」消息数据
     */
    defaultMessageBackgroundData(data: pushCommon.PushPayload): Promise<boolean>
```

### 代码示例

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
        if (jg) { //如果是true为已经处理
          return
        }
      });
    } catch (e) {
      hilog.info(0x0000, TAG, '%{public}s', 'DEFAULT fail:'+JSON.stringify(e));
    }
  }
}
```

### 参数说明

- data
    - receiveMessage中的参数固定为DEFAULT数据，即「前台不展示」消息数据
- return
    - 反回数据，true表示正确处理了，false表示不是极光的数据或异常出错



## 通过消息ID清除通知（clearNotificationByMsgId）
开始支持的版本：JPush HarmonyOS SDK v1.3.0

### 功能说明

> * 通过消息ID清除指定通知
> * 只能清除已经显示过的通知

### 接口定义

```
    /**
     * 通过消息ID清除通知
     * @param msgId 消息ID
     */
    clearNotificationByMsgId(msgId: string)
```

### 代码示例

```
JPushInterface.clearNotificationByMsgId("your_message_id")
```

### 参数说明

- msgId 消息ID，用于指定要清除的通知


## 清除所有通知（clearNotificationAll）
开始支持的版本：JPush HarmonyOS SDK v1.3.0

### 功能说明

> * 清除极光展示的所有通知

### 接口定义

```
    /**
     * 清除所有通知
     */
    clearNotificationAll()
```

### 代码示例

```
JPushInterface.clearNotificationAll()
```

### 参数说明

- 无


## 消息状态上报 API
开始支持的版本：JPush HarmonyOS SDK v1.3.0

### 上报自定义消息展示（reportCustomDisplay）

#### 功能说明

> * 请先[init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89)，否则调用无效

#### 接口定义

```
    /**
     * 上报自定义消息展示
     * @param channel 数据来源通道 0:厂商通道 1:极光通道
     * @param msgId 消息ID
     */
    reportCustomDisplay(channel: number, msgId: string)
```

#### 代码示例

```
JPushInterface.reportCustomDisplay(jCustomMessage.channel, jCustomMessage.msgId as string)
```

#### 参数说明

- **channel**: 数据来源通道
  - `0`: 厂商通道
  - `1`: 极光通道
- **msgId**: 消息ID


### 上报自定义消息点击（reportCustomClick）
开始支持的版本：JPush HarmonyOS SDK v1.3.0

#### 功能说明

> * 请先[init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89)，否则调用无效

#### 接口定义

```
    /**
     * 上报自定义消息点击
     * @param channel 数据来源通道 0:厂商通道 1:极光通道
     * @param msgId 消息ID
     */
    reportCustomClick(channel: number, msgId: string)
```

#### 代码示例

```
JPushInterface.reportCustomClick(jCustomMessage.channel, jCustomMessage.msgId as string)
```

#### 参数说明

- **channel**: 数据来源通道
  - `0`: 厂商通道
  - `1`: 极光通道
- **msgId**: 消息ID


### 上报通知展示（reportNotificationDisplay）
开始支持的版本：JPush HarmonyOS SDK v1.3.0

#### 功能说明

> * 请先[init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89)，否则调用无效

#### 接口定义

```
    /**
     * 上报通知展示
     * @param channel 数据来源通道 0:厂商通道 1:极光通道
     * @param msgId 消息ID
     */
    reportNotificationDisplay(channel: number, msgId: string)
```

#### 代码示例

```
JPushInterface.reportNotificationDisplay(jMessage.channel, jMessage.msgId as string)
```

#### 参数说明

- **channel**: 数据来源通道
  - `0`: 厂商通道
  - `1`: 极光通道
- **msgId**: 消息ID


### 上报通知点击（reportNotificationClick）
开始支持的版本：JPush HarmonyOS SDK v1.3.0

#### 功能说明

> * 请先[init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89)，否则调用无效

#### 接口定义

```
    /**
     * 上报通知点击
     * @param channel 数据来源通道 0:厂商通道 1:极光通道
     * @param msgId 消息ID
     */
    reportNotificationClick(channel: number, msgId: string)
```

#### 代码示例

```
JPushInterface.reportNotificationClick(jMessage.channel, jMessage.msgId as string)
```

#### 参数说明

- **channel**: 数据来源通道
  - `0`: 厂商通道
  - `1`: 极光通道
- **msgId**: 消息ID


## 应用活跃时长统计开关（setEnableAppTerminate）

### 功能说明

> * 请先[setAppKey](#setAppKey)，否则调用无效

### 接口定义

```
    /**
     * @param applicationContext 上下文
     * @param enable 默认为true，false-不允许统计
     *
     */
    setEnableAppTerminate(applicationContext: common.ApplicationContext, enable: boolean)
```

### 代码示例

```
JCollectControl.setEnableAppTerminate(this.context.getApplicationContext(), false)
```

### 参数说明

- applicationContext
  - 上下文
- enable
  -  默认为true，false-不允许统计


## 扩展业务相关设置

### wifi列表采集开关（setListWifi）

#### 功能说明

> * 请先[setAppKey](#setAppKey)，否则调用无效

#### 接口定义

```
    /**
     * @param applicationContext 上下文
     * @param enable 默认为true，false-不允许采集
     *
     */
    setListWifi(applicationContext: common.ApplicationContext, enable: boolean)
```

#### 代码示例

```
JCollectControl.setListWifi(this.context.getApplicationContext(), false)
```

#### 参数说明

- applicationContext
  - 上下文
- enable
  -  默认为true，false-不允许采集

### 设置用户分群推送开关（setSmartPushEnable）
开始支持的版本：JPush HarmonyOS SDK v1.3.0

#### 功能说明
控制用户分群推送功能的开关。用户分群推送是基于用户行为、地理位置等维度进行精准推送的功能。

> * 请在 AbilityStage(#onCreate) 里面调用
> * 请在 [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89) 之前调用
> * 可选接口

#### 接口定义

```ts
    /**
     * 设置用户分群推送开关
     * @param applicationContext 应用上下文
     * @param enable true: 启用用户分群推送功能, false: 禁用用户分群推送功能
     */
    setSmartPushEnable(applicationContext: common.ApplicationContext, enable: boolean)
```

#### 代码示例

```ts
// 启用用户分群推送功能
JPushInterface.setSmartPushEnable(this.context.getApplicationContext(), true)

// 禁用用户分群推送功能
JPushInterface.setSmartPushEnable(this.context.getApplicationContext(), false)
```

#### 参数说明

- **applicationContext**: 应用上下文，用于初始化SDK
- **enable**: 
  - `true`: 启用用户分群推送功能
  - `false`: 禁用用户分群推送功能

#### 使用说明

- 用户分群推送功能可以帮助开发者根据用户特征进行精准推送
- 建议在用户同意隐私政策后启用此功能
- 默认情况下此功能为启用状态


### 设置用户洞察开关（setDataInsightsEnable）
开始支持的版本：JPush HarmonyOS SDK v1.3.0

#### 功能说明
控制用户行为数据收集功能的开关。用户洞察功能用于分析用户行为模式，为推送策略提供数据支持。

> * 请在 AbilityStage(#onCreate) 里面调用
> * 请在 [init](https://docs.jiguang.cn/jpush/client/HarmonyOS/hmos_api#%E5%BC%80%E5%90%AF%E6%8E%A8%E9%80%81%E4%B8%9A%E5%8A%A1%E5%8A%9F%E8%83%BD-api%EF%BC%88init%EF%BC%89) 之前调用
> * 可选接口

#### 接口定义

```ts
    /**
     * 设置用户洞察开关
     * @param applicationContext 应用上下文
     * @param enable true: 允许采集用户行为数据用于用户洞察, false: 不允许采集用户行为数据
     */
    setDataInsightsEnable(applicationContext: common.ApplicationContext, enable: boolean)
```

#### 代码示例

```ts
// 启用用户洞察功能
JPushInterface.setDataInsightsEnable(this.context.getApplicationContext(), true)

// 禁用用户洞察功能
JPushInterface.setDataInsightsEnable(this.context.getApplicationContext(), false)
```

#### 参数说明

- **applicationContext**: 应用上下文，用于初始化SDK
- **enable**: 
  - `true`: 允许采集用户行为数据用于用户洞察
  - `false`: 不允许采集用户行为数据

#### 使用说明

- 用户洞察功能会收集用户的使用行为数据，用于优化推送效果
- 建议在用户同意隐私政策后启用此功能
- 默认情况下此功能为启用状态
- 此功能与用户分群推送功能相互独立，可以分别控制


### GPS采集开关（setGPS）--(1.3.0版本废弃)

#### 功能说明

> * 请先[setAppKey](#setAppKey)，否则调用无效

#### 接口定义

```
    /**
     * @param applicationContext 上下文
     * @param enable 默认为true，false-不允许采集
     *
     */
    setGPS(applicationContext: common.ApplicationContext, enable: boolean)
```

#### 代码示例

```
JCollectControl.setGPS(this.context.getApplicationContext(), false)
```

#### 参数说明

- applicationContext
  - 上下文
- enable
  -  默认为true，false-不允许采集


