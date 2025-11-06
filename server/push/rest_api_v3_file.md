# File Management API

## Overview

API level support for file push functionality, refer to [File Push](/jpush/server/push/rest_api_v3_push_advanced#文件推送-api) for specific push methods;

This module API is mainly for file upload, query, and delete operations;

Before calling the file push interface to push, you must first upload the file through this module interface to get the file unique identifier (file_id) before you can push.    

### API Domain

https://api.jpush.cn/v3/files

### Authentication
- For details, see the [Authentication Method](/jpush/server/push/server_overview#鉴权方式) description in REST API Overview.

- Starting from August 11, 2020, newly added support for base64(dev_key:dev_secret) authentication. When using base64(dev_key:dev_secret) authentication, developers are required to have opened VIP file application group push permission through the JPush platform. Only developers with permission enabled can call various interfaces of fileapi through dev_key, otherwise error code 1105 will be returned.

  - dev_key and dev_secret correspond to: "Developer Identifier (DevKey)" and "API DevSecret" in the personal account information on JPush official website.

## Upload File

You can write the alias or registration_id values to be pushed to a local file first, then upload the local file to JPush server, and then you can directly specify the file to push later.

### API Address

POST https://api.jpush.cn/v3/files/{type}

### Request Example

```
curl -F "filename=@registration_id.txt" -F "ttl=720" https://api.jpush.cn/v3/files/registration_id -u "115cc609860982ede0e3bdd4:2e2023ade697b989087dcc53"

> POST /v3/files/registration_id HTTP/2
> Host: api.jpush.cn
> Authorization: Basic MTE1Y2M2MDk4NjA5ODJlZGUwZTNiZGQ0OjJlMjAyM2FkZTY5N2I5ODkwODdkY2M1Mw==
> User-Agent: curl/7.64.1
> Accept: */*
> Content-Length: 209
> Content-Type: multipart/form-data; boundary=------------------------6fd6ff237027ae34
```

**Request Parameters**

+ type: File type, currently can be: alias, registration_id, cannot be empty.
+ filename: File name
    + One content per line in the file, ignoring leading and trailing spaces and newline characters of each line as the actual registration_id value or alias value.
    + File only supports txt format, and file content must be utf8 encoded.
    + File size should not exceed 10M.
    + Since file creation, if the `ttl` parameter is not specified, the server will save it for 720 hours (i.e. 30 days) by default. After the validity period expires, the server automatically deletes the file.
    + The number of files within the validity period is not allowed to exceed 20.
+ ttl: File validity period
    + Optional parameter, integer type, unit is hours, default value is 720 hours.
    + Value range is [1,720], i.e. 1 hour to 720 hours (30 days).

### Response Example

```
HTTP/1.1 200

{
"file_id": "8103a4c628a0b98994ec1949-374004a2-bc6c-4abc-bde5-9f1a9671d307"
}
```

**Response Parameters**

+ file_id: File id, used for subsequent delete, query, and push operations.

## Query Valid File List

Get the list of valid files currently saved on JPush server.

### API Address

GET https://api.jpush.cn/v3/files

### Request Example

```
curl -X GET -u "7d431e42dfa6a6d693ac2d04:5e987ac6d2e04d95a9d8f0d1" https://api.jpush.cn/v3/files
```

### Response Example

```
HTTP/1.1 200

{
    "total_count": 3,
    "files": [
        {"file_id": "xxxx-xxxx", "type": "alias", "create_time": "2019-10-12 13:36:55", "expire_time": "2019-10-19 13:36:57", "file_name": "xxx"},
        {"file_id": "xxxx-xxxx", "type": "registration_id", "create_time": "2019-10-13 13:36:55", "expire_time": "2019-10-20 13:36:57", "file_name": "xxx"},
        {...}
    ]
}
```

**Response Parameters**

JSON Array

+ total_count: Current number of valid files.
+ files: File list details
    + file_id: File id
    + type: File type, currently only alias and registration_id
    + create_time: File creation (upload) time
    + expire_time: File expiration time, this field is returned when file validity period is set (i.e. ttl parameter is submitted)
    + file_name: File name at upload time (activated since October 14, 2021)

## Delete File

Delete the specified file saved on JPush server.

### API Address

DELETE https://api.jpush.cn/v3/files/{file_id}

### Request Example

```
curl -X DELETE -u "7d431e42dfa6a6d693ac2d04:5e987ac6d2e04d95a9d8f0d1" https://api.jpush.cn/v3/files/7d431e42dfa6a6d693ac2d04-374004a2-bc6c-4abc-bde5-9f1a9671d307
```

### Response Example

```
HTTP/1.1 200
```

**Response Parameters**

N/A

+ Successful deletion returns empty string, http status code is 200.
+ file_id does not exist is treated as success.
+ For immediate push, it is recommended to perform file deletion operation 5 minutes after creating the push task, otherwise the push task may fail.
+ For file scheduled push, after successfully creating a scheduled task, if the file is deleted before the task is executed, the push action will fail when the task is executed.

## Query Specified File Details

Query the detailed information of a specified file saved on JPush server.

### API Address

GET https://api.jpush.cn/v3/files/{file_id}

### Request Example

```
curl  -XGET -u "7d431e42dfa6a6d693ac2d04:5e987ac6d2e04d95a9d8f0d1" https://api.jpush.cn/v3/files/7d431e42dfa6a6d693ac2d04-374004a2-bc6c-4abc-bde5-9f1a9671d307
```

### Response Example

```
HTTP/1.1 200

{
    "file_id": "7d431e42dfa6a6d693ac2d04-374004a2-bc6c-4abc-bde5-9f1a9671d307",
    "type": "alias", // File type
    "create_time": "2019-10-12 13:36:55",    // Creation time
    "expire_time": "2019-10-20 13:36:57",    // File expiration time, this field is returned when file validity period is set (i.e. ttl parameter is submitted)
    "file_name": "test.txt"                  // File name at upload time (activated since October 14, 2021)
}
```

**Response Parameters**

JSON Object

+ file_id: File id
+ type: File type, currently only alias and registration_id
+ create_time: File creation (upload) time
+ expire_time: File expiration time, this field is returned when file validity period is set (i.e. ttl parameter is submitted)
+ file_name: File name at upload time (activated since October 14, 2021)

## Call Return

<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th >Code</th>
            <th >Description</th>
            <th >Detailed Explanation</th>
            <th >HTTP Status Code</th>
        </tr>
        <tr >
            <td>1100</td>
            <td>System internal error</td>
            <td>Server-side internal logic error, please retry later</td>
            <td>500</td>
        </tr>
        <tr >
            <td>1101</td>
            <td>Authentication failed</td>
            <td>Check Appkey and MasterSecret</td>
            <td>400</td>
        </tr>
        <tr >
            <td>1102</td>
            <td>Missing required parameter</td>
            <td>Missing filename field when uploading file</td>
            <td>400</td>
        </tr>
        <tr >
            <td>1103</td>
            <td>Invalid parameter value</td>
            <td>1. Uploaded file is empty<br/>2. Uploaded file is too large<br/>3. File format is incorrect<br/>4. Some lines in the file exceed the 40-byte threshold<br/>5. Validity period range is incorrect<br/>6. Other errors</td>
            <td>400</td>
        </tr>
        <tr >
            <td>1104</td>
            <td>Requested file does not exist</td>
            <td>Server cannot find the corresponding file based on the file_id passed by the caller</td>
            <td>400</td>
        </tr>
        <tr >
            <td>1112</td>
            <td>Number of files exceeds limit</td>
            <td>Valid files for a single appkey cannot exceed 20, exceeding the limit returns this error</td>
            <td>400</td>
        </tr>    
        <tr >
             <td>1105</td>
             <td>No permission</td>
             <td>Developer-level file operation interface related permissions not enabled</td>
             <td>403</td>
        </tr>
    </table>
</div>

## Call Restrictions

+ Maximum number of valid files (currently non-expired) is 20; exceeds will return failure.
+ File size should not exceed 10M
+ Files are saved for up to 30 days
+ Maximum API request frequency is currently 20 times/min
+ The frequency of all file-related interfaces above will affect and consume each other.
