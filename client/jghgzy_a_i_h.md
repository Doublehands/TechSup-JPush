# Compliance Guide


## Upgrade to Latest SDK Version
Please ensure you have upgraded JiGuang Push SDK to the [latest version](https://docs.jiguang.cn/jpush/resources) that meets regulatory new requirements.<br/><br/>

## Configuration Instructions for SDK Extended Business Functions
**Integration Instructions**: JiGuang Push SDK includes basic business functions and extended business functions.<br/>
Basic Functions: Empower developers with message and notification push capabilities, enabling message push to your end users.</br>
Extended Functions: To enhance developer service experience, we provide user segmentation push, geofence push, app self-start, link regulator, user insights, and app active duration statistics functions.</br>


<div class="table-d" align="center" >
	<table border="1" width = "100%">
		<tr bgcolor="#D3D3D3">
      <th style="text-align:center;">Function Category</th>
      <th style="text-align:center;">Business Function</th>
      <th>Function Introduction</th>
      <th>Related Personal Information and Processing Purpose</th>
      <th>Configuration Method</th>
    </tr>
    <tr style="text-align:center;">
      <td style="text-align:center;">Basic Function</td>
      <td style="text-align:center;">Message Push</td>
      <td style="text-align:left;">Empower developers with message and notification push capabilities, enabling message push to your end users</td>
      <td style="text-align:left;">Necessary Information:<br/>
      Device identifiers (including Android ID, GAID, OAID, UAID, IDFA, AAID, Boot ID): Used to generate desensitized end user device uniqueness identifier to ensure accurate message push;<br/>
      Device hardware information (including device model, device screen resolution, device hardware manufacturer, device product name, device storage space), operating system information (including operating system version, system name, system language): Used to ensure service compatibility on different devices, ensuring accurate message delivery;<br/>
      Network information (including network type, carrier information, IP address, DHCP, WIFI status information): Used to determine SDK and server network connection status, ensuring service stability and continuity;<br/>
      Push information log: Used for you to query push service records, understand push information delivery situation.<br/>
      Optional Information:<br/>
      Device identifiers (including IMEI, MAC, IMSI): Used to supplement generation of end user device unique identifier, improve unique device identifier accuracy, thereby improving push precision and arrival rate;<br/>
      Network information (including SSID, BSSID, WiFi list information, base station information, SIM card status): Used to determine fuzzy location information, select nearby push service nodes to provide push service, improve push arrival rate.<br/>
      </td>
      <td style="text-align:left;">Basic business, optional personal information configuration see "SDK Optional Personal Information Configuration Instructions"</td>
    </tr>
    <tr style="text-align:center;">
      <td style="text-align:center;" rowspan="6">Extended Functions</td>
      <td style="text-align:center;">User Segmentation Push</td>
      <td style="text-align:left;">Helps you insight into your end users' interest preferences, achieve user segmentation push, reduce useless push content disturbance to users, further improve user experience.</td>
      <td style="text-align:left;">Software list information (including software list and software running list information), location related information, bluetooth information (including bluetooth mac, bluetooth name, bluetooth type): Helps you insight into your end users' interest preferences, achieve user segmentation push function.</td>
      <td style="text-align:left;">
      Android:<br/>
      Enable:
      JPushInterface.setSmartPushEnable(context, true); <br/>
      Disable:
      JPushInterface.setSmartPushEnable(context, false);<br/>
      Default enabled
      <br/>
      iOS:<br/>
      Enable/Disable configuration example: [JPUSHService setSmartPushEnable:YES]; // NO disable YES enable
      <br/>
      Default enabled<br/>
      Harmony:<br/>
      Enable:
      JPushInterface.setSmartPushEnable(context,true);<br/>
      Disable:
      JPushInterface.setSmartPushEnable(context, false);<br/>
      Default enabled<br/>
      </td>
    </tr>
    <tr style="text-align:center;">
      <td style="text-align:center;">Geofence Push</td>
      <td style="text-align:left;">Provides refined push for offline scenarios based on location information</td>
      <td style="text-align:left;">Location related information, bluetooth information (including bluetooth MAC, bluetooth name, bluetooth type): Used for geofence push function.</td>
      <td style="text-align:left;">
      Android:<br/>
      Enable:
      JPushInterface.setGeofenceEnable(context ,true); <br/>
      Disable:
      JPushInterface.setGeofenceEnable(context ,false);<br/>
      Default enabled
      <br/>
      iOS:<br/>
      Enable/Disable configuration example: JPushCollectControl *control = [[JPushCollectControl alloc] init];control.gps = NO; // NO disable YES enable[JPUSHService setCollectControl:control];
      <br/>
      Default enabled<br/>
      Harmony does not support this function
      </td>
    </tr>
    <tr style="text-align:center;">
      <td style="text-align:center;">App Self-start</td>
      <td style="text-align:left;">This interface allows developers to control whether to allow SDK self-start. SDK self-start is mainly used to optimize SDK long connection, improve push arrival rate and app activity.</td>
      <td style="text-align:left;"> Software list information (including software list and software running list information): Optimize SDK long connection stability, improve push arrival rate and app activity.</td>
      <td style="text-align:left;">
      Android:<br/>
      Enable:
      JCollectionAuth.enableAutoWakeup(context, true);  <br/>
      Disable:
      JCollectionAuth.enableAutoWakeup(context, false);
      <br/>
      Default enabled<br/>
      iOS, Harmony do not support this function
      </td>
    </tr>
    <tr style="text-align:center;">
      <td style="text-align:center;">Link Regulator</td>
      <td style="text-align:left;">In reasonable application scenarios of shared push links, can enable associated start function, saving power and data for users. After disabling, will lead to increased power and data consumption while message arrival rate also decreases.</td>
      <td style="text-align:left;">Software list information (including software list and software running list information): When multiple APP push links are simultaneously active on one device, we adopt link merging technology, randomly merging into one link, to achieve power and data saving for users.</td>
      <td style="text-align:left;">
      Android:<br/>
      Enable:
      JPushInterface.setLinkMergeEnable(context, true);  <br/>
      Disable:
      JPushInterface.setLinkMergeEnable(context, false);
      <br/>
      Default enabled<br/>
      iOS, Harmony do not support this function
      </td>
    </tr>
    <tr style="text-align:center;">
      <td style="text-align:center;">User Insights</td>
      <td style="text-align:left;">Helps you insight into APP end users' interest preferences and geographic distribution and other user profiles, providing you with precise user profiling and offline behavior analysis services, supporting device analysis function.</td>
      <td style="text-align:left;">Software list information (including software list and software running list information), location related information, bluetooth information (including bluetooth MAC, bluetooth name, bluetooth type): Helps you insight into APP end users' interest preferences and regional distribution information, achieve user profiling insights.</td>
      <td style="text-align:left;">
      Android:<br/>
      Enable:
      JPushInterface.setDataInsightsEnable(context ,true);  <br/>
      Disable:
      JPushInterface.setDataInsightsEnable(context ,false);
      <br/>
      Default enabled<br/><br/>
      Harmony:<br/>
      Enable:
      JPushInterface.setDataInsightsEnable(context ,true); <br/>
      Disable:
      JPushInterface.setDataInsightsEnable(context ,false);<br/>
      Default enabled<br/><br/>
      iOS can contact technical support to resolve
      </td>
    </tr>
    <tr style="text-align:center;">
      <td style="text-align:center;">App Active Duration Statistics</td>
      <td style="text-align:left;">To help developers better analyze push effects and user behavior, further optimize your push strategy, improve user engagement and conversion rate.</td>
      <td style="text-align:left;">Active duration data of app switching to background and foreground after receiving push.</td>
      <td style="text-align:left;">
      Android:<br/>
      Enable:
      JCollectionAuth.enableAppTerminate(this, true);  <br/>
      Disable:
      JCollectionAuth.enableAppTerminate(this, false);
      <br/>
      Harmony:<br/>
      Enable:
      JPushInterface.setDataInsightsEnable(context ,true);<br/>
      Disable:
      JPushInterface.setDataInsightsEnable(context ,false);<br/>
      Default enabled<br/><br/>
      iOS does not support this function
      </td>
    </tr>

  </table>
</div>

<br/>

## SDK Optional Personal Information Configuration Instructions
**Integration Instructions**: For control of optional personal information collected by JiGuang Push SDK, developers can configure through SDK optional personal information configuration examples. **If you disable optional information collection, will seriously affect your use of some functions of JiGuang Push SDK implementation and effect, but will not affect push basic function implementation**, please developers configure reasonably according to actual business needs.</br>


## SDK Optional Personal Information Configuration Examples


<div class="table-d" align="center" >
	<table border="1" width = "100%">
		<tr  bgcolor="#D3D3D3" >
      <th colspan="3" style="text-align:center;">Personal Information Configuration Instructions</th>
    </tr>
    <tr style="text-align:center;">
      <td>Personal Information Type</td>
      <td>Personal Information Collection Purpose</td>
      <td>Configuration Method</td>
    </tr>
    <tr>
      <td style="text-align:center;">Device Information (IMEI)</td>
      <td>Used to generate desensitized end user device identifier, send push messages to device.</td>
      <td>
      Android:<br/>
      Enable/Disable configuration example: <br/>
      JPushCollectControl.Builder builder=new JPushCollectControl.Builder(); <br/>
      builder.imei(boolean enable); <br/>
      JPushInterface.setCollectControl(Context context, builder.build()); <br/>
      Parameters: <br/>  context: App Context, enable: Whether to allow imei acquisition, true: allow; false: not allow; default is true <br/><br/>
      iOS, Harmony do not collect <br/>
      </td>
    </tr>
    <tr>
      <td style="text-align:center;">Device Information (MAC)</td>
      <td>Used to generate desensitized end user device identifier, send push messages to device.</td>
      <td>
      Android:<br/>
      Enable/Disable configuration example: <br/>
      JPushCollectControl.Builder builder=new JPushCollectControl.Builder(); <br/>
      builder.mac(boolean enable); <br/>
      JPushInterface.setCollectControl(Context context, builder.build()); <br/>
      Parameters: <br/>  context: App Context,  enable: Whether to allow mac acquisition, true: allow; false: not allow; default is true <br/><br/>
      iOS, Harmony do not collect <br/>
      </td>
    </tr>
    <tr>
      <td style="text-align:center;">Device Information (IMSI)</td>
      <td>Used to generate desensitized end user device identifier, send push messages to device.</td>
      <td>
      Android:<br/>
      Enable/Disable configuration example: <br/>
      JPushCollectControl.Builder builder=new JPushCollectControl.Builder(); <br/>
      builder.imsi(boolean enable); <br/>
      JPushInterface.setCollectControl(Context context, builder.build()); <br/>
      Parameters: <br/> context: App Context,  enable: Whether to allow imsi acquisition, true: allow; false: not allow; default is true <br/><br/>
      iOS, Harmony do not collect <br/>
      </td>
    </tr>
    <tr>
      <td style="text-align:center;">Network Information (SSID)</td>
      <td>Used to determine fuzzy location information, select nearby push service nodes to provide push service, improve push arrival rate.</td>
      <td>
      Android:<br/>
      Enable/Disable configuration example:<br/>
      JPushCollectControl.Builder builder=new JPushCollectControl.Builder();<br/>
      builder.ssid(boolean enable);<br/>
      JPushInterface.setCollectControl(Context context, builder.build());<br/>
      Parameters:<br/> context: App Context,  enable: Whether to allow ssid acquisition, true: allow; false: not allow; default is true <br/> <br/>
      iOS:<br/>
      Enable/Disable configuration example:<br/>
      JPushCollectControl *control = [[JPushCollectControl alloc] init];<br/>
      control.ssid = NO; // NO disable YES enable<br/>
      [JPUSHService setCollectControl:control];<br/><br/>
      Harmony does not collect <br/>
      </td>
    </tr>
    <tr>
      <td style="text-align:center;">Network Information (BSSID)</td>
      <td>Used to determine fuzzy location information, select nearby push service nodes to provide push service, improve push arrival rate.</td>
      <td>
      Android:<br/>
      Enable/Disable configuration example:<br/>
      JPushCollectControl.Builder builder=new JPushCollectControl.Builder();<br/>
      builder.bssid(boolean enable);<br/>
      JPushInterface.setCollectControl(Context context, builder.build());<br/>
      Parameters: <br/> context: App Context,  enable: Whether to allow bssid acquisition, true: allow; false: not allow; default is true <br/><br/>
      iOS:<br/>
      Enable/Disable configuration example:<br/>
      JPushCollectControl *control = [[JPushCollectControl alloc] init];<br/>
      control.bssid = NO; // NO disable YES enable<br/>
      [JPUSHService setCollectControl:control];<br/><br/>
      Harmony does not collect <br/>
      </td>
    </tr>
    <tr>
      <td style="text-align:center;">WIFI List Information</td>
      <td>Used to determine fuzzy location information, select nearby push service nodes to provide push service, improve push arrival rate.</td>
      <td>
      Android:<br/>
      Enable/Disable configuration example:<br/>
      JPushCollectControl.Builder builder=new JPushCollectControl.Builder();<br/>
      builder.wifi(boolean enable);<br/>
      JPushInterface.setCollectControl(Context context, builder.build());<br/>
      Parameters: <br/> context: App Context,  enable: Whether to allow wifi list information acquisition, true: allow; false: not allow; default is true <br/><br/>
      Harmony:<br/>
      Enable:<br/>
      JCollectControl.setListWifi(this.context.getApplicationContext(),true)<br/>
      Disable:<br/>
      JCollectControl.setListWifi(this.context.getApplicationContext(),false)<br/><br/>
      iOS does not collect <br/>
      </td>
    </tr>
    <tr>
      <td style="text-align:center;">Base Station Information, SIM Card Status</td>
      <td>Used to determine fuzzy location information, select nearby push service nodes to provide push service, improve push arrival rate.</td>
      <td>
      Android:<br/>
      Enable/Disable configuration example:<br/>
      JPushCollectControl.Builder builder=new JPushCollectControl.Builder();<br/>
      builder.cell(boolean enable);<br/>
      JPushInterface.setCollectControl(Context context, builder.build());<br/>
      Parameters: <br/> context: App Context,  enable: Whether to allow base station information acquisition, true: allow; false: not allow; default is true <br/><br/>
      iOS:<br/>
      Enable/Disable configuration example:<br/>
      JPushCollectControl *control = [[JPushCollectControl alloc] init];<br/>
      control.cell = NO; // NO disable YES enable<br/>
      [JPUSHService setCollectControl:control];<br/><br/>
      Harmony does not collect <br/>
      </td>
    </tr>
    <tr>
      <td style="text-align:center;">Location Related Information</td>
      <td>Based on location information achieve user segmentation push, geofence, user insights function.</td>
      <td>Refer to "SDK Extended Business Functions Configuration Instructions" for configuration implementation</td>
    </tr>
    <tr>
      <td style="text-align:center;">Software List Information</td>
      <td>Used for user segmentation push, app self-start and link regulator functions.</td>
      <td>Refer to "SDK Extended Business Functions Configuration Instructions" for configuration implementation<br/>Harmony does not collect this information</td>
    </tr>
    <tr>
      <td style="text-align:center;">Bluetooth Information (including bluetooth mac, bluetooth name, bluetooth type)</td>
      <td>Based on location information achieve user segmentation push, user insights function.</td>
      <td>Refer to "SDK Extended Business Functions Configuration Instructions" for configuration implementation</td>
    </tr>
  </table>
</div>


## SDK Personal Information Collection Frequency, Precision Instructions
**Integration Instructions**: We will collect user personal information according to minimum necessity for business function implementation. Regarding collection frequency, JiGuang Push SDK data collection is only triggered when APP calls related functions, regarding frequency APP developers cannot configure themselves, so we do not provide configurable methods and examples for frequency externally; Regarding collection precision, mainly involves location related functions, mainly controlled through permissions, JiGuang Push SDK through optional permissions allows APP to control whether to apply for precise geographic location permission or coarse geographic location permission. If you need to configure location permissions, can refer to following "**SDK Application System Permissions Instructions**" for configuration.
<br/><br/>

## SDK Application System Permissions Instructions
**Integration Instructions**: For optional system permissions applied by JiGuang Push SDK, you can refer to content in following table, understand in detail relationship between related permissions and various business functions and their application timing, as not applying related permissions will affect corresponding functions, you can configure reasonably according to actual business needs.<br/>

<div class="table-d" align="center" >
	<table border="1" width = "100%">
		<tr  bgcolor="#D3D3D3" >
      <th colspan="4" style="text-align:center;">Android Operating System Application Permission List</th>
    </tr>
    <tr style="text-align:center;">
      <td>Permission</td>
      <td>Optional or Not</td>
      <td>Purpose</td>
      <td>Application Timing</td>
    </tr>
    <tr>
      <td>INTERNET</td>
      <td style="text-align:center;">Required</td>
      <td>Network permission. Used to communicate with server to provide information push service.</td>
      <td>Read when enabling business function</td>
    </tr>
    <tr>
      <td>ACCESS_NETWORK_STATE</td>
      <td style="text-align:center;">Required</td>
      <td>Permission to view network status. Used to reconnect SDK after network disconnection.</td>
      <td>Read when enabling business function</td>
    </tr>
    <tr>
      <td>POST_NOTIFICATIONS</td>
      <td style="text-align:center;">Required</td>
      <td>Used to adapt application pop-up notifications on Android 13 and above devices.</td>
      <td>Used when message push</td>
    </tr>
    <tr>
      <td>JPUSH_MESSAGE</td>
      <td style="text-align:center;">Required</td>
      <td>JPush custom permission, used for sending and receiving broadcast permission verification.</td>
      <td>Read when enabling business function</td>
    </tr>
    <tr>
      <td>ACCESS_COARSE_LOCATION</td>
      <td style="text-align:center;">Optional</td>
      <td>Allows app to obtain coarse location. Used to implement geofence function in push scenarios.</td>
      <td>Used when geofence push</td>
    </tr>
    <tr>
      <td>ACCESS_FINE_LOCATION</td>
      <td style="text-align:center;">Optional</td>
      <td>Allows app to obtain precise location. Used to implement geofence, user segmentation push, user insights functions in push scenarios.</td>
      <td>Used when geofence push</td>
    </tr>
    <tr>
      <td>ACCESS_BACKGROUND_LOCATION</td>
      <td style="text-align:center;">Optional</td>
      <td>Android 10 and above device adaptation for app background location permission. Used to implement geofence, user segmentation push, user insights functions in push scenarios.</td>
      <td>Used when geofence push</td>
    </tr>
    <tr>
      <td>READ_PHONE_STATE</td>
      <td style="text-align:center;">Optional</td>
      <td>Get phone status parameters, assist in generating JiGuang unique device identifier.</td>
      <td>Read when enabling business function</td>
    </tr>
    <tr>
      <td>QUERY_ALL_PACKAGES</td>
      <td style="text-align:center;">Optional</td>
      <td>Android10 and above device adaptation, deeplink notification jump, determine if target application is installed.</td>
      <td>Used when segmentation push</td>
    </tr>
    <tr>
      <td>ACCESS_WIFI_STATE</td>
      <td style="text-align:center;">Optional</td>
      <td>Allows program to access wifi network status information, implement information push service.</td>
      <td>Read when enabling business function</td>
    </tr>
    <tr>
      <td>WRITE_EXTERNAL_STORAGE</td>
      <td style="text-align:center;">Optional</td>
      <td>Used to avoid generating multiple push target IDs (JiGuang RID) for same user, avoid repeatedly pushing to same user, save push cost.</td>
      <td>Read when enabling business function</td>
    </tr>
    <tr>
      <td>READ_EXTERNAL_STORAGE</td>
      <td style="text-align:center;">Optional</td>
      <td>Used to avoid generating multiple push target IDs (JiGuang RID) for same user, avoid repeatedly pushing to same user, save push cost.</td>
      <td>Read when enabling business function</td>
    </tr>
    <tr>
      <td>BLUETOOTH</td>
      <td style="text-align:center;">Optional</td>
      <td>Collect bluetooth information, used to implement geofence, user segmentation push, user insights functions in push scenarios.</td>
      <td>Read when enabling geofence, user segmentation push, user insights functions, and user authorizes bluetooth permission</td>
    </tr>
    <tr>
      <td>BLUETOOTH_ADMIN</td>
      <td style="text-align:center;">Optional</td>
      <td>Collect bluetooth information, used to implement geofence, user segmentation push, user insights functions in push scenarios.</td>
      <td>Read when enabling geofence, user segmentation push, user insights functions, and user authorizes bluetooth permission</td>
    </tr>
		<tr bgcolor="#D3D3D3" >
      <th colspan="4" style="text-align:center;">iOS Operating System Application Permission List</th>
    </tr>
    <tr style="text-align:center;">
      <td>Permission</td>
      <td>Optional or Not</td>
      <td>Purpose</td>
      <td>Application Timing</td>
    </tr>
    <tr>
      <td>Network Access Permission</td>
      <td style="text-align:center;">Required</td>
      <td>Allows SDK to connect to network and report data, most basic permission to implement SDK business functions.</td>
      <td>Read when enabling business function (system will automatically pop up dialog to apply when there is network business, no code application needed).</td>
    </tr>
    <tr>
      <td>Location Permission</td>
      <td style="text-align:center;">Optional</td>
      <td>Used to implement geofence function in push scenarios.</td>
      <td>Used when geofence push.</td>
    </tr>
    <tr>
      <td>IDFA</td>
      <td style="text-align:center;">Optional</td>
      <td>idfa package usage, used to obtain device unique identifier.</td>
      <td>Read when enabling business function.</td>
    </tr>
		<tr bgcolor="#D3D3D3" >
      <th colspan="4" style="text-align:center;">Harmony Operating System Application Permission List</th>
    </tr>
    <tr style="text-align:center;">
      <td>Permission</td>
      <td>Optional or Not</td>
      <td>Purpose</td>
      <td>Application Timing</td>
    </tr>
    <tr>
      <td>INTERNET</td>
      <td style="text-align:center;">Required</td>
      <td>Network permission. Used to communicate with server to provide information push service.</td>
      <td>Read when enabling business function</td>
    </tr>
    <tr>
      <td>GET_WIFI_INFO</td>
      <td style="text-align:center;">Required</td>
      <td>View WIFI connection status. Used to reconnect SDK after network disconnection.</td>
      <td>Read when enabling business function</td>
    </tr>
    <tr>
      <td>GET_NETWORK_INFO</td>
      <td style="text-align:center;">Required</td>
      <td>View network connection status. Used to implement information push service.</td>
      <td>Read when enabling business function</td>
    </tr>
    <tr>
      <td>APP_TRACKING_CONSENT</td>
      <td style="text-align:center;">Required</td>
      <td>Used to generate desensitized end user device uniqueness identifier to ensure accurate message push.</td>
      <td>Read when enabling business function</td>
    </tr>
    <tr>
      <td>APPROXIMATELY_LOCATION</td>
      <td style="text-align:center;">Optional</td>
      <td>Allows app to obtain precise location. Used to implement segmentation push, user insights functions.</td>
      <td>Read when enabling business function</td>
    </tr>
    <tr>
      <td>LOCATION</td>
      <td style="text-align:center;">Optional</td>
      <td>Allows app to obtain coarse location. Used to implement segmentation push, user insights functions.</td>
      <td>Read when enabling business function</td>
    </tr>
    <tr>
      <td>ACCESS_BLUETOOTH</td>
      <td style="text-align:center;">Optional</td>
      <td>Allows app to obtain bluetooth information. Used to implement segmentation push, user insights functions.</td>
      <td>Read when enabling user segmentation push, user insights functions, and user authorizes bluetooth permission</td>
    </tr>
  </table>
</div>

### SDK Permission Control

### Android Required Permissions

- Following are required permissions, must configure following permissions to meet basic push function capability

```xml
<!-- JPush custom permission, used for sending and receiving broadcast permission verification (Required)-->
<permission
    android:name="${applicationId}.permission.JPUSH_MESSAGE"
    android:protectionLevel="signature" />
<uses-permission android:name="${applicationId}.permission.JPUSH_MESSAGE" />

<!-- Network permission (Required)-->
<uses-permission android:name="android.permission.INTERNET" />
<!-- View network status, sdk reconnection mechanism etc need to use-->
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<!-- Adapt Android 13, app pop-up notification required permission-->
 <uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>
```

### Android Optional Permissions

- If you need to access geofence business, user segmentation, user insights, recommend integrating following permissions (optional)

```xml
<!--Allows app to obtain coarse location-->
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<!--Allows app to obtain precise location-->
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<!-- Android Q adaptation app background location permission -->
<uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" /> 
<!--Bluetooth related permissions-->
<uses-permission android:name="android.permission.BLUETOOTH" />
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
```

- If you need corresponding device notification related capabilities, recommend integrating following permissions (optional)

```xml
<!-- Huawei badge permission -->
<uses-permission android:name="com.huawei.android.launcher.permission.CHANGE_BADGE" />
<!-- VIVO badge permission -->
<uses-permission android:name="com.vivo.notification.permission.BADGE_ICON" />
<!--Vibrator permission, JPUSH supports notification vibration function, Xiaomi push required-->
<uses-permission android:name="android.permission.VIBRATE" />
<!--honor badge-->
<uses-permission android:name="com.hihonor.android.launcher.permission.CHANGE_BADGE" />
```

- Used to generate accurate push target ID (JiGuang RID), ensure precise message push delivery, reasonably allocate vendor push channels to improve message arrival rate (optional)

```xml
<!-- Get phone status parameters, assist in generating JiGuang unique ID -->
<uses-permission android:name="android.permission.READ_PHONE_STATE" />
<!-- AndroidR adaptation, deeplink notification jump, determine if target application is installed -->
<uses-permission android:name="android.permission.QUERY_ALL_PACKAGES" />
<!-- Allows program to access wifi network status information -->
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
  <!-- Allows program to read and write to external storage -->
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
  <!-- Allows program to read from external storage -->
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
```
<br/>

### iOS Required Permissions

- Following are required permissions, must configure following permissions to meet basic push function capability

```
JPUSHRegisterEntity * entity = [[JPUSHRegisterEntity alloc] init];
entity.types = JPAuthorizationOptionAlert|JPAuthorizationOptionBadge|JPAuthorizationOptionSound;
[JPUSHService registerForRemoteNotificationConfig:entity delegate:self];
```

### iOS Optional Permissions

- If you need to access geofence, user insights, user segmentation push business, recommend integrating following permissions (optional)  

```
NSLocationWhenInUseUsageDescription  //Access location information
NSLocationAlwaysAndWhenInUseUsageDescription  //Access location information
NSUserTrackingUsageDescription  //idfa package usage
```
<br/>


### Harmony Required Permissions

- Following are required permissions, must configure following permissions to meet basic push function capability

```
"requestPermissions": [
  {
    //Network permission
    "name": "ohos.permission.INTERNET"
  },
  {
    //Get WIFI connection status permission
    "name": "ohos.permission.GET_WIFI_INFO"
  },
  {
    //Get network status permission
    "name": "ohos.permission.GET_NETWORK_INFO"
  },
  {
    //Get OAID
    "name": "ohos.permission.APP_TRACKING_CONSENT"
  }
]

```

### Harmony Optional Permissions

- Following are optional permissions, if you need to use user segmentation, user insights business, recommend configuring following permissions (optional)

```
"requestPermissions": [
  {
    //Get coarse location information permission
    "name": "ohos.permission.APPROXIMATELY_LOCATION"
  },
  {
    //Get location information permission
    "name": "ohos.permission.LOCATION"
  },
  {
    //Bluetooth information permission
    "name":"ohos.permission.ACCESS_BLUETOOTH"
  }
]

```
<br/>



## SDK Privacy Policy Disclosure Requirements and Examples
**Integration Instructions**: After developers integrate JiGuang Push SDK in APP, normal operation of JiGuang Push SDK will collect necessary end user information for information push. Please developers according to actual situation of integrating JiGuang Push SDK, in your APP's privacy policy, disclose JiGuang Push SDK name, company name, personal information processing types and purposes, collection methods, privacy policy link and other content. **Suggestion: Confirm JiGuang Push SDK version and function modules you access, determine data content that interacts with JiGuang Push SDK from privacy policy and compliance guidelines; In your APP's privacy policy, disclose relevant information of JiGuang Push SDK to public in text or list format.**<br/>
<br/>

**Disclosure Example (For reference only, please use actual cooperation situation as standard)**:<br/>
**SDK Name**: JiGuang Push SDK <br>
**Third-party Entity**: Shenzhen Hexun Huagu Information Technology Co., Ltd.<br>
**Cooperation Purpose**: Provide information push service for APP users<br>
**Personal Information Processing Types and Purposes**: Device identifiers (including Android ID, GAID, OAID, UAID, IDFA, AAID, Boot ID), device hardware information (including device model, device screen resolution, device hardware manufacturer, device product name, device storage space), operating system information (including operating system version, system name, system language), network information (including network type, carrier information, IP address, DHCP, WIFI status information), push information log: Necessary personal information, used in push service basic business function scenarios to generate desensitized end user device uniqueness identifier, ensure service compatibility on different devices and accurate identification, also understand push information delivery situation. Device identifiers (including IMEI, MAC, IMSI): Optional personal information, used in push service basic business function scenarios to supplement generation of end user device unique identifier, improve unique device identifier accuracy, thereby improving push precision and arrival rate; Network information (including SSID, BSSID, WIFI list information, base station information, SIM card status): Optional personal information, used in push service basic business function scenarios to determine fuzzy location information, select nearby push service nodes to provide push service, improve push arrival rate. **Location related information**, bluetooth information (including bluetooth MAC, bluetooth name, bluetooth type): Personal information necessary for geofence, user segmentation push, user insights extended functions, used to provide refined push for offline scenarios, recommend push content more suitable for your needs based on location information; Software list information (including software list and software running list information): Personal information necessary for user segmentation, app self-start, link regulator, user insights extended functions: Helps you insight into your end users' interest preferences, helps you provide more suitable push content for users, also optimize SDK long connection stability, improve push arrival rate and app activity and achieve power and data saving for users through link merging.<br>
**Data Processing Method**: Through de-identification, encrypted transmission and other security methods<br>
**JiGuang Privacy Policy Link**: 《[AURORA JiGuang Privacy Policy](https://www.jiguang.cn/license/privacy)》<br>
**Official Website Link**: https://www.jiguang.cn/ <br>
<br/>

## End User Consent Method Instructions and Examples
**Integration Instructions**: When APP runs for first time should have privacy popup, privacy popup should publicize simplified privacy policy content and attach complete privacy policy link, and clearly prompt end users to read and choose whether to agree to privacy policy; Privacy popup should provide agree button and refuse to agree button, and be actively chosen by end users. **If involving sensitive personal information, should obtain your end users' separate authorization consent, you can implement end users' authorization through separate popup form, and display sensitive personal information through bold font or other prominent identification in your《Privacy Policy》**.<br/>
<br/>
Privacy policy authorization popup example:<br/>
<img src="https://img.jiguang.cn/docs/2023/jad/assets/jadjghgzy001.png" style="width:30%;height:50%;" alt="">

<br/>
Sensitive personal information authorization popup example:<br/>
<img src="https://img.jiguang.cn/docs/2023/jad/assets/jadjghgzy002.png" style="width:30%;height:auto;" alt="">

<br/>

**Sensitive Personal Information Privacy Policy Disclosure Example**: "**Location Related Information**: Used to provide geofence push and user segmentation push functions."
<br/><br/>

## End User Exercise Rights Instructions
**Integration Instructions**: After developers integrate JiGuang Push SDK in their APP, normal operation of JiGuang Push SDK will collect necessary end user information for information push or extended function purposes. Developers should provide paths or functions for end users to exercise personal information subject rights according to relevant laws and regulations, when JiGuang Push SDK cooperation is needed, please contact JiGuang company in time, we will coordinate with developers to properly resolve end users' demands.
<br/><br/>

## SDK Business Function Calling Timing
**Integration Instructions**: Please ensure to call JiGuang Push SDK business functions only after users agree to your APP's privacy policy. Before users agree to privacy policy, avoid dynamically applying for sensitive device permissions involving user personal information; Before users agree to privacy policy, you should avoid privately collecting and reporting personal information.

### SDK Push Business Function Enablement
* Push business function interface call: Ensure when APP first starts, only call push business function interface after users read your《Privacy Policy》and obtain user authorization: Android: JPushInterface.init(); iOS: [JPUSHService setupWithOption:appKey:channel:apsForProduction:]; Harmony: JPushInterface.init(), at this time SDK will register, and generate JiGuang push unique identifier (RID) and collect personal information necessary for business functions (according to information that each system function must collect and developers self-configure can collect) and report.
* If users do not authorize or do not agree to your《Privacy Policy》, cannot call push business function interface.
* Once APP does not obtain《Privacy Policy》user authorization, for subsequent APP cold starts, developers should ensure not to call any other JiGuang push service interfaces before calling push business function interface.

### Compliance Authorization Related Interface Calling
- Before users agree to privacy terms:
  - If users have not agreed to privacy terms, must call JCollectionAuth.setAuth(context, false), to inform SDK not to enable push business functions.
  - (**JCore 5.0.4 and above versions no longer force require calling setAuth(context, false), but still need to ensure not to call any SDK interfaces before user consent.**)
  - Do not call any interfaces of JiGuang SDK. Including JPushInterface, JCoreInterface, JCollectionAuth and vendor related interfaces, for example: JPluginPlatformInterface. And Huawei cannot configure `<meta-data android:name="push_kit_auto_init_enabled" android:value="true"/>`.
- After users agree to privacy terms:
  - If users have agreed to privacy terms, or users triggered agree operation, must call JCollectionAuth.setAuth(context, true), to enable push business functions.
  - If never called setAuth(context, false) (for example in JCore 5.0.4 and later versions did not explicitly set false), no need to additionally call setAuth(context, true), SDK will automatically process authorization status.

Code sample as follows:
```java

// Adjustment point one: Add setAuth call before calling enable push business function code
boolean isPrivacyReady; // app assigns value according to whether has popped up to obtain privacy authorization
if(!isPrivacyReady){
  // JCore versions before 5.0.4 need to explicitly set false
  if (JCoreInterface.getJCoreSDKVersionInt() < 504) { // Version 5.0.4 corresponds to 504
    JCollectionAuth.setAuth(context, false);
  }
  
  // All versions should not initialize SDK when not authorized
  return;
}

JPushInterface.init();
  
// Adjustment point two: Call after App user agrees to privacy policy authorization and developer determines to enable push service
// JCore 5.0.4+ will automatically process authorization status, can not need to explicitly set true
JCollectionAuth.setAuth(context, true);

```


## Third-party Privacy Policy Disclosure Reference
If through JiGuang Push SDK (Android version) also integrated vendor channels, please add privacy policy instructions for vendor channels in《Privacy Policy》, content as follows:<br /><br />

**Xiaomi Push SDK**<br />
Involved personal information types:<br />
Android: App information (app package name, version number and running status), push message content, device related information (device manufacturer, device model, device memory, operating system version, Xiaomi push SDK version, device location (country or region), SIM card carrier name, current network type, WiFi status), notification bar settings information<br />
iOS: IDFV, app package name, version number, push message content, device related information (device model, operating system version, Xiaomi push SDK version), notification bar settings information<br />
Usage purpose: Push message<br />
Usage scenario: Used when pushing messages on Xiaomi phone terminals<br />
Third-party entity: Beijing Xiaomi Mobile Software Co., Ltd.<br />
Official website link: https://dev.mi.com/console/appservice/push.html<br />
Privacy policy: https://dev.mi.com/console/doc/detail?pId=1822<br /><br />


**Huawei HMS SDK**<br />
Involved personal information types: App information, device information (device hardware information, system basic information and system settings)<br />
Usage purpose: Push message<br />
Usage scenario: Used when pushing messages on Huawei phone terminals<br />
Third-party entity: Huawei Software Technologies Co., Ltd.<br />
Official website link: https://developer.huawei.com/consumer/cn/<br />
Privacy policy: https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/sdk-data-security-0000001050042177<br /><br />


**Honor Push SDK**<br />
Involved personal information types: Device identifiers (AAID, PushToken), APPID, app package name<br />
Usage purpose: Push message<br />
Usage scenario: Used when pushing messages on Honor phone terminals<br />
Third-party entity: Shenzhen Honor Software Technology Co., Ltd.<br />
Official website link: https://developer.hihonor.com/cn/<br />
Privacy policy: https://developer.hihonor.com/cn/kitdoc/?category=%E5%9F%BA%E7%A1%80%E6%9C%8D%E5%8A%A1&kitId=11002&navigation=guides&docId=sdk-data-security.md<br /><br />


**OPPO Push SDK**<br />
Involved personal information types: App basic information (MCS app package name, app version number, OPUSH SDK version number), in-app device identifiers (RegistraterID, appKey, appSecret)<br />
Usage purpose: Push message<br />
Usage scenario: Used when pushing messages on OPPO phone terminals<br />
Third-party entity: Guangdong Huantai Technology Co., Ltd.<br />
Official website link: https://open.oppomobile.com/<br />
Privacy policy: https://open.oppomobile.com/new/developmentDoc/info?id=11228<br /><br />


**vivo Push SDK**<br />
Involved personal information types: App basic information, in-app device identifiers, device hardware information, system basic information<br />
Usage purpose: Provide push message service, statistics push SDK interface call success rate<br />
Usage scenario: Used when pushing messages on vivo phone terminals<br />
Third-party entity: Vivo Mobile Communication Co., Ltd.<br />
Official website link: https://dev.vivo.com.cn/promote/pushNews<br />
Privacy policy: https://dev.vivo.com.cn/documentCenter/doc/652#w1-12075822<br /><br />


**Meizu Push SDK**<br />
Involved personal information types: Device related information (phone brand, phone model, system version, system language, and device identifier PUSHID) and app information, push status<br />
Usage purpose: Provide Meizu phone real-time message push, optimize push experience and statistical analysis<br />
Usage scenario: Used when pushing messages on Meizu phone terminals<br />
Third-party entity: Zhuhai Geely Meizu Information Technology Co., Ltd.<br />
Official website link: https://open.flyme.cn/service?type=push<br />
Privacy policy: https://open.flyme.cn/docs?id=202<br />


**NIO Push SDK**<br />
Involved personal information types: Device related information (GAID, OAID, VDID, AAID, device model), app related information (push service SDK version number, app version number, app package name)<br />
Usage purpose: Message push message push<br />
Usage scenario: Used when pushing messages on NIO phone terminals<br />
Third-party entity: NIO Mobile Technology Co., Ltd.<br />
Privacy policy: https://phone.nio.com/privacy/push/privacy.html?policy_lang=zh_CN<br />


  > **Please note that third-party vendor channel SDKs may change information processing situation due to version upgrades and other reasons, specifically based on their official publicity, please pay attention in time.**

<br/>


## Privacy Protection Mechanism
If you have any questions, comments and suggestions about JiGuang Push SDK permissions, or need JiGuang assistance to close certain permission collection capabilities, can contact us through following contact methods:

- Email: [support@jiguang.cn](mailto:support@jiguang.cn)
 
- Phone: 400-888-2376

- Contact Address: 31st Floor, Building 12A, Shenzhen Bay Science and Technology Ecological Park, at the intersection of Baishi Road and Shahe West Road, Gaoxin South District, Yuehai Street, Nanshan District, Shenzhen

You can also contact us anytime through visiting [JiGuang Official Website](https://www.jiguang.cn) online customer service system, we will provide you with consultation and service in time, ensure implementation and execution of privacy protection mechanism.
