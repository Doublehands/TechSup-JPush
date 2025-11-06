# Application Management API
JPush Admin API provides developers with operations to create/delete apps, upload certificates, and other functions.  
This type of API address is uniformly: https://admin.jpush.cn/v1/

**Note: Admin API is not yet fully open. If you want to experience this function, please** [contact us](https://www.jiguang.cn/accounts/business_contact?fromPage=push).


<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px;">
<p>Request header definition:</p>
<ul style="margin-bottom: 0;">
<li>HTTP Header Authorization value: Basic base64_auth_string;</li>
<li>base64_auth_string generation rule is: base64(dev_key:dev_secret), dev_key and dev_secret can be obtained by logging into the official website on the developer account page;</li>
<li>Note that dev_key and dev_secret are separated by a ":" colon.</li>
</ul>
</div>

Please refer to the relevant specification documentation: [HTTP Basic Authentication](http://zh.wikipedia.org/zh/HTTP基本认证).

## Create JPush App

### Feature Description  
Create an app under the developer account

### API Address

POST https://admin.jpush.cn/v1/app

### Request Example

```
	curl  -X POST -v https://admin.jpush.cn/v1/app
		  -H 'Content-type: application/json'
		  -u 'd61988533983cbc7a2eceb0a:fb3ea2a1830d9731ef202a8f'
		  -d '{"app_name":"myapp","android_package":"cn.jpush.app","group_name":"groupOne"}'

	> POST /v1/app HTTP/1.1
	> Authorization: Basic ZDYxOTg4NTMzOTgzY2JjN2EyZWNlYjBhOmZiM2VhMmExODMwZDk3MzFlZjIwMmE4Zg==
```



**Request Parameters**

Request parameters are an App object, expressed in JSON format, containing the following field information:


Parameter Name           | Type          | Required  | Description
---------------- | ------------  | -------- | ------------
app_name         |string 	      | Yes       | Application name
android_package  |string 	      | Yes       | Application package name (Android)
group_name       |string 	      | No       | Application group name

```
	{"app_name":"myapp","android_package":"cn.jpush.app","group_name":"groupOne"}
```

### Response Example

```
	< HTTP/1.1 200 OK
	< Content-Type: application/json
	{"app_key":"dc51b6829206b2736e7e6d63","is_new_created":true,"android_package":"cn.jpush.app"}
```

**Response Parameters**

Parameter Name          | Type         | Description
---------------- | ----------- | ------------
app_key          |string 	    | Application identifier
android_package  |string 	    | Application package name (Android)
is_new_created   |boolean 	    |
master_secret    |string       |  Used with AppKey for server-side API calls to achieve authentication.            

## App Deletion

### Feature Description

Delete specified app under developer account

### API Address

POST https://admin.jpush.cn/v1/app/{appKey}/delete

### Request Example

```
    curl https://admin.jpush.cn/v1/app/ffbb0932c267d938941e470b/delete
         -X POST
         -u devKey:devSecret
```

### Response Example

```
    Error:{"error":{"code":1015,"message":"app delete fail"}}
    Success:{"success":"Synchronized success"}
```


## Certificate Upload

### Feature Description

Developers can use this API to upload certificates to corresponding JPush app

### API Address

POST https://admin.jpush.cn/v1/app/{appKey}/certificate

### Request Example

```
    curl https://admin.jpush.cn/v1/app/ffbb0932c267d938941e470b/certificate
         -F "devCertificatePassword=your dev certificate passowrd"
         -F "proCertificatePassword=your pro certificate passowrd"
         -F "devCertificateFile=@your dev certificate file"
         -F "proCertificateFile=@your pro certificate file"
         -u '{devKey}:{devSecret}'
```

   If there is no dev certificate or pro certificate, then no corresponding -F parameter and corresponding password are needed. Request example with only dev certificate:

```
    curl https://admin.jpush.cn/v1/app/ffbb0932c267d938941e470b/certificate
         -F "devCertificatePassword=your dev certificate passowrd"
         -F "devCertificateFile=@your dev certificate file"
         -u 'devKey:devSecret'
```

**Request Parameters**

Parameter Name                 | Type           | Description
----------------------  | ------------  | ----------
devCertificatePassword  |string 	    | Dev certificate password
proCertificatePassword  |string 	    | Pro certificate password
devCertificateFile      | File 	        | Dev certificate file
proCertificateFile      | File 	        | Pro certificate file

### Response Example

```
    Error:{"error":{"code":1012,"message":"certificate invalid"}}
    Success:{"success":"Synchronized success"}
```

**Response Parameters**

Parameter Name          | Description         | Description
---------------- | ----------- | ------------
code             |int 	       | Return code
message          |string 	   | Response message


## Error Codes

HTTP Status Code| Error Code| Description|
----- | ----- | ----- |
200|- |Success!|
200|1010| Certificate already exists|
200|1012| Certificate invalid|
200|1013| appkey invalid|
200|1014| No certificate file in parameters|
200|1015| App deletion failed|
405|4001| Only HTTP Post method supported|
400|4002| Request parameters are empty|
400|4003| Request parameters illegal|
401|4004| Permission verification error: dev_key does not exist|
401|4005| Permission verification error: dev_secret incorrect|
401|4007| Permission not enabled|
500|10| System error|

Reference documentation: [HTTP-Status-Code](http_status_code)
