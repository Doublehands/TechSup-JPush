# Image API


## Overview

### Feature Description
Needs to be used in conjunction with Push Android SDK v3.9.0 and above. Developers submit images or network resource URLs to JPush server, JPush will adapt to various vendors according to developer needs, and at the same time developers will get the corresponding resource's MediaID from JPush. This MediaID can be used in [Push API v3](rest_api_v3_push/) to achieve unified push of large images, large icons and small icons.



### API Domain
https://api.jpush.cn/v3/images

### Authentication
For details, see the [Authentication Method](/jpush/server/push/server_overview#鉴权方式) description in REST API Overview.

### Call Restrictions
- Uploaded image size should not exceed 2M
- Images are saved for up to 30 days by default (implemented from August 31, 2023, please pay attention developers)
    - Special note: One image corresponds to one image resource media_id
- API request frequency limit is shared with [Push API v3](rest_api_v3_push/) interface

### Channel Support and Requirements
1. Vendor channels that this interface can adapt to: JPush, OPPO, Huawei, Honor and FCM;
2. Starting from August 2023, Xiaomi officially no longer supports dynamically setting small icons, right icons, and large images during push on new devices/systems, and is gradually covering historical devices and applications, which means it no longer supports dynamically setting small icons, right icons, and large images during push;
3. Currently, this interface does not provide file storage services, so please ensure that the submitted image resources can be accessed and meet the requirements;
4. Different channels have different support for different types of images, as shown in the following table:
<div class="table-d" align="center">
    <table border="1" width="100%">
        <tr bgcolor="#D3D3D3">
            <th style="width:10%">&nbsp;</th>
            <th>JPush Channel</th>
            <th style="width:15%">Xiaomi</th>
            <th style="width:15%">OPPO</th>
            <th>Huawei</th>
            <th>Honor</th>
            <th>FCM</th>
        </tr>
        <tr>
            <td>Large Image</td>
            <td>
                1. Supports http<br/>
                2. Supports https<br/>
                3. Supports local resource path, must be relative path of sdcard, need to specify file extension<br/>
            </td>
            <td> - </td>
            <td>
                1. Supports http<br/>
                2. Supports https<br/>
            </td>
            <td> - </td>
            <td> - </td>
            <td>
                1. Supports http<br/>
                2. Supports https<br/>
                3. Supports local resource path, must be relative path of sdcard, need to specify file extension<br/>
            </td>
        </tr>
        <tr>
            <td>Large Icon</td>
            <td>
                1. Supports http<br/>
                2. Supports https<br/>
                3. Supports icon path in drawable resource folder, no need to specify file extension<br/>
            </td>
            <td> - </td>
            <td>
                1. Supports http<br/>
                2. Supports https<br/>
            </td>
            <td>
                1. Supports https<br/>
            </td>
            <td>
                1. Supports https<br/>
            </td>
            <td>
                1. Supports http<br/>
                2. Supports https<br/>
                3. Supports icon path in drawable resource folder, no need to specify file extension<br/>
            </td>
        </tr>
        <tr>
            <td>Small Icon</td>
            <td>
                1. Supports http<br/>
                2. Supports https<br/>
                3. Supports icon path in drawable resource folder, no need to specify file extension<br/>
            </td>
            <td> - </td>
            <td> - </td>
            <td>
                1. Supports local resource path, must submit path starting with /raw/, no need to specify file extension
            </td>
            <td>
                1. Supports local resource path, must submit path starting with /raw/, no need to specify file extension
            </td>
            <td> - </td>
        </tr>
    </table>
</div>

**Note: All above only support jpg, jpeg and png format resources.**





## Add Image (URL Method)

### API Address
POST https://api.jpush.cn/v3/images/byurls

### Feature Description
Add an adaptation by specifying the URL of network image resources

### Request Example
**Request Header**
```
> POST /v3/images/byurls HTTP/1.1
> Content-Type: application/json
> Authorization: Basic MjhhMTBjMDkwNGI1Y2Q2MjJhYWRhZWIxOmU5ZmFhMmM5NzYzZGViZDIwZTdkZTFlYg==
```
**Request Data**
```
{
    "image_type": 2,
    "image_url": "https://xx.com/xx.jpg",
    "oppo_image_url": "https://xx.com/oppo.jpg",
    "xiaomi_image_url": "https://xx.com/xiaomi.jpg",
    "huawei_image_url": "",
    "honor_image_url": "",
    "fcm_image_url": "",
    "jiguang_image_url": "https://xx.com/jiguang.jpg",
    "hmos_image_url": "https://xx.com/hmos.jpg"     // Added on August 13, 2024, adapt HarmonyOS upload image
}
```
Complete parameter description:
<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th>Key</th>
            <th >Option</th>
            <th >Meaning</th>
        </tr>
        <tr >
            <td>image_type</td>
            <td>Required</td>
            <td>Specify adapted image type: 1-Large Image, 2-Large Icon, 3-Small Icon</td>
        </tr>
        <tr >
            <td>image_url</td>
            <td>Optional</td>
            <td>
                Common image address;<br/>
                If this field is set, when other fields are not set, the content of this field will be used as the default value for other fields;<br/>
                For example: Only this field and JPush field have values, while Xiaomi and OPPO fields have no values, then Xiaomi and OPPO field values will be set to the same as this field value, but will not change JPush field value.<br/>
            </td>
        </tr>
        <tr >
            <td>jiguang_image_url</td>
            <td>Optional</td>
            <td>Configure image address for JPush channel</td>
        </tr>
        <tr >
            <td>xiaomi_image_url</td>
            <td>Optional</td>
            <td>
                Configure image address for Xiaomi channel;<br/>
                If your application has not opened Xiaomi vendor channel through JPush platform, this field will not be processed;<br/>
                This interface will automatically adjust the size and compression of the image resource at this address to adapt to Xiaomi's requirements for the image, see reference for specific requirements;<br/>
                If the submitted image resource size does not match, it will be scaled proportionally and adjusted with blank space, without cropping the image; if adaptation adjustment fails, an error will be returned; it is recommended to submit image resources that meet the requirements, please refer to <a href="https://dev.mi.com/console/doc/detail?pId=1278#4_4_2">Xiaomi-Image Upload</a> for Xiaomi vendor's image requirements.<br/>Starting from August 2023, Xiaomi officially no longer supports dynamically setting small icons, right icons, and large images during push on new devices/systems, and is gradually covering historical devices and applications, which means it no longer supports dynamically setting small icons, right icons, and large images during push.
            </td>
        </tr>
        <tr>
            <td>oppo_image_url</td>
            <td>Optional</td>
            <td>
                Configure image address for OPPO channel;<br/>
                If your application has not opened OPPO vendor channel through JPush platform, this field will not be processed;<br/>
                This interface will automatically adjust the size and compression of the image resource at this address to adapt to OPPO's requirements for the image, see reference for specific requirements;<br/>
                If the submitted image resource size does not match, it will be scaled proportionally and adjusted with blank space, without cropping the image; if adaptation adjustment fails, an error will be returned; it is recommended to submit image resources that meet the requirements, please refer to <a href="https://open.oppomobile.com/new/developmentDoc/info?id=11241">OPPO-Image Upload</a> for OPPO vendor's image requirements.
            </td>
        </tr>
        <tr >
            <td>huawei_image_url</td>
            <td>Optional</td>
            <td>
                Configure image address for Huawei channel;<br/>
                If your application has not opened Huawei vendor channel through JPush platform, this field will not be processed.<br/>
            </td>
        </tr>
        <tr >
            <td>honor_image_url</td>
            <td>Optional</td>
            <td>
                Configure image address for Honor channel;<br/>
                If your application has not opened Honor vendor channel through JPush platform, this field will not be processed.<br/>
            </td>
        </tr>
        <tr >
            <td>fcm_image_url</td>
            <td>Optional</td>
            <td>
                Configure image address for FCM channel;<br/>
                If your application has not opened FCM vendor channel through JPush platform, this field will not be processed.<br/>
            </td>
        </tr>
        <tr >
            <td>hmos_image_url</td>
            <td>Optional</td>
            <td>
                Configure image address for HarmonyOS vendor;<br/>
                If your application has not opened HarmonyOS vendor through JPush platform, this field will not be processed.<br/>
            </td>
        </tr>
    </table>
</div>

**Note:**  
1. `image_url` and each channel's field values cannot all be empty;  
2. The specified vendor image field will only be processed when the vendor supports the corresponding image type; if configuring Huawei vendor's large image address, since Huawei vendor does not support large image type, the Huawei field in the result will be empty.  

### Response Example
**Success Response**
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

Success Response Data
{
    "media_id": "jgmedia-2-14b23451-0001-41ce-89d9-987b465122da",   // The resulting media_id, which can be passed as a parameter to the Push API when pushing, see reference for details
    "oppo_image_url": "3653918_5f92b5739ae676f5745bcbf4",   // OPPO's id obtained after adapting to OPPO requirements
    "xiaomi_image_url": "http://f6.market.xiaomi.com/download/MiPass/01fff50f50ba193f94074ec/d1671936d468383f.png",     // Icon address obtained from Xiaomi after adapting to Xiaomi requirements, Xiaomi no longer supports after August 2023
    "huawei_image_url": "https://xx.com/xx.jpg",    // Configured Huawei icon address
    "honor_image_url": "https://xx.com/xx.jpg",    // Configured Honor icon address
    "fcm_image_url": "https://xx.com/xx.jpg",   // Configured FCM icon address
    "jiguang_image_url": "https://xx.com/jiguang.jpg",   // Configured JPush channel icon address
    "hmos_image_url": "https://xx.com/xx.jpg"    // Configured HarmonyOS icon address, added August 13, 2024
}
```
**Failure Response**
```
HTTP/1.1 400 OK
Content-Type: application/json; charset=utf-8

Failed Response Data
{
    "error": {
        "code": 1002,
        "message": "Missing authen info."
    }
}
```

## Add Image (File Method)

### API Address
POST https://api.jpush.cn/v3/images/byfiles

### Feature Description
Add an adaptation by uploading image files, this interface currently only supports Xiaomi and OPPO.
> **Note:** Starting from August 2023, Xiaomi officially no longer supports dynamically setting small icons, right icons, and large images during push on new devices/systems, and is gradually covering historical devices and applications, which means it no longer supports dynamically setting small icons, right icons, and large images during push.

### Request Example
```
curl  --request POST 'https://api.jpush.cn/v3/images/byfiles' --header 'Content-Type: multipart/form-data' --header 'Authorization: Basic MjhhMTBjMDkwNGI1Y2Q2MjJhYWRhZWIxOmU5ZmFhMmM5NzYzZGViZDIwZTdkZTFlYg=='  --form 'xiaomi_file=@/home/user/pictures/test_file1.jpg'  --form 'oppo_file=@/home/user/pictures/test_file2.jpg' --form 'image_type=1'
```
Complete parameter description:
<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th>Key</th>
            <th >Option</th>
            <th >Meaning</th>
        </tr>
        <tr >
            <td>image_type</td>
            <td>Required</td>
            <td>Specify adapted image type: 1-Large Image, 2-Large Icon, 3-Small Icon</td>
        </tr>
        <tr >
            <td>oppo_file</td>
            <td>Optional</td>
            <td>
                Upload image file configured for OPPO channel;<br/>
                This interface will verify the image file size, if it does not meet OPPO's requirements for the image, an error will be returned, refer to <a href="https://open.oppomobile.com/new/developmentDoc/info?id=11241">OPPO-Image Upload</a> for OPPO's image requirements.
            </td>
        </tr>
        <tr >
            <td>xiaomi_file</td>
            <td>Optional</td>
            <td>
                Upload image file configured for Xiaomi channel<br/>
                This interface will verify the image file size, if it does not meet Xiaomi's requirements for the image, an error will be returned, refer to <a href="https://dev.mi.com/console/doc/detail?pId=1278#4_4_2">Xiaomi-Image Upload</a> for Xiaomi's image requirements.<br/>Starting from August 2023, Xiaomi no longer supports dynamically setting small icons, right icons, and large images during push, developers may not set this field value.
            </td>
        </tr>
    </table>
</div>

**Note: `oppo_file` and `xiaomi_file` cannot both be empty.**

### Response Example
**Success Response**
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

Success Response Data
{
    "media_id": "jgmedia-1-6d98e85f-d3a5-412a-bdec-de1b75bd3ad3",   // The resulting media_id, which can be passed as a parameter to the Push API when pushing, see reference for details
    "oppo_image_url": "3653918_5f92b5739ae676f5745bcbf4",   // OPPO's id obtained after adapting to OPPO requirements
    "xiaomi_image_url": "http://f6.market.xiaomi.com/download/MiPass/01fff50f50ba193f94074ec/d1671936d468383f.png",     // Icon address obtained from Xiaomi after adapting to Xiaomi requirements
    "huawei_image_url": "",
    "honor_image_url": "",
    "fcm_image_url": "",
    "jiguang_image_url": ""
}
```
**Failure Response**
```
HTTP/1.1 400 OK
Content-Type: application/json; charset=utf-8

Failed Response Data
{
    "error": {
        "code": 1002,
        "message": "Missing authen info."
    }
}
```

## Update Image (URL Method)

### API Address
PUT https://api.jpush.cn/v3/images/byurls/{mediaId}

### Feature Description
Modify/update adaptation results by specifying the URL of network image resources

### Request Example
**Request Header**
```
> PUT /v3/images/byurls/jgmedia-2-14b23451-0001-41ce-89d9-987b465122da HTTP/1.1
> Content-Type: application/json
> Authorization: Basic MjhhMTBjMDkwNGI1Y2Q2MjJhYWRhZWIxOmU5ZmFhMmM5NzYzZGViZDIwZTdkZTFlYg==
```
**Request Data**
```
{
    "oppo_image_url": "",
    "xiaomi_image_url": "",
    "huawei_image_url": "https://xx.com/new_huawei.jpg",
    "honor_image_url": "https://xx.com/new_honor.jpg",
    "fcm_image_url": "",
    "jiguang_image_url": "http://xx.com/new_jiguang.jpg",
    "hmos_image_url": "https://xx.com/hmos.jpg"     // Adapt HarmonyOS update image, added August 13, 2024
}
```
Complete parameter description:
<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th>Key</th>
            <th >Option</th>
            <th >Meaning</th>
        </tr>
        <tr >
            <td>jiguang_image_url</td>
            <td>Optional</td>
            <td>Update configured image address for JPush channel</td>
        </tr>
        <tr >
            <td>xiaomi_image_url</td>
            <td>Optional</td>
            <td>
                Configure image address for Xiaomi channel;<br/>
                If your application has not opened Xiaomi vendor channel through JPush platform, this field will not be processed;<br/>
                This interface will automatically adjust the size and compression of the image resource at this address to adapt to Xiaomi's requirements for the image, see reference for specific requirements;<br/>
                If the submitted image resource size does not match, it will be scaled proportionally and adjusted with blank space, without cropping the image; if adaptation adjustment fails, an error will be returned; it is recommended to submit image resources that meet the requirements, please refer to <a href="https://dev.mi.com/console/doc/detail?pId=1278#4_4_2">Xiaomi-Image Upload</a> for Xiaomi vendor's image requirements.<br/>Starting from August 2023, Xiaomi no longer supports dynamically setting small icons, right icons, and large images during push, developers may not set this field value
            </td>
        </tr>
        <tr>
            <td>oppo_image_url</td>
            <td>Optional</td>
            <td>
                Configure image address for OPPO channel;<br/>
                If your application has not opened OPPO vendor channel through JPush platform, this field will not be processed;<br/>
                This interface will automatically adjust the size and compression of the image resource at this address to adapt to OPPO's requirements for the image, see reference for specific requirements;<br/>
                If the submitted image resource size does not match, it will be scaled proportionally and adjusted with blank space, without cropping the image; if adaptation adjustment fails, an error will be returned; it is recommended to submit image resources that meet the requirements, please refer to <a href="https://open.oppomobile.com/new/developmentDoc/info?id=11241">OPPO-Image Upload</a> for OPPO vendor's image requirements.
            </td>
        </tr>
        <tr >
            <td>huawei_image_url</td>
            <td>Optional</td>
            <td>
                Configure image address for Huawei channel;<br/>
                If your application has not opened Huawei vendor channel through JPush platform, this field will not be processed.<br/>
            </td>
        </tr>
        <tr >
            <td>honor_image_url</td>
            <td>Optional</td>
            <td>
                Configure image address for Honor channel;<br/>
                If your application has not opened Honor vendor channel through JPush platform, this field will not be processed.<br/>
            </td>
        </tr>
        <tr >
            <td>fcm_image_url</td>
            <td>Optional</td>
            <td>
                Configure image address for FCM channel;<br/>
                If your application has not opened FCM vendor channel through JPush platform, this field will not be processed.<br/>
            </td>
        </tr>
        <tr >
            <td>hmos_image_url</td>
            <td>Optional</td>
            <td>
                Configure image address for HarmonyOS vendor;<br/>
                If your application has not opened HarmonyOS vendor through JPush platform, this field will not be processed.<br/>
            </td>
        </tr>
    </table>
</div>

**Note:**  
1. Each channel's field values cannot all be empty;  
2. If the vendor address to be updated is not specified, the vendor's configuration result will retain the value before the update and will not be cleared;  
3. If the vendor specified for update does not support the corresponding type, the vendor's configuration result will retain the value before the update and will not be overwritten.  

### Response Example
**Success Response**
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

Success Response Data
{
    "media_id": "jgmedia-2-14b23451-0001-41ce-89d9-987b465122da",   // Updated media_id, which can be passed as a parameter to the Push API when pushing, see reference for details
    "oppo_image_url": "3653918_5f92b5739ae676f5745bcbf4",   // OPPO's id obtained after adapting to OPPO requirements
    "xiaomi_image_url": "http://f6.market.xiaomi.com/download/MiPass/01fff50f50ba193f94074ec/d1671936d468383f.png",     // Icon address obtained from Xiaomi after adapting to Xiaomi requirements
    "huawei_image_url": "https://xx.com/new_huawei.jpg",    // Configured Huawei icon address
    "honor_image_url": "https://xx.com/new_honor.jpg",    // Configured Honor icon address
    "fcm_image_url": "https://xx.com/xx.jpg",   // Configured FCM icon address
    "jiguang_image_url": "http://xx.com/new_jiguang.jpg",   // Configured JPush channel icon address
    "hmos_image_url": "http://xx.com/new_hmos.jpg"   // Configured HarmonyOS channel icon address, added August 13, 2024
}
```
**Failure Response**
```
HTTP/1.1 400 OK
Content-Type: application/json; charset=utf-8

Failed Response Data
{
    "error": {
        "code": 1002,
        "message": "Missing authen info."
    }
}
```


## Update Image (File Method)

### API Address
PUT https://api.jpush.cn/v3/images/byfiles/{mediaId}

### Feature Description
Modify/update adaptation results by uploading image files, this interface currently only supports OPPO
> **Note:** Starting from August 2023, Xiaomi officially no longer supports dynamically setting small icons, right icons, and large images during push on new devices/systems, and is gradually covering historical devices and applications, which means it no longer supports dynamically setting small icons, right icons, and large images during push.

### Request Example
```
curl  --request PUT 'https://api.jpush.cn/v3/images/byfiles/jgmedia-1-6d98e85f-d3a5-412a-bdec-de1b75bd3ad3' --header 'Content-Type: multipart/form-data' --header 'Authorization: Basic MjhhMTBjMDkwNGI1Y2Q2MjJhYWRhZWIxOmU5ZmFhMmM5NzYzZGViZDIwZTdkZTFlYg=='  --form 'xiaomi_file=@/home/user/pictures/test_file1.jpg'  --form 'oppo_file=@/home/user/pictures/test_file2.jpg'
```
Complete parameter description:
<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th>Key</th>
            <th >Option</th>
            <th >Meaning</th>
        </tr>
        <tr >
            <td>oppo_file</td>
            <td>Optional</td>
            <td>
                Upload image file configured for OPPO channel;<br/>
                This interface will verify the image file size, if it does not meet OPPO's requirements for the image, an error will be returned, refer to <a href="https://open.oppomobile.com/new/developmentDoc/info?id=11241">OPPO-Image Upload</a> for OPPO's image requirements.
            </td>
        </tr>
        <tr >
            <td>xiaomi_file</td>
            <td>Optional</td>
            <td>
                Upload image file configured for Xiaomi channel<br/>
                This interface will verify the image file size, if it does not meet Xiaomi's requirements for the image, an error will be returned, refer to <a href="https://dev.mi.com/console/doc/detail?pId=1278#4_4_2">Xiaomi-Image Upload</a> for Xiaomi's image requirements.<br/>Starting from August 2023, Xiaomi no longer supports dynamically setting small icons, right icons, and large images during push, developers may not set this field value.
            </td>
        </tr>
    </table>
</div>

**Note: `oppo_file` and `xiaomi_file` cannot both be empty**

### Response Example
**Success Response**
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

Success Response Data
{
    "media_id": "jgmedia-1-6d98e85f-d3a5-412a-bdec-de1b75bd3ad3",   // Updated media_id, which can be passed as a parameter to the Push API when pushing, see reference for details
    "oppo_image_url": "3653918_3_5f9a5f7cb3c87bf699b332a5",   // OPPO's id obtained after adapting to OPPO requirements
    "xiaomi_image_url": "http://f8.market.xiaomi.com/download/MiPass/0dfdb5eba1bbb8d1671983fdb2be94074ec/8a350da36d46835768f17f48a6b12b2765cec115.png",     // Icon address obtained from Xiaomi after adapting to Xiaomi requirements
    "huawei_image_url": "",
    "honor_image_url": "",
    "fcm_image_url": "",
    "jiguang_image_url": ""
}
```
**Failure Response**
```
HTTP/1.1 400 OK
Content-Type: application/json; charset=utf-8

Failed Response Data
{
    "error": {
        "code": 1002,
        "message": "Missing authen info."
    }
}
```


## Status Code Description
<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr bgcolor="#D3D3D3">
            <th >Code</th>
            <th >Description</th>
            <th >Detailed Explanation</th>
            <th >HTTP Status Code</th>
        </tr>
        <tr >
            <td>1000</td>
            <td>System internal error</td>
            <td>Server-side internal logic error, please retry later</td>
            <td>500</td>
        </tr>
        <tr >
            <td>1002</td>
            <td>Authentication failed</td>
            <td>Missing Authorization information</td>
            <td>400</td>
        </tr>
        <tr >
            <td>1004</td>
            <td>Authentication failed</td>
            <td>
                1. Token format in Authorization is incorrect<br/>
                2. Invalid appkey<br/>
                3. Appkey and masterSecret do not match<br/>
            </td>
            <td>401</td>
        </tr>
        <tr >
            <td>1102</td>
            <td>Missing required parameter</td>
            <td>Missing required parameter</td>
            <td>400</td>
        </tr>
        <tr >
            <td>1103</td>
            <td>Invalid parameter value</td>
            <td>
               1. Uploaded file is too large<br/>
               2. File format is incorrect<br/>
               3. Submitted mediaId is invalid<br/>
               4. OPPO uploaded images exceed daily limit, limit is: up to 100 large images per day, up to 500 large icons per day, refer to <a href="https://open.oppomobile.com/new/developmentDoc/info?id=11257">OPPO Official Description</a> for details.<br/>
               5. "the result is all of invalid" please check if the corresponding vendor channel is configured and if the image type is supported<br/>
               6. Other errors</td>
            </td>
            <td>400</td>
        </tr>
        <tr >
            <td>1030</td>
            <td>Service timeout</td>
            <td>
                1. Service internal call timeout<br/>
                2. Image adaptation vendor response timeout<br/>
            </td>
            <td>503</td>
        </tr>
    </table>
</div>





## Reference
- HTTP Status Code: [HTTP-Status-Code](http_status_code/)
- HTTP Specification Reference: [HTTP Basic Authentication](http://zh.wikipedia.org/zh/HTTP基本认证)
- Push API: [Push API v3](rest_api_v3_push/)
- OPPO Image Requirements: [OPPO-Image Upload](https://open.oppomobile.com/new/developmentDoc/info?id=11241)
- Huawei Downlink Message Image Description: [Huawei-Downlink Message](https://developer.huawei.com/consumer/cn/doc/development/HMSCore-References-V5/https-send-api-0000001050986197-V5#ZH-CN_TOPIC_0000001050986197__section13271045101216)
- Honor Message Image Description: [Honor API Access Documentation](https://developer.hihonor.com/cn/doc/guides/100372)
