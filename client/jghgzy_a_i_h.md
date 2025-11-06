# 合规指引


## 升级最新版 SDK
请务必确保您已经将极光推送SDK升级到满⾜监管新规的[ 最新版本 ](https://docs.jiguang.cn/jpush/resources)。<br/><br/>

## SDK 扩展业务功能的配置说明
**接入说明**：极光推送 SDK 包括基本业务功能和扩展业务功能。<br/>
基本功能：为开发者赋予消息和通知的推送能力，实现向您的终端用户进行消息推送。</br>
扩展功能：为提升开发者的服务体验，我们提供了⽤户分群推送、地理围栏推送、应用自启动、链路调节器、用户洞察、应用活跃时长统计功能。</br>


<div class="table-d" align="center" >
	<table border="1" width = "100%">
		<tr bgcolor="#D3D3D3">
      <th style="text-align:center;">功能区分</th>
      <th style="text-align:center;">业务功能</th>
      <th>功能介绍</th>
      <th>相关个人信息及处理目的</th>
      <th>配置方式</th>
    </tr>
    <tr style="text-align:center;">
      <td style="text-align:center;">基本功能</td>
      <td style="text-align:center;">消息推送</td>
      <td style="text-align:left;">为开发者赋予消息和通知的推送能⼒，实现向您的终端⽤户进⾏消息推送</td>
      <td style="text-align:left;">必要信息：<br/>
      设备标识符（包括Android ID、GAID、OAID、UAID、IDFA、AAID、Boot ID）：用于生成脱敏的终端用户设备唯一性标识，以确保能准确进行消息推送；<br/>
      设备硬件信息（包括设备型号、设备屏幕分辨率、设备硬件制造商、设备产品名称、设备存储空间）、操作系统信息（包括操作系统版本、系统名称、系统语言）：用于保证服务在不同设备上的兼容性，确保消息准确下发；<br/>
      网络信息（包括网络类型、运营商信息、IP地址、DHCP、WIFI状态信息）：用于判断SDK与服务器的网络连接状态，保证服务的稳定性和连续性；<br/>
      推送信息日志：用于您查询推送服务记录，了解推送信息送达的情况。<br/>
      可选信息：<br/>
      设备标识符（包括IMEI、MAC、IMSI）：用于对生成终端用户设备唯一标识的补充，提升唯一设备标识的准确性，进而提升推送的精确度和触达率；<br/>
      网络信息（包括SSID、BSSID、WiFi列表信息、基站信息、SIM卡状态）：用于判定模糊位置信息，选择就近推送服务节点提供推送服务，提升推送触达率。<br/>
      </td>
      <td style="text-align:left;">基本业务，可选个人信息配置详见“SDK可选个⼈信息的配置说明”</td>
    </tr>
    <tr style="text-align:center;">
      <td style="text-align:center;" rowspan="6">扩展功能</td>
      <td style="text-align:center;">用户分群推送</td>
      <td style="text-align:left;">有助于帮助您洞察您终端用户的兴趣偏好，实现用户分群推送，减少无用推送内容对用户的打扰，进一步提升用户体验。</td>
      <td style="text-align:left;">软件列表信息（包括软件列表及软件运行列表信息）、位置相关信息、蓝牙信息（包括蓝牙mac、蓝牙名称、蓝牙类型）：有助于帮助您洞察您终端用户的兴趣偏好，实现用户分群推送功能。</td>
      <td style="text-align:left;">
      Android：<br/>
      开启：
      JPushInterface.setSmartPushEnable(context, true); <br/>
      关闭：
      JPushInterface.setSmartPushEnable(context, false);<br/>
      默认开启
      <br/>
      iOS：<br/>
      开启、关闭配置示例：[JPUSHService setSmartPushEnable:YES]; // NO关闭 YES 开启
      <br/>
      默认开启<br/>
      Harmony：<br/>
      开启：
      JPushInterface.setSmartPushEnable(context,true);<br/>
      关闭：
      JPushInterface.setSmartPushEnable(context, false);<br/>
      默认开启<br/>
      </td>
    </tr>
    <tr style="text-align:center;">
      <td style="text-align:center;">地理围栏推送</td>
      <td style="text-align:left;">基于位置信息提供线下场景的精细化推送</td>
      <td style="text-align:left;">位置相关信息、蓝牙信息（包括蓝牙MAC、蓝牙名称、蓝牙类型）：用于地理围栏推送功能。</td>
      <td style="text-align:left;">
      Android：<br/>
      开启：
      JPushInterface.setGeofenceEnable(context ,true); <br/>
      关闭：
      JPushInterface.setGeofenceEnable(context ,false);<br/>
      默认开启
      <br/>
      iOS：<br/>
      开启、关闭配置示例：JPushCollectControl *control = [[JPushCollectControl alloc] init];control.gps = NO; // NO关闭 YES 开启[JPUSHService setCollectControl:control];
      <br/>
      默认开启<br/>
      Harmony 不支持此功能
      </td>
    </tr>
    <tr style="text-align:center;">
      <td style="text-align:center;">应用自启动</td>
      <td style="text-align:left;">该接⼝允许开发者控制是否允许SDK⾃启动，SDK⾃启动主要⽤于优化SDK⻓连接，提升推送送达率及应用活跃度。</td>
      <td style="text-align:left;"> 软件列表信息（包括软件列表及软件运行列表信息）：优化SDK长连接稳定性，提升推送送达率及应用活跃度。</td>
      <td style="text-align:left;">
      Android：<br/>
      开启：
      JCollectionAuth.enableAutoWakeup(context, true);  <br/>
      关闭：
      JCollectionAuth.enableAutoWakeup(context, false);
      <br/>
      默认开启<br/>
      iOS、Harmony 不支持此功能
      </td>
    </tr>
    <tr style="text-align:center;">
      <td style="text-align:center;">链路调节器</td>
      <td style="text-align:left;">在共享推送链路合理应⽤场景下可以启⽤关联启动功能，为用户省电省流量。关闭后，会导致电量和流量消耗加大的同时消息触达率也会降低。</td>
      <td style="text-align:left;">软件列表信息（包括软件列表及软件运行列表信息）：当一个设备有多个APP的推送链路同时活跃时，我们采用合并链路技术，随机合并成一条链路，以达到为用户省电省流量的目的。</td>
      <td style="text-align:left;">
      Android：<br/>
      开启：
      JPushInterface.setLinkMergeEnable(context, true);  <br/>
      关闭：
      JPushInterface.setLinkMergeEnable(context, false);
      <br/>
      默认开启<br/>
      iOS、Harmony 不支持此功能
      </td>
    </tr>
    <tr style="text-align:center;">
      <td style="text-align:center;">用户洞察</td>
      <td style="text-align:left;">帮助您洞察APP终端用户的兴趣偏好与地域分布等用户画像，为您提供用户精准画像和线下行为分析服务、支持设备分析功能。</td>
      <td style="text-align:left;">软件列表信息（包括软件列表及软件运行列表信息）、位置相关信息、蓝牙信息（包括蓝牙MAC、蓝牙名称、蓝牙类型）：帮助您洞察APP终端用户的兴趣偏好与区域分布信息，实现用户画像洞察。</td>
      <td style="text-align:left;">
      Android：<br/>
      开启：
      JPushInterface.setDataInsightsEnable(context ,true);  <br/>
      关闭：
      JPushInterface.setDataInsightsEnable(context ,false);
      <br/>
      默认开启<br/><br/>
      Harmony：<br/>
      开启：
      JPushInterface.setDataInsightsEnable(context ,true); <br/>
      关闭：
      JPushInterface.setDataInsightsEnable(context ,false);<br/>
      默认开启<br/><br/>
      iOS 可联系技术支持解决
      </td>
    </tr>
    <tr style="text-align:center;">
      <td style="text-align:center;">应用活跃时长统计</td>
      <td style="text-align:left;">为了帮助开发者更好的分析推送效果和用户行为，进一步优化您的推送策略，提高用户参与度和转化率。</td>
      <td style="text-align:left;">应用收到推送后切换到后台和前台的活跃时长数据。</td>
      <td style="text-align:left;">
      Android：<br/>
      开启：
      JCollectionAuth.enableAppTerminate(this, true);  <br/>
      关闭：
      JCollectionAuth.enableAppTerminate(this, false);
      <br/>
      Harmony：<br/>
      开启：
      JPushInterface.setDataInsightsEnable(context ,true);<br/>
      关闭：
      JPushInterface.setDataInsightsEnable(context ,false);<br/>
      默认开启<br/><br/>
      iOS 不支持此功能
      </td>
    </tr>

  </table>
</div>

<br/>

## SDK 可选个人信息的配置说明
**接入说明**：对于极光推送 SDK 可选收集的个⼈信息的控制，开发者可以通过 SDK 可选个⼈信息的配置示例说明进⾏配置。**如您关闭可选信息的采集，将会严重影响您使⽤极光推送SDK部分功能的实现和效果，但不会影响推送基本功能的实现**，请开发者结合业务实际需要进⾏合理配置。</br>


## SDK 可选个人信息的配置示例


<div class="table-d" align="center" >
	<table border="1" width = "100%">
		<tr  bgcolor="#D3D3D3" >
      <th colspan="3" style="text-align:center;">个人信息配置说明</th>
    </tr>
    <tr style="text-align:center;">
      <td>个⼈信息类型</td>
      <td>个人信息采集目的</td>
      <td>配置⽅式</td>
    </tr>
    <tr>
      <td style="text-align:center;">设备信息（IMEI）</td>
      <td>用于生成脱敏的终端用户设备标识，向设备发送推送消息。</td>
      <td>
      Android：<br/>
      开启、关闭配置示例： <br/>
      JPushCollectControl.Builder builder=new JPushCollectControl.Builder(); <br/>
      builder.imei(boolean enable); <br/>
      JPushInterface.setCollectControl(Context context, builder.build()); <br/>
      参数： <br/>  context：应⽤的 Context，enable：是否允许imei获取，true: 允许；false: 不允许；默认为true <br/><br/>
      iOS、Harmony 不收集 <br/>
      </td>
    </tr>
    <tr>
      <td style="text-align:center;">设备信息（MAC）</td>
      <td>用于生成脱敏的终端用户设备标识，向设备发送推送消息。</td>
      <td>
      Android：<br/>
      开启、关闭配置示例： <br/>
      JPushCollectControl.Builder builder=new JPushCollectControl.Builder(); <br/>
      builder.mac(boolean enable); <br/>
      JPushInterface.setCollectControl(Context context, builder.build()); <br/>
      参数： <br/>  context：应⽤的 Context，  enable：是否允许mac获取，true: 允许；false: 不允许；默认为true <br/><br/>
      iOS、Harmony 不收集 <br/>
      </td>
    </tr>
    <tr>
      <td style="text-align:center;">设备信息（IMSI）</td>
      <td>用于生成脱敏的终端用户设备标识，向设备发送推送消息。</td>
      <td>
      Android：<br/>
      开启、关闭配置示例： <br/>
      JPushCollectControl.Builder builder=new JPushCollectControl.Builder(); <br/>
      builder.imsi(boolean enable); <br/>
      JPushInterface.setCollectControl(Context context, builder.build()); <br/>
      参数： <br/> context：应⽤的 Context，  enable：是否允许imsi获取，true: 允许；false: 不允许；默认为true <br/><br/>
      iOS、Harmony 不收集 <br/>
      </td>
    </tr>
    <tr>
      <td style="text-align:center;">网络信息（SSID）</td>
      <td>用于判定模糊位置信息，选择就近推送服务节点提供推送服务，提升推送触达率。</td>
      <td>
      Android：<br/>
      开启、关闭配置示例：<br/>
      JPushCollectControl.Builder builder=new JPushCollectControl.Builder();<br/>
      builder.ssid(boolean enable);<br/>
      JPushInterface.setCollectControl(Context context, builder.build());<br/>
      参数：<br/> context：应⽤的 Context，  enable：是否允许ssid获取，true: 允许；false: 不允许；默认为true <br/> <br/>
      iOS：<br/>
      开启、关闭配置示例：<br/>
      JPushCollectControl *control = [[JPushCollectControl alloc] init];<br/>
      control.ssid = NO; // NO关闭 YES 开启<br/>
      [JPUSHService setCollectControl:control];<br/><br/>
      Harmony 不收集 <br/>
      </td>
    </tr>
    <tr>
      <td style="text-align:center;">网络信息（BSSID）</td>
      <td>用于判定模糊位置信息，选择就近推送服务节点提供推送服务，提升推送触达率。</td>
      <td>
      Android：<br/>
      开启、关闭配置示例：<br/>
      JPushCollectControl.Builder builder=new JPushCollectControl.Builder();<br/>
      builder.bssid(boolean enable);<br/>
      JPushInterface.setCollectControl(Context context, builder.build());<br/>
      参数： <br/> context：应⽤的 Context，  enable：是否允许bssid获取，true: 允许；false: 不允许；默认为true <br/><br/>
      iOS：<br/>
      开启、关闭配置示例：<br/>
      JPushCollectControl *control = [[JPushCollectControl alloc] init];<br/>
      control.bssid = NO; // NO关闭 YES 开启<br/>
      [JPUSHService setCollectControl:control];<br/><br/>
      Harmony 不收集 <br/>
      </td>
    </tr>
    <tr>
      <td style="text-align:center;">WIFI列表信息</td>
      <td>用于判定模糊位置信息，选择就近推送服务节点提供推送服务，提升推送触达率。</td>
      <td>
      Android：<br/>
      开启、关闭配置示例：<br/>
      JPushCollectControl.Builder builder=new JPushCollectControl.Builder();<br/>
      builder.wifi(boolean enable);<br/>
      JPushInterface.setCollectControl(Context context, builder.build());<br/>
      参数： <br/> context：应⽤的 Context，  enable：是否允许wifi列表信息获取，true: 允许；false: 不允许；默认为true <br/><br/>
      Harmony：<br/>
      开启：<br/>
      JCollectControl.setListWifi(this.context.getApplicationContext(),true)<br/>
      关闭：<br/>
      JCollectControl.setListWifi(this.context.getApplicationContext(),false)<br/><br/>
      iOS 不收集 <br/>
      </td>
    </tr>
    <tr>
      <td style="text-align:center;">基站信息、SIM卡状态</td>
      <td>用于判定模糊位置信息，选择就近推送服务节点提供推送服务，提升推送触达率。</td>
      <td>
      Android：<br/>
      开启、关闭配置示例：<br/>
      JPushCollectControl.Builder builder=new JPushCollectControl.Builder();<br/>
      builder.cell(boolean enable);<br/>
      JPushInterface.setCollectControl(Context context, builder.build());<br/>
      参数： <br/> context：应⽤的 Context，  enable：是否允许基站信息获取，true: 允许；false: 不允许；默认为true <br/><br/>
      iOS：<br/>
      开启、关闭配置示例：<br/>
      JPushCollectControl *control = [[JPushCollectControl alloc] init];<br/>
      control.cell = NO; // NO关闭 YES 开启<br/>
      [JPUSHService setCollectControl:control];<br/><br/>
      Harmony 不收集 <br/>
      </td>
    </tr>
    <tr>
      <td style="text-align:center;">位置相关信息</td>
      <td>基于位置信息实现用户分群推送、地理围栏、用户洞察功能。</td>
      <td>参照“SDK 扩展业务功能的配置说明”进行配置实现</td>
    </tr>
    <tr>
      <td style="text-align:center;">软件列表信息</td>
      <td>用于用户分群推送、应用自启动和链路调节器功能。</td>
      <td>参照“SDK 扩展业务功能的配置说明”进行配置实现<br/>Harmony不收集此信息</td>
    </tr>
    <tr>
      <td style="text-align:center;">蓝牙信息（包括蓝牙mac、蓝牙名称、蓝牙类型）</td>
      <td>基于位置信息实现用户分群推送、用户洞察功能。</td>
      <td>参照“SDK扩展业务功能的配置说明”进行配置实现</td>
    </tr>
  </table>
</div>


## SDK 个人信息收集频次、精度说明
**接入说明**：我们将根据业务功能实现之最⼩必要进⾏⽤户个⼈信息的收集。收集频次⽅⾯，极光推送 SDK 的数据采集仅在App调⽤相关功能时触发，关于频次 APP 开发者不可⾃⾏配置，故我们对频次不对外提供可选择的配置⽅式、示例；收集精度⽅⾯，主要涉及定位相关功能，主要通过权限进⾏控制，极光推送SDK 通过可选权限让 APP 可以控制是否申请精确地理位置权限或粗略地理位置权限。如果您需要对定位权限进⾏配置，可参考以下“**SDK申请系统权限的说明**”进行配置。
<br/><br/>

## SDK 申请系统权限的说明
**接入说明**：对于极光推送 SDK 可选申请的系统权限，您可以参考相关如下表格的内容，详细了解相关权限与各业  务功能的关系及其申请时机，因相关权限的不申请将会对其对应的功能造成影响，您可以结合业务实际需要进⾏合理配置。<br/>

<div class="table-d" align="center" >
	<table border="1" width = "100%">
		<tr  bgcolor="#D3D3D3" >
      <th colspan="4" style="text-align:center;">Android 操作系统应用权限列表</th>
    </tr>
    <tr style="text-align:center;">
      <td>权限</td>
      <td>是否可选</td>
      <td>用途</td>
      <td>申请时机</td>
    </tr>
    <tr>
      <td>INTERNET</td>
      <td style="text-align:center;">必选</td>
      <td>网络权限。用于实现和服务器通信，以便提供信息推送服务。</td>
      <td>启用业务功能读取</td>
    </tr>
    <tr>
      <td>ACCESS_NETWORK_STATE</td>
      <td style="text-align:center;">必选</td>
      <td>查看网络状态的权限。用于实现网络断开后 sdk 重新连接。</td>
      <td>启用业务功能读取</td>
    </tr>
    <tr>
      <td>POST_NOTIFICATIONS</td>
      <td style="text-align:center;">必选</td>
      <td>用于适配 Android 13 及以上设备的应用弹出通知。</td>
      <td>消息推送时使用</td>
    </tr>
    <tr>
      <td>JPUSH_MESSAGE</td>
      <td style="text-align:center;">必选</td>
      <td>JPush 自定义权限，用于发送接收广播权限校验。</td>
      <td>启用业务功能读取</td>
    </tr>
    <tr>
      <td>ACCESS_COARSE_LOCATION</td>
      <td style="text-align:center;">可选</td>
      <td>允许应用获取粗略位置。用于实现推送场景中的地理围栏功能。</td>
      <td>地理围栏推送时使用</td>
    </tr>
    <tr>
      <td>ACCESS_FINE_LOCATION</td>
      <td style="text-align:center;">可选</td>
      <td>允许应用获取精准位置。用于实现推送场景中的地理围栏、用户分群推送、用户洞察功能。</td>
      <td>地理围栏推送时使用</td>
    </tr>
    <tr>
      <td>ACCESS_BACKGROUND_LOCATION</td>
      <td style="text-align:center;">可选</td>
      <td>Android 10 及以上设备适配应用后台定位权限。用于实现推送场景中的地理围栏、用户分群推送、用户洞察功能。</td>
      <td>地理围栏推送时使用</td>
    </tr>
    <tr>
      <td>READ_PHONE_STATE</td>
      <td style="text-align:center;">可选</td>
      <td>获取手机状态参数，辅助生成极光唯一设备标识符。</td>
      <td>启用业务功能读取</td>
    </tr>
    <tr>
      <td>QUERY_ALL_PACKAGES</td>
      <td style="text-align:center;">可选</td>
      <td>Android10及以上设备适配，deeplink通知跳转，判断目标应用是否已安装。</td>
      <td>分群推送时使用</td>
    </tr>
    <tr>
      <td>ACCESS_WIFI_STATE</td>
      <td style="text-align:center;">可选</td>
      <td>允许程序访问 wifi 网络状态信息，实现信息推送服务。</td>
      <td>启用业务功能读取</td>
    </tr>
    <tr>
      <td>WRITE_EXTERNAL_STORAGE</td>
      <td style="text-align:center;">可选</td>
      <td>⽤于避免对同一用户生成多个推送⽬标 ID  (极光RID)，避免对同一用户重复推送，节省推送成本。</td>
      <td>启用业务功能读取</td>
    </tr>
    <tr>
      <td>READ_EXTERNAL_STORAGE</td>
      <td style="text-align:center;">可选</td>
      <td>⽤于避免对同一用户生成多个推送⽬标 ID  (极光RID)，避免对同一用户重复推送，节省推送成本。</td>
      <td>启用业务功能读取</td>
    </tr>
    <tr>
      <td>BLUETOOTH</td>
      <td style="text-align:center;">可选</td>
      <td>收集蓝牙信息，⽤于实现推送场景中的地理围栏、用户分群推送、用户洞察功能。</td>
      <td>启用地理围栏、用户分群推送、用户洞察功能，且用户授权蓝牙权限时读取</td>
    </tr>
    <tr>
      <td>BLUETOOTH_ADMIN</td>
      <td style="text-align:center;">可选</td>
      <td>收集蓝牙信息，⽤于实现 推送场景中的地理围栏、用户分群推送、用户洞察功能。</td>
      <td>启用地理围栏、用户分群推送、用户洞察功能，且用户授权蓝牙权限时读取</td>
    </tr>
		<tr bgcolor="#D3D3D3" >
      <th colspan="4" style="text-align:center;">iOS 操作系统应用权限列表</th>
    </tr>
    <tr style="text-align:center;">
      <td>权限</td>
      <td>是否可选</td>
      <td>用途</td>
      <td>申请时机</td>
    </tr>
    <tr>
      <td>网络访问权限</td>
      <td style="text-align:center;">必选</td>
      <td>允许SDK联网和上报数据，实现SDK业务功能最基础的权限。</td>
      <td>启用业务功能读取（有网络业务时系统会自动弹窗申请，无需代码申请）。</td>
    </tr>
    <tr>
      <td>定位权限</td>
      <td style="text-align:center;">可选</td>
      <td>⽤于实现推送场景中的地理围栏功能。</td>
      <td>地理围栏推送时使用。</td>
    </tr>
    <tr>
      <td>IDFA</td>
      <td style="text-align:center;">可选</td>
      <td>idfa 包使用，用于获取设备唯一标识符。</td>
      <td>启用业务功能读取。</td>
    </tr>
		<tr bgcolor="#D3D3D3" >
      <th colspan="4" style="text-align:center;">Harmony 操作系统应用权限列表</th>
    </tr>
    <tr style="text-align:center;">
      <td>权限</td>
      <td>是否可选</td>
      <td>用途</td>
      <td>申请时机</td>
    </tr>
    <tr>
      <td>INTERNET</td>
      <td style="text-align:center;">必选</td>
      <td>⽹络权限。⽤于实现和服务器通信，以便提供信息推送服务。</td>
      <td>启用业务功能读取</td>
    </tr>
    <tr>
      <td>GET_WIFI_INFO</td>
      <td style="text-align:center;">必选</td>
      <td>查看WIFI连接状态。⽤于实现⽹络断开后 sdk 重新连接。</td>
      <td>启用业务功能读取</td>
    </tr>
    <tr>
      <td>GET_NETWORK_INFO</td>
      <td style="text-align:center;">必选</td>
      <td>查看网络连接状态。用于实现信息推送服务。</td>
      <td>启用业务功能读取</td>
    </tr>
    <tr>
      <td>APP_TRACKING_CONSENT</td>
      <td style="text-align:center;">必选</td>
      <td>用于生成脱敏的终端用户设备唯一性标识，以确保能准确进行消息推送。</td>
      <td>启用业务功能读取</td>
    </tr>
    <tr>
      <td>APPROXIMATELY_LOCATION</td>
      <td style="text-align:center;">可选</td>
      <td>允许应用获取精确位置。用于实现分群推送、用户洞察功能。</td>
      <td>启用业务功能读取</td>
    </tr>
    <tr>
      <td>LOCATION</td>
      <td style="text-align:center;">可选</td>
      <td>允许应用获取粗略位置。用于实现分群推送、用户洞察功能。</td>
      <td>启用业务功能读取</td>
    </tr>
    <tr>
      <td>ACCESS_BLUETOOTH</td>
      <td style="text-align:center;">可选</td>
      <td>允许应用获取蓝牙信息。用于实现分群推送、用户洞察功能。</td>
      <td>启用用户分群推送、用户洞察功能，且用户授权蓝牙权限时读取</td>
    </tr>
  </table>
</div>

### SDK 权限控制

### Android 必选权限

- 以下为必选权限，必须配置以下权限才能满足基本的推送功能能力

```xml
<!-- JPush自定义权限，用于发送接收广播权限校验（必选）-->
<permission
    android:name="${applicationId}.permission.JPUSH_MESSAGE"
    android:protectionLevel="signature" />
<uses-permission android:name="${applicationId}.permission.JPUSH_MESSAGE" />

<!-- 网络权限 （必选）-->
<uses-permission android:name="android.permission.INTERNET" />
<!-- 查看网络状态，sdk重连机制等需要使用-->
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<!-- 适配Android 13，应用弹出通知必须权限-->
 <uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>
```

### Android 可选权限

- 如您需要接入地理围栏业务、用户分群、用户洞察，建议集成以下权限（可选）

```xml
<!--允许应用获取粗略位置-->
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<!--允许应用获取精准位置-->
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<!-- Android Q适配 应用后台定位权限 -->
<uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" /> 
<!--蓝牙相关权限-->
<uses-permission android:name="android.permission.BLUETOOTH" />
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
```

- 如您需要对应设备通知相关的能力，建议集成以下权限（可选）

```xml
<!-- 华为角标权限 -->
<uses-permission android:name="com.huawei.android.launcher.permission.CHANGE_BADGE" />
<!-- VIVO角标权限 -->
<uses-permission android:name="com.vivo.notification.permission.BADGE_ICON" />
<!--振动器权限，JPUSH支持通知开启振动功能，小米推送必须-->
<uses-permission android:name="android.permission.VIBRATE" />
<!--honor 角标-->
<uses-permission android:name="com.hihonor.android.launcher.permission.CHANGE_BADGE" />
```

- 用于生成准确的推送目标 ID（极光RID)，保证消息推送的精准送达，合理分配厂商推送通道，以提升消息送达率（可选）

```xml
<!-- 获取手机状态参数，辅助生成极光唯一ID -->
<uses-permission android:name="android.permission.READ_PHONE_STATE" />
<!-- AndroidR 适配，deeplink通知跳转，判断目标应用是否已安装 -->
<uses-permission android:name="android.permission.QUERY_ALL_PACKAGES" />
<!-- 允许程序访问wifi网络状态信息 -->
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
  <!-- 允许程序对外部存储进行读写操作 -->
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
  <!-- 允许程序对外部存储进行读操作 -->
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
```
<br/>

### iOS 必选权限

- 以下为必选权限，必须配置以下权限才能满足基本的推送功能能力

```
JPUSHRegisterEntity * entity = [[JPUSHRegisterEntity alloc] init];
entity.types = JPAuthorizationOptionAlert|JPAuthorizationOptionBadge|JPAuthorizationOptionSound;
[JPUSHService registerForRemoteNotificationConfig:entity delegate:self];
```

### iOS 可选权限

- 如您需要接⼊地理围栏、用户洞察、用户分群推送业务，建议集成以下权限(可选)  

```
NSLocationWhenInUseUsageDescription  //访问位置信息
NSLocationAlwaysAndWhenInUseUsageDescription  //访问位置信息
NSUserTrackingUsageDescription  //idfa包使用
```
<br/>


### Harmony必选权限

- 以下为必选权限，必须配置以下权限才能满足基本的推送功能能力

```
"requestPermissions": [
  {
    //网络权限
    "name": "ohos.permission.INTERNET"
  },
  {
    //获取WIFI连接状态权限
    "name": "ohos.permission.GET_WIFI_INFO"
  },
  {
    //获取网络状态权限
    "name": "ohos.permission.GET_NETWORK_INFO"
  },
  {
    //获取OAID
    "name": "ohos.permission.APP_TRACKING_CONSENT"
  }
]

```

### Harmony可选权限

- 以下为可选权限，如您需要使用用户分群、用户洞察业务，建议配置如下权限(可选)

```
"requestPermissions": [
  {
    //获取粗略位置信息权限
    "name": "ohos.permission.APPROXIMATELY_LOCATION"
  },
  {
    //获取位置信息权限
    "name": "ohos.permission.LOCATION"
  },
  {
    //蓝牙信息权限
    "name":"ohos.permission.ACCESS_BLUETOOTH"
  }
]

```
<br/>



## SDK隐私政策披露要求与示例
**接入说明**：开发者在 App 集成极光推送SDK后，极光推送 SDK 的正常运⾏会收集必要的最终⽤户信息⽤于信息推送。请开发者根据集成极光推送SDK的实际情况，在您 App 的隐私政策中，对极光推送 SDK 名称、公司名称、处理个⼈信息种类及⽬的、采集⽅式、隐私政策链接等内容进⾏披露。**建议：确认您所接⼊的极光推送 SDK 版本和功能模块，从隐私政策、合规指引中确定与极光推送SDK交互的数据内容；在您 App 的隐私政策中，以⽂字或列表的⽅式向公众披露极光推送 SDK 的相关信息。**<br/>
<br/>

**披露示例（仅供参考，请以实际合作情况为准）**：<br/>
**SDK名称**：极光推送 SDK <br>
**第三方主体**：深圳市和讯华谷信息技术有限公司<br>
**合作目的**：为 APP 用户提供信息推送服务<br>
**处理个人信息类型及用途**：设备标识符（包括Android ID、GAID、OAID、UAID、IDFA、AAID、Boot ID）、设备硬件信息（包括设备型号、设备屏幕分辨率、设备硬件制造商、设备产品名称、设备存储空间）、操作系统信息（包括操作系统版本、系统名称、系统语言）、网络信息（包括网络类型、运营商信息、IP地址、DHCP、WIFI状态信息）、推送信息日志：必要个人信息，用于推送服务基本业务功能场景中生成脱敏的终端用户设备唯一性标识，保证服务在不同设备上的兼容性和准确识别，同时了解推送信息送达的情况。设备标识符（包括IMEI、MAC、IMSI）：可选个人信息，用于推送服务基本业务功能场景中生成终端用户设备唯一标识的补充，提升唯一设备标识的准确性，进而提升推送的精确度和触达率；网络信息（包括SSID、BSSID、WIFI列表信息、基站信息、SIM卡状态）：可选个人信息，用于推送服务基本业务功能场景中判定模糊位置信息，选择就近推送服务节点提供推送服务，提升推送触达率。**位置相关信息**、蓝牙信息（包括蓝牙MAC、蓝牙名称、蓝牙类型）：地理围栏、用户分群推送、用户洞察扩展功能所必要个人信息，用于提供线下场景的精细化推送，根据位置信息推荐更符合您需要的推送内容；软件列表信息（包括软件列表及软件运行列表信息）：用户分群、应用自启动、链路调节器、用户洞察扩展功能所必要个人信息：有助于帮助您洞察您终端用户的兴趣偏好，帮助您为用户提供更合适的推送内容，同时优化SDK长连接稳定性，提升推送送达率及应用活跃度及通过合并链路，达到为用户省电省流量的目的。<br>
**数据处理方式**：通过去标识化、加密传输及其他安全方式<br>
**极光隐私权政策链接**：《[AURORA 极光隐私政策](https://www.jiguang.cn/license/privacy)》<br>
**官网链接**：https://www.jiguang.cn/ <br>
<br/>

## 最终用户同意方式的说明及示例
**接入说明**：App ⾸次运⾏时应当有隐私弹窗，隐私弹窗中应公示简版隐私政策内容并附完整版隐私政策链接，并明 确提示最终⽤户阅读并选择是否同意隐私政策；隐私弹窗应提供同意按钮和拒绝同意的按钮，并由最终⽤户主动选择。**如涉及敏感个⼈信息，应当取得您最终⽤户的单独授权同意，您可以通过单独弹窗的形式来实现最终⽤户的授权，并在您的《隐私政策》中针对敏感个⼈信息通过字体加粗或其他显著标识显示**。<br/>
<br/>
隐私政策授权弹窗示例：<br/>
<img src="https://img.jiguang.cn/docs/2023/jad/assets/jadjghgzy001.png" style="width:30%;height:50%;" alt="">

<br/>
敏感个人信息授权弹窗示例：<br/>
<img src="https://img.jiguang.cn/docs/2023/jad/assets/jadjghgzy002.png" style="width:30%;height:auto;" alt="">

<br/>

**敏感个人信息隐私政策披露示例**：“**位置相关信息**：⽤于提供地理围栏推送和用户分群推送功能。”
<br/><br/>

## 最终用户行使权利说明
**接入说明**：开发者在其 APP 中集成极光推送 SDK 后，极光推送 SDK 的正常运⾏会收集必要的最终⽤户信息⽤于信息推送或扩展功能⽬的。开发者应根据相关法律法规为最终⽤户提供⾏使个⼈信息主体权利的路径或功能，需极光推送 SDK 配合的，请与极光公司及时进⾏联系，我们将与开发者协同妥善解决最终⽤户的诉求。
<br/><br/>

## SDK 业务功能调用时机
**接入说明**：请务必在⽤户同意您 APP 中的隐私政策后，再进⾏极光推送 SDK 的业务功能调用。⽤户同意隐私政策之前，避免动态申请涉及⽤户个⼈信息的敏感设备权限；⽤户同意隐私政策前，您应避免私⾃采集和上报个⼈信息。

### SDK 推送业务功能启用
* 推送业务功能接⼝调⽤：确保 APP ⾸次启动时，在⽤户阅读您的《隐私政策》并取得⽤户授权，才调⽤推送业务功能接口：Android：JPushInterface.init()；iOS：[JPUSHService setupWithOption:appKey:channel:apsForProduction:]；Harmony：JPushInterface.init()，此时 SDK会进行注册，并生成极光推送唯一标识（RID）和采集业务功能所必要的个⼈信息（根据各系统功能所必需及开发者自行配置可采集之信息）并上报。
* 若⽤户未授权或未同意您的《隐私政策》，则不能调⽤推送业务功能接口。
* ⼀旦 APP 未获取到《隐私政策》的⽤户授权，后续的 APP 冷启动，开发者应该保证在调⽤推送业务功能接口之前，不得调用其它任何极光推送服务接口。

### 合规授权相关接口的调用
- 在用户同意隐私条款之前：
  - 如果用户尚未同意隐私条款，必须调用 JCollectionAuth.setAuth(context, false)，以告知 SDK 不启用推送业务功能。
  - （**JCore 5.0.4 及以上版本不再强制要求调用 setAuth(context, false)，但仍需确保在用户同意前不调用任何 SDK 接口。**）
  - 不要调用极光 SDK 的任何接口。包括 JPushInterface、JCoreInterface、JCollectionAuth以及厂商相关接口，例如：JPluginPlatformInterface。并且华为不能配置 `<meta-data android:name="push_kit_auto_init_enabled" android:value="true"/>`。
- 在用户同意隐私条款之后：
  - 如果用户已同意隐私条款，或用户触发了同意操作，必须调用 JCollectionAuth.setAuth(context, true)，以启用推送业务功能。
  - 若未调用过 setAuth(context, false)（例如在 JCore 5.0.4 及之后版本中未显式设置 false），则无需额外调用 setAuth(context, true)，SDK 会自动处理授权状态。

代码样例如下：
```java

// 调整点一：调用启用推送业务功能代码前增加setAuth调用
boolean isPrivacyReady; // app根据是否已弹窗获取隐私授权来赋值
if(!isPrivacyReady){
  // JCore 5.0.4之前版本需要显式设置false
  if (JCoreInterface.getJCoreSDKVersionInt() < 504) { // 5.0.4版本号对应504
    JCollectionAuth.setAuth(context, false);
  }
  
  // 所有版本在未授权时都不应初始化SDK
  return;
}

JPushInterface.init();
  
// 调整点二：App用户同意了隐私政策授权，并且开发者确定要开启推送服务后调用
// JCore 5.0.4+会自动处理授权状态，可不需要显式设置true
JCollectionAuth.setAuth(context, true);

```


## 第三方隐私政策披露参考
若通过极光推送 SDK（Android版）同时集成了厂商通道，请在《隐私政策》中增加对于厂商通道的隐私政策说明，内容如下：<br /><br />

**小米推送 SDK**<br />
涉及的个人信息类型：<br />
Android：应用信息（应用包名、版本号和运行状态）、推送消息内容、设备相关信息（设备厂商、设备型号、设备内存、操作系统版本、小米推送SDK版本、设备归属地（国家或地区）、SIM卡运营商名称、当前网络类型、WiFi状态）、通知栏设置信息<br />
iOS：IDFV、应用包名、版本号、推送消息内容、设备相关信息（设备型号、操作系统版本、小米推送SDK版本）、通知栏设置信息<br />
使用目的：推送消息<br />
使用场景：在小米手机终端推送消息时使用<br />
第三方主体：北京小米移动软件有限公司<br />
官网链接：https://dev.mi.com/console/appservice/push.html<br />
隐私政策：https://dev.mi.com/console/doc/detail?pId=1822<br /><br />


**华为 HMS SDK**<br />
涉及的个人信息类型：应用信息、设备信息（设备的硬件信息、系统基本信息和系统设置）<br />
使用目的：推送消息<br />
使用场景：在华为手机终端推送消息时使用<br />
第三方主体：华为软件技术有限公司<br />
官网链接：https://developer.huawei.com/consumer/cn/<br />
隐私政策：https://developer.huawei.com/consumer/cn/doc/development/HMSCore-Guides/sdk-data-security-0000001050042177<br /><br />


**荣耀推送 SDK**<br />
涉及的个人信息类型：设备标识符（AAID、PushToken）、APPID、应用包名<br />
使用目的：推送消息<br />
使用场景：在荣耀手机终端推送消息时使用<br />
第三方主体：深圳荣耀软件技术有限公司<br />
官网链接：https://developer.hihonor.com/cn/<br />
隐私政策：https://developer.hihonor.com/cn/kitdoc/?category=%E5%9F%BA%E7%A1%80%E6%9C%8D%E5%8A%A1&kitId=11002&navigation=guides&docId=sdk-data-security.md<br /><br />


**OPPO 推送 SDK**<br />
涉及的个人信息类型：应用基本信息（MCS 应用包名、应用版本号、OPUSH SDK版本号），应用内设备标识符（RegistraterID、appKey、appSecret）<br />
使用目的：推送消息<br />
使用场景：在 OPPO 手机终端推送消息时使用<br />
第三方主体：广东欢太科技有限公司<br />
官网链接：https://open.oppomobile.com/<br />
隐私政策：https://open.oppomobile.com/new/developmentDoc/info?id=11228<br /><br />


**vivo 推送 SDK**<br />
涉及的个人信息类型：应用基本信息、应用内设备标识符、设备的硬件信息、系统基本信息<br />
使用目的：提供推送消息服务、统计推送 SDK 接口调用成功率<br />
使用场景：在 vivo 手机终端推送消息时使用<br />
第三方主体：维沃移动通信有限公司<br />
官网链接：https://dev.vivo.com.cn/promote/pushNews<br />
隐私政策：https://dev.vivo.com.cn/documentCenter/doc/652#w1-12075822<br /><br />


**魅族推送 SDK**<br />
涉及的个人信息类型：设备相关信息（手机品牌、手机型号、系统版本、系统语言，以及设备标识符PUSHID）和应用信息、推送状态<br />
使用目的：提供魅族手机实时消息推送、优化推送体验和统计分析<br />
使用场景：在魅族手机终端推送消息时使用<br />
第三方主体：珠海星纪魅族信息技术有限公司<br />
官网链接：https://open.flyme.cn/service?type=push<br />
隐私政策：https://open.flyme.cn/docs?id=202<br />


**蔚来推送 SDK**<br />
涉及的个人信息类型：设备相关信息（GAID、OAID、VDID、AAID、设备型号），应用程序相关信息（推送服务SDK版本号、应用版本号、应用包名）<br />
使用目的：消息推送消息推送<br />
使用场景：在蔚来手机终端推送消息时使用<br />
第三方主体：蔚来移动科技有限公司<br />
隐私政策：https://phone.nio.com/privacy/push/privacy.html?policy_lang=zh_CN<br />


  > **请注意，第三方厂商通道SDK可能因版本升级等原因改变信息处理情况，具体以其官方公示为准，请您及时关注。**

<br/>


## 隐私保护机制
如果您对极光推送 SDK 权限有任何疑问、意见和建议，或者因为需要极光协助关闭某项权限采集能力，可通过以下联系方式与我们联系：

- 电子邮件：[support@jiguang.cn](mailto:support@jiguang.cn)
 
- 电 话：400-888-2376

- 联系地址：深圳市南山区粤海街道高新南区白石路与沙河西路交汇处深圳湾科技生态园12栋A座31层

您还可以随时通过访问[ 极光官网 ](https://www.jiguang.cn)在线客服系统与我们联系，我们将及时为您提供咨询和服务，确保隐私保护机制的落实和执行。

