# Android SDK API

## Unified Push Service Standard Interface


The Unified Push Service (UPS) technical standard aims to establish unified standards for domestic message push services, providing end users with a better mobile phone experience and better solving message push needs for application developers.

Starting from JPush version 3.5.8, the cn.jpush.android.ups.JPushUPSManager class has been added, which provides interfaces that comply with UPS standards.

### Register Interface

Note 1: This interface is not recommended to be mixed with the JPushInterface.init interface, you can directly use this interface instead of the JPushInterface.init interface.

Note 2: The appkey configured in manifest should be consistent with the appkey passed to this interface. If inconsistent, the interface configured in manifest shall prevail.

Note 3: If the appkey configuration in manifest is empty, the appkey passed to this interface shall prevail.

#### Interface Definition

```
 public static void registerToken (Context context, String appID,String appKey, String appSecret, UPSRegisterCallBack callback);
```

#### Parameter Description

- context: Application context
- appId: APPKEY generated when registering the application on the JiGuang official website
- appKey: Fill in null
- appSecret: Fill in empty string
- callback: Result callback for this interface, status code 0 indicates successful call, other values indicate failure

#### Usage Instructions

- If developers actively call the registerToken method or other methods with context parameters, SDK registration will be completed and JPush push service will be enabled
- >**Special Reminder:** Considering APP online compliance, developers must call the registration interface to use JiGuang services only after APP users have agreed to the privacy policy and developers have determined to start providing push services to App users.
- > For APP privacy policy recommendations and instructions, please refer to [JPush SDK Compliance Guide](/jpush/client/jghgzy_a_i_h).

### Unregister Interface

> Note: After calling this interface, all functions provided by Push SDK will be disabled. It can only be restored through the registerToken interface or by reinstalling the application.

#### Interface Definition

```
 public static void unRegisterToken (Context context, UPSUnRegisterCallBack callback);
```

#### Parameter Description

- context: Application context
- callback: Unregistration result. Status code 0 indicates successful call, other values indicate failure

### Stop Push Service

After calling this API, JPush push service will be completely stopped. Specifically:

- Cannot receive push messages
- All other JiGuang Push API calls are invalid, need to call cn.jpush.android.ups.JPushUPSManager.turnOnPush to restore.

#### Interface Definition

```
 public static void turnOffPush (Context context, UPSTurnCallBack callback);
```

#### Parameter Description

- context: Application context
- callback: Service stop result. Status code 0 indicates successful call, other values indicate failure

### Resume Push Service

After calling this API, JiGuang Push is fully restored to normal operation.

#### Interface Definition

```
 public static void turnOnPush (Context context, UPSTurnCallBack callback);
```

#### Parameter Description

- context: Application context
- callback: Service resume result. Status code 0 indicates successful call, other values indicate failure

## Set Debug Mode API

### Feature Description

Note: This interface needs to be called before the init interface to avoid some logs not being printed. In multi-process situations, it is recommended to call in onCreate of custom Application.

### Interface Definition

    public static void setDebugMode(boolean debug);

### Parameter Description

- debug is true will print debug level logs, false will only print warning level and above logs

## Enable Push Business Function API

### Feature Description
JiGuang Push service, after calling this API, enables JPush push service and will start collecting and reporting user personal information necessary for SDK business functions. It is recommended to call in onCreate of custom Application.
This API supports dynamically setting JiGuang AppKey and vendor AppIds.
Note: If using this interface to configure AppKey to enable push business, then JPUSH_APPKEY in build.gradle file does not need to be configured, i.e., JPUSH_APPKEY  : "".

### Interface Definition
```
public static void init(Context context, JPushConfig config); 
```
### Parameter Description

* context Application's ApplicationContext

* config Configuration object, please refer to the description of JPushConfig class for details.

### Interface Usage Instructions

- If developers actively call the init method or other methods with context parameters, JPush push service will be enabled.
- >**Special Reminder:** Considering APP online compliance, developers must call the registration interface to use JiGuang services only after APP users have agreed to the privacy policy and developers have determined to start providing push services to App users.
- > For APP privacy policy recommendations and instructions, please refer to [JPush SDK Compliance Guide](/jpush/client/jghgzy_a_i_h).

### Code Example

```java

boolean isPrivacyReady; // app assigns value based on whether privacy authorization has been obtained via popup
if(!isPrivacyReady){
    //Do not call any JiGuang API interfaces before users agree to privacy policy
}else{
    //Call after App users have agreed to privacy policy authorization and developers have determined to enable push business function
    JPushInterface.init()
}

```

## Stop and Resume Push Service API

### Supported Versions

Start supporting version: JPush Android SDK v1.3.3

### Feature Description

The push service provided by JPush SDK is enabled by default.

Developer Apps can stop JiGuang push service by calling the stop push service API. When JiGuang push service is needed again, the resume push service API must be called.

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px;">
<p> Note: The effect of this interface varies depending on the SDK version you integrated.</p>
<ul style="margin-bottom: 0;">
<li> SDK ≥ v5.0.0 version, the status of stopped push service will be saved to the server;<br/>Messages pushed during the stopped push service period will be directly discarded, and even if push service is subsequently restored, messages from the stopped service period will not be received again.</li><br/>
<li> SDK < v5.0.0 version, the status of stopped push service will not be saved to the server;<br/>Function behavior is similar to network interruption effect, that is: messages pushed during the stopped push service period, after restoring push service, if the pushed messages are still within the retention duration, the client will receive offline messages.</li>
</ul>
</div>

### Stop Push Service

After calling this API, JPush push service is completely stopped. Specifically:

- All other JiGuang Push API calls are invalid, cannot be restored through JPushInterface.init, need to call resumePush to restore.

#### Interface Definition

    public static void stopPush(Context context);

#### Parameter Description

- context Application's ApplicationContext

### Resume Push Service

Resume push service.

After calling this API, JiGuang Push is fully restored to normal operation.

#### Interface Definition

    public static void resumePush(Context context);

#### Parameter Description

    context Application's ApplicationContext

### Check If Push Is Stopped

- JPush Android SDK v1.5.2 and above versions support.

#### Interface Definition

    public static boolean isPushStopped(Context context);

#### Parameter Description

- context Application's ApplicationContext

#### Code Example

The following code is from JPush Android Example.

    public class MainActivity extends InstrumentedActivity implements OnClickListener {
        private Button mStopPush;
        private Button mResumePush;
         
        @Override
        public void onCreate(Bundle savedInstanceState) {super.onCreate(savedInstanceState);
            setContentView(R.layout.main);
            initView();}
         
        // Initialize buttons
        private void initView() {mStopPush = (Button)findViewById(R.id.stopPush);
            mStopPush.setOnClickListener(this);
             
            mResumePush = (Button)findViewById(R.id.resumePush);
            mResumePush.setOnClickListener(this);
        }
     
        @Override
        public void onClick(View v) {switch (v.getId()) {
     
            // After clicking stop button, JiGuang push service will be stopped
            case R.id.stopPush:
                JPushInterface.stopPush(getApplicationContext());
                break;
     
            // After clicking resume button, JiGuang push service will be restored to normal operation
            case R.id.resumePush:
                JPushInterface.resumePush(getApplicationContext());
                break;
            }
        }
    }



## Request Required Permissions Interface (Android 6.0 and Above)

### Supported Versions

Start supporting version: JPush Android SDK v4.9.0

### Feature Description

On Android 6.0 and above systems, you need to request permissions that JPush SDK must use. Specifically:
 
    "android.permission.POST_NOTIFICATIONS"


### Implementation Method

#### Interface Definition

    public static void requestRequiredPermission(Activity activity);

#### Parameter Description

- activity The context of the current application's Activity.


## Request Optional Permissions Interface (Android 6.0 and Above)

### Supported Versions

Start supporting version: JPush Android SDK v2.1.0

### Feature Description

On Android 6.0 and above systems, you need to request some permissions used. Some permissions that JPush SDK uses need to be requested as follows, because these permissions are needed to make statistics more accurate and functions richer, it is recommended that developers call.

    "android.permission.READ_PHONE_STATE"
    "android.permission.WRITE_EXTERNAL_STORAGE"
    "android.permission.READ_EXTERNAL_STORAGE"
    "android.permission.ACCESS_FINE_LOCATION"

### Implementation Method

#### Interface Definition

    public static void requestPermission(Context context);

#### Parameter Description

- context The context of the current application's Activity


### Tag Operation Callback

Tag create, delete, check, and update operations will callback results in this method.

#### Supported Versions

Start supporting version: JPush Android SDK v3.0.7

#### Interface Definition

    public void onTagOperatorResult(Context context, JPushMessage jPushMessage);

#### Parameter Definition

- jPushMessage
  - The message result body returned from tag-related operations, please refer to the description of JPushMessage class for details.

### Query Tag Binding Status Callback

Method - onCheckTagOperatorResult

The operation to query the binding status of a tag with the current user will callback results in this method.

#### Interface Definition

    public void onCheckTagOperatorResult(Context context, JPushMessage jPushMessage);

#### Parameter Definition

- jPushMessage
  - The message result body returned from checking tag binding status with current user, please refer to the description of JPushMessage class for details.

### Alias Operation Callback

Alias-related operations will callback results in this method.

#### Method Definition

    public void onAliasOperatorResult(Context context, JPushMessage jPushMessage);

#### Parameter Definition

- jPushMessage
  - The message result body returned from alias-related operations, please refer to the description of JPushMessage class for details.

### Set Mobile Number Callback

Setting mobile number will callback results in this method.

#### Supported Versions

Start supporting version: JPush Android SDK v3.1.1

#### Method Definition

     public void onMobileNumberOperatorResult(Context context, JPushMessage jPushMessage)

#### Parameter Definition

- context
  - Application's Application Context.
- jPushMessage
  - The message result body returned from setting mobile number, please refer to the description of JPushMessage class for details.

### Custom Message Callback

Also serves as in-app reminder callback.

#### Supported Versions

Start supporting version: JPush Android SDK v3.3.0  
**Description:**
If you need to receive cn.jpush.android.intent.MESSAGE_RECEIVED broadcast in the old version of Receiver  
You can either not override this method, or override this method and call super.onMessage  
If you override this method without calling super, the broadcast will not be sent to the old version Receiver

#### Method Definition

     public void onMessage(Context context, CustomMessage customMessage)

#### Parameter Definition

- context
  - Application's Application Context.
- CustomMessage
  - Receive custom message content

### Notification Received Callback

#### Supported Versions

Start supporting version: JPush Android SDK v3.3.0  
**Description:**
If you need to receive cn.jpush.android.intent.NOTIFICATION_RECEIVED broadcast in the old version of Receiver  
You can either not override this method, or override this method and call super.onNotifyMessageArrived  
If you override this method without calling super, the broadcast will not be sent to the old version Receiver

#### Method Definition

    public void onNotifyMessageArrived(Context context, NotificationMessage message)

#### Parameter Definition

- context
  - Application's Application Context.
- NotificationMessage
  - Received notification content

### Notification Clicked Callback

#### Supported Versions

Start supporting version: JPush Android SDK v3.3.0  
**Description:**
If you need to receive cn.jpush.android.intent.NOTIFICATION_OPENED broadcast in the old version of Receiver  
You can either not override this method, or override this method and call super.onNotifyMessageOpened  
If you override this method without calling super, the broadcast will not be sent to the old version Receiver

#### Method Definition

    public void onNotifyMessageOpened(Context context, NotificationMessage message)

#### Parameter Definition

- context
  - Application's Application Context.
- NotificationMessage
  - Clicked notification content

### Notification Button Click Callback

#### Supported Versions

Start supporting version: JPush Android SDK v5.9.0  

#### Method Definition

    public void onNotifyButtonClick(Context context, NotificationCustomButton notificationCustomButton)

#### Parameter Definition

- context
  - Application's Application Context.
- NotificationCustomButton
  - Clicked custom notification button content, including button name, action type, action content, etc.

### Clear Notification Callback

#### Supported Versions

Start supporting version: JPush Android SDK v3.3.0

Description:

1. Deleting multiple notifications simultaneously may not trigger the clear notification callback multiple times

2. Only user manual clearing has callback, clearing via interface does not have callback

#### Method Definition

    public void onNotifyMessageDismiss(Context context, NotificationMessage message)

#### Parameter Definition

- context
  - Application's Application Context.
- NotificationMessage
  - Cleared notification content

### Notification Not Displayed Callback

#### Supported Versions

Start supporting version: JPush Android SDK v3.5.8

Description:

1. After 3.5.8, supports specifying not to display in foreground when pushing. When notification is not displayed, this interface will be called back

#### Method Definition

    public void onNotifyMessageUnShow(Context context, NotificationMessage message)

#### Parameter Definition

- context
  - Application's Application Context.
- NotificationMessage
  - Not displayed notification content

### Registration Success Callback

#### Supported Versions

Start supporting version: JPush Android SDK v3.3.0

#### Method Definition

    public void onRegister(Context context, String registrationId)

#### Parameter Definition

- context
  - Application's Application Context.
- registrationId
  - Registration id

### Long Connection Status Callback

#### Supported Versions

Start supporting version: JPush Android SDK v3.3.0

#### Method Definition

    public void onConnected(Context context, boolean isConnected)

#### Parameter Definition

- context
  - Application's Application Context.
- isConnected
  - Long connection status

### Interactive Event Callback

#### Supported Versions

Start supporting version: JPush Android SDK v3.3.0

#### Method Definition

    public void onCommandResult(Context context, CmdMessage cmdMessage)

#### Parameter Definition

- context

  - Application's Application Context.

- CmdMessage
  - Interactive event callback information.

|  cmd  | errorCode |           msg           | DESCRIPTION                                      |
| :--- | :------- | :--------------------- |:-------------------------------------------------|
|   0   | Failure code |        Failure message         | Registration failed                                             |
| 1000  |     0     |        Error message         | Custom message display error                                        |
| 2003  |   0 / 1   |   not stop / stopped    | isPushStopped async callback                               |
| 2004  |   0 / 1   | connected / not connect | getConnectionState async callback                          |
| 2005  |     0     |        Corresponding rid         | getRegistrationID async callback                           |
| 2006  |     0     |       set success       | onResume set callback                                    |
| 2007  |     0     |       set success       | onStop set callback                                      |
| 2008  |     0     |       success       | After cold start of app, SDK first successful start of push business function callback (only called once)                |
| 10000 |     0     |           None            | Vendor token registration callback, corresponding platform and token information can be obtained through extra |

### Notification MultiAction Callback

#### Supported Versions

Start supporting version: JPush Android SDK v3.3.2  
**Description:**
If you need to receive cn.jpush.android.intent.NOTIFICATION_CLICK_ACTION broadcast in the old version of Receiver  
You can either not override this method, or override this method and call super.onMultiActionClicked  
If you override this method without calling super, the broadcast will not be sent to the old version Receiver

#### Method Definition

     public void onMultiActionClicked(Context context,Intent intent)

#### Parameter Definition

- context
  - Application's Application Context.
- intent
  - Intent triggered after clicking

**Description:** Note that calling super.onMultiActionClicked is prohibited in this method, as it will cause logic confusion

### Notification Switch Status Callback

#### Supported Versions

Start supporting version: JPush Android SDK v3.5.0  
**Description:**

This method will be called back when the following situations trigger.

1. The SDK checks notification switch status every time it starts and calls back to developers through this method.
2. When the SDK detects notification status change, it calls back to developers through this method.

#### Method Definition

     public void onNotificationSettingsCheck(Context context,boolean isOn,int source)

#### Parameter Definition

- context
  - Application's Application Context.
- isOn
  - Notification switch status
- source
  - Trigger scenario, 0 for SDK startup, 1 for detecting notification switch status change

**Description:** Due to system differences, the SDK's internal method for detecting notification switch status may have compatibility issues (inaccurate judgment) on a small number of device models.

### Pull Geofence List Callback

#### Supported Versions

Start supporting version: JPush Android SDK v4.0.7

#### Method Definition

    public void onGeofenceReceived(Context context, String geofences)

#### Parameter Definition

- context
  - Application's Application Context.
- geofences
  - Geofence list, when returned geofence list is empty, it indicates that there is no geofence business in current status.

#### Geofence Array

Pass-through of geofence json array returned by backend

An example of geofence array:

```json
[
  {
    "geofenceid": "a4e6cec303",
    "name": "Callback geofence 3",
    "center": {
      "lon": "113.87500970263449",
      "lat": "22.777723585199613"
    },
    "radius": 1000,
    "status": "in",
    "repeat": true,
    "repeat_week_num": 0,
    "repeat_day_num": 0,
    "repeat_time": 0,
    "expiration": 1635581786,
    "type": 2, //2 indicates callback type
    "create_time": 1600330718
  },
  {
    "geofenceid": "26349557cd",
    "name": "Callback type",
    "center": {
      "lon": "113.90311563111466",
      "lat": "22.55477581705612"
    },
    "radius": 350,
    "status": "in",
    "repeat": true,
    "repeat_week_num": 0,
    "repeat_day_num": 0,
    "repeat_time": 0,
    "expiration": 1632992234,
    "type": 2,
    "create_time": 1600074007
  }
]
```

### Trigger Geofence Callback

#### Supported Versions

Start supporting version: JPush Android SDK v4.0.7

#### Method Definition

    public void onGeofenceRegion(Context context, String geofence, double longitude, double latitude)

#### Parameter Definition

- context
  - Application's Application Context.
- geofence
  - Triggered geofence details
- longitude
  - Longitude when triggered
- latitude
  - Latitude when triggered

#### Triggered Geofence Details

String triggered geofence details json, after SDK processing, will add some local status

An example of triggered geofence details:

```json
{
  "op": "add",
  "geofenceid": "5543826e95",
  "name": "gdv22021040802",
  "radius": 1000,
  "status": "inside",
  "repeat": true,
  "repeat_week_num": 10,
  "repeat_day_num": 10,
  "repeat_time": 3600,
  "expiration": 1627766421,
  "type": 2,
  "lon": 113.9544839625204,
  "lat": 22.84907665318461,
  "lastTime": 1617896526398, // Current trigger time
  "lastTimeWeek": "2021-15", // Natural week
  "weekNum": 3, // Number of triggers this week
  "lastTimeDay": "2021-098", // Natural day
  "dayNum": 3, // Number of triggers this day
  "lastGeoStatus": "in" // Current status whether inside or outside the circle
}
```

  
### In-App Message Display Callback

In-app message successfully displayed will callback results in this method.


#### Supported Versions

Start supporting version: JPush Android SDK v5.0.0

#### Interface Definition

    public void onInAppMessageShow(Context context, NotificationMessage message);

#### Parameter Definition

- context
  - Application's Application Context.
- NotificationMessage
  - In-app message display content

### In-App Message Click Callback

In-app message clicked by user will callback results in this method.

#### Supported Versions

Start supporting version: JPush Android SDK v5.0.0

#### Interface Definition

    public void onInAppMessageClick(Context context, NotificationMessage message);

#### Parameter Definition

- context
  - Application's Application Context.
- NotificationMessage
  - In-app message click content



## JPushMessageReceiver Callback Class
### Supported Versions
This method is a new callback method added after version 3.0.7 (modified to JPushMessageService method between versions 5.2.0--5.3.1), JPushMessageReceiver method restored after version 5.4.0
### Feature Description

Class - cn.jpush.android.service.JPushMessageReceiver

1. Related callback class in new message callback method.
2. New tag and alias operation callbacks will be triggered in subclasses of this class defined by developers.
3. Mobile number setting callbacks will be triggered in subclasses of this class defined by developers.
4. New callback method is compatible with old custom Receiver:  
   After configuring this Receiver, broadcasts will be sent to old Receiver by default  
   For onMessage, onNotifyMessageArrived, onNotifyMessageOpened, onMultiActionClicked  
   If these methods are overridden, need to call super to send to old Receiver

This class is the callback parent class, developers need to inherit this class and [configure in Manifest](/jpush/client/Android/android_guide#configure-androidmanifestxml) your corresponding implementation class, interface operation results will be called back in the following methods in your configured class.

**Note: Although this callback class is based on BroadcastReceiver, in order to speed up callback, the SDK will determine the process internally. When the trigger process is consistent with the component's configured process, the callback method of java object is used internally, so it will not produce the lifecycle of android components, so it is not recommended to declare Handler properties in this class**

**JPushMessageService method: If you want to use Service method, you need:**
   * Supported version range: 5.2.0--5.3.1
   * Inherited class from: Change JPushMessageReceiver to JPushMessageService 
   * In manifest file: cn.jpush.android.intent.RECEIVER_MESSAGE-->cn.jpush.android.intent.SERVICE_MESSAGE  
   


## Message Callback Description (Deprecated)

### Supported Versions

Initial version: From the beginning.

### Feature Description

JPush SDK receives push and forwards it to developer App through broadcast, so developers can handle it flexibly.

This action is not necessary. Users only need to define Receiver class to handle broadcasts from SDK when needed.

If you don't do this action, that is, don't write custom Receiver and don't configure this Receiver in AndroidManifest.xml, the default behavior is:

- Received custom messages are not handled
- Can normally receive notifications, users click to open the application main interface

**If using JPush Android SDK v3.3.0 and later versions, notification click default behavior is changed as follows:**

- If onNotifyMessageOpened is overridden, it will callback to this method
- If onNotifyMessageOpened is not overridden, it will callback to the receiver configured with cn.jpush.android.intent.NOTIFICATION_OPENED broadcast
- If onNotifyMessageOpened is not overridden and action is not configured, clicking has no response


**If using JPush Android SDK v3.5.0 and later versions, notification click default behavior is changed as follows:**

- If onNotifyMessageOpened is not overridden and action is not configured, clicking will jump to homepage

**If using JPush Android SDK v4.6.0 and later versions, notification click default behavior is changed as follows:**
- When there is notification jump target address, extras parameters are no longer broadcast. If there is no notification jump target address, extras parameters are broadcast (onNotifyMessageOpened method)

### Receiving Broadcast

If receiving all types of broadcasts, you need to add the following configuration in AndroidManifest.xml:

    <receiver
        android:name="Your Receiver"
        android:enabled="true"
        android:exported="false">
        <intent-filter>
            <action android:name="cn.jpush.android.intent.REGISTRATION" />
            <action android:name="cn.jpush.android.intent.MESSAGE_RECEIVED" />
            <action android:name="cn.jpush.android.intent.NOTIFICATION_RECEIVED" />
            <action android:name="cn.jpush.android.intent.NOTIFICATION_OPENED" />
            <action android:name="cn.jpush.android.intent.NOTIFICATION_CLICK_ACTION" />
            <action android:name="cn.jpush.android.intent.CONNECTION" />
            <category android:name="You package Name" />
        </intent-filter>
    </receiver>

Detailed explanations for each Receiver action are as follows.

#### Action - JPushInterface.ACTION_REGISTRATION_ID

 #### String Value

    "cn.jpush.android.intent.REGISTRATION"

 #### Feature Description

Registration ID obtained from SDK registering to JPush Server.

Generally speaking, this broadcast information does not need to be handled.

To deeply integrate JiGuang Push, when developers want to save the relationship between App users and JPush users themselves, accept this broadcast, obtain Registration ID and save the relationship with App uid to developer's own application server.

Using the alias and tag functions provided by JiGuang Push is a simpler and lighter way to bind App users with JPush users, please refer to the document: [Alias and Tag Usage Tutorial.](android_senior/#_1)

 #### Intent Parameters

- JPushInterface.EXTRA_REGISTRATION_ID

  - The globally unique Registration ID obtained from SDK registering to JPush Server, messages and notifications can be sent to corresponding clients through this ID.

          Bundle bundle = intent.getExtras();
          String title = bundle.getString(JPushInterface.EXTRA_REGISTRATION_ID);

#### Action - JPushInterface.ACTION_MESSAGE_RECEIVED

 #### String Value

    "cn.jpush.android.intent.MESSAGE_RECEIVED"

 #### Feature Description

Received custom message Push.

SDK only passes custom messages without any interface display.

If developers want to push custom message Push, they need to configure this Receiver action in AndroidManifest.xml and receive and handle it in their own BroadcastReceiver.

 #### Intent Parameters

- JPushInterface.EXTRA_TITLE

  - Saves the title of message pushed down from server.
  - Corresponds to title field of API message content.

    - Not displayed on Portal push message interface

      Bundle bundle = intent.getExtras();
      String title = bundle.getString(JPushInterface.EXTRA_TITLE);

- JPushInterface.EXTRA_MESSAGE

  - Saves message content pushed down from server.
  - Corresponds to message field of API message content.
  - Corresponds to "Custom Message Content" field on Portal push message interface.

        Bundle bundle = intent.getExtras();
        String message = bundle.getString(JPushInterface.EXTRA_MESSAGE);

- JPushInterface.EXTRA_EXTRA

  - Saves additional fields pushed down from server. This is a JSON string.
  - Corresponds to extras field of API message content.
  - Corresponds to additional field in "Optional Settings" on Portal push message interface.

        Bundle bundle = intent.getExtras();
        String extras = bundle.getString(JPushInterface.EXTRA_EXTRA);

- JPushInterface.EXTRA_MSG_ID

  - JPush Android SDK v1.6.1 and above versions support.
  - ID that uniquely identifies message, can be used for reporting statistics, etc.

        Bundle bundle = intent.getExtras();
        String file = bundle.getString(JPushInterface.EXTRA_MSG_ID);

#### Action - JPushInterface.ACTION_NOTIFICATION_RECEIVED

 #### String Value

    "cn.jpush.android.intent.NOTIFICATION_RECEIVED"

 #### Feature Description

Received notification Push.

If notification content is empty, the notification will not be displayed in the notification bar.

However, this broadcast Intent will still exist. Developers can get other information besides notification content.

 #### Intent Parameters

- JPushInterface.EXTRA_NOTIFICATION_TITLE

  - Saves notification title pushed down from server.
  - Corresponds to title field of API notification content.
  - Corresponds to "Notification Title" field on Portal push notification interface.

        Bundle bundle = intent.getExtras();
        String title = bundle.getString(JPushInterface.EXTRA_NOTIFICATION_TITLE);

- JPushInterface.EXTRA_ALERT

  - Saves notification content pushed down from server.
  - Corresponds to alert field of API notification content.
  - Corresponds to "Notification Content" field on Portal push notification interface.

        Bundle bundle = intent.getExtras();
        String content = bundle.getString(JPushInterface.EXTRA_ALERT);

- JPushInterface.EXTRA_EXTRA

  - JPush Android SDK v1.2.9 and above versions support.
  - Saves additional fields pushed down from server. This is a JSON string.
  - Corresponds to extras field of API notification content.
  - Corresponds to additional field in "Optional Settings" on Portal push message interface.

        Bundle bundle = intent.getExtras();
        String extras = bundle.getString(JPushInterface.EXTRA_EXTRA);

- JPushInterface.EXTRA_NOTIFICATION_ID

  - JPush Android SDK v1.3.5 and above versions support.
  - Notification bar Notification ID, can be used to clear Notification
  - If server content (alert) field is empty, Notification ID is 0

        Bundle bundle = intent.getExtras();
        int notificationId = bundle.getInt(JPushInterface.EXTRA_NOTIFICATION_ID);

- JPushInterface.EXTRA_RICHPUSH_HTML_PATH

  - JPush Android SDK v1.4.0 and above versions support.
  - Rich media notification push downloaded HTML file path, used to display WebView.

        Bundle bundle = intent.getExtras();
        String fileHtml = bundle.getString(JPushInterface.EXTRA_RICHPUSH_HTML_PATH);

- JPushInterface.EXTRA_RICHPUSH_HTML_RES

  - JPush Android SDK v1.4.0 and above versions support.
  - Rich media notification push downloaded image resource file names, multiple file names separated by ",". Located in the same path as "JPushInterface.EXTRA_RICHPUSH_HTML_PATH".

        Bundle bundle = intent.getExtras();
        String fileStr = bundle.getString(JPushInterface.EXTRA_RICHPUSH_HTML_RES);
        String[] fileNames = fileStr.split(",");

- JPushInterface.EXTRA_MSG_ID

  - JPush Android SDK v1.6.1 and above versions support.
  - ID that uniquely identifies notification message, can be used for reporting statistics, etc.

        Bundle bundle = intent.getExtras();
        String file = bundle.getString(JPushInterface.EXTRA_MSG_ID);

- JPushInterface.EXTRA_BIG_TEXT

  - JPush Android SDK v3.0.0 and above versions support, supports api 16 and above rom.
  - Big text content in big text notification style.

        Bundle bundle = intent.getExtras();
        String bigText = bundle.getString(JPushInterface.EXTRA_BIG_TEXT);


- JPushInterface.EXTRA_BIG_PIC_PATH

  - JPush Android SDK v3.0.0 and above versions support, supports api 16 and above rom.
  - Can support local image path or fill in network image address.
  - Big image path / address in big image notification style.

        Bundle bundle = intent.getExtras();
        String bigPicPath = bundle.getString(JPushInterface.EXTRA_BIG_PIC_PATH);

- JPushInterface.EXTRA_INBOX

  - JPush Android SDK v3.0.0 and above versions support, supports api 16 and above rom.
  - Gets a JSONObject, each key's corresponding value in json will be displayed as text items line by line.
  - Inbox content in inbox notification style.

        Bundle bundle = intent.getExtras();
        String inboxJson = bundle.getString(JPushInterface.EXTRA_INBOX);

- JPushInterface.EXTRA_NOTI_PRIORITY

  - JPush Android SDK v3.0.0 and above versions support, supports api 16 and above rom.
  - Default is 0, range is -2 ~ 2, other values will be ignored and default will be used.
  - Notification priority.

        Bundle bundle = intent.getExtras();
        String prio = bundle.getString(JPushInterface.EXTRA_NOTI_PRIORITY);

- JPushInterface.EXTRA_NOTI_CATEGORY

  - JPush Android SDK v3.0.0 and above versions support, supports api 21 and above rom.
  - Completely depends on rom manufacturer's handling strategy for each category, such as notification bar sorting.
  - Notification category.

        Bundle bundle = intent.getExtras();
        String prio = bundle.getString(JPushInterface.EXTRA_NOTI_CATEGORY);

#### Action - JPushInterface.ACTION_NOTIFICATION_OPENED

 #### String Value

    "cn.jpush.android.intent.NOTIFICATION_OPENED"

 #### Feature Description

User clicked notification.
Generally, users do not need to configure this receiver action.

If developer does not configure this receiver action in AndroidManifest.xml, then SDK will open the application's main Activity by default, equivalent to user clicking desktop icon effect.

If developer configured this receiver action in AndroidManifest.xml, then when user clicks notification, SDK will not take action. Developer should handle it in their own BroadcastReceiver class, such as opening某个Activity.

 #### Intent Parameters

- JPushInterface.EXTRA_NOTIFICATION_TITLE

  - Saves notification title pushed down from server.
  - Corresponds to title field of API notification content.
  - Corresponds to "Notification Title" field on Portal push notification interface.

        Bundle bundle = intent.getExtras();
        String title = bundle.getString(JPushInterface.EXTRA_NOTIFICATION_TITLE);

- JPushInterface.EXTRA_ALERT

  - Saves notification content pushed down from server.
  - Corresponds to alert field of API notification content.
  - Corresponds to "Notification Content" field on Portal push notification interface.

        Bundle bundle = intent.getExtras();
        String content = bundle.getString(JPushInterface.EXTRA_ALERT);

- JPushInterface.EXTRA_EXTRA

  - JPush Android SDK v1.2.9 and above versions support.
  - Saves additional fields pushed down from server. This is a JSON string.
  - Corresponds to extras field of API message content.
  - Corresponds to additional field in "Optional Settings" on Portal push message interface.

        Bundle bundle = intent.getExtras();
        String type = bundle.getString(JPushInterface.EXTRA_EXTRA);

- JPushInterface.EXTRA_NOTIFICATION_ID

  - JPush Android SDK v1.3.5 and above versions support.
  - Notification bar Notification ID, can be used to clear Notification

        Bundle bundle = intent.getExtras();
        int notificationId = bundle.getInt(JPushInterface.EXTRA_NOTIFICATION_ID);

- JPushInterface.EXTRA_MSG_ID

  - JPush Android SDK v1.6.1 and above versions support.
  - ID that uniquely identifies notification message, can be used for reporting statistics, etc.

        Bundle bundle = intent.getExtras();
        String file = bundle.getString(JPushInterface.EXTRA_MSG_ID);

#### Action - JPushInterface.ACTION_NOTIFICATION_CLICK_ACTION

 #### String Value

    "cn.jpush.android.intent.NOTIFICATION_CLICK_ACTION"

 #### Feature Description

User clicked custom button in notification bar. (JPush Android SDK v3.0.0 and above versions support)

Developers using normal notifications do not need to configure this receiver action. Only when developers use MultiActionsNotificationBuilder to build notifications with buttons in notification bar, this action can capture user clicking notification bar buttons and handle it themselves.

 #### Intent Parameters

- JPushInterface.EXTRA_NOTIFICATION_ACTION_EXTRA

  - SDK 3.0.0 and above versions support.
  - Get additional information carried by notification bar button click event.
  - Corresponds to button information added using MultiActionsNotificationBuilder.addJPushAction.

        private void setAddActionsStyle() {MultiActionsNotificationBuilder builder = new MultiActionsNotificationBuilder(PushSetActivity.this);
        		builder.addJPushAction(R.drawable.jpush_ic_richpush_actionbar_back, "first", "my_extra1");
        		builder.addJPushAction(R.drawable.jpush_ic_richpush_actionbar_back, "second", "my_extra2");
        		builder.addJPushAction(R.drawable.jpush_ic_richpush_actionbar_back, "third", "my_extra3");
        		JPushInterface.setPushNotificationBuilder(10, builder);

        		Toast.makeText(PushSetActivity.this, "AddActions Builder - 10", Toast.LENGTH_SHORT).show();}

  - Get corresponding additional information, determine which button it is and handle it yourself.

        else if (JPushInterface.ACTION_NOTIFICATION_CLICK_ACTION.equals(intent.getAction())){Log.d(TAG, "[MyReceiver] User clicked notification bar button");
        	String nActionExtra = intent.getExtras().getString(JPushInterface.EXTRA_NOTIFICATION_ACTION_EXTRA);

        	// Developer assigns different actions based on extra field carried by different Action.
        	if(nActionExtra==null){Log.d(TAG,"ACTION_NOTIFICATION_CLICK_ACTION nActionExtra is null");
        		return;
        	}
        	if (nActionExtra.equals("my_extra1")) {Log.d(TAG, "[MyReceiver] User clicked notification bar button 1");} else if (nActionExtra.equals("my_extra2")) {Log.d(TAG, "[MyReceiver] User clicked notification bar button 2");} else if (nActionExtra.equals("my_extra3")) {Log.d(TAG, "[MyReceiver] User clicked notification bar button 3");} else {Log.d(TAG, "[MyReceiver] User clicked undefined notification bar button");}
        }

#### Action - JPushInterface.ACTION_CONNECTION_CHANGE

 #### String Value

    "cn.jpush.android.intent.CONNECTION"

 #### Feature Description

JPush service connection status has changed. (Note: Not referring to Android system network connection status.)

 #### Intent Parameters

- JPushInterface.EXTRA_CONNECTION_CHANGE

  - JPush Android SDK v1.6.3 and above versions support.
  - Get current JPush service connection status.

        Bundle bundle = intent.getExtras();
        boolean connected = bundle.getBooleanExtra(JPushInterface.EXTRA_CONNECTION_CHANGE, false);

    ​

### Developer Custom Receiver Code Example

    public void onReceive(Context context, Intent intent) {Bundle bundle = intent.getExtras();
        Log.d(TAG, "onReceive -" + intent.getAction());

        if (JPushInterface.ACTION_REGISTRATION_ID.equals(intent.getAction())) {String regId = bundle.getString(JPushInterface.EXTRA_REGISTRATION_ID);
            Log.d(TAG, "[MyReceiver] Receive Registration Id :" + regId);}else if (JPushInterface.ACTION_MESSAGE_RECEIVED.equals(intent.getAction())) {Log.d(TAG, "Received custom message. Message content is:" + bundle.getString(JPushInterface.EXTRA_MESSAGE));
            // Custom messages will not be displayed in notification bar, developers need to write code to handle it completely
        } else if (JPushInterface.ACTION_NOTIFICATION_RECEIVED.equals(intent.getAction())) {Log.d(TAG, "Received notification");
            // Can do some statistics here, or do some other work
        } else if (JPushInterface.ACTION_NOTIFICATION_OPENED.equals(intent.getAction())) {Log.d(TAG, "User clicked to open notification");
            // Can write code here to define user's behavior after clicking
            Intent i = new Intent(context, TestActivity.class);  // Custom open interface
            i.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
            context.startActivity(i);
        } else {Log.d(TAG, "Unhandled intent -" + intent.getAction());
        }
    }

For more example code, please refer to the example project in [Android SDK compressed package](https://docs.jiguang.cn/jpush/resources/).


## JPushMessage Result Class (New Callback)
### Supported Versions
New callback method added after JPush Android SDK v3.0.7 version.
### Feature Description

Class - cn.jpush.android.api.JPushMessage

1. Result class for related callbacks in new message callback method, use this class object to get corresponding operation results.
2. Currently only new tag and alias operation callbacks involve this class.

### Query Alias

Alias passed or queried by developer.

#### Supported Versions

Start supporting version: JPush Android SDK v3.0.7

#### Method Definition

    public String getAlias();
    

### Query Tags

Tags passed or queried by developer.

#### Supported Versions

Start supporting version: JPush Android SDK v3.0.7

#### Method Definition

    public Set<String> getTags();

### Get Operation Return Code

Return code for corresponding operation, 0 for success, refer to error code definition for other return codes.

#### Supported Versions

Start supporting version: JPush Android SDK v3.0.7

#### Method Definition

    public int getErrorCode();

### Get Sequence

Sequence passed in when developer calls interface, through this sequence developer can get corresponding operation from developer's own cache.

#### Supported Versions

Start supporting version: JPush Android SDK v3.0.7

#### Method Definition

    public int getSequence();

### Query Tag Binding Status

Binding status of tag developer wants to query with current user.

#### Supported Versions

Start supporting version: JPush Android SDK v3.0.7

#### Method Definition

    public boolean getTagCheckStateResult();

### Query Tag of Binding Status

Tag that developer wants to query binding status for.

#### Supported Versions

Start supporting version: JPush Android SDK v3.0.7

#### Method Definition

    public String getCheckTag();

### Get Mobile Number

Mobile number passed in when developer calls setting interface.

#### Supported Versions

Start supporting version: JPush Android SDK v3.1.1

#### Method Definition

    public String getMobileNumber();



## NotificationChannel Configuration

### Supported Versions

Start supporting version: JPush Android SDK v3.3.4

### Feature Description

After Android 8.0, notifications all go through NotificationChannel. Developers can define NotificationChannel themselves, and then specify channelId when pushing via API;
On Android 8.0 and above devices, notifications will first search for channel with corresponding channelId. Notification's importance level, sound, vibration, breathing light are determined by channel;
If channelId is not found, or within silent time, default JiGuang channel will be used.

Custom NotificationChannel example

```
    private void initChannel(){if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {NotificationManager nm = (NotificationManager) getSystemService(Context.NOTIFICATION_SERVICE);
            if (nm != null){NotificationChannelGroup notificationChannelGroup = new NotificationChannelGroup("MyGroupId", "Custom notification group");
                nm.createNotificationChannelGroup(notificationChannelGroup);

                NotificationChannel notificationChannel = new NotificationChannel("MyChannelId", "Custom notification", NotificationManager.IMPORTANCE_HIGH);
                notificationChannel.setGroup("MyGroupId");
                notificationChannel.enableLights(true);
                notificationChannel.enableVibration(true);
                notificationChannel.setSound("android.resource:// package name /raw/ ringtone file", null);    // Set custom ringtone

                nm.createNotificationChannel(notificationChannel);
            }
        }
    }
```

## Custom Ringtone Configuration

### Supported Versions

Start supporting version: JPush Android SDK v3.3.8

### Feature Description

This function implements custom ringtone when user receives push notification.

- Ringtone file needs to be placed in /res/raw/ directory of application project
- Fill in custom ringtone file name on portal side, note no need for preceding directory or file extension
- Note if push specifies [channel_id](/jpush/server/push/rest_api_v3_push#android), ringtone effect is based on existing channel ringtone effect on phone. Due to certain compatibility issues with different device models and vendor channels, we recommend developers create custom channel and configure custom ringtone in channel (like example in previous section), so there can be better control.
- Note if silent push time is specified, notifications received during silent time will have no ringtone even if custom ringtone is set.


## Alias and Tag API

New alias and tag interface supports create, delete, update, query functions, supported starting from version 3.0.7, old version alias and tag interface is no longer maintained starting from version 3.0.7.

**Note: JiGuang limited「Alias Setting」upper limit on 2020/03/10, maximum 10 devices allowed to bind. If higher limit is needed, please [contact sales](https://www.jiguang.cn/accounts/business_contact?fromPage=push), for details please read [announcement](https://community.jiguang.cn/notice/197).**

- JPush Android v3.5.8 and above, JPush iOS v3.3.2 and above versions will return error code: 6027.

- JPush Android v3.5.8 and below, JPush iOS v3.3.2 and below versions will return error code: 6017.

- If you are still using outdated old version alias and tag interfaces, such as JPushInterface.setAliasAndTags and JPushInterface.setAlias interfaces, when backend detects setting exceeds limit, it will callback error code 5 through interface.


### Feature Description

```
Friendly reminder, when setting tag alias please pay attention to handling call back result, only when setting is successful can push to target, otherwise server API will return 1011 error.
Starting from version 3.0.7, alias and tags are asynchronous callbacks, note to configure custom broadcast receiver in Androidmanifest
```

#### Alias alias

For users who have installed the application, give an alias to identify. Later when pushing messages to this user, you can use this alias to specify.

Each user can only specify one alias.

Within the same application, it is recommended to use different aliases for different users. This way, users can be uniquely determined based on alias as much as possible.

System does not limit one alias to only specify one user. If one alias is specified to multiple users, when sending message to this alias specified, [Server-side API](../../server/push/rest_api_v3_push) will send message to these multiple users simultaneously.

Example: In a game where users need to log in, alias might be set to userid. When game is operating, if found this user hasn't played game for 3 days, then call [Server-side API](../../server/push/rest_api_v3_push) based on userid to send notification to client to remind user.

**Note: JiGuang limited「Alias Setting」upper limit on 2020/03/10, maximum 10 devices allowed to bind. If higher limit is needed, please [contact sales](https://www.jiguang.cn/accounts/business_contact?fromPage=push), for details please read [announcement](https://community.jiguang.cn/notice/197).**

- JPush Android v3.5.8 and above, JPush iOS v3.3.2 and above versions will return error code: 6027.

- JPush Android v3.5.8 and below, JPush iOS v3.3.2 and below versions will return error code: 6017.

#### Tag tag

For users who have installed the application, tag them. The main purpose is to facilitate developers to batch send Push messages based on tags.

Can tag multiple tags for each user.

Example: game, old_page, women


### Callback Description

New alias alias and tag tag interface callback triggers cn.jpush.android.service.JPushMessageReceiver, for detailed callback methods please refer to [New Message Callback Method Description](/jpush/client/Android/android_api#jpushmessagereceiver-callback-class).

### Filter Valid Tags

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px;">
<p>Usage Recommendation</p>
 <br>
 <p>When setting tags, if one tag is invalid, the entire setting process fails.</p>
 <br>
 <p>If App's tags are dynamically set during runtime, and there are invalid characters specified by JPush SDK tag rules,</p>
 <p>then one invalid tag might cause all tags in this call to fail updating.</p>
 <br>
 <p>At this time you can call this method filterValidTags to filter out invalid tags and get valid tags,</p>
 <p>then call JPush SDK's set tags / alias method.</p>
</div>

#### Supported Versions

Start supporting version: JPush Android SDK v1.5.0

#### Interface Definition

    public static Set<String> filterValidTags(Set<String> tags);

#### Interface Return

Valid tag set.



### Set Alias

Call this API to set alias.

Need to understand that this interface is override logic, not incremental logic. That is, new call will override previous settings.

#### Supported Versions

Start supporting version: JPush Android SDK v3.0.7

#### Interface Definition

    public static void setAlias(Context context, int sequence, String alias);

#### Parameter Definition

- sequence

  - User-defined operation sequence number, returned together with operation result, used to identify uniqueness of one operation, recommended to use different number sequence each time.

- alias

  - Each call sets valid alias, overriding previous settings.
  - Valid alias composition: letters (case sensitive), numbers, underscores, Chinese characters, special characters @!#$&\*+=.|.
  - Limit: alias naming length limit is 40 bytes. (Length judgment needs to use UTF-8 encoding)


#### Result Callback 
See [onAliasOperatorResult](/jpush/client/Android/android_api#alias-operation-callback) method for details.
       
#### Precautions

- Set operation immediately after init has a high probability of failure, may get 6022,6002 etc. in callback. Can add 7-8 seconds delay for testing, in actual business usually used with user registration, delay is basically sufficient
- When target alias already has 10 devices bound, trying to bind again may report 6002,6022, can try calling our [server delete interface](/jpush/server/push/rest_api_v3_device) from backend to clear all binding relationships.

### Delete Alias

Call this API to delete alias.

#### Supported Versions

Start supporting version: JPush Android SDK v3.0.7

#### Interface Definition

    public static void deleteAlias(Context context,int sequence);

#### Parameter Definition

- sequence
  - User-defined operation sequence number, returned together with operation result, used to identify uniqueness of one operation.

#### Result Callback 
See [onAliasOperatorResult](/jpush/client/Android/android_api#alias-operation-callback) method for details.

#### Precautions

- This interface can only clear the binding relationship between current device and target alias. If you want to clear binding relationship between target alias and all devices, please call [server delete interface](/jpush/server/push/rest_api_v3_device).

### Query Alias

Call this API to query alias.

#### Supported Versions

Start supporting version: JPush Android SDK v3.0.7

#### Interface Definition

    public static void getAlias(Context context,int sequence);

#### Parameter Definition

- sequence
  - User-defined operation sequence number, returned together with operation result, used to identify uniqueness of one operation.

#### Result Callback 
See [onAliasOperatorResult](/jpush/client/Android/android_api#alias-operation-callback) method for details.

### Set Tags

Call this API to set tags.

Need to understand that this interface is override logic, not incremental logic. That is, new call will override previous settings.

#### Supported Versions

Start supporting version: JPush Android SDK v3.0.7

#### Interface Definition

    public static void setTags(Context context, int sequence,Set<String> tags);

#### Parameter Definition

- sequence

  - User-defined operation sequence number, returned together with operation result, used to identify uniqueness of one operation.

- tags

  - Each call sets at least one tag, overriding previous settings, not adding.
  - Valid tag composition: letters (case sensitive), numbers, underscores, Chinese characters, special characters @!#$&\*+=.|.
  - Limit: Each tag naming length limit is 40 bytes, maximum support for setting 1000 tags, and single operation total length must not exceed 5000 bytes. (Length judgment needs to use UTF-8 encoding)
    - Single device maximum supports setting 1000 tags. App global tag number has no limit.

#### Result Callback 
See [onTagOperatorResult](/jpush/client/Android/android_api#tag-operation-callback) method for details.

### Add Tags

Call this API to add tags.

#### Supported Versions

Start supporting version: JPush Android SDK v3.0.7

#### Interface Definition

    public static void addTags(Context context, int sequence,Set<String> tags);

#### Parameter Definition

- sequence

  - User-defined operation sequence number, returned together with operation result, used to identify uniqueness of one operation.

- tags

  - Each call adds at least one tag.
  - Valid tag composition: letters (case sensitive), numbers, underscores, Chinese characters, special characters @!#$&\*+=.|.
  - Limit: Each tag naming length limit is 40 bytes, maximum support for setting 1000 tags, and single operation total length must not exceed 5000 bytes. (Length judgment needs to use UTF-8 encoding)
    - Single device maximum supports setting 1000 tags. App global tag number has no limit.

#### Result Callback 
See [onTagOperatorResult](/jpush/client/Android/android_api#tag-operation-callback) method for details.


### Delete Tags

Call this API to delete specified tags.

#### Supported Versions

Start supporting version: JPush Android SDK v3.0.7

#### Interface Definition

    public static void deleteTags(Context context, int sequence,Set<String> tags);

#### Parameter Definition

- sequence

  - User-defined operation sequence number, returned together with operation result, used to identify uniqueness of one operation.

- tags

  - Each call deletes at least one tag.
  - Valid tag composition: letters (case sensitive), numbers, underscores, Chinese characters, special characters @!#$&\*+=.|.
  - Limit: Each tag naming length limit is 40 bytes, maximum support for setting 1000 tags, and single operation total length must not exceed 5000 bytes. (Length judgment needs to use UTF-8 encoding)
    - Single device maximum supports setting 1000 tags. App global tag number has no limit.
    
#### Result Callback 
See [onTagOperatorResult](/jpush/client/Android/android_api#tag-operation-callback) method for details.
     
### Clear All Tags

Call this API to clear all tags.

#### Supported Versions

Start supporting version: JPush Android SDK v3.0.7

#### Interface Definition

    public static void cleanTags(Context context, int sequence);

#### Parameter Definition

- sequence
  - User-defined operation sequence number, returned together with operation result, used to identify uniqueness of one operation.
  
#### Result Callback 
See [onTagOperatorResult](/jpush/client/Android/android_api#tag-operation-callback) method for details.

### Query All Tags

Call this API to query all tags.

#### Supported Versions

Start supporting version: JPush Android SDK v3.0.7

#### Interface Definition

    public static void getAllTags(Context context, int sequence);

#### Parameter Definition

- sequence
  - User-defined operation sequence number, returned together with operation result, used to identify uniqueness of one operation.
  
#### Result Callback 
See [onTagOperatorResult](/jpush/client/Android/android_api#tag-operation-callback) method for details.

### Query Specified Tag Binding Status

Call this API to query binding status of specified tag with current user.

#### Supported Versions

Start supporting version: JPush Android SDK v3.0.7

#### Interface Definition

    public static void checkTagBindState(Context context,int sequence,String tag);

#### Parameter Definition

- sequence

  - User-defined operation sequence number, returned together with operation result, used to identify uniqueness of one operation.

- tag

  - Queried tag

#### Result Callback 
See [onCheckTagOperatorResult](/jpush/client/Android/android_api#query-tag-binding-status-callback) method for details.



## Alias and Tag API (Old)

Alias and tag interfaces provided in versions 1.5.0 ~ 3.0.6 are all override logic, no longer maintained starting from version 3.0.7 (but will continue to be retained). It is recommended that developers use the new tag and alias interfaces provided starting from 3.0.7.

### Set Alias and Tags (with Callback)

Call this API to set alias and tags simultaneously.

Need to understand that this interface is override logic, not incremental logic. That is, new call will override previous settings.

After previous call, if you need to change alias and tags again, just call this API again.

#### Supported Versions

Start supporting version: JPush Android SDK v1.5.0

#### Interface Definition

    public static void setAliasAndTags(Context context,
                                       String alias,
                                       Set<String> tags,
                                       TagAliasCallback callback);

#### Parameter Definition

- alias

  - null This call does not set this value. (Note: Not referring to string "null")
  - "" (empty string) means cancel previous settings.
  - Each call sets valid alias, overriding previous settings.
  - Valid alias composition: letters (case sensitive), numbers, underscores, Chinese characters, special characters (2.1.6 support) @!#$&\*+=.|.
  - Limit: alias naming length limit is 40 bytes. (Length judgment needs to use UTF-8 encoding)

- tags

  - null This call does not set this value. (Note: Not referring to string "null")
  - Empty array or list means cancel previous settings.
  - Each call sets at least one tag, overriding previous settings, not adding.
  - Valid tag composition: letters (case sensitive), numbers, underscores, Chinese characters, special characters (2.1.6 support) @!#$&\*+=.|.
  - Limit: Each tag naming length limit is 40 bytes, maximum support for setting 1000 tags, and single operation total length must not exceed 7000 bytes. (Length judgment needs to use UTF-8 encoding)

- callback

  - In gotResult method of TagAliasCallback, returns corresponding parameters alias, tags. And returns corresponding status code: 0 for success, refer to error code definition for other return codes.

### Set Alias

Call this API to set alias.

Need to understand that this interface is override logic, not incremental logic. That is, new call will override previous settings. In other words, a device can only have one alias.

#### Supported Versions

Start supporting version: JPush Android SDK v1.5.0

#### Interface Definition

    public static void setAlias(Context context, String alias, TagAliasCallback callback)

Parameter Definition

- alias

  - "" (empty string) means cancel previous settings.
  - Each call sets valid alias, overriding previous settings.
  - Valid alias composition: letters (case sensitive), numbers, underscores, Chinese characters, special characters (2.1.6 support) @!#$&\*+=.|.
  - Limit: alias naming length limit is 40 bytes. (Length judgment needs to use UTF-8 encoding)

- callback

  - In gotResult method of TagAliasCallback, returns corresponding parameters alias, tags. And returns corresponding status code: 0 for success, refer to error code definition for other return codes.

### Set Tags

Call this API to set tags.

Need to understand that this interface is override logic, not incremental logic. That is, new call will override previous settings.

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px;">
<p>Usage Recommendation</p>
 <br>
 <p>If alias / tags to be set are dynamic, there is a possibility that when calling setAliasAndTags, the entire call fails because alias / tags are invalid.</p>
 <br>
 <p>Calling this method to only set tags can exclude the impact of potentially invalid alias on this call.</p>
</div>

#### Supported Versions

Start supporting version: JPush Android SDK v1.5.0

#### Interface Definition

    public static void setTags(Context context, Set<String> tags, TagAliasCallback callback)

#### Parameter Definition

- tags

  - Empty array or list means cancel previous settings.
  - Each call sets at least one tag, overriding previous settings, not adding.
  - Valid tag composition: letters (case sensitive), numbers, underscores, Chinese characters, special characters (2.1.6 support) @!#$&\*+=.|.
  - Limit: Each tag naming length limit is 40 bytes, maximum support for setting 1000 tags, and single operation total length must not exceed 7000 bytes. (Length judgment needs to use UTF-8 encoding)
    - Single device maximum supports setting 1000 tags. App global tag number has no limit.

- callback

  - In gotResult method of TagAliasCallback, returns corresponding parameters alias, tags. And returns corresponding status code: 0 for success, refer to error code definition for other return codes.

### Callback Class for Set Alias and Tags Method

Class - TagAliasCallback

Callback class for set alias and tags method, can get callback result in gotResult method. When callback responseCode = 0, confirm setting is successful.

#### Supported Versions

Start supporting version: JPush Android SDK v1.5.0

#### Interface Definition

    public void gotResult(int responseCode, String alias, Set<String> tags);

#### Parameter Definition

- responseCode
  - 0 indicates successful call.
  - Refer to error code definition for other return codes.
- alias
  - Originally set alias
- tags
  - Originally set tags

### Error Code Definition

Please jump to [Error Code Definition List](/jpush/client/Android/android_code)

### Related Documents

- [Android SDK Tag and Alias API](/jpush/client/Android/android_api#alias-and-tag-api)
- [iOS SDK Tag and Alias API](/jpush/client/iOS/ios_api/#api-ios)



## Get RegistrationID API

### Supported Versions

Start supporting version: JPush Android SDK v1.6.0

### Feature Description

#### RegistrationID Definition

When an application integrated with JPush SDK successfully registers to JPush server for the first time, JPush server will return a unique identifier for that device - RegistrationID. JPush SDK will send RegistrationID to the application in broadcast form.

The application can save this RegistrationID to its own application server, and then can push messages or notifications to devices based on RegistrationID.

### Implementation Method

Call this API to get the RegistrationID corresponding to the application. **Only returns corresponding value when application successfully registers to JPush server, otherwise returns empty string.**

Note: Starting from v3.3.0 version, you can listen to RegistrationID in new callback (onRegister method).

#### Supported Versions

Start supporting version: JPush Android SDK v1.6.0

#### Interface Definition

    After SDK initial successful registration, developers can listen to Action - cn.jpush.android.intent.REGISTRATION in custom Receiver to get corresponding RegistrationID.
    After successful registration, can also get through function public static String getRegistrationID(Context context)

### Additional Notes

#### Point-to-Point Push through RegistrationID

Can push messages and notifications through RegistrationID, refer to document Push API v3, [Set Audience](/jpush/server/push/rest_api_v3_push#push-target) to RegistrationID can push based on RegistrationID.

Note: To use this feature, client App must integrate JPush Android SDK version 1.6.0 or above.

## Set Mobile Number API


### Supported Versions

Start supporting version: JPush Android SDK v3.1.1

### Feature Description

Call this API to set mobile number, used for [SMS supplement function](/jpush/practice/push-SMS-intro). This interface will control call frequency, frequency is maximum 3 times within 10s.

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px;">
<p>Note: SMS supplement only supports domestic business, number format is 11 digits, with or without +86 prefix.</p>
</div>

### Implementation Method
#### Interface Definition

    public static void setMobileNumber(Context context,int sequence, String mobileNumber);

#### Parameter Definition

- context
  - Application's ApplicationContext.
- sequence
  - User-defined operation sequence number, returned together with operation result, used to identify uniqueness of one operation.
- mobileNumber
  - Mobile number. If pass null or empty string, it means unbinding number operation.
  - Limit: Can only start with "+" or digits; following content can only contain "-" and digits.

### Callback Description

Interface callback triggers cn.jpush.android.service.JPushMessageReceiver, for detailed callback methods please refer to [New Message Callback Method Description](/jpush/client/Android/android_api#set-mobile-number-callback).



## Vendor Channel Token Callback Description

In domestic Android ecology, push channels are maintained by long connections between terminal and cloud, heavily dependent on app process survival status. Now some phone manufacturers will make system-level push channels in their own rom, then distributed by system to each app, to improve push delivery rate on their own rom. Each rom provides different token callback interfaces, JPush SDK provides unified callback interface.

### Example Code

    @Override
    public void onCommandResult(Context context, CmdMessage cmdMessage) {
        // Registration failure + third-party vendor registration callback
        Log.e(TAG,"[onCommandResult]"+cmdMessage);
        //When cmd is 10000, it means vendor token callback
        if(cmdMessage!=null&&cmdMessage.cmd==10000&&cmdMessage.extra!=null){String token = cmdMessage.extra.getString("token");
            int platform = cmdMessage.extra.getInt("platform");
            String deviceName = "unkown";
            switch (platform){
                case 1:
                    deviceName = "Xiaomi";
                    break;
                case 2:
                    deviceName = "Huawei";
                    break;
                case 3:
                    deviceName = "Meizu";
                    break;
                case 4:
                    deviceName = "OPPO";
                    break;
                case 5:
                    deviceName = "VIVO";
                    break;
                case 6:
                    deviceName = "ASUS";
                    break;
                case 7:
                    deviceName = "Honor";
                    break;                    
                case 8:
                    deviceName = "FCM";
                    break;
                case 16:
                    deviceName = "NIO";
                    break;
            }
        Log.e(TAG,"Got "+deviceName+" token:"+token);
    	}
    }

### Callback Timing

Callback when sdk successfully binds token, will trigger callback again when sdk version has changes.

Cases where token is null in callback: 1. When integration has problems, will callback null. 2. When vendor token cannot be obtained due to vendor service issues.


## Configure Download Channel API

### Feature Description

Dynamically configure channel (program package download channel), higher priority than configured in AndroidManifest

- channel specifies download channel of application program package, for convenient channel statistics, specific value is defined by yourself, such as Huawei App Market, Xiaomi App Store, etc.
- JPush Android SDK v3.1.5 and above versions support.

### Interface Definition

    public static void setChannel(Context context, String channel);

### Parameter Description

- context Application's ApplicationContext
- channel Desired configured channel (program package download channel), pass null means still use channel configured in AndroidManifest

### Code Example

    JPushInterface.setChannel(this, "Huawei App Market");



## In-App Message Page Get and Switch

### Page Lifecycle Monitoring
   In-app message display depends on page, so need to monitor page lifecycle

#### Activity Method
   JiGuang SDK will internally monitor Activity lifecycle and perform dynamic control processing, developers do not need special handling

#### Fragment Method
   Fragment requires developers to actively call JPushInterface class following two interfaces for dynamic control
   
    
    /**
    * Enter Fragment page, call this interface
    * @param context ApplicationContext
    * @param fragmentName Fragment page full class name (this.getClass().getCanonicalName())
    */
    public static void onFragmentResume(Context context, String fragmentName)
     
     
    /**
    * Exit Fragment page, call this interface
    * @param context
    * @param fragmentName Fragment page full class name (this.getClass().getCanonicalName())
    */
    public static void onFragmentPause(Context context, String fragmentName)
**Usage Instructions:** Because Android has four ways to add Fragment, and each different addition method requires different handling of Fragment. Below are instructions for specifying in-app display control methods in specified Fragment for Fragment's four methods.

| Fragment usage method               | Can monitor Fragment lifecycle                                                    | JiGuang dynamic specified display page interface call method                                |
| :----------------------------- | ---------------------------------------------------- | ---------------------------------------- |
| Method 1: add/show/hide   | Cannot monitor lifecycle                                | Call onFragmentResume and onHiddenChaned callback in Fragment 
| Method 2: ViewPager   | Cannot monitor lifecycle                                | Call setUserVisibleHint callback in Fragment |
| Method 3: replace    | Can monitor lifecycle                                | Call lifecycle callbacks onResume and onPause in Fragment |
| Method 4: attach/detach   | Can monitor lifecycle                                | Call lifecycle callbacks onResume and onPause in Fragment |

- add/show/hide method

      1) Call dynamic control interface in Fragment's onCreateView callback function, and pass required parameters.
  
      @Override
      public View onCreateView(LayoutInflater inflater, ViewGroup container,Bundle savedInstanceState) {
          String classname = this.getClass().getCanonicalName();
          JPushInterface.onFragmentResumed(MyApplication.gContext, classname);
          return inflater.inflate(R.layout.black_fragment, container, false);
      }  

      2) Call dynamic control interface in Fragment's onHiddenChaned callback interface, and pass required parameters.
   
      @Override
      public void onHiddenChanged(boolean hidden) {
          String classname = this.getClass().getCanonicalName();
          if(!hidden){//context pass application context
              JPushInterface.onFragmentResumed(MyApplication.gContext, classname);
          }else{//hide
              JPushInterface.onFragmentPaused(MyApplication.gContext, classname);  
          } 
          
          super.onHiddenChanged(hidden);
      }  

- ViewPager method 

      1) Call dynamic control interface in Fragment's setUserVisibleHint callback interface, and pass required parameters.

      @Override
      public void setUserVisibleHint(boolean isVisibleToUser) {
          String classname = this.getClass().getCanonicalName();
          if(isVisibleToUser){
              //pass application context
              JPushInterface.onFragmentResumed(MyApplication.gContext, classname);
          }else{//hide
              JPushInterface.onFragmentPause(MyApplication.gContext, classname);  
          } 
          
          super.setUserVisibleHint(isVisibleToUser);
      }    

- replace method or attach/detach method

      Call dynamic page configuration interface in Fragment lifecycle callback interface.

      @Override
      public void onResume() {//pass application context
          String classname = this.getClass().getCanonicalName();
          JPushInterface.onFragmentResumed(MyApplication.gContext, classname);
          super.onResume();
      }
    
      @Override
      public void onPause() {
          String classname = this.getClass().getCanonicalName();
          JPushInterface.onFragmentPause(MyApplication.gContext, classname);  
          super.onPause();
      }

### Report Notification Open Event

#### Start Version

- JPush Android SDK v1.6.1

#### Feature Description

- Used to report that user's notification bar has been opened, or to report events that client needs to statistically track such as user custom message display.

#### Interface Definition

    public static void reportNotificationOpened(Context context, String msgId)

Parameter Description

- context: Application's ApplicationContext
- msgId: Unique ID corresponding to each push message and notification. (msgId comes from Extra field JPushInterface.EXTRA_MSG_ID for sending messages and notifications, refer to Receive Push Message Receiver)

#### Code Example

       JPushInterface.reportNotificationOpened(context,bundle.getString(JPushInterface.EXTRA_MSG_ID));

## Extended Business Related Settings

### Optional Personal Information Settings

Call this API to configure optional personal information collection

#### Supported Versions

Recommended version: JPush Android SDK v5.3.1, needs to work with JCore Android SDK v4.6.0 and above versions

#### Interface Definition

    JPushInterface.setCollectControl(Context context,JPushCollectControl control);

#### Parameter Definition

- context

  - Application context

- JPushCollectControl

  - Collection control item configuration class



#### JPushCollectControl Control Class


#### IMEI Collection Switch

    public Build imei(boolean enable)
        
##### Method Description

Configure IMEI information collection switch, default is true, false-not allowed to collect


#### IMSI Collection Switch

    public Build imsi(boolean enable)
        
##### Method Description

Configure IMSI information collection switch, default is true, false-not allowed to collect


#### MAC Collection Switch

    public Build mac(boolean enable)
        
##### Method Description

Configure MAC information collection switch, default is true, false-not allowed to collect


#### SSID Collection Switch

    public Build ssid(boolean enable)
        
##### Method Description

Configure SSID information collection switch, default is true, false-not allowed to collect

#### BSSID Collection Switch

    public Build bssid(boolean enable)
        
##### Method Description

Configure BSSID information collection switch, default is true, false-not allowed to collect

#### Cell Tower Information Collection Switch

    public Build cell(boolean enable)
        
##### Method Description

Configure cell tower information collection switch, default is true, false-not allowed to collect

#### WIFI List Information Collection Switch

    public Build wifi(boolean enable)
        
##### Method Description

Configure WIFI list information collection switch, default is true, false-not allowed to collect


```

Complete example:
public class MyApplication extends Application {
    @Override
    public void onCreate() {
    JPushCollectControl.Builder builder=new JPushCollectControl.Builder();
    builder.mac(false);
    JPushInterface.setCollectControl(this,builder.build());
    JPushInterface.init(this);
    }
}

```

### Extended Business Function Settings

Call this API to configure extended business functions

#### Supported Versions

Recommended version: JPush Android SDK v5.3.0, needs to work with JCore Android SDK v4.6.0 and above versions

#### User Segmented Push

    JPushInterface.setSmartPushEnable(Context context,boolean isSmartPushEnable);

##### Parameter Definition

- context

  - Application context

- isSmartPushEnable

  - User segmented push switch, default is true, false-means close

#### Geofence Push

    JPushInterface.setGeofenceEnable(Context context,boolean isGeoPushEnable);
     
##### Parameter Definition

- context

  - Application context

- isGeoPushEnable

  - Geofence push switch, default is true, false-means close
##### Note

JPushInterface.setLbsEnable(Context context,boolean isGeoPushEnable) deprecated starting from version 5.4.0

#### Application Auto-Start

    JCollectionAuth.enableAutoWakeup(Context context,boolean isAutoWakeupEnable);

##### Parameter Definition

- context

  - Application context

- isAutoWakeupEnable

  - Application auto-start switch, default is true, false-means close


#### Link Regulator

    JPushInterface.setLinkMergeEnable(Context context,boolean isLinkMergeEnable);

##### Parameter Definition

- context

  - Application context

- isLinkMergeEnable

  - Link regulator switch, default is true, false-means close

#### Application Active Duration Statistics

    JCollectionAuth.enableAppTerminate(Context context,boolean enable);

##### Parameter Definition

- context

  - Application context

- enable

  - Application active duration statistics switch, default is true, false-means close


## Notification Switch API

### Notification Enable Status

#### Supported Versions

Start supporting version: JPush Android SDK v3.5.0

#### Feature Description

- Check if current application's notification switch is enabled

#### Interface Definition

```
public static int isNotificationEnabled(Context context)
```

#### Parameter Description

- context is Application's ApplicationContext
- Return result: 1 means enabled, 0 means disabled, -1 means detection failed

### Jump to Application Notification Settings Page

#### Supported Versions

Start supporting version: JPush Android SDK v3.5.0

#### Feature Description

- Jump to phone's application notification settings page, user can operate to enable notification switch

#### Interface Definition

```
public static void goToAppNotificationSettings(Context context)
```

#### Parameter Description

- context is Application's ApplicationContext

### Trigger Notification State Check

#### Supported Versions

Start supporting version: JPush Android SDK v5.9.0

#### Feature Description

- Actively trigger notification state check, used to detect current application's notification switch status, report if changed

#### Interface Definition

```
public static void triggerNotificationStateCheck(Context context)
```

#### Parameter Description

- context is Application's ApplicationContext

#### Usage Instructions

- This method will actively check current application's notification switch status, report if changed

#### Code Example

```java
// Trigger notification state check, report if changed
JPushInterface.triggerNotificationStateCheck(context);
```

## Set Power Saving Mode

### Supported Versions

Start supporting version: JPush Android SDK v3.0.9

### Feature Description

JPush SDK enable and disable power saving mode, default is disabled.

### Implementation Method

#### Interface Definition

    public static void setPowerSaveMode(Context context,boolean enable);

#### Parameter Description

- context The context of current application's Activity
- enable Whether need to enable or disable, true to enable, false to disable

## Notification Bar Style Customization API

### Supported Versions

Start supporting version: Initial

### Feature Description

In most cases, developers do not need to call these customization notification bar APIs to customize notification bar style, just use SDK default.

If you want to:

- Change ringtone, vibration, display and dismiss behavior in Notification
- Customize notification bar display style
- Different Push notifications with different Notification styles

Then please use the capabilities provided by this notification bar customization API.

### Tutorial and Code Example

Please refer to document: [Custom Notification Bar Style Tutorial](android_senior/#_8)

### Set Default Notification Bar Style Builder Class

    public static void setDefaultPushNotificationBuilder(DefaultPushNotificationBuilder builder)

When users need to customize default notification bar style, can call this method.

JiGuang Push SDK provides 3 builder classes for customizing notification bar style:

- BasicPushNotificationBuilder
  - Basic is used to customize basic styles (behaviors) like defaults / flags / icon in Android Notification
- CustomPushNotificationBuilder
  - Inherits Basic to further let developers customize Notification Layout
- MultiActionsNotificationBuilder
  - Inherits DefaultPushNotificationBuilder to further let developers customize Notification Layout

If this method is not called for customization, JiGuang Push SDK's default notification bar style is: Android standard notification bar prompt.

### Set Notification Bar Style Builder Class for Certain Number

    public static void setPushNotificationBuilder(Integer notificationBuilderId, BasicPushNotificationBuilder builder)

When developers need to specify different notification bar styles (behaviors) for different notifications, need to call this method to set multiple notification bar builder classes.

Version 3.0.0 adds MultiActionsNotificationBuilder, which is notification bar builder class with buttons, can be set through this api.

When setting, developers maintain notificationBuilderId number themselves, use [builder_id](/jpush/server/push/rest_api_v3_push#android) to specify this number when sending notification, so Push SDK will call the notification bar builder class with specified number set in developer's application to customize notification bar style.

## Set Keep Recent Notification Count API

### Supported Versions

Start supporting version: JPush Android SDK v1.3.0

### Feature Description

When pushing many notifications to client through JiGuang Push, if users don't handle them, there will be many retained there.

Starting from JPush Android SDK v1.3.0 version, SDK adds this function to limit retained notification count. Default is to keep recent 5 notifications.

Developers can call this API to define different count.

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px;">
 <p>Only valid for notifications. By keeping recent ones, it means if there is a new notification arrival, the oldest one in the previous list will be removed.</p>
 <br>
 <p>For example, set to keep recent 5 notifications. Suppose there are already 5 displayed in notification bar, when the 6th arrives, the 1st will be removed.</p>
</div>

### Implementation Method

#### Interface Definition

    public static void setLatestNotificationNumber(Context context, int maxNum)

#### Parameter Description

- context Application's ApplicationContext
- maxNum Maximum number to display

#### Call Instructions

This interface can be called anywhere after JPushInterface.init. Can be called multiple times. SDK uses the value from last call.

#### Code Example

```
JPushInterface.setLatestNotificationNumber(context, 3);
```

## CrashLog Collection and Report

### Supported Versions

- JPush Android SDK v2.1.8 and later versions, default is enabled, and adds stopCrashHandler interface.

### Feature Description

SDK captures program crash logs through Thread.UncaughtExceptionHandler and reports in real-time when program crashes. If real-time report fails, it will send to server next time program starts. Can call this method if program crash log function is needed.

### Close CrashLog Report

#### Interface Definition

    public static void stopCrashHandler(Context context)

#### Parameter Description

- Context Application's Applicationcontext

### Enable CrashLog Report

#### Interface Definition

    public static void initCrashHandler(Context context);

#### Parameter Description

- Context Application's Applicationcontext

## Get Push Connection State

### Supported Versions

Start supporting version: JPush Android SDK v1.6.3

### Feature Description

Developers can use this function to get current Push service connection status

When connection status changes (connected, disconnected), will send out a broadcast, developers can listen to cn.jpush.android.intent.CONNECTION in custom Receiver to get changed status, can also actively get through API.

### Implementation Method

#### Feature Description

Get current connection state

#### Interface Definition

```
public static boolean getConnectionState(Context context);
```

#### Parameter Description

- context Application's ApplicationContext

#### ACTION cn.jpush.android.intent.CONNECTION

 #### intent Parameters

JPushInterface.EXTRA_CONNECTION_CHANGE
Value passed by Push connection status change broadcast

```
boolean connected = bundle.getBooleanExtra(JPushInterface.EXTRA_CONNECTION_CHANGE, false);
```

 #### Example Code

Add following code in JPush Demo's MyReceiver onReceive method:

```
else if(JPushInterface.ACTION_CONNECTION_CHANGE.equals(intent.getAction())) {boolean connected = intent.getBooleanExtra(JPushInterface.EXTRA_CONNECTION_CHANGE, false);
            Log.e(TAG, "[MyReceiver]" + intent.getAction()+"connected:"+connected);
        }
```

## Local Notification API

### Supported Versions

Start supporting version: JPush Android SDK v1.6.4

### Feature Description

Through JiGuang Push SDK, developers only need to simply call a few interfaces to send local notifications on schedule in application

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px;">
<p>Local notification API does not depend on network, can still trigger under no network condition</p>
<br>
<p>Local notifications and network push notifications are independent of each other, not subject to the limit of keeping recent notification count</p>
<br>
<p>Local notification scheduled time is calculated from sending time, not affected by operations like shutdown in between</p>
</div>

### Add a Local Notification

#### Interface Definition

```
public static void addLocalNotification(Context context, JPushLocalNotification notification)
```

#### Parameter Description

- context is Application's ApplicationContext
- notification is local notification object; recommend setting notificationId as positive integer, setting to 0 or negative number will cause local notification unable to clear.
- Note Huawei classification needs priority and category cooperation, only need to set priority, sdk will convert priority to importance, corresponding relationship as follows:
  - PRIORITY_MIN = -2 corresponds to IMPORTANCE_MIN = 1;
  - PRIORITY_LOW = -1; corresponds to IMPORTANCE_LOW = 2;
  - PRIORITY_DEFAULT = 0; corresponds to IMPORTANCE_DEFAULT = 3;
  - PRIORITY_HIGH = 1; corresponds to IMPORTANCE_HIGH = 4;
  - PRIORITY_MAX = 2; corresponds to IMPORTANCE_MAX = 5;

#### Call Instructions

This interface can be called anywhere after JPushInterface.init

### Remove Specified Local Notification

#### Interface Definition

```
public static void removeLocalNotification(Context context, long notificationId)
```

#### Parameter Description

- context is Application's ApplicationContext
- notificationId is ID of local notification to remove, note notifications with notificationId 0 or negative numbers cannot be removed

#### Call Instructions

This interface can be called anywhere after JPushInterface.init

### Remove All Local Notifications
> Note notifications with notificationId 0 or negative numbers cannot be removed.

#### Interface Definition

```
public static void clearLocalNotifications(Context context)
```

#### Parameter Description

- context is Application's ApplicationContext

#### Call Instructions

This interface can be called anywhere after JPushInterface.init

### Local Notification Related Settings

```
// Set local notification category, supported starting from version 5.2.0
public void setCategory(String category)

// Set local notification priority
public void setPriority(int priority)

// Set local notification style, supported starting from version 5.2.0

public void setBuilderId(long)

// Set local notification title

public void setTitle(String paramString)

// Set local notification content

public void setContent(String paramString)

// Set additional data information extras as json string

public void setExtras(String extras)

// Set local notification ID

public void setNotificationId(long notificationId)

// Set local notification trigger time

public void setBroadcastTime(long broadCastTime)

public void setBroadcastTime(Date date)

public void setBroadcastTime(int year, int month, int day, int hour, int minute, int second)
```

### Example Code

```
JPushLocalNotification ln = new JPushLocalNotification();
ln.setBuilderId(0);
ln.setContent("hhh");
ln.setTitle("ln");
ln.setNotificationId(11111111) ;
ln.setBroadcastTime(System.currentTimeMillis() + 1000 * 60 * 10);

//Classification handling supported starting from version 5.2.0
ln.setCategory(Notification.CATEGORY_ALARM);
ln.setPriority(Notification.PRIORITY_DEFAULT);
//PRIORITY and IMPORTANCE conversion relationship
//PRIORITY_MIN = -2 corresponds to IMPORTANCE_MIN = 1;
//PRIORITY_LOW = -1; corresponds to IMPORTANCE_LOW = 2;
//PRIORITY_DEFAULT = 0; corresponds to IMPORTANCE_DEFAULT = 3;
//PRIORITY_HIGH = 1; corresponds to IMPORTANCE_HIGH = 4;
// PRIORITY_MAX = 2; corresponds to IMPORTANCE_MAX = 5;
//Classification handling

Map<String , Object> map = new HashMap<String, Object>() ;
map.put("name", "jpush") ;
map.put("test", "111") ;
JSONObject json = new JSONObject(map) ;
ln.setExtras(json.toString()) ;
JPushInterface.addLocalNotification(getApplicationContext(), ln);
```


## Geofence API

### Supported Versions

Start supporting version: JPush Android SDK v3.1.8

### Feature Description

JPush SDK provides geofence function, trigger notification or custom message only when device enters or leaves corresponding geographic area. Developers can use this function to set geofence function provided by SDK.

### Set Geofence Monitoring Period

#### Feature Description

Set geofence monitoring period, minimum 3 minutes, maximum 1 day. Default is 15 minutes, when distance to geofence boundary is less than 1000 meters, period automatically adjusts to 3 minutes. After successful setting, always use set period, will not adjust.

#### Interface Definition

```
 public static void setGeofenceInterval(Context context, long interval)
```

#### Parameter Description

- context is Application's ApplicationContext
- interval Monitoring period, unit is milliseconds.

### Set Maximum Number of Geofences Allowed to Save

#### Feature Description

Set maximum number of geofences allowed to save, if exceeding maximum limit and continuing to create, will delete earliest created geofence. Default number is 10, allow setting minimum 1, maximum 100.

#### Interface Definition

```
public static void setMaxGeofenceNumber(Context context, int maxNumber)
```

#### Parameter Description

- context is Application's ApplicationContext
- maxNumber Maximum number of geofences allowed to save

### Delete Geofence

#### Feature Description

Delete geofence with specified id

#### Interface Definition

```
public static void deleteGeofence(Context context, String geofenceid)
```

#### Parameter Description

- context is Application's ApplicationContext
- geofenceid Geofence id

## Badge API

### Supported Versions

Start supporting version: JPush Android SDK v3.3.6

### Set Badge Number

#### Feature Description

- Set badge number (currently only supports Huawei phones)
- If need to call this interface, also need to configure Huawei specified permissions in AndroidManifest.xml

  ```
    <uses-permission
        android:name="com.huawei.android.launcher.permission.CHANGE_BADGE"/>
  ```

#### Interface Definition

```
public static void setBadgeNumber(Context context, int num)
```

#### Parameter Description

- context is Application's ApplicationContext
- num New badge number, passing negative number will be corrected to 0


## Clear Notification API

### Supported Versions

Start supporting version: JPush Android SDK v1.3.5

### Feature Description

When pushing notifications to client, displayed to notification bar by JPush SDK.

This API provides function to clear notifications, including: clear all notifications displayed by JPush (not including non-JPush SDK displayed); clear specific notification.

### Clear All Notifications

 #### Interface Definition

    public static void clearAllNotifications(Context context);

 #### Parameter Description

- Context context: Application's ApplicationContext

### Clear Notification

 #### Interface Definition

    public static void clearNotificationById(Context context, int notificationId);

 #### Parameter Description

    + Context context: Application's ApplicationContext
    + int notificationId: Notification ID

```
This notificationId comes from intent parameter JPushInterface.EXTRA_NOTIFICATION_ID, can refer to document: Receive Push Message Receiver
```

## Set Allowed Push Time API

### Supported Versions

Start version: Initial

### Feature Description

By default users allow push at any time. That is, whenever there is push down, client will receive and display.

Developers can call this API to set allowed push time.

If receiving message not within this time period, SDK handling is: **Pushed notification will be discarded.**

```
 This is a purely client-side implementation, so has nothing to do with whether client time is accurate, time zone, etc.
 And this interface is only valid for notifications, custom messages are not affected.
```

### Implementation Method

 #### Interface Definition

    public static void setPushTime(Context context, Set<Integer> weekDays, int startHour, int endHour)

 #### Parameter Description

- Context context Application's ApplicationContext
- Set<Integer> days 0 means Sunday, 1 means Monday, and so on. (7-day system, int range in Set collection is 0 to 6)
  - If set value is null, can receive notifications at any time. If set size is 0, means cannot receive notifications at any time.
- int startHour Allowed push start time (24-hour system: startHour range is 0 to 23)
- int endHour Allowed push end time (24-hour system: endHour range is 0 to 23)

 #### Code Example

    Set<Integer> days = new HashSet<Integer>();
    days.add(1);
    days.add(2);
    days.add(3);
    days.add(4);
    days.add(5);
    JPushInterface.setPushTime(getApplicationContext(), days, 10, 23);

This code means Monday to Friday, 10 AM to 11 PM, can push.

## Set Notification Silent Time API

### Supported Versions

Start supporting version: JPush Android SDK v1.4.0

### Feature Description

By default when users receive push notification, client may have vibration, ringtone and other prompts. But users want "Do Not Disturb" mode during sleeping, meetings and other times, which is the concept of silent period.

Developers can call this API to set silent period. If receiving message during this time period, then: no ringtone and vibration.

### Implementation Method

#### Interface Definition

    public static void setSilenceTime(Context context, int startHour, int startMinute, int endHour, int endMinute)

#### Parameter Description

- Context context Application's ApplicationContext
- int startHour Silent period start time - hour (24-hour system, range: 0~23)
- int startMinute Silent period start time - minute (range: 0~59)
- int endHour Silent period end time - hour (24-hour system, range: 0~23)
- int endMinute Silent period end time - minute (range: 0~59)

#### Code Example

    JPushInterface.setSilenceTime(getApplicationContext(), 22, 30, 8, 30);

This code means 10:30 PM to 8:30 AM next day is silent period.

