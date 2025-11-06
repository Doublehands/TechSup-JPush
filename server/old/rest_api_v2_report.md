# Report API 

The Received API uses msg_id as a parameter to retrieve delivery statistics for that msg_id.

If one API call pushes to many targets (such as a broadcast push), the statistics returned by this API will continue to increase as clients continue to receive the message.

Delivery statistics for each push message are kept for up to 10 days. That is, delivery statistics will be cleared 10 days after a message push is initiated.

### API Endpoint

https://report.jpush.cn

```
(Message) Note: Only https access is supported, direct http access is not supported.
```

### Resource

GET /v2/received

### Example Request

	curl -v https://report.jpush.cn/v2/received?msg_ids=1613113584,1229760629,1174658841,1174658641 -u "7d431e42dfa6a6d693ac2d04:5e987ac6d2e04d95a9d8f0d1"
	 
	< GET /v2/received?msg_ids=1613113584,1229760629,1174658841,1174658641 HTTP/1.1
	< Authorization: Basic N2Q0MzFlNDJkZmE2YTZkNjkzYWMyZDA0OjVlOTg3YWM2ZDJlMDRkOTVhOWQ4ZjBkMQ==


### Request Params

+ msg_ids: List of msg_id returned by Push API, multiple msg_ids separated by commas, supports up to 100 msg_ids.
+ HTTP Header Authorization value: Basic base64_auth_string
	+ base64_auth_string generation rule: base64(appKey:masterSecret) 
	+ Note that appKey and masterSecret are separated by ":" colon
	+ Please refer to the specification: [HTTP Basic Authentication.](http://zh.wikipedia.org/zh/HTTP基本认证)


### Example Response


	< HTTP/1.1 200 OK 
	< Content-Type: application/json
	< 
	[  {"android_received":62,
	    "ios_apns_sent":11,
	    "msg_id":1613113584},
	   {"android_received":56,
	     "ios_apns_sent":33,
	     "msg_id":1229760629},
	   {"android_received":null,
	    "ios_apns_sent":14,
	    "msg_id":1174658841},
	   {"android_received":32,
	    "ios_apns_sent":null,
	    "msg_id":1174658641}
	]


### Response Params

JSON Array.

+ android_received: Android delivery count. null if no data available.
+ ios_apns_sent: iOS push success count. null if no data available.

### Example Error Response

	< HTTP/1.1 401 Unauthorized
	< Content-Type: application/json
	< 
	{
	  "error": {
	        "code": 3001, 
	        "message": "Basic authentication failed"
	     }
	}

### HTTP Status Code

Reference documentation: [HTTP-Status-Code](http://zh.wikipedia.org/zh/HTTP基本认证)

### Error Code Definitions

| Code | Description	| Detailed Explanation |
| ----| ---- | ---- |
|10|System internal error||	 
|3001	|HTTP Basic authorization failed.|Please refer to API documentation for details
|3002	|msg_ids parameter does not exist	 


