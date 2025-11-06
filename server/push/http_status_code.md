# HTTP Status Codes

This document defines the HTTP status code specification for JPush REST API.  
The new version of JPush Push API v3 complies with this specification. JPush Report API also complies with this specification.

## Status Code Definitions

<div class="table-d" align="center" >
	<table border="1" width = "100%">
		<tr  bgcolor="#D3D3D3" >
			<th >Code</th>
			<th >Description</th>
			<th >Detailed Explanation</th>
		</tr>
		<tr >
			<td>200</td>
			<td>OK</td>
			<td>Success!</td>
		</tr>
		<tr >
			<td>400</td>
			<td>Bad Request</td>
			<td>The request is invalid. The corresponding description will explain the reason.</td>
		</tr>
		<tr >
			<td>401</td>
			<td>Unauthorized</td>
			<td>No authentication information or authentication failed</td>
		</tr>
		<tr >
			<td>403</td>
			<td>Forbidden</td>
			<td>The request is understood but not accepted. The corresponding description will explain the reason.</td>
		</tr>
		<tr >
			<td>404</td>
			<td>Not Found</td>
			<td>Resource does not exist, the requested user does not exist, the requested format is not supported.</td>
		</tr>
		<tr >
			<td>405</td>
			<td>Method Not Allowed</td>
			<td>The interface does not support this method of request.</td>
		</tr>
		<tr >
			<td>410</td>
			<td>Gone</td>
			<td>The requested resource has been deprecated. Please refer to related announcements.</td>
		</tr>
		<tr >
			<td>429</td>
			<td>Too Many Requests</td>
			<td>The request exceeds the rate limit. The corresponding description will explain the specific reason.</td>
		</tr>
		<tr >
			<td>500</td>
			<td>Internal Server Error</td>
			<td>Internal server error. Please contact us to resolve the issue as soon as possible.</td>
		</tr>
		<tr >
			<td>502</td>
			<td>Bad Gateway</td>
			<td>The business server is offline or being upgraded. Please try again later.</td>
		</tr>
		<tr >
			<td>503</td>
			<td>Service Unavailable</td>
			<td>The server cannot respond to the request. Please try again later.</td>
		</tr>
		<tr >
			<td>504</td>
			<td>Gateway Timeout</td>
			<td>The server is running but cannot respond to the request. Please try again later.</td>
		</tr>
	</table>
</div>


## Followed Specifications

+ 200 definitely means correct. All exceptions do not use 200 status code
+ For business logic errors, use 4xx with a specific error code when possible, otherwise use 400.
+ For server-side internal errors, use 500 when no specific error code exists.
+ For business exceptions, return content uses JSON format to define error information.

## Documentation References

+ [Twitter Status Codes](https://developer.twitter.com/en/docs/twitter-ads-api/response-codes)
+ [Wikipedia HTTP Status Codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)



