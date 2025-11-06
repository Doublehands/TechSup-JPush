# iOS SDK 错误码
## 客户端错误码定义

<A NAME="client_error_code"></a>

<div class="table-d" align="center" >
  <table border="1" width = "100%">
    <tr  bgcolor="#D3D3D3" >
      <th >Code</th>
      <th >描述</th>
      <th >详细解释</th>
    </tr>
    <tr >
      <td>1005</td>
      <td>AppKey 不存在</td>
      <td>请到官网检查 Appkey 对应的应用是否已被删除</td>
    </tr>
    <tr >
      <td>1008</td>
      <td>AppKey 非法</td>
      <td>请到官网检查此应用详情中的 Appkey，确认无误</td>
    </tr>
    <tr >
      <td>1009</td>
      <td><li>当前的 Appkey 下没有创建 iOS 应用<li>你所使用的 SDK 版本低于 2.1.0</td>
      <td><li>请到官网检查此应用的应用详情<li>更新应用中集成的极光 SDK 至最新</td>
    </tr>
        <tr >
      <td>6001</td>
      <td>无效的设置，tag/alias/property 不应参数都为 null</td>
      <td>设置非空参数</td>
    </tr>
    <tr >
      <td>6002</td>
      <td>设置超时</td>
      <td>建议重试，一般出现在网络不佳、初始化尚未完成时</td>
    </tr>
    <tr >
      <td>6003</td>
      <td>alias 字符串不合法</td>
      <td>有效的别名、标签组成：字母（区分大小写）、数字、下划线、汉字、特殊字符（2.1.9 支持）@!#$&*+=.|</td>
    </tr>
    <tr >
      <td>6004</td>
      <td>alias 超长，最多 40 个字节</td>
      <td>中文 UTF-8 是 3 个字节</td>
    </tr>
    <tr >
      <td>6005</td>
      <td>某一个 tag 字符串不合法</td>
      <td>有效的别名、标签组成：字母（区分大小写）、数字、下划线、汉字、特殊字符（2.1.9 支持）@!#$&*+=.|</td>
    </tr>
    <tr >
      <td>6006</td>
      <td>某一个 tag 超长，一个 tag 最多 40 个字节</td>
      <td>中文 UTF-8 是 3 个字节</td>
    </tr>
    <tr >
      <td>6007</td>
      <td>tags 数量超出限制，最多 1000 个</td>
      <td>这是一台设备的限制，一个应用全局的标签数量无限制</td>
    </tr>
    <tr >
      <td>6008</td>
      <td>tag 超出总长度限制</td>
      <td>总长度最多 7 K 字节</td>
    </tr>
    <tr >
      <td>6009</td>
      <td>未知错误</td>
      <td>SDK 发生了意料之外的异常，客户端日志中将有详细的报错信息，可据此排查</td>
    </tr>
    <tr >
      <td>6011</td>
      <td>短时间内操作过于频繁</td>
      <td>10s 内设置 tag/alias/property 大于 10 次，或 10s 内设置手机号码大于 3 次，或 10s 内设置 property 大于 10 次 </td>
    </tr>
    <tr >
      <td>6012</td>
      <td>在 JPush 服务 stop 状态下设置了 tag 或 alias 或手机号码</td>
      <td>开发者可根据这个错误码的信息做相关处理或者提示</td>
    </tr>
    <tr >
      <td>6013</td>
      <td>用户设备时间轴异常</td>
      <td>设备本地时间轴异常变化影响了设置手机号码</td>
    </tr>
    <tr >
      <td>6014</td>
      <td>网络繁忙</td>
      <td>网络繁忙，本次请求失败，请重新发起请求</td>
    </tr>
    <tr >
      <td>6015</td>
      <td>黑名单</td>
      <td>用户被拉入黑名单，请联系 support 解除</td>
    </tr>
    <tr >
      <td>6016</td>
      <td>该用户无效</td>
      <td>失效用户请求失败</td>
    </tr>
    <tr >
      <td>6017</td>
      <td>该请求无效</td>
      <td><li>本次请求出现异常参数，请求无效<li>2020/03/10 日新增：别名绑定的设备数超过限制，最高允许绑定 10 个，更多请联系商务</td>
    </tr>
	 <tr >
      <td>6018</td>
      <td>Tags 过多</td>
      <td>该用户 tags 已设置超过 1000 个，不能再设置</td>
    </tr>
    <tr >
      <td>6019</td>
      <td>获取 Tags 失败</td>
      <td>在获取全部 tags 时发生异常</td>
    </tr>
	  <tr >
      <td>6020</td>
      <td>请求失败</td>
      <td>发生了特殊问题导致请求失败</td>
    </tr>
    <tr >
      <td>6021</td>
      <td>上一次的 tags 请求还在等待响应，暂时不能执行下一次请求</td>
      <td>多次调用 tag 相关的 API，请在获取到上一次调用回调后再做下一次操作；在未取到回调的情况下，等待 20 秒后可做下一次操作</td>
    </tr>
	 <tr >
      <td>6022</td>
      <td>上一次的 alias 请求还在等待响应，暂时不能执行下一次请求</td>
      <td>多次调用 alias 相关的 API，请在获取到上一次调用回调后再做下一次操作；在未取到回调的情况下，等待 20 秒后可做下一次操作</td>
    </tr>
    <tr >
      <td>6023</td>
      <td>手机号码不合法</td>
      <td>只能以 “+” 或者数字开头，后面的内容只能包含 “-” 和数字</td>
    </tr>
    <tr >
      <td>6024</td>
      <td>服务器内部错误</td>
      <td>服务器内部错误，过一段时间再重试</td>
    </tr>
    <tr >
      <td>6025</td>
      <td>手机号码太长</td>
      <td>手机号码过长，目前极光检测手机号码的最大长度为 20</td>
    </tr>
    <tr >
			<td>6027</td>
			<td>别名绑定的设备数超过限制</td>
			<td>3.3.2 版本新增的错误码；极光于 2020/03/10 对「别名设置」的上限进行限制，最多允许绑定 10 个设备，如需更高上限，请联系商务</td>
		</tr>
		 <tr >
			<td>6036</td>
			<td>属性操作权限限制</td>
			<td>4.8.0 版本新增的错误码；该 appkey 未开通用户属性功能，如需要，请联系商务</td>
		</tr>
		 <tr >
			<td>6037</td>
			<td>属性操作参数错误</td>
			<td>请检查属性参数类型格式是否正确；属性名应为 NSString 类型，属性值只支持 NSString、NSNumber、NSDate 类型</td>
		</tr>
		 <tr >
			<td>6038</td>
			<td>上一次的 property 请求还在等待响应，暂时不能执行下一次请求</td>
			<td> 多次调用 property 相关的 API，请在获取到上一次调用回调后再做下一次操作；在未取到回调的情况下，等待 20 秒后可做下一次操作</td>
		</tr>
		<tr >
			<td>6039</td>
			<td>liveActivity的PushToken长度超过限制</td>
			<td> 检查PushToken是否正确传值 </td>
		</tr>
		<tr >
			<td>6040</td>
			<td>liveActivity的标识长度超出限制或者未填写，liveActivity标识最多 64 个字节</td>
			<td> 检查liveActivity标识是否正确传值 </td>
		</tr>
		<tr >
			<td>6041</td>
			<td>liveActivity PushToken 设置过于频繁</td>
			<td> 请 等待 60 秒 再重试 </td>
		</tr>
		<tr >
			<td>6042</td>
			<td>liveActivity PushToken 设置数量超过限制</td>
			<td> 请检查接口调用是否正常 </td>
		</tr>
    <tr >
      <td>7000</td>
      <td>地理围栏过期</td>
      <td>当前时间超过设置的过期时间</td>
    </tr>
    <tr >
      <td>7001</td>
      <td>地理围栏不存在</td>
      <td>逻辑是触发地理围栏的时候，本地缓存列表没有查找到对应的 geofenceid</td>
    </tr>

  </table>
</div>

