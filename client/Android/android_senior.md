# Android SDK Advanced Tutorial

## Custom Notification Bar Style Tutorial

### About Custom Notification Bar Style

When JPush pushes notifications to the client, it uses the phone's default settings to display the notification bar by default, including sound, vibration, and other effects.

If developers want to achieve the following effects, they need to use the "Custom Notification Bar Style" function:

- Use notification bar style with different settings from default, for example, to control:
  - Sound, vibration
  - Display icon
  - Replace default notification bar style.

### Push Message Specifies Notification Bar Style Number

The notification bar style is only represented as a number when pushed down from the server.

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px; padding-bottom: 0;margin-bottom: 0;">
<p>The style number for push notifications should be set with custom notification bar style on the client.</p>
<br>
<p>If the style number on the notification does not exist on the client, the default notification bar style is used.</p>
</div>

<br>
When not using a custom notification bar style, this number defaults to 0. If you want to use a custom notification bar style, the number should be greater than 0 and less than 1000. First call the API on the client to set the notification bar style, then set the Builder ID value in the push to get the corresponding style effect when receiving the message.

When calling the API for pushing, set the [builder_id value](/jpush/server/push/rest_api_v3_push#android) under Notification - Android properties

When sending notifications on the Portal, first select Android as the push platform, then expand "Optional Settings", where developers can specify the style number of the notification to be pushed. As shown below:

![](https://img.jiguang.cn/docs/2021/jpush/client/image/20190523-101530.png)

### Client Setting Notification Bar Style

Custom notification bar styles are set on the client. Please refer to [Notification Bar Style Customization API](/jpush/client/Android/android_api#通知栏样式定制-api) to see the supported features.

#### Custom Notification Bar Style Design

- There is a PushNotificationBuilder concept. Developers use the setPushNotificationBuilder method to specify a number for a certain type of PushNotificationBuilder.
- setPushNotificationBuilder can be called anywhere after JPushInterface.init(). It can be triggered by the developer's application logic or called during initialization.
- It only needs to be set once. JPush SDK will remember this setting. The next time a push notification is received, it will find the PushNotificationBuilder based on the number specified in the notification to display and execute.

#### API - setDefaultPushNotificationBuilder Set Default

This API changes the default notification bar style with number 0.

#### API - setPushNotificationBuilder Specify Number

This API sets a custom PushNotificationBuilder (notification style builder) for the number specified by the developer.

#### Example - Basic PushNotificationBuilder

Customize sound, vibration, blinking lights and other Notification styles.

    BasicPushNotificationBuilder builder = new BasicPushNotificationBuilder(MainActivity.this);
    builder.statusBarDrawable = R.drawable.jpush_notification_icon;
    builder.notificationFlags = Notification.FLAG_AUTO_CANCEL
    		| Notification.FLAG_SHOW_LIGHTS;  //Set to auto-dismiss and breathing light flash
    builder.notificationDefaults = Notification.DEFAULT_SOUND
    		| Notification.DEFAULT_VIBRATE
    		| Notification.DEFAULT_LIGHTS;  // Set to require sound, vibration, and breathing light flash
    JPushInterface.setPushNotificationBuilder(1, builder);

Customize Notification style with buttons (only supported by SDK version 3.0.0 and above, and this style cannot be displayed normally on some models that differ from the native Android system).

    MultiActionsNotificationBuilder builder = new MultiActionsNotificationBuilder(PushSetActivity.this);
    //Add button, parameters (button image, button text, extended data)
    builder.addJPushAction(R.drawable.jpush_ic_richpush_actionbar_back, "first", "my_extra1");
    builder.addJPushAction(R.drawable.jpush_ic_richpush_actionbar_back, "second", "my_extra2");
    builder.addJPushAction(R.drawable.jpush_ic_richpush_actionbar_back, "third", "my_extra3");
    JPushInterface.setPushNotificationBuilder(2, builder);

#### Example - Advanced Custom PushNotificationBuilder

Based on the basic PushNotificationBuilder, the Notification Layout can be further customized.

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px; padding-bottom: 0;margin-bottom: 0;">
<p>The customer_notitfication_layout used here as an example can be found in the /res/layout/ of our example project. You can fully use your own layout.</p>
</div>
<br>

```
	CustomPushNotificationBuilder builder = new
	CustomPushNotificationBuilder(MainActivity.this,
	                          R.layout.customer_notitfication_layout,
	                          R.id.icon,
	                          R.id.title,
	                          R.id.text,
	                          R.id.time); 
	                         // Specify custom Notification Layout
	builder.statusBarDrawable = R.drawable.your_notification_icon;     
	// Specify top-level status bar small icon
	builder.layoutIconDrawable = R.drawable.your_2_notification_icon;  
	// Specify notification icon displayed when pulling down the status bar
	JPushInterface.setPushNotificationBuilder(2, builder);
```

#### Notification Bar Style Definition Does Not Meet Requirements?

The custom notification bar style function provided above is limited. For example: Android SDK 4.0 and later [Notification](http://developer.android.com/reference/android/app/Notification.html) supports specifying Style, and this complex notification style definition is not yet supported by JPush SDK.

Or you want to customize complex notification styles, but don't want to use the above advanced custom notification bar customization function.

It is recommended not to use the notification function provided by JPush, but to use the custom message function instead.

That is: after pushing a custom message to the client, the App retrieves the full content of the custom message, and then the App writes its own code to display the notification. Please refer to the documentation: Notification vs. Custom Message.

<a name="vs"></a>

## Notification vs Custom Message

JiGuang Push includes two types of push: Notification and Custom Message. This article describes their differences and recommended usage scenarios.

### Difference Between The Two - From Functional Perspective

#### Notification

Notification refers to a notification message that will be displayed on the phone's notification bar (status bar). This is a basic feature of Android / iOS.

Notifications are mainly used to alert users. A notification can simply be filled with plain text content.

Adding notification function to an application helps improve application engagement.

#### Custom Message

Custom messages are not notifications and will not be displayed on the notification bar by the SDK by default. JiGuang Push is only responsible for passing them through to the SDK. The content and display form are completely defined by the developer.

Custom messages are mainly used for internal business logic and special display requirements of the application.

### Difference Between The Two - From Developer's Perspective

#### Notification

For simple notification scenarios, users can write zero lines of code, and the SDK is completely responsible for the default effect display and the default behavior of opening the application's main interface when users click.

JPush Android SDK provides APIs for developers to customize the notification bar effect, please refer to: Custom Notification Bar Style Tutorial; it also provides a Receiver for receiving push messages that allows you to customize different behaviors when receiving notifications and when users click on notifications.

#### Custom Message

The SDK will not display custom messages in the notification bar. Therefore, during debugging, you need to check the log to see the custom messages pushed from the server.

Custom messages must be handled by developers writing a [Receiver for Receiving Push Messages](/jpush/client/Android/android_api#接收推送消息-receiver) to handle received messages.

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px; padding-bottom: 0;margin-bottom: 0;">
<p>Note:<p>
	<p>When the custom message content msg_content is empty, the SDK will not broadcast the message, making it impossible for the App to receive the pushed message. Therefore, it is recommended to add content when using custom message push.</p>
</div>

### Using Notification   

Please refer to the following sample code.

```
public class MyReceiver extends BroadcastReceiver {
    private static final String TAG = "MyReceiver";
     
    private NotificationManager nm;
     
    @Override
    public void onReceive(Context context, Intent intent) {
        if (null == nm) {
            nm = (NotificationManager) context.getSystemService(Context.NOTIFICATION_SERVICE);
        }
         
        Bundle bundle = intent.getExtras();
        Logger.d(TAG, "onReceive - " + intent.getAction() + ", extras: " + AndroidUtil.printBundle(bundle));
         
        if (JPushInterface.ACTION_REGISTRATION_ID.equals(intent.getAction())) {
            Logger.d(TAG, "JPush user registration successful");
             
        } else if (JPushInterface.ACTION_MESSAGE_RECEIVED.equals(intent.getAction())) {
            Logger.d(TAG, "Received custom message pushed down");
                     
        } else if (JPushInterface.ACTION_NOTIFICATION_RECEIVED.equals(intent.getAction())) {
            Logger.d(TAG, "Received notification pushed down");
     
            receivingNotification(context,bundle);

        } else if (JPushInterface.ACTION_NOTIFICATION_OPENED.equals(intent.getAction())) {
            Logger.d(TAG, "User clicked to open notification");
        
           openNotification(context,bundle);

        } else {
            Logger.d(TAG, "Unhandled intent - " + intent.getAction());
        }
    }

   private void receivingNotification(Context context, Bundle bundle){
        String title = bundle.getString(JPushInterface.EXTRA_NOTIFICATION_TITLE);
        Logger.d(TAG, " title : " + title);
        String message = bundle.getString(JPushInterface.EXTRA_ALERT);
        Logger.d(TAG, "message : " + message);
        String extras = bundle.getString(JPushInterface.EXTRA_EXTRA);
        Logger.d(TAG, "extras : " + extras);
    }

   private void openNotification(Context context, Bundle bundle){
        String extras = bundle.getString(JPushInterface.EXTRA_EXTRA);
        String myValue = "";
        try {
            JSONObject extrasJson = new JSONObject(extras);
            myValue = extrasJson.optString("myKey");
        } catch (Exception e) {
            Logger.w(TAG, "Unexpected: extras is not a valid json", e);
            return;
        }
        if (TYPE_THIS.equals(myValue)) {
            Intent mIntent = new Intent(context, ThisActivity.class);
            mIntent.putExtras(bundle);
            mIntent.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
            context.startActivity(mIntent);
        } else if (TYPE_ANOTHER.equals(myValue)){
            Intent mIntent = new Intent(context, AnotherActivity.class);
            mIntent.putExtras(bundle);
            mIntent.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
            context.startActivity(mIntent);
        }
    }
}
```

### Using Custom Message

When using custom messages, the client App must write code to receive the broadcast from JPush SDK, thereby obtaining the content of the pushed message. For details, please refer to the documentation: [Receiver for Receiving Push Messages](/jpush/client/Android/android_api#接收推送消息-receiver).

The following code is from TalkPush.

```
public class TalkReceiver extends BroadcastReceiver {
    private static final String TAG = "TalkReceiver";
     
    private NotificationManager nm;
     
    @Override
    public void onReceive(Context context, Intent intent) {
        if (null == nm) {
            nm = (NotificationManager) context.getSystemService(Context.NOTIFICATION_SERVICE);
        }
         
        Bundle bundle = intent.getExtras();
        Logger.d(TAG, "onReceive - " + intent.getAction() + ", extras: " + AndroidUtil.printBundle(bundle));
         
        if (JPushInterface.ACTION_REGISTRATION_ID.equals(intent.getAction())) {
            Logger.d(TAG, "JPush user registration successful");
             
        } else if (JPushInterface.ACTION_MESSAGE_RECEIVED.equals(intent.getAction())) {
            Logger.d(TAG, "Received custom message pushed down");
             
            // Push Talk messages are push down by custom message format
            processCustomMessage(context, bundle);
         
        } else if (JPushInterface.ACTION_NOTIFICATION_RECEIVED.equals(intent.getAction())) {
            Logger.d(TAG, "Received notification pushed down");
     
            receivingNotification(context,bundle);

        } else if (JPushInterface.ACTION_NOTIFICATION_OPENED.equals(intent.getAction())) {
            Logger.d(TAG, "User clicked to open notification");
        
           openNotification(context,bundle);

        } else {
            Logger.d(TAG, "Unhandled intent - " + intent.getAction());
        }
    }
     
    private void processCustomMessage(Context context, Bundle bundle) {
        String title = bundle.getString(JPushInterface.EXTRA_TITLE);
        String message = bundle.getString(JPushInterface.EXTRA_MESSAGE);
        if (StringUtils.isEmpty(title)) {
            Logger.w(TAG, "Unexpected: empty title (friend). Give up");
            return;
        }
         
        boolean needIncreaseUnread = true;
         
        if (title.equalsIgnoreCase(Config.myName)) {
            Logger.d(TAG, "Message from myself. Give up");
            needIncreaseUnread = false;
            if (!Config.IS_TEST_MODE) {
                return;
            }
        }
         
        String channel = null;
        String extras = bundle.getString(JPushInterface.EXTRA_EXTRA);
        try {
            JSONObject extrasJson = new JSONObject(extras);
            channel = extrasJson.optString(Constants.KEY_CHANNEL);
        } catch (Exception e) {
            Logger.w(TAG, "Unexpected: extras is not a valid json", e);
        }
         
        // Send message to UI (Webview) only when UI is up
        if (!Config.isBackground) {
            Intent msgIntent = new Intent(MainActivity.MESSAGE_RECEIVED_ACTION);
            msgIntent.putExtra(Constants.KEY_MESSAGE, message);
            msgIntent.putExtra(Constants.KEY_TITLE, title);
            if (null != channel) {
                msgIntent.putExtra(Constants.KEY_CHANNEL, channel);
            }
             
            JSONObject all = new JSONObject();
            try {
                all.put(Constants.KEY_TITLE, title);
                all.put(Constants.KEY_MESSAGE, message);
                all.put(Constants.KEY_EXTRAS, new JSONObject(extras));
            } catch (JSONException e) {
            }
            msgIntent.putExtra("all", all.toString());
             
            context.sendBroadcast(msgIntent);
        }
         
        String chatting = title;
        if (!StringUtils.isEmpty(channel)) {
            chatting = channel;
        }
         
        String currentChatting = MyPreferenceManager.getString(Constants.PREF_CURRENT_CHATTING, null);
        if (chatting.equalsIgnoreCase(currentChatting)) {
            Logger.d(TAG, "Is now chatting with - " + chatting + ". Dont show notificaiton.");
            needIncreaseUnread = false;
            if (!Config.IS_TEST_MODE) {
                return;
            }
        }
         
        if (needIncreaseUnread) {
            unreadMessage(title, channel);
        }
         
        NotificationHelper.showMessageNotification(context, nm, title, message, channel);
    }
     
    // When received message, increase unread number for Recent Chat
    private void unreadMessage(final String friend, final String channel) {
        new Thread() {
            public void run() {
                String chattingFriend = null;
                if (StringUtils.isEmpty(channel)) {
                    chattingFriend = friend;
                }
                 
                Map<String, String> params = new HashMap<String, String>();
                params.put("udid", Config.udid);
                params.put("friend", chattingFriend);
                params.put("channel_name", channel);
                 
                try {
                    HttpHelper.post(Constants.PATH_UNREAD, params);
                } catch (Exception e) {
                    Logger.e(TAG, "Call pushtalk api to report unread error", e);
                }
            }
        }.start();
    }
}
```

<br />
