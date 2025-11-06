# HarmonyOS SDK 错误码

## 极光通道错误码定义

<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th >Code</th>
            <th >描述</th>
            <th>详细解释</th>
        </tr>
        <tr >
            <td>1005</td>
            <td>包名和 AppKey 不匹配</td>
            <td>请检查客户端配置的包名与官网对应 Appkey 应用下配置的包名是否一致</td>
        </tr>
        <tr >
            <td>1008</td>
            <td>AppKey 非法</td>
            <td>请到官网检查此应用信息中的 appkey，确认无误</td>
        </tr>
        <tr >
            <td>1009</td>
            <td><li>当前的 appkey 下没有创建应用<li>你所使用的 SDK 版本较低</td>
            <td><li>请到官网检查此应用的应用详情<li>更新应用中集成的极光 SDK 至最新</td>
        </tr>
        <tr >
            <td>6001</td>
            <td>无效的设置</td>
            <td>tag/alias 接口报此错误码表示 tag/alia 参数不能为空</td>
        </tr>
        <tr >
            <td>6002</td>
            <td>设置超时</td>
            <td>建议重试，一般出现在网络不佳、初始化尚未完成时</td>
        </tr>
        <tr >
            <td>6003</td>
            <td>alias 字符串不合法</td>
            <td>有效的别名、标签组成：字母（区分大小写）、数字、下划线、汉字、特殊字符@!#$&*+=.|</td>
        </tr>
        <tr >
            <td>6004</td>
            <td>alias 超长，最多 40 个字节</td>
            <td>中文 UTF-8 是 3 个字节</td>
        </tr>
        <tr >
            <td>6005</td>
            <td>某一个 tag 字符串不合法</td>
            <td>有效的别名、标签组成：字母（区分大小写）、数字、下划线、汉字、特殊字符@!#$&*+=.|</td>
        </tr>
        <tr >
            <td>6006</td>
            <td>某一个 tag 超长，一个 tag 最多 40个字节</td>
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
            <td>tag/alias 接口最长度最多 5000 字节</td>
        </tr>
        <tr >
            <td>6009</td>
            <td>未知错误</td>
            <td>由于权限问题，导致的 PushService 启动异常，客户端日志中将有详细的报错信息，可据此排查</td>
        </tr>
        <tr >
            <td>6011</td>
            <td>短时间内操作过于频繁</td>
            <td>10s 内设置 tag/alias/property 大于 10 次，或 10s 内设置手机号码大于 3 次</td>
        </tr>
        <tr >
            <td>6014</td>
            <td>服务器繁忙,建议重试</td>
            <td>服务器繁忙,建议重试</td>
        </tr>
        <tr >
            <td>6015</td>
            <td>appkey 在黑名单中</td>
            <td>该 appkey 在黑名单中，请联系 support 解除</td>
        </tr>
        <tr >
            <td>6016</td>
            <td>无效用户</td>
            <td>无效用户</td>
        </tr>
        <tr >
            <td>6017</td>
            <td>无效请求</td>
            <td>别名绑定的设备数超过限制，最高允许绑定 10 个，更多请联系商务</td>
        </tr>
        <tr >
            <td>6018</td>
            <td>Tags 过多</td>
            <td>该设备设置的 tag 数超过 1000 个，建议先清除部分 tag</td>
        </tr>
        <tr >
            <td>6019</td>
            <td>查询请求已过期</td>
            <td>查询请求已过期</td>
        </tr>
        <tr >
            <td>6020</td>
            <td>tag/alias 操作暂停</td>
            <td>建议过一段时间再设置</td>
        </tr>
        <tr >
            <td>6021</td>
            <td>tags 操作正在进行中，暂时不能进行其他 tags 操作</td>
            <td>多次调用 tag 相关的 API，请在获取到上一次调用回调后再做下一次操作；在未取到回调的情况下，等待 20 秒后再做下一次操作</td>
        </tr>
        <tr >
            <td>6022</td>
            <td>alias 操作正在进行中，暂时不能进行其他 alias 操作</td>
            <td>多次调用 alias 相关的 API，请在获取到上一次调用回调后再做下一次操作；在未取到回调的情况下，等待 20 秒后再做下一次操作</td>
        </tr>
         <tr >
            <td>6024</td>
            <td>服务器内部错误</td>
            <td>服务器内部错误，过一段时间再重试</td>
        </tr>
        <tr >
            <td>6027</td>
            <td>别名绑定的设备数超过限制</td>
            <td>对「别名设置」的上限进行限制，最多允许绑定 10 个设备，如需更高上限，请联系商务</td>
        </tr>
        <tr >
			<td>6036</td>
			<td>属性操作权限限制</td>
			<td>该 appkey 未开通用户属性功能，如需要，请联系商务</td>
		</tr>
		 <tr >
			<td>6037</td>
			<td>属性操作参数错误</td>
			<td>请检查属性参数类型格式是否正确；属性名应为 string 类型，属性值只支持 string、number、bool、datetime 类型</td>
		</tr>
		 <tr >
			<td>6038</td>
			<td>上一次的 property 请求还在等待响应，暂时不能执行下一次请求</td>
			<td>多次调用 property 相关的 API，请在获取到上一次调用回调后再做下一次操作；在未取到回调的情况下，等待 20 秒后可做下一次操作</td>
		</tr>
    </table>
</div>
