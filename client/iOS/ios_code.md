# iOS SDK Error Codes
## Client Error Code Definition

<A NAME="client_error_code"></a>

<div class="table-d" align="center" >
  <table border="1" width = "100%">
    <tr  bgcolor="#D3D3D3" >
      <th >Code</th>
      <th >Description</th>
      <th >Detailed Explanation</th>
    </tr>
    <tr >
      <td>1005</td>
      <td>AppKey does not exist</td>
      <td>Please check on official website whether application corresponding to Appkey has been deleted</td>
    </tr>
    <tr >
      <td>1008</td>
      <td>AppKey illegal</td>
      <td>Please check Appkey in application details on official website, confirm no error</td>
    </tr>
    <tr >
      <td>1009</td>
      <td><li>No iOS application created under current Appkey<li>SDK version you are using is lower than 2.1.0</td>
      <td><li>Please check application details of this application on official website<li>Update JiGuang SDK integrated in application to latest</td>
    </tr>
        <tr >
      <td>6001</td>
      <td>Invalid setting, tag/alias/property parameters should not all be null</td>
      <td>Set non-null parameters</td>
    </tr>
    <tr >
      <td>6002</td>
      <td>Setting timeout</td>
      <td>Suggest retry, generally occurs when network is poor, initialization not completed yet</td>
    </tr>
    <tr >
      <td>6003</td>
      <td>alias string illegal</td>
      <td>Valid alias, tag composition: letters (case sensitive), numbers, underscores, Chinese characters, special characters (2.1.9 support) @!#$&*+=.|</td>
    </tr>
    <tr >
      <td>6004</td>
      <td>alias too long, maximum 40 bytes</td>
      <td>Chinese UTF-8 is 3 bytes</td>
    </tr>
    <tr >
      <td>6005</td>
      <td>One tag string illegal</td>
      <td>Valid alias, tag composition: letters (case sensitive), numbers, underscores, Chinese characters, special characters (2.1.9 support) @!#$&*+=.|</td>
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
      <td>Total length maximum 7K bytes</td>
    </tr>
    <tr >
      <td>6009</td>
      <td>Unknown error</td>
      <td>SDK encountered unexpected exception, client log will have detailed error information, can troubleshoot accordingly</td>
    </tr>
    <tr >
      <td>6011</td>
      <td>Operations too frequent in short time</td>
      <td>Set tag/alias/property more than 10 times within 10s, or set mobile number more than 3 times within 10s, or set property more than 10 times within 10s </td>
    </tr>
    <tr >
      <td>6012</td>
      <td>Set tag or alias or mobile number when JPush service is in stop state</td>
      <td>Developers can handle or prompt accordingly based on this error code information</td>
    </tr>
    <tr >
      <td>6013</td>
      <td>User device timeline abnormal</td>
      <td>Abnormal changes in device local timeline affected mobile number setting</td>
    </tr>
    <tr >
      <td>6014</td>
      <td>Network busy</td>
      <td>Network busy, this request failed, please resend request</td>
    </tr>
    <tr >
      <td>6015</td>
      <td>Blacklist</td>
      <td>User added to blacklist, please contact support to remove</td>
    </tr>
    <tr >
      <td>6016</td>
      <td>This user invalid</td>
      <td>Invalid user request failed</td>
    </tr>
    <tr >
      <td>6017</td>
      <td>This request invalid</td>
      <td><li>This request has abnormal parameters, request invalid<li>New on 2020/03/10: Number of devices bound to alias exceeds limit, maximum 10 allowed, for more contact sales</td>
    </tr>
	 <tr >
      <td>6018</td>
      <td>Too many Tags</td>
      <td>This user has set more than 1000 tags, cannot set more</td>
    </tr>
    <tr >
      <td>6019</td>
      <td>Get Tags failed</td>
      <td>Exception occurred when getting all tags</td>
    </tr>
	  <tr >
      <td>6020</td>
      <td>Request failed</td>
      <td>Special problem caused request to fail</td>
    </tr>
    <tr >
      <td>6021</td>
      <td>Previous tags request still waiting for response, temporarily cannot execute next request</td>
      <td>Multiple calls to tag related API, please do next operation after getting callback from previous call; if callback not received, can do next operation after waiting 20 seconds</td>
    </tr>
	 <tr >
      <td>6022</td>
      <td>Previous alias request still waiting for response, temporarily cannot execute next request</td>
      <td>Multiple calls to alias related API, please do next operation after getting callback from previous call; if callback not received, can do next operation after waiting 20 seconds</td>
    </tr>
    <tr >
      <td>6023</td>
      <td>Mobile number illegal</td>
      <td>Can only start with "+" or digits, following content can only contain "-" and digits</td>
    </tr>
    <tr >
      <td>6024</td>
      <td>Server internal error</td>
      <td>Server internal error, retry after a while</td>
    </tr>
    <tr >
      <td>6025</td>
      <td>Mobile number too long</td>
      <td>Mobile number too long, currently JiGuang detects maximum mobile number length is 20</td>
    </tr>
    <tr >
			<td>6027</td>
			<td>Number of devices bound to alias exceeds limit</td>
			<td>New error code in version 3.3.2; JiGuang limited「Alias Setting」upper limit on 2020/03/10, maximum 10 devices allowed to bind, if higher limit needed, please contact sales</td>
		</tr>
		 <tr >
			<td>6036</td>
			<td>Property operation permission restricted</td>
			<td>New error code in version 4.8.0; This appkey has not enabled user property function, if needed, please contact sales</td>
		</tr>
		 <tr >
			<td>6037</td>
			<td>Property operation parameter error</td>
			<td>Please check whether property parameter type format is correct; property name should be NSString type, property value only supports NSString, NSNumber, NSDate types</td>
		</tr>
		 <tr >
			<td>6038</td>
			<td>Previous property request still waiting for response, temporarily cannot execute next request</td>
			<td> Multiple calls to property related API, please do next operation after getting callback from previous call; if callback not received, can do next operation after waiting 20 seconds</td>
		</tr>
		<tr >
			<td>6039</td>
			<td>liveActivity PushToken length exceeds limit</td>
			<td> Check if PushToken is passed correctly </td>
		</tr>
		<tr >
			<td>6040</td>
			<td>liveActivity identifier length exceeds limit or not filled, liveActivity identifier maximum 64 bytes</td>
			<td> Check if liveActivity identifier is passed correctly </td>
		</tr>
		<tr >
			<td>6041</td>
			<td>liveActivity PushToken setting too frequent</td>
			<td> Please wait 60 seconds and retry </td>
		</tr>
		<tr >
			<td>6042</td>
			<td>liveActivity PushToken setting quantity exceeds limit</td>
			<td> Please check if interface call is normal </td>
		</tr>
    <tr >
      <td>7000</td>
      <td>Geofence expired</td>
      <td>Current time exceeds set expiration time</td>
    </tr>
    <tr >
      <td>7001</td>
      <td>Geofence does not exist</td>
      <td>Logic is when triggering geofence, corresponding geofenceid not found in local cache list</td>
    </tr>

  </table>
</div>

