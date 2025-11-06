# Android SDK Error Codes

## JiGuang Channel Error Code Definitions

<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th >Code</th>
            <th >Description</th>
            <th>Detailed Explanation</th>
        </tr>
        <tr >
            <td>-994</td>
            <td>Network Connection Timeout</td>
            <td>Retry later</td>
        </tr>
        <tr >
            <td>-996</td>
            <td>Network Connection Disconnected</td>
            <td>If device network is confirmed to be normal, it may be due to incorrect package name, and the server forcibly disconnects the client connection</td>
        </tr>
        <tr >
            <td>-997</td>
            <td>Registration Failed/Login Failed</td>
            <td>(Usually caused by no network) If device network is confirmed to be normal and this problem persists, there is another reason: JPush server refuses registration. The reason for this is generally: the Android package name and AppKey of your current App are different from the Android package name and AppKey of the application you registered on the Portal</td>
        </tr>
        <tr >
            <td>1005</td>
            <td>Package Name and AppKey Mismatch</td>
            <td>Please check if the package name configured on the client is consistent with the package name configured under the corresponding Appkey application on the official website</td>
        </tr>
        <tr >
            <td>1008</td>
            <td>Invalid AppKey</td>
            <td>Please check the appkey in this application information on the official website to confirm it is correct</td>
        </tr>
        <tr >
            <td>1009</td>
            <td><li>No Android application created under the current appkey<li>The SDK version you are using is lower than 1.8.2</td>
            <td><li>Please check the application details of this application on the official website<li>Update the JiGuang SDK integrated in the application to the latest</td>
        </tr>
        <tr >
            <td>6001</td>
            <td>Invalid Setting</td>
            <td>Before version 3.0.7, the old interface for setting tag/alias/property should not have all parameters as null. Starting from version 3.0.7, the new tag/alias interface reports this error code indicating that tag/alias/property parameters cannot be empty</td>
        </tr>
        <tr >
            <td>6002</td>
            <td>Setting Timeout</td>
            <td>Retry recommended, generally occurs when network is poor or initialization has not been completed</td>
        </tr>
        <tr >
            <td>6003</td>
            <td>Invalid alias String</td>
            <td>Valid alias and tag composition: letters (case-sensitive), numbers, underscores, Chinese characters, special characters (supported in 2.1.6)@!#$&*+=.|</td>
        </tr>
        <tr >
            <td>6004</td>
            <td>alias Too Long, Maximum 40 Bytes</td>
            <td>Chinese UTF-8 is 3 bytes</td>
        </tr>
        <tr >
            <td>6005</td>
            <td>Invalid tag String</td>
            <td>Valid alias and tag composition: letters (case-sensitive), numbers, underscores, Chinese characters, special characters (supported in 2.1.6)@!#$&*+=.|</td>
        </tr>
        <tr >
            <td>6006</td>
            <td>A tag is Too Long, Maximum 40 Bytes per tag</td>
            <td>Chinese UTF-8 is 3 bytes</td>
        </tr>
        <tr >
            <td>6007</td>
            <td>tags Number Exceeds Limit, Maximum 1000</td>
            <td>This is a limit for one device, there is no limit on the global number of tags for an application</td>
        </tr>
        <tr >
            <td>6008</td>
            <td>tag Total Length Limit Exceeded</td>
            <td>In version 3.0.7, the new tag/alias interface has a maximum length of 5000 bytes, the old tag/alias interface has a maximum total length of 7000 bytes</td>
        </tr>
        <tr >
            <td>6009</td>
            <td>Unknown Error</td>
            <td>PushService startup exception caused by permission issues, the client log will have detailed error information for troubleshooting</td>
        </tr>
        <tr >
            <td>6011</td>
            <td>Operation Too Frequent in Short Time</td>
            <td>Setting tag/alias/property more than 10 times within 10s, or setting phone number more than 3 times within 10s</td>
        </tr>
        <tr >
            <td>6012</td>
            <td>Set tag or alias or Phone Number While JPush Service is in stop State</td>
            <td>New error code in version 3.0.0. After calling stopPush, you must call resumePush to restore the service before calling other APIs. Developers can handle or prompt based on this error code information</td>
        </tr>
        <tr >
            <td>6013</td>
            <td>User Device Timeline Abnormal</td>
            <td>New error code in version 3.0.6, abnormal changes in device local timeline affect setting frequency</td>
        </tr>
        <tr >
            <td>6014</td>
            <td>Server Busy, Retry Recommended</td>
            <td>New error code in version 3.0.7</td>
        </tr>
        <tr >
            <td>6015</td>
            <td>appkey is in Blacklist</td>
            <td>New in version 3.0.7, this appkey is in the blacklist, please contact support to remove</td>
        </tr>
        <tr >
            <td>6016</td>
            <td>Invalid User</td>
            <td>New error code in version 3.0.7</td>
        </tr>
        <tr >
            <td>6017</td>
            <td>Invalid Request</td>
            <td>New error code in version 3.0.7; Added on 2020/03/10: the number of devices bound to alias exceeds the limit, up to 10 allowed, contact sales for more</td>
        </tr>
        <tr >
            <td>6018</td>
            <td>Too Many Tags</td>
            <td>New in version 3.0.7, the number of tags set for this device exceeds 1000, it is recommended to clear some tags first</td>
        </tr>
        <tr >
            <td>6019</td>
            <td>Query Request Expired</td>
            <td>New error code in version 3.0.7</td>
        </tr>
        <tr >
            <td>6020</td>
            <td>tag/alias Operation Suspended</td>
            <td>New error code in version 3.0.7, it is recommended to set again after a while</td>
        </tr>
        <tr >
            <td>6021</td>
            <td>tags Operation in Progress, Other tags Operations Cannot be Performed Temporarily</td>
            <td>New error code in version 3.0.7. Multiple calls to tag-related APIs, please perform the next operation after receiving the callback from the previous call; if the callback is not received, wait 20 seconds before performing the next operation</td>
        </tr>
        <tr >
            <td>6022</td>
            <td>alias Operation in Progress, Other alias Operations Cannot be Performed Temporarily</td>
            <td>New error code in version 3.0.7. Multiple calls to alias-related APIs, please perform the next operation after receiving the callback from the previous call; if the callback is not received, wait 20 seconds before performing the next operation</td>
        </tr>
         <tr >
            <td>6023</td>
            <td>Invalid Phone Number</td>
            <td>New error code in version 3.1.1; can only start with "+" or digits; subsequent content can only contain "-" and digits</td>
        </tr>
         <tr >
            <td>6024</td>
            <td>Server Internal Error</td>
            <td>New error code in version 3.1.1; server internal error, retry after a while</td>
        </tr>
         <tr >
            <td>6025</td>
            <td>Phone Number Too Long</td>
            <td>New error code in version 3.1.1; phone number is too long, currently JiGuang detects a maximum phone number length of 20</td>
        </tr>
        <tr >
            <td>6026</td>
            <td>Data Packet Too Large</td>
            <td>New error code in version 3.1.5; data packet is too large, currently JiGuang supports a maximum data communication packet size of 8128</td>
        </tr>
        <tr >
            <td>6027</td>
            <td>Number of Devices Bound to alias Exceeds Limit</td>
            <td>New error code in version 3.5.8; JiGuang limited the upper limit of "alias setting" on 2020/03/10, allowing a maximum of 10 devices to be bound. For a higher limit, please contact sales</td>
        </tr>
        <tr >
			<td>6036</td>
			<td>Property Operation Permission Restricted</td>
			<td>New error code in version 4.8.0; this appkey has not enabled user property function. If needed, please contact sales</td>
		</tr>
		 <tr >
			<td>6037</td>
			<td>Property Operation Parameter Error</td>
			<td>Please check if the property parameter type format is correct; property name should be string type, property value only supports string, number, bool, datetime types</td>
		</tr>
		 <tr >
			<td>6038</td>
			<td>Previous property Request Still Waiting for Response, Cannot Execute Next Request Temporarily</td>
			<td>Multiple calls to property-related APIs, please perform the next operation after receiving the callback from the previous call; if the callback is not received, the next operation can be performed after waiting 20 seconds</td>
		</tr>
    </table>
</div>
