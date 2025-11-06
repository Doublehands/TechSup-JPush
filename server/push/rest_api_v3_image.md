# 图片 API


## 概述

### 功能说明
需要结合Push Android SDK v3.9.0及其以上版本配套使用。开发者提交图片或者网络资源 URL 至极光服务器，极光会根据开发者需求对接适配各个厂商，同时开发者将从极光得到对应资源的MediaID，该MediaID可于 [Push API v3](rest_api_v3_push/) 中使用，达到统一推送大图片、大图标和小图标的需求。



### 调用地址
https://api.jpush.cn/v3/images

### 调用验证
详情参见 REST API 概述的 [鉴权方式](/jpush/server/push/server_overview#鉴权方式) 说明。

### 调用限制
- 上传图片大小不超过 2M
- 图片默认最多保存30天（从 2023-08-31 号开始实施，请开发者关注）
    - 特别说明：一个图片对应一个图片资源media_id
- API 请求频率限制与 [Push API v3](rest_api_v3_push/) 接口共享

### 各通道支持及要求情况
1. 该接口可适配的厂商通道有：极光、OPPO、华为、荣耀以及FCM；
2. 小米从 2023.08 开始，官方在新设备/系统已经不再支持推送时动态设置小图标、右侧图标、大图片功能，对于历史设备和应用也在逐步覆盖，等于不再支持推送时动态设置小图标、右侧图标、大图片功能；
3. 目前该接口暂不提供存储文件服务，故请确保提交的图片资源可被访问且符合要求；
4. 不同通道对不同类型的图片支持情况不同，具体如下表格所示：
<div class="table-d" align="center">
    <table border="1" width="100%">
        <tr bgcolor="#D3D3D3">
            <th style="width:10%">&nbsp;</th>
            <th>极光通道</th>
            <th style="width:15%">小米</th>
            <th style="width:15%">OPPO</th>
            <th>华为</th>
            <th>荣耀</th>
            <th>FCM</th>
        </tr>
        <tr>
            <td>大图片</td>
            <td>
                1. 支持http<br/>
                2. 支持https<br/>
                3. 支持本地资源路径,且必须是sdcard的相对路径,需要指定文件后缀<br/>
            </td>
            <td> - </td>
            <td>
                1. 支持http<br/>
                2. 支持https<br/>
            </td>
            <td> - </td>
            <td> - </td>
            <td>
                1. 支持http<br/>
                2. 支持https<br/>
                3. 支持本地资源路径,且必须是sdcard的相对路径,需要指定文件后缀<br/>
            </td>
        </tr>
        <tr>
            <td>大图标</td>
            <td>
                1. 支持http<br/>
                2. 支持https<br/>
                3. 支持位于drawable资源文件夹的图标路径,无需指定文件后缀<br/>
            </td>
            <td> - </td>
            <td>
                1. 支持http<br/>
                2. 支持https<br/>
            </td>
            <td>
                1. 支持https<br/>
            </td>
            <td>
                1. 支持https<br/>
            </td>
            <td>
                1. 支持http<br/>
                2. 支持https<br/>
                3. 支持位于drawable资源文件夹的图标路径,无需指定文件后缀<br/>
            </td>
        </tr>
        <tr>
            <td>小图标</td>
            <td>
                1. 支持http<br/>
                2. 支持https<br/>
                3. 支持位于drawable资源文件夹的图标路径,无需指定文件后缀<br/>
            </td>
            <td> - </td>
            <td> - </td>
            <td>
                1. 支持本地资源路径,且必须提交以 /raw/ 开头的路径,无需指定文件后缀
            </td>
            <td>
                1. 支持本地资源路径,且必须提交以 /raw/ 开头的路径,无需指定文件后缀
            </td>
            <td> - </td>
        </tr>
    </table>
</div>

**备注：以上都仅支持 jpg 、 jpeg 以及 png 格式的资源。**





## 新增图片（URL方式）

### 调用地址
POST https://api.jpush.cn/v3/images/byurls

### 功能说明
通过指定网络图片资源的URL形式来新增一个适配

### 调用示例
**请求报头**
```
> POST /v3/images/byurls HTTP/1.1
> Content-Type: application/json
> Authorization: Basic MjhhMTBjMDkwNGI1Y2Q2MjJhYWRhZWIxOmU5ZmFhMmM5NzYzZGViZDIwZTdkZTFlYg==
```
**请求数据**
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
    "hmos_image_url": "https://xx.com/hmos.jpg"     // 20240813新增，适配鸿蒙上传图片
}
```
完整的参数说明如下：
<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th>关键字</th>
            <th >选项</th>
            <th >含义</th>
        </tr>
        <tr >
            <td>image_type</td>
            <td>必填</td>
            <td>指定适配的图片类型：1大图片-2大图标-3小图标</td>
        </tr>
        <tr >
            <td>image_url</td>
            <td>可选</td>
            <td>
                公共的图片地址；<br/>
                如果设置了该字段，则当其他字段不设置值时，将该字段的内容作为其他字段的默认值；<br/>
                例如：仅该字段以及极光字段有值，而小米、OPPO字段无值，则小米、OPPO字段值将被设置成与该字段值相同，但不会改变极光字段值。<br/>
            </td>
        </tr>
        <tr >
            <td>jiguang_image_url</td>
            <td>可选</td>
            <td>配置极光通道的图片地址</td>
        </tr>
        <tr >
            <td>xiaomi_image_url</td>
            <td>可选</td>
            <td>
                配置小米通道的图片地址；<br/>
                如果您的应用没有通过极光平台开通小米厂商通道，则不对该字段做处理；<br/>
                本接口将会对该地址的图片资源自动进行尺寸的调整和压缩，以适配小米对该图片的要求，其要求具体见参考；<br/>
                若提交的图片资源尺寸不符，则进行等比例缩放且以留白的形式进行调整，而不会对图片进行剪裁；若适配调整失败，将返回错误；建议提交与要求相符的图片资源，小米厂商对该图片要求请参考 <a href="https://dev.mi.com/console/doc/detail?pId=1278#4_4_2">小米-图片上传</a>。<br/>小米从 2023.08 开始，官方在新设备/系统已经不再支持推送时动态设置小图标、右侧图标、大图片功能，对于历史设备和应用也在逐步覆盖，等于不再支持推送时动态设置小图标、右侧图标、大图片功能。
            </td>
        </tr>
        <tr>
            <td>oppo_image_url</td>
            <td>可选</td>
            <td>
                配置适配OPPO通道的图片地址；<br/>
                如果您的应用没有通过极光平台开通OPPO厂商通道，则不对该字段做处理；<br/>
                本接口将会对该地址的图片资源自动进行尺寸的调整和压缩，以适配 OPPO 对该图片的要求，其要求具体见参考；<br/>
                若提交的图片资源尺寸不符，则进行等比例缩放且以留白的形式进行调整，而不会对图片进行剪裁；若适配调整失败，将返回错误；建议提交与要求相符的图片资源，OPPO 厂商对该图片要求请参考 <a href="https://open.oppomobile.com/new/developmentDoc/info?id=11241">OPPO-图片上传</a>。
            </td>
        </tr>
        <tr >
            <td>huawei_image_url</td>
            <td>可选</td>
            <td>
                配置华为通道的图片地址；<br/>
                如果您的应用没有通过极光平台开通华为厂商通道，则不对该字段做处理。<br/>
            </td>
        </tr>
        <tr >
            <td>honor_image_url</td>
            <td>可选</td>
            <td>
                配置荣耀通道的图片地址；<br/>
                如果您的应用没有通过极光平台开通荣耀厂商通道，则不对该字段做处理。<br/>
            </td>
        </tr>
        <tr >
            <td>fcm_image_url</td>
            <td>可选</td>
            <td>
                配置 FCM 通道的图片地址；<br/>
                如果您的应用没有通过极光平台开通 FCM 厂商通道，则不对该字段做处理。<br/>
            </td>
        </tr>
        <tr >
            <td>hmos_image_url</td>
            <td>可选</td>
            <td>
                配置鸿蒙厂商的图片地址；<br/>
                如果您的应用没有通过极光平台开通鸿蒙厂商，则不对该字段做处理。<br/>
            </td>
        </tr>
    </table>
</div>

**备注：**  
1. `image_url`以及各通道的字段值不能同时为空；  
2. 指定的厂商图片字段，仅在厂商支持相应图片类型的情况下被处理；如配置了华为厂商的大图片地址，由于华为厂商不支持大图片类型，则结果中华为字段将为空值。  

### 返回示例
**成功返回**
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

Success Response Data
{
    "media_id": "jgmedia-2-14b23451-0001-41ce-89d9-987b465122da",   // 得到的结果 media_id ，推送时可将该id作为参数传递给 Push 推送接口，具体见参考
    "oppo_image_url": "3653918_5f92b5739ae676f5745bcbf4",   // 适配 OPPO 要求后 OPPO 响应得到的 id
    "xiaomi_image_url": "http://f6.market.xiaomi.com/download/MiPass/01fff50f50ba193f94074ec/d1671936d468383f.png",     // 适配小米要求后小米响应得到的图标地址，小2023.08 开始不再支持
    "huawei_image_url": "https://xx.com/xx.jpg",    // 配置的华为图标地址
    "honor_image_url": "https://xx.com/xx.jpg",    // 配置的荣耀图标地址
    "fcm_image_url": "https://xx.com/xx.jpg",   // 配置的FCM图标地址
    "jiguang_image_url": "https://xx.com/jiguang.jpg",   // 配置的极光通道的图标地址
    "hmos_image_url": "https://xx.com/xx.jpg"    // 配置的鸿蒙图标地址，20240813新增
}
```
**失败返回**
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

## 新增图片（文件方式）

### 调用地址
POST https://api.jpush.cn/v3/images/byfiles

### 功能说明
通过上传图片文件形式来新增一个适配，该接口目前仅支持小米和 OPPO 。
> **注意：**小米从 2023.08 开始，官方在新设备/系统已经不再支持推送时动态设置小图标、右侧图标、大图片功能，对于历史设备和应用也在逐步覆盖，等于不再支持推送时动态设置小图标、右侧图标、大图片功能。

### 调用示例
```
curl  --request POST 'https://api.jpush.cn/v3/images/byfiles' --header 'Content-Type: multipart/form-data' --header 'Authorization: Basic MjhhMTBjMDkwNGI1Y2Q2MjJhYWRhZWIxOmU5ZmFhMmM5NzYzZGViZDIwZTdkZTFlYg=='  --form 'xiaomi_file=@/home/user/pictures/test_file1.jpg'  --form 'oppo_file=@/home/user/pictures/test_file2.jpg' --form 'image_type=1'
```
完整的参数说明如下：
<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th>关键字</th>
            <th >选项</th>
            <th >含义</th>
        </tr>
        <tr >
            <td>image_type</td>
            <td>必填</td>
            <td>指定适配的图片类型：1大图片-2大图标-3小图标</td>
        </tr>
        <tr >
            <td>oppo_file</td>
            <td>可选</td>
            <td>
                上传配置OPPO通道的图片文件；<br/>
                本接口将会对该图片文件大小进行校验，若不适配 OPPO 对该图片的要求，则返回错误，OPPO 对该图片对要求参考 <a href="https://open.oppomobile.com/new/developmentDoc/info?id=11241">OPPO-图片上传</a>。
            </td>
        </tr>
        <tr >
            <td>xiaomi_file</td>
            <td>可选</td>
            <td>
                上传配置小米通道的图片文件<br/>
                本接口将会对该图片文件大小进行校验，若不适配小米对该图片的要求，则返回错误，小米对该图片对要求参考 <a href="https://dev.mi.com/console/doc/detail?pId=1278#4_4_2">小米-图片上传</a>。<br/>小米从 2023.08 开始不再支持推送时动态设置小图标、右侧图标、大图片功能，开发者可不在设置此字段值。
            </td>
        </tr>
    </table>
</div>

**备注：`oppo_file`和`xiaomi_file`不能同时为空。**

### 返回示例
**成功返回**
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

Success Response Data
{
    "media_id": "jgmedia-1-6d98e85f-d3a5-412a-bdec-de1b75bd3ad3",   // 得到的结果 media_id ，推送时可将该id作为参数传递给 Push 推送接口，具体见参考
    "oppo_image_url": "3653918_5f92b5739ae676f5745bcbf4",   // 适配 OPPO 要求后 OPPO 响应得到的 id
    "xiaomi_image_url": "http://f6.market.xiaomi.com/download/MiPass/01fff50f50ba193f94074ec/d1671936d468383f.png",     // 适配小米要求后小米响应得到的图标地址
    "huawei_image_url": "",
    "honor_image_url": "",
    "fcm_image_url": "",
    "jiguang_image_url": ""
}
```
**失败返回**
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

## 更新图片（URL方式）

### 调用地址
PUT https://api.jpush.cn/v3/images/byurls/{mediaId}

### 功能说明
通过指定网络图片资源的URL形式来修改/更新适配结果

### 调用示例
**请求报头**
```
> PUT /v3/images/byurls/jgmedia-2-14b23451-0001-41ce-89d9-987b465122da HTTP/1.1
> Content-Type: application/json
> Authorization: Basic MjhhMTBjMDkwNGI1Y2Q2MjJhYWRhZWIxOmU5ZmFhMmM5NzYzZGViZDIwZTdkZTFlYg==
```
**请求数据**
```
{
    "oppo_image_url": "",
    "xiaomi_image_url": "",
    "huawei_image_url": "https://xx.com/new_huawei.jpg",
    "honor_image_url": "https://xx.com/new_honor.jpg",
    "fcm_image_url": "",
    "jiguang_image_url": "http://xx.com/new_jiguang.jpg",
    "hmos_image_url": "https://xx.com/hmos.jpg"     // 适配鸿蒙更新图片，20240813新增
}
```
完整的参数说明如下：
<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th>关键字</th>
            <th >选项</th>
            <th >含义</th>
        </tr>
        <tr >
            <td>jiguang_image_url</td>
            <td>可选</td>
            <td>更新配置极光通道的图片地址</td>
        </tr>
        <tr >
            <td>xiaomi_image_url</td>
            <td>可选</td>
            <td>
                配置小米通道的图片地址；<br/>
                如果您的应用没有通过极光平台开通小米厂商通道，则不对该字段做处理；<br/>
                本接口将会对该地址的图片资源自动进行尺寸的调整和压缩，以适配小米对该图片的要求，其要求具体见参考；<br/>
                若提交的图片资源尺寸不符，则进行等比例缩放且以留白的形式进行调整，而不会对图片进行剪裁；若适配调整失败，将返回错误；建议提交与要求相符的图片资源，小米厂商对该图片要求请参考 <a href="https://dev.mi.com/console/doc/detail?pId=1278#4_4_2">小米-图片上传</a>。<br/>小米从 2023.08 开始不再支持推送时动态设置小图标、右侧图标、大图片功能，开发者可不在设置此字段值
            </td>
        </tr>
        <tr>
            <td>oppo_image_url</td>
            <td>可选</td>
            <td>
                配置适配OPPO通道的图片地址；<br/>
                如果您的应用没有通过极光平台开通OPPO厂商通道，则不对该字段做处理；<br/>
                本接口将会对该地址的图片资源自动进行尺寸的调整和压缩，以适配 OPPO 对该图片的要求，其要求具体见参考；<br/>
                若提交的图片资源尺寸不符，则进行等比例缩放且以留白的形式进行调整，而不会对图片进行剪裁；若适配调整失败，将返回错误；建议提交与要求相符的图片资源，OPPO 厂商对该图片要求请参考 <a href="https://open.oppomobile.com/new/developmentDoc/info?id=11241">OPPO-图片上传</a>。
            </td>
        </tr>
        <tr >
            <td>huawei_image_url</td>
            <td>可选</td>
            <td>
                配置华为通道的图片地址；<br/>
                如果您的应用没有通过极光平台开通华为厂商通道，则不对该字段做处理。<br/>
            </td>
        </tr>
        <tr >
            <td>honor_image_url</td>
            <td>可选</td>
            <td>
                配置荣耀通道的图片地址；<br/>
                如果您的应用没有通过极光平台开通荣耀厂商通道，则不对该字段做处理。<br/>
            </td>
        </tr>
        <tr >
            <td>fcm_image_url</td>
            <td>可选</td>
            <td>
                配置 FCM 通道的图片地址；<br/>
                如果您的应用没有通过极光平台开通 FCM 厂商通道，则不对该字段做处理。<br/>
            </td>
        </tr>
        <tr >
            <td>hmos_image_url</td>
            <td>可选</td>
            <td>
                配置鸿蒙厂商的图片地址；<br/>
                如果您的应用没有通过极光平台开通鸿蒙厂商，则不对该字段做处理。<br/>
            </td>
        </tr>
    </table>
</div>

**备注：**  
1. 各通道的字段值不能同时为空；  
2. 若未指定更新配置的厂商地址，则该厂商的配置结果保留更新前的值而不会被置空；  
3. 若指定更新配置的厂商不支持对应类型，则该厂商的配置结果将保留更新前的值而不会被覆盖。  

### 返回示例
**成功返回**
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

Success Response Data
{
    "media_id": "jgmedia-2-14b23451-0001-41ce-89d9-987b465122da",   // 更新的 media_id ，推送时可将该id作为参数传递给 Push 推送接口，具体见参考
    "oppo_image_url": "3653918_5f92b5739ae676f5745bcbf4",   // 适配 OPPO 要求后 OPPO 响应得到的 id
    "xiaomi_image_url": "http://f6.market.xiaomi.com/download/MiPass/01fff50f50ba193f94074ec/d1671936d468383f.png",     // 适配小米要求后小米响应得到的图标地址
    "huawei_image_url": "https://xx.com/new_huawei.jpg",    // 配置的华为图标地址
    "honor_image_url": "https://xx.com/new_honor.jpg",    // 配置的荣耀图标地址
    "fcm_image_url": "https://xx.com/xx.jpg",   // 配置的FCM图标地址
    "jiguang_image_url": "http://xx.com/new_jiguang.jpg",   // 配置的极光通道的图标地址
    "hmos_image_url": "http://xx.com/new_hmos.jpg"   // 配置的鸿蒙通道的图标地址，20240813新增
}
```
**失败返回**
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


## 更新图片（文件方式）

### 调用地址
PUT https://api.jpush.cn/v3/images/byfiles/{mediaId}

### 功能说明
通过上传图片文件形式来修改/更新适配结果，该接口目前仅支持OPPO
> **注意：**小米从 2023.08 开始，官方在新设备/系统已经不再支持推送时动态设置小图标、右侧图标、大图片功能，对于历史设备和应用也在逐步覆盖，等于不再支持推送时动态设置小图标、右侧图标、大图片功能。

### 调用示例
```
curl  --request PUT 'https://api.jpush.cn/v3/images/byfiles/jgmedia-1-6d98e85f-d3a5-412a-bdec-de1b75bd3ad3' --header 'Content-Type: multipart/form-data' --header 'Authorization: Basic MjhhMTBjMDkwNGI1Y2Q2MjJhYWRhZWIxOmU5ZmFhMmM5NzYzZGViZDIwZTdkZTFlYg=='  --form 'xiaomi_file=@/home/user/pictures/test_file1.jpg'  --form 'oppo_file=@/home/user/pictures/test_file2.jpg'
```
完整的参数说明如下：
<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th>关键字</th>
            <th >选项</th>
            <th >含义</th>
        </tr>
        <tr >
            <td>oppo_file</td>
            <td>可选</td>
            <td>
                上传配置OPPO通道的图片文件；<br/>
                本接口将会对该图片文件大小进行校验，若不适配 OPPO 对该图片的要求，则返回错误，OPPO 对该图片对要求参考 <a href="https://open.oppomobile.com/new/developmentDoc/info?id=11241">OPPO-图片上传</a>。
            </td>
        </tr>
        <tr >
            <td>xiaomi_file</td>
            <td>可选</td>
            <td>
                上传配置小米通道的图片文件<br/>
                本接口将会对该图片文件大小进行校验，若不适配小米对该图片的要求，则返回错误，小米对该图片对要求参考 <a href="https://dev.mi.com/console/doc/detail?pId=1278#4_4_2">小米-图片上传</a>。<br/>小米从 2023.08 开始不再支持推送时动态设置小图标、右侧图标、大图片功能，开发者可不在设置此字段值。
            </td>
        </tr>
    </table>
</div>

**备注：`oppo_file`和`xiaomi_file`不能同时为空**

### 返回示例
**成功返回**
```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

Success Response Data
{
    "media_id": "jgmedia-1-6d98e85f-d3a5-412a-bdec-de1b75bd3ad3",   // 更新的 media_id ，推送时可将该id作为参数传递给 Push 推送接口，具体见参考
    "oppo_image_url": "3653918_3_5f9a5f7cb3c87bf699b332a5",   // 适配 OPPO 要求后 OPPO 响应得到的 id
    "xiaomi_image_url": "http://f8.market.xiaomi.com/download/MiPass/0dfdb5eba1bbb8d1671983fdb2be94074ec/8a350da36d46835768f17f48a6b12b2765cec115.png",     // 适配小米要求后小米响应得到的图标地址
    "huawei_image_url": "",
    "honor_image_url": "",
    "fcm_image_url": "",
    "jiguang_image_url": ""
}
```
**失败返回**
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


## 状态码说明
<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr bgcolor="#D3D3D3">
            <th >Code</th>
            <th >描述</th>
            <th >详细解释</th>
            <th >HTTP Status Code</th>
        </tr>
        <tr >
            <td>1000</td>
            <td>系统内部错误</td>
            <td>服务器端内部逻辑错误，请稍后重试</td>
            <td>500</td>
        </tr>
        <tr >
            <td>1002</td>
            <td>验证失败</td>
            <td>缺少Authorization信息</td>
            <td>400</td>
        </tr>
        <tr >
            <td>1004</td>
            <td>验证失败</td>
            <td>
                1. Authorization中的token格式错误<br/>
                2. appkey无效<br/>
                3. appkey与masterSecret不匹配<br/>
            </td>
            <td>401</td>
        </tr>
        <tr >
            <td>1102</td>
            <td>缺少必要参数</td>
            <td>缺少必要参数</td>
            <td>400</td>
        </tr>
        <tr >
            <td>1103</td>
            <td>参数值不合法</td>
            <td>
               1. 上传文件太大<br/>
               2. 文件格式不正确<br/>
               3. 提交的 mediaId 无效<br/>
               4. OPPO 上传图片数量超过了每天限制，限制数量为：大图每天最多上传 100 张，大图标每天最多上传 500 张，详情参考 <a href="https://open.oppomobile.com/new/developmentDoc/info?id=11257">OPPO 官网说明</a>。<br/>
               5. “the result is all of invalid”请检查是否开通配置了对应的厂商通道及图片类型是否支持<br/>
               6. 其他错误</td>
            </td>
            <td>400</td>
        </tr>
        <tr >
            <td>1030</td>
            <td>服务超时</td>
            <td>
                1. 服务内部调用超时<br/>
                2. 图片适配厂商响应超时<br/>
            </td>
            <td>503</td>
        </tr>
    </table>
</div>





## 参考
- HTTP 返回码：[HTTP-Status-Code](http_status_code/)
- HTTP 规范参考：[HTTP 基本认证](http://zh.wikipedia.org/zh/HTTP基本认证)
- 推送Push API：[Push API v3](rest_api_v3_push/)
- OPPO图片要求说明：[OPPO-图片上传](https://open.oppomobile.com/new/developmentDoc/info?id=11241)
- 华为下行消息图片说明：[华为-下行消息](https://developer.huawei.com/consumer/cn/doc/development/HMSCore-References-V5/https-send-api-0000001050986197-V5#ZH-CN_TOPIC_0000001050986197__section13271045101216)
- 荣耀消息图片说明：[荣耀 API 接入文档](https://developer.hihonor.com/cn/doc/guides/100372)
  