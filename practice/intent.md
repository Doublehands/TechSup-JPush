# Android Notification Click Jump
This article aims to introduce how to use intent, deeplink and direct app opening methods to implement click notification jump to target page when there is target address. JiGuang strongly recommends you upgrade SDK to version 4.6.0 and above, and configure intent method to implement click notification jump function.
>- When SDK < 4.6.0 version, JiGuang channel has onNotifyMessageOpened click callback, vendor channels don't have onNotifyMessageOpened click callback.
>- When SDK ≥ 4.6.0 version, Android JiGuang channel and vendor channels unified processing: no notification jump target address has onNotifyMessageOpened click callback, has notification jump target address doesn't have onNotifyMessageOpened click callback.

## Supported Versions

Rest API intent field includes intent, deeplink and direct app opening jump methods.
- SDK < 4.2.2 versions, intent field value only takes effect when using Asus channel and JiGuang channel, doesn't affect request using other vendor channels.
- SDK ≥ 4.2.2 versions, recommend filling intent field when API pushing, otherwise clicking notification may have no jump action.

## Configure Target Address Description
Configure notification jump target address refers to completing following configuration in console or API when push delivery.
### Console Configuration
When console delivery, configure any one option in "Android Click Notification Open".
![](https://img.jiguang.cn/docs/2023/jpush/practice/assets/16488113370468.jpg)

### API Usage
When API pushing, deliver intent or uri_activity, uri_action fields under notification.android.

- SDK ≥ 4.2.2 versions, only need to fill intent parameter.
- SDK < 4.2.2 versions, and configured uri_activity and uri_action jump, only need to fill uri_activity and uri_action.

| Keyword | Type | Option | Meaning | Description |
| --- | --- | --- | --- | --- |
| intent | JSON Object | Optional | Specify jump page | Use url in intent to specify target page to jump to after clicking notification bar;<li>SDK < 4.2.2 versions, this field value only takes effect for Asus channel and JiGuang self-owned channel delivery, doesn't affect request using other vendor channels.<li>SDK ≥ 4.2.2 versions, recommend filling intent field when API pushing, otherwise clicking notification may have no jump action. This field supports following three types:<br />1. Jump to target page:<br />intent:#Intent;action=action path;component=package name/Activity full name;end<br />(OPPO and FCM channels must pass "action path", other vendors must pass "Activity full name", otherwise will have corresponding vendor unable to jump problem)<br />2. Jump to deeplink address:<br />scheme://test?key1=val1&key2=val2<br />3. Application homepage: intent:#Intent;action=android.intent.action.MAIN;end (fixed to this address)<br /> |
| uri_activity | string | Optional | Specify jump page | <li>This field used to specify activity developer wants to open, value is activity node's "android:name" attribute value.<li>Adapts Huawei, Xiaomi, vivo vendor channel jump.<li>Jpush SDK≥V4.2.2, no need to fill this field anymore, only set intent field.|
| uri_action | string | Optional | Specify jump page | <li>This field used to specify activity developer wants to open, value is "activity"-"intent-filter"-"action" node's "android:name" attribute value.<li>Adapts oppo, fcm jump.<li>Jpush SDK≥V4.2.2, no need to fill this field anymore, only set intent field, but if need to be compatible with old SDK must fill this field.|


## intent Method (Recommended)
### Format Description
Fixed format: intent:#Intent;action="action path";component="package name"/"Activity component path";end
> - intenturi must start with "intent:#Intent;", end with ";end".
> - Not allowed to have multiple "action=" characters or "component=" characters.

Example:
```
intent:#Intent;action=cn.jiguang.myaction;component=cn.jiguang.jumptest/cn.jiguang.jumptest.OpenClickActivity;end
```

Carrying parameters format: intent:#Intent;action="action path";component="package name"/"Activity component path";S.key1=value1;i.key2=2;end
> - "S.": Indicates parameter value is String format.
> - "i.": Indicates parameter value is Int format.

Example:
```
intent:#Intent;action=cn.jiguang.myaction;component=cn.jiguang.jumptest/cn.jiguang.jumptest.OpenClickActivity;S.key1=value;i.key2=2;end
```

### Client Configuration
Complete following configuration in AndroidManifest.
> OPPO channel and FCM channel must configure action and category to jump.

```
<activity
    android:name="cn.jiguang.jumptest.OpenClickActivity"
    android:exported="true"
    android:launchMode="singleTask"
    android:screenOrientation="portrait">
    <intent-filter>
        <action android:name="cn.jiguang.myaction" ></action>
        <category android:name="android.intent.category.DEFAULT" />
    </intent-filter>
</activity>
```

### Server Side Usage
#### Console Usage
Enter [Message Push]-[Push Management]-[Create Push] page, select Android platform, and select "intent (recommended)" in "Android Click Notification Open", fill in intent.![](https://img.jiguang.cn/docs/2023/jpush/practice/assets/16485250671009.jpg)
#### API Usage
- SDK ≥ 4.2.2 versions, only need to fill intent parameter, parameter details refer to [API Usage](#api-usage).
- SDK < 4.2.2 versions, and configured uri_activity and uri_action jump, only need to fill uri_activity and uri_action.


```java
{
    "notification" : {
        "android" : {
             "alert" : "hello, JPush!", 
             "title" : "JPush test", 
             "intent": {
                "url": "intent:#Intent;action=cn.jiguang.myaction;component=cn.jiguang.jumptest/cn.jiguang.jumptest.OpenClickActivity;S.key1=value;i.key2=3;end"
            },
            "uri_activity": "cn.jiguang.jumptest.OpenClickActivity",//Compatible with versions below 4.2.2
            "uri_action": "cn.jiguang.jumptest.OpenClickActivity"//Compatible with versions below 4.2.2
            
        }
    }
}
```

### Client Get intent Carrying Parameters
- If need to jump to specified position on page, can deliver custom parameters when pushing, get parameters then handle business jump logic by yourself.
- SDK for intent configured parameters are all pass-through, so directly get intent jump get parameters in target Activity.

```
package cn.jiguang.jumptest;
import androidx.appcompat.app.AppCompatActivity;
import android.content.Intent;
import android.os.Bundle;
import android.util.Log;

public class MainActivity extends AppCompatActivity {
 
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        handleIntent();
    }
 
    @Override
    protected void onNewIntent(Intent intent) {
        super.onNewIntent(intent);
        handleIntent();
    }
    void handleIntent(){
        if(getIntent()!=null){
            String value1 =getIntent().getStringExtra("key1");
            int value2 =getIntent().getIntExtra("key2",0);
            Log.e("MainActivity",""+value1);
            Log.e("MainActivity",""+value2);
        }
    }
}
```

### Client Get Extras Additional Parameters
If need to jump to specified position on page, can deliver custom parameters when pushing, get parameters then handle business jump logic by yourself.
![](https://img.jiguang.cn/docs/2023/jpush/practice/assets/16445716890734.jpg)
>- When SDK < 4.6.0 version, JiGuang channel has onNotifyMessageOpened click callback, vendor channels don't have onNotifyMessageOpened click callback.
>- When SDK ≥ 4.6.0 version, Android JiGuang channel and vendor channels unified processing: no notification jump target address has onNotifyMessageOpened click callback, has notification jump target address doesn't have onNotifyMessageOpened click callback.

1.When has configured notification jump target address:
- SDK < 4.6.0 versions
  - Huawei channel uses `getIntent().getData().toString()` method to get parameters.
  - Xiaomi, vivo, OPPO, FCM, Meizu channels use `getIntent().getExtras().getString("JMessageExtra")` method to get parameters.
  - JiGuang channel gets parameters in message in callback function `onNotifyMessageOpened(Context context, NotificationMessage message)`.
- SDK ≥ 4.6.0 versions
  - Huawei channel uses `getIntent().getData().toString()` method to get parameters.
  - Xiaomi, vivo, OPPO, FCM, Meizu, Honor, JiGuang channels use `getIntent().getExtras().getString("JMessageExtra")` method to get parameters.
  
2.When hasn't configured notification jump target address:
> **Note:**
>- When REST API delivers without configuring intent parameter can go through `onNotifyMessageOpened` callback.
>- Console delivery only selects intent and doesn't fill parameters goes through `onNotifyMessageOpened` callback, rest all configured notification target address, cannot go through `onNotifyMessageOpened` callback! Details refer to [Configure Target Address Description](#configure-target-address-description).

- When SDK < 4.6.0 versions:
  - Vendor channels have no click callback, clicking cannot jump, cannot get parameters.
  - JiGuang channel gets parameters in message in callback function `onNotifyMessageOpened(Context context, NotificationMessage message)`.
- When SDK ≥ 4.6.0 versions, all channels get parameters in message in callback function `onNotifyMessageOpened(Context context, NotificationMessage message)`.

**Example as follows**
```
package com.HuananThirdPush.cn;

import android.app.Activity;
import android.os.Bundle;
import android.text.TextUtils;
import android.util.Log;
import android.widget.TextView;
import org.json.JSONException;
import org.json.JSONObject;
import cn.jpush.android.api.JPushInterface;

public class OpenClickActivity extends Activity {
    private static final String TAG = "OpenClickActivity";
    /**Notification additional field**/
    private static final String KEY_EXTRAS = "n_extras";
    private TextView mTextView;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        mTextView = new TextView(this);
        setContentView(mTextView);
        handleOpenClick();
    }

    /**
     * Handle click event, current startup configured Activity all use
     * Intent.FLAG_ACTIVITY_CLEAR_TOP | Intent.FLAG_ACTIVITY_NEW_TASK
     * method startup, only need to call this method for processing in onCreate
     */
    private void handleOpenClick() {
        Log.d(TAG, "User clicked to open notification");
        String data = null;
        
        //Get jpush information attached by Huawei platform
        if (getIntent().getData() != null) {
            data = getIntent().getData().toString();
        }

        //Get jpush information attached by fcm/oppo/xiaomi/vivo/meizu/honor platform
        if (TextUtils.isEmpty(data) && getIntent().getExtras() != null) {
            data = getIntent().getExtras().getString("JMessageExtra");
        }

        Log.w(TAG, "msg content is " + String.valueOf(data));
        if (TextUtils.isEmpty(data)) return;
        try {
            JSONObject jsonObject = new JSONObject(data);
            String extras = jsonObject.optString(KEY_EXTRAS);
            StringBuilder sb = new StringBuilder();
            sb.append("extras:");
            sb.append(String.valueOf(extras));
            sb.append("\n");
            mTextView.setText(sb.toString());

    }
}
```

## deeplink Method
### Format Description

**Fixed format:**

- scheme://
- scheme://host
- scheme://host/path

**Carrying parameters format:**<br/>
scheme://host/path?key1=val1&key2=val2


### Client Configuration

Complete following configuration in AndroidManifest.
>- action, category must be configured according to following example.
>- data's scheme must be configured, other parameters optional.

```

<activity android:name=".DeeplinkTestActivity">
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data
            android:scheme="jiguang"
            android:host="deeptest"
            android:path="/index"/>
    </intent-filter>
</activity>
```

### Server Side Usage
#### Console Usage
Enter [Message Push]-[Push Management]-[Create Push] page, select Android platform, and select "DeepLink" in "Android Click Notification Open", fill in DeepLink.
![](https://img.jiguang.cn/docs/2023/jpush/practice/assets/16485222606733.jpg)


#### API Usage
- SDK ≥ 4.2.2 versions, only need to fill intent parameter, parameter details refer to [API Usage](#api-usage).
- SDK < 4.2.2 versions, and configured uri_activity and uri_action jump, only need to fill uri_activity and uri_action.

```java
{
    "notification" : {
        "android" : {
             "alert" : "hello, JPush!", 
             "title" : "JPush test", 
             "intent": {
                "url": "jiguang://deeptest/index?key1=val1&key2=val2"
            },
            "uri_activity": "cn.jiguang.jumptest.DeeplinkTestActivity",//Compatible with versions below 4.2.2
            "uri_action": "cn.jiguang.jumptest.DeeplinkTestActivity"//Compatible with versions below 4.2.2
            
        }
    }
}
```

## Open Application Method
### API Usage
#### Console Usage
Enter [Message Push]-[Push Management]-[Create Push] page, select Android platform, and select "Open Application" in "Android Click Notification Open".
![](https://img.jiguang.cn/docs/2023/jpush/practice/assets/16485235187263.jpg)

#### API Usage
- SDK ≥ 4.2.2 versions, only need to fill intent parameter, parameter details refer to [API Usage](#api-usage).
- SDK < 4.2.2 versions, and configured uri_activity and uri_action jump, only need to fill uri_activity and uri_action.

```java
{
    "notification": {
        "android": {
            "alert": "hello, JPush!",
            "title": "JPush test",
            "intent": {
                "url": "intent:#Intent;action=android.intent.action.MAIN;end"
            },
            "uri_activity": "cn.jiguang.jumptest.MainActivity", //Compatible with versions below 4.2.2
            "uri_action": "cn.jiguang.jumptest.MainActivity" //Compatible with versions below 4.2.2
        }
    }
}
```
