# App-Create-API
## Create App
### Function Description

Facilitates developers to create App

### Call Address

POST https://admin.jpush.cn/v1/app

### Request Example

	curl  -X POST -v https://admin.jpush.cn/v1/app
		  -H 'Content-type: application/json'
		  -u 'd61988533983cbc7a2eceb0a:fb3ea2a1830d9731ef202a8f'
		  -d '{"app_name":"myapp","android_package":"cn.jpush.app","group_name":"groupOne"}'
		  
	> POST /v1/app HTTP/1.1
	> Authorization: Basic ZDYxOTg4NTMzOTgzY2JjN2EyZWNlYjBhOmZiM2VhMmExODMwZDk3MzFlZjIwMmE4Zg==
	
	
### Response Example

	< HTTP/1.1 200 OK
	< Content-Type: application/json
	{"app_key":"dc51b6829206b2736e7e6d63","is_new_created":true,"android_package":"cn.jpush.app"}
	
	
## Request Parameters

### Request Header

Value of HTTP Header Authorization: Basic base64_auth_string

+ base64_auth_string generation rule is: base64(dev_key:dev_secret), dev_key and dev_secret please log into official website account page to obtain.
+ Pay attention dev_key and dev_secret are separated by ":" colon in middle
+ Please refer to related specification documentation: [HTTP Basic Authentication](http://zh.wikipedia.org/zh/HTTP基本认证).

### Request Body

Request parameter is an App object, expressed in JSON format, containing following field information:


Parameter Name           | Type          |Required  |Description
---------------- | ------------  | -------- | ------------
app_name         |string 	      | Yes       |Application name
android_package  |string 	      | Yes       |Application package name (Android)
group_name       |string 	      | No       |Application group name

	{"app_name":"myapp","android_package":"cn.jpush.app","group_name":"groupOne"}

## Response Parameters

Parameter Name          | Description         |Description
---------------- | ----------- | ------------
app_key          |string 	    | Application identifier
android_package  |string 	    | Application package name (Android)
is_new_created   |boolean 	    | 


## HTTP Status Codes and Business Error Codes

### HTTP Status Codes

- HTTP Return codes: [HTTP-Status-Code](http_status_code/)

HTTP Status Code| Code|Description|Detailed Explanation|Prompt Message
----- | ----- | ----- | ----- |------
200||OK|Success!|
405|4001|Only supports HTTP Post method|Get method not supported.|Get HTTP method is not allowed
400|4002|Request parameter illegal|Must correct.|Request parameter {param} is null or empty
400|4003|Request parameter illegal|Must correct, currently only validates android_package.|Request parameter {param} is null or empty
401|4004|Permission validation error: dev_key does not exist|Must correct, please input correct dev_key.|Authentication failed: dev_key does not exist
401|4005|Permission validation error: dev_secret incorrect|Must correct, please input correct dev_secret.|Authentication failed: dev_key and dev_secret are not matched
401|4006|Verification parameter illegal|Not a valid HTTP Basic verification string|Authentication failed: it is not a valid authorization string
500|10|System error||System error





