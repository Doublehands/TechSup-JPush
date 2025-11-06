# HarmonyOS SDK Error Codes

## JiGuang Channel Error Code Definition

<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th >Code</th>
            <th >Description</th>
            <th>Detailed Explanation</th>
        </tr>
        <tr >
            <td>1005</td>
            <td>Package name and AppKey do not match</td>
            <td>Please check whether package name configured on client is consistent with package name configured under application corresponding to appkey on official website</td>
        </tr>
        <tr >
            <td>1008</td>
            <td>AppKey illegal</td>
            <td>Please check appkey in application information on official website, confirm no error</td>
        </tr>
        <tr >
            <td>1009</td>
            <td><li>No application created under current appkey<li>SDK version you are using is outdated</td>
            <td><li>Please check application details on official website<li>Update JiGuang SDK integrated in application to latest</td>
        </tr>
        <tr >
            <td>6001</td>
            <td>Invalid setting</td>
            <td>tag/alias interface reports this error code indicating tag/alias parameters cannot be empty</td>
        </tr>
        <tr >
            <td>6002</td>
            <td>Setting timeout</td>
            <td>Suggest retry, generally occurs when network is poor, initialization not completed yet</td>
        </tr>
        <tr >
            <td>6003</td>
            <td>alias string illegal</td>
            <td>Valid alias, tag composition: letters (case sensitive), numbers, underscores, Chinese characters, special characters@!#$&*+=.|</td>
        </tr>
        <tr >
            <td>6004</td>
            <td>alias too long, maximum 40 bytes</td>
            <td>Chinese UTF-8 is 3 bytes</td>
        </tr>
        <tr >
            <td>6005</td>
            <td>One tag string illegal</td>
            <td>Valid alias, tag composition: letters (case sensitive), numbers, underscores, Chinese characters, special characters@!#$&*+=.|</td>
        </tr>
        <tr >
            <td>6006</td>
            <td>One tag too long, one tag maximum 40 bytes</td>
            <td>Chinese UTF-8 is 3 bytes</td>
        </tr>
        <tr >
            <td>6007</td>
            <td>tags number exceeds limit, maximum 1000</td>
            <td>This is limit for one device, global tag number for one application has no limit</td>
        </tr>
        <tr >
            <td>6008</td>
            <td>tag exceeds total length limit</td>
            <td>tag/alias interface maximum length is 5000 bytes</td>
        </tr>
        <tr >
            <td>6009</td>
            <td>Unknown error</td>
            <td>PushService startup exception caused by permission issues, client log will have detailed error information, can troubleshoot accordingly</td>
        </tr>
        <tr >
            <td>6011</td>
            <td>Operations too frequent in short time</td>
            <td>Set tag/alias/property more than 10 times within 10s, or set mobile number more than 3 times within 10s</td>
        </tr>
        <tr >
            <td>6014</td>
            <td>Server busy, suggest retry</td>
            <td>Server busy, suggest retry</td>
        </tr>
        <tr >
            <td>6015</td>
            <td>appkey in blacklist</td>
            <td>This appkey is in blacklist, please contact support to remove</td>
        </tr>
        <tr >
            <td>6016</td>
            <td>Invalid user</td>
            <td>Invalid user</td>
        </tr>
        <tr >
            <td>6017</td>
            <td>Invalid request</td>
            <td>Number of devices bound to alias exceeds limit, maximum 10 allowed, for more contact sales</td>
        </tr>
        <tr >
            <td>6018</td>
            <td>Too many Tags</td>
            <td>This device has set more than 1000 tags, suggest clearing some tags first</td>
        </tr>
        <tr >
            <td>6019</td>
            <td>Query request expired</td>
            <td>Query request expired</td>
        </tr>
        <tr >
            <td>6020</td>
            <td>tag/alias operation paused</td>
            <td>Suggest setting again after a while</td>
        </tr>
        <tr >
            <td>6021</td>
            <td>tags operation in progress, temporarily cannot perform other tags operations</td>
            <td>Multiple calls to tag related API, please do next operation after getting callback from previous call; if callback not received, wait 20 seconds before next operation</td>
        </tr>
        <tr >
            <td>6022</td>
            <td>alias operation in progress, temporarily cannot perform other alias operations</td>
            <td>Multiple calls to alias related API, please do next operation after getting callback from previous call; if callback not received, wait 20 seconds before next operation</td>
        </tr>
         <tr >
            <td>6024</td>
            <td>Server internal error</td>
            <td>Server internal error, retry after a while</td>
        </tr>
        <tr >
            <td>6027</td>
            <td>Number of devices bound to alias exceeds limit</td>
            <td>Limit on「Alias Setting」upper limit, maximum 10 devices allowed to bind, if higher limit needed, please contact sales</td>
        </tr>
        <tr >
			<td>6036</td>
			<td>Property operation permission restricted</td>
			<td>This appkey has not enabled user property function, if needed, please contact sales</td>
		</tr>
		 <tr >
			<td>6037</td>
			<td>Property operation parameter error</td>
			<td>Please check whether property parameter type format is correct; property name should be string type, property value only supports string, number, bool, datetime types</td>
		</tr>
		 <tr >
			<td>6038</td>
			<td>Previous property request still waiting for response, temporarily cannot execute next request</td>
			<td>Multiple calls to property related API, please do next operation after getting callback from previous call; if callback not received, can do next operation after waiting 20 seconds</td>
		</tr>
    </table>
</div>

