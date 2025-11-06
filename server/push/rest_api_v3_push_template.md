# 推送模板 API（VIP）

## 概述

开发者可以将推送时所需参数通过极光 webPortal 页面提前配置好，形成一套“推送模板”，然后通过此 API 接口，指定[“模板 ID”](https://docs.jiguang.cn/jpush/console/config_manage/push_template#%E6%8C%87%E5%AE%9A%E6%A8%A1%E6%9D%BF%E6%8E%A8%E9%80%81)推送，大大降低开发难度，节省开发调试时间，节省服务器带宽成本。

### 调用域名

https://api.jpush.cn

### 调用验证
- 详情参见 REST API 概述的 [鉴权方式](/jpush/server/push/server_overview#鉴权方式) 说明。


## 指定模板推送
### 指定模板【立即推送】

指定模板ID，模板参数（如有设置），进行立即推送。

#### 调用地址

POST https://api.jpush.cn/v3/push/template

#### 请求示例

```
//完整示例
{
	"id": "c65b34b96512",  // 创建模板后，极光生产的模板ID
	"params": [{
			"keys": {    // 创建模板时，开发者设置的变量参数
				"title": "这是推送给第⼀个regid的标题",
				"content": "这是第⼀个regid的内容"
			},
			"audience": {    // 本次推送，实际想推送的人群
				"registration_id": [
					"13065ffa4ee8411496f"
				]
			},
            "options": {
                "test_model": true,         // 表示是否测试模式消息，false：正式消息（默认值），true：测试消息
            }
		},
		{
			"keys": {    // 创建模板时，开发者设置的变量参数
				"title": "这是推送给第⼆个regid的标题",
				"content": "这是第⼆个regid的内容"
			},
			"audience": {    // 本次推送，实际想推送的人群
				"registration_id": [
					"170976fa8a754363cd1"
				]
			},
            "options": {
                "test_model": true,         // 表示是否测试模式消息，false：正式消息（默认值），true：测试消息
            }
		}
	]
}



// 注意：不支持多种不同Audience类型的组合（tag\tagnot\tagand除外）
// 1. params 数组里面，同一个推送里面的 Audience 不允许不同类型组合（tag\tagnot\tagand除外）
// 2. params 数组里面，不同推送的 Audience 也不允许不同类型（tag\tagnot\tagand除外）
// 3. 如果是文件方式推送，一次推送只支持指定一个文件；
// 4. 如果是地理围栏方式推送，一次推送仅支持指定一个地理围栏
// 也就是说：假设数组长度是3，那么就表示有3个推送，这3个推送要么都是regid方式推送，要么都是alias方式推送


// 广播推送，"audience": "all"，且 params 数组里面仅允许1个json体
{
  "id": "c65b34b96512",
  "params": [
    {
        "keys": {
            "title": "这是推送给第⼀个regid的标题",
            "content": "这是第⼀个regid的内容"
        },
        "audience": "all",
        "options": {
            "test_model": true,         // 表示是否测试模式消息，false：正式消息（默认值），true：测试消息
        },
        "trace_id": "8de06fh-8djfgg"
    }
  ]
}


// regid推送，"audience": {"registration_id":[]}，params里面全部regid个数最多1000个
{
  "id": "c65b34b96512",
  "params": [
    {
        "keys": {
            "title": "这是推送给第⼀个regid的标题",
            "content": "这是第⼀个regid的内容"
        },
        "audience": {"registration_id":["13065ffa4ee8411496f"]},
        "options": {
            "test_model": true,         // 表示是否测试模式消息，false：正式消息（默认值），true：测试消息
        },
        "trace_id": "98ode06fh-8dgg"
    },
    {
        "keys": {
            "title": "这是推送给第二个regid的标题",
            "content": "这是第二个regid的内容"
        },
        "audience": {"registration_id":["8914afdsa31"]},
        "options": {
            "test_model": true,         // 表示是否测试模式消息，false：正式消息（默认值），true：测试消息
        },
        "trace_id": "8de06fh-8djfgg"
    },
  ]
}

// alias推送，"audience": {"alias":[]}，params里面全部alias个数最多1000个
{
  "id": "c65b34b96512",
  "params": [
    {
        "keys": {
            "title": "这是推送给第⼀个alias的标题",
            "content": "这是第⼀个alias的内容"
        },
        "audience": {"alias":["4312kjkla31"]},
        "options": {
            "test_model": true,         // 表示是否测试模式消息，false：正式消息（默认值），true：测试消息
        },
        "trace_id": "98ode06fh-8dgg"
    },
    {
        "keys": {
            "title": "这是推送给第二个alias的标题",
            "content": "这是第二个alias的内容"
        },
        "audience": {"alias":["8914sa31"]},
        "options": {
            "test_model": true,         // 表示是否测试模式消息，false：正式消息（默认值），true：测试消息
        },
        "trace_id": "8de06fh-8djfgg"
    },
  ]
}

// 标签推送，"audience": {"tag":[]}，且 params 数组里面允许1个json体，允许 "audience":{"tag":["tag1","tag2"], "tag_and":["tag3","tag4"], "tag_not":["tag5", "tag6"]}，规则同Push APi
{
  "id": "c65b34b96512",
  "params": [
    {
        "keys": {
            "title": "这是推送给tag的标题",
            "content": "这是第tag的内容"
        },
        "audience": {"tag":["tag1"]},
        "options": {
            "test_model": true,         // 表示是否测试模式消息，false：正式消息（默认值），true：测试消息
        },
        "trace_id": "8de06fh-8djfgg"
    }
  ]
}

// segmentid 推送，"audience": {"segment":[]}，，且 params 数组里面允许1个json体，且只允许设置一个分组id值
{
  "id": "c65b34b96512",
  "params": [
    {
        "keys": {
            "title": "这是推送给tag的标题",
            "content": "这是第tag的内容"
        },
        "audience": {"segment":["segmentid001"]},
        "options": {
            "test_model": true,         // 表示是否测试模式消息，false：正式消息（默认值），true：测试消息
        },
        "trace_id": "8de06fh-8djfgg"
    }
  ]
}

```


**请求参数**

+ id：String类型，必填，模板ID（由极光服务器生成）
+ params：JSON Array，必填，模板参数列表，可支持如下字段
    + keys：JSON object，可选，若创建模板时有设置变量，此处推送时则必须指定并设置变量名和变量值。
    + audience：格式和pushapi的⼀致。但是有如下限制：
        + ⼴播推送，"audience": "all"，且 params 数组⾥⾯仅允许1个json体
        + regid推送，"audience": {"registration_id":[]}，params⾥⾯全部regid个数最多1000个
        + alias推送，"audience": {"alias":[]}，params⾥⾯全部alias个数最多1000个
        + 标签推送，"audience": {"tag":[]}，且 params 数组⾥⾯允许1个json体
        + segmentid 推送，"audience": {"segment":[]}，且 params 数组⾥⾯允许1个json体，且只允许设置⼀个分组id值
    + options：JSON object，可选，支持字段和格式同pushapi的⼀致
        + test_model：boolean，可选，表示是否测试模式消息，false：正式消息（默认值），true：测试消息
    + trace_id：string，可选，客户自行指定的标识，api会原样返回。
    + geofence：JSON object，可选，地理围栏推送时，此处指定围栏相关参数。



#### 返回示例

```
HTTP/2 200

{
	"code": 0,
	"message": "success",
	"data": {
		"push_list": [{  // 返回结果是按照请求参数 params 数组下标顺序一一对应
				"code": 0,
				"message_id": "2252000892313098"
			},
            {
				"code": 0,
				"message_id": "1098252000313050"
			},
            {
				"code": 1011,
				"message_id": "2252000000123130",
				"message": "cannot find user by this audience or has been inactive for morethan 255 days "
			},
			{,
				"code": 1003,
				"message_id": "2252000003001231",
				"message": "The registration_id aaaa is invalid!"
			}
		]
	}
}
```


```
HTTP/2 400

{
	"code": 10004,
	"message": "Missing parameters"
}
```


**返回参数**

JSON Object

+ code：integer类型，返回code 0表示接⼝调⽤成功 ，⾮0表示失败
+ message：string类型，"success"表示接口调用成功；接口调用失败，则提示失败原因
+ data：json类型，模板推送返回数据
    + push_list：JSON Array类型，推送列表结果
        + message_id ：string类型，推送message id
        + code ：integer类型，实际Push发送时的错误，⽐如⽤户不存在，错误码同push API错误码，有异常才返回此字段
        + message ：string类型，实际Push发送时的错误原因，错误push API，有异常才返回此字段



### 指定模板【定时推送】

指定模板，指定时间，定时推送。

#### 调用地址

POST https://api.jpush.cn/v3/push/template/schedule

#### 请求示例

```
//完整示例
{
	"id": "c65b34b96512",
	"params": [{    // 注意：params 数组⾥⾯仅允许1个json体，params里面各字段要求同[指定模板立即推送]
		"keys": {
			"title": "这是推送给第⼀个regid的标题",
			"content": "这是第⼀个regid的内容"
		},
		"audience": {
			"registration_id": [
				"13065ffa4ee8411496f"
			]
		},
        "options": {
            "test_model": true,         // 表示是否测试模式消息，false：正式消息（默认值），true：测试消息
        }
	}],
	"schedule_name": "定时⽂件推送示例",
	"trigger": {
		"periodical": {
			"start": "2023-10-19 12:00:00",
			"end": "2023-11-19 18:30:00",
			"time": "18:05:00",
			"time_unit": "day",
			"frequency": 1
		}
	}
}

```


**请求参数**

+ id：String类型，必填，模板ID
+ params：JSON Array，必填，模板参数列表，可支持如下字段（定时推送 params 数组长度限制为1）
    + keys：JSON object，可选，若创建模板时有设置变量，此处推送时则必须指定并设置变量名和变量值。
    + audience：格式和pushapi的⼀致。但是有如下限制：
        + ⼴播推送，"audience": "all"，且 params 数组⾥⾯仅允许1个json体
        + regid推送，"audience": {"registration_id":[]}，params⾥⾯全部regid个数最多1000个，且 params 数组⾥⾯仅允许1个json体
        + alias推送，"audience": {"alias":[]}，params⾥⾯全部alias个数最多1000个，且 params 数组⾥⾯仅允许1个json体
        + 标签推送，"audience": {"tag":[]}，且 params 数组⾥⾯允许1个json体
        + segmentid 推送，"audience": {"segment":[]}，且 params 数组⾥⾯允许1个json体，且只允许设置⼀个分组id值
    + options：JSON object，可选，支持字段和格式同pushapi的⼀致
        + test_model：boolean，可选，表示是否测试模式消息，false：正式消息（默认值），true：测试消息
    + trace_id：string，可选，客户自行指定的标识，api会原样返回。
+ schedule_name：String类型，必填，定时任务名称
+ trigger：JSON object类型，必填，传值同 [Schedule API](https://docs.jiguang.cn/jpush/server/push/rest_api_push_schedule#字段说明) ⼀致



#### 返回示例

```
HTTP/2 200

{
	"code": 0,
	"message": "success",
	"data": {
		"schedule_list": [{
			"schedule_id": "0eac1b80-c2ac-4b69-948b-c65b34b96512",
			"code": 1011,
			"messge": "**********"
		}]
	}
}
```

**返回参数**

JSON Object

+ code：integer类型，返回code 0表示接⼝调⽤成功 ，⾮0表示失败
+ message：string类型，"success"表示接口调用成功；接口调用失败，则提示失败原因
+ data：json类型，模板推送返回数据
    + schedule_list：JSON Array类型，定时任务推送列表
        + schedule_id ：string类型，定时任务 id
        + code ：integer类型，实际Push发送时的错误，⽐如⽤户不存在，错误码同push API错误码，有异常才返回此字段
        + message ：string类型，实际Push发送时的错误原因，错误push API，有异常才返回此字段



## 调用返回

<div class="table-d" align="center" >
    <table border="1" width = "100%">
        <tr  bgcolor="#D3D3D3" >
            <th >Code</th>
            <th >描述</th>
            <th >详细解释</th>
            <th >HTTP Status Code</th>
        </tr>
        <tr >
            <td>10001</td>
            <td>参数错误</td>
            <td>json解析失败，反序列化失败</td>
            <td>406</td>
        </tr>
        <tr >
            <td>10002</td>
            <td>参数错误</td>
            <td>json序列化失败</td>
            <td>406</td>
        </tr>
        <tr >
            <td>10003</td>
            <td>系统内部错误</td>
            <td>服务不可用</td>
            <td>503</td>
        </tr>
        <tr >
            <td>10004</td>
            <td>参数错误</td>
            <td>参数缺失</td>
            <td>400</td>
        </tr>
        <tr >
            <td>10005</td>
            <td>参数错误</td>
            <td>不支持的消息类型</td>
            <td>400</td>
        </tr>
        <tr >
            <td>10006</td>
            <td>参数错误</td>
            <td>缺失模板ID</td>
            <td>400</td>
        </tr>    
        <tr >
             <td>10007</td>
             <td>参数错误</td>
             <td>offset或limit必须为整数</td>
             <td>400</td>
        </tr>   
        <tr >
             <td>10008</td>
             <td>参数错误</td>
             <td>记录不存在</td>
             <td>404</td>
        </tr>  
        <tr >
             <td>10009</td>
             <td>参数错误</td>
             <td>不能混合推送</td>
             <td>400</td>
        </tr>  
        <tr >
             <td>10010</td>
             <td>参数错误</td>
             <td>参数长度超限；<br/>如果是模板定时推送，请注意字段 params 数组长度限制为1</td>
             <td>400</td>
        </tr>    
        <tr >
             <td>10011</td>
             <td>参数错误</td>
             <td>模板和变量key不匹配</td>
             <td>400</td>
        </tr>      
        <tr >
             <td>10012</td>
             <td>参数错误</td>
             <td>超过模板数上限100</td>
             <td>400</td>
        </tr>      
        <tr >
             <td>10013</td>
             <td>参数错误</td>
             <td>定时任务名字重复</td>
             <td>400</td>
        </tr>       
        <tr >
             <td>2006</td>
             <td>请求非法</td>
             <td>接口只针对 VIP 开放</td>
             <td>403</td>
        </tr>    
    </table>
</div>


## 调用限制

+ 以上所有API相关接口的频率和Push API接口频率共用，会互相影响和消耗。
+ 如果是定时任务推送，[定时任务调用限制](/jpush/server/push/rest_api_push_schedule#调用限制) 同样生效
+ 此文档对应的所有接口均是 VIP 应用专属接口，非 VIP 使用会返回 2006 错误码。



