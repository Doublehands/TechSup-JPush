# Push Plan Management API


## Overview

- API level support for scheduled push, refer to [Push Plan Usage Guide](https://docs.jiguang.cn/jpush/console/config_manage/push_plan#%E9%80%9A%E8%BF%87-api-%E6%8E%A8%E9%80%81) for specific push methods;

- This module API is mainly for create, modify, and query operations on push plans themselves.

### API Domain

https://api.jpush.cn/

### Authentication
- For details, see the [Authentication Method](/jpush/server/push/server_overview#鉴权方式) description in REST API Overview.


## Create Push Plan

- API Path: /v3/push_plan/create
- Request Method: POST	

- Request Parameters:

```
{
	"name":string,
	"description":string
}
```

- Response Parameters

```
{
	"code":int,
	"message":string
}
Returns 0, success on success, returns corresponding error code and description on failure
```



## Query Push Plan List

- API Path: /v3/push_plan/list?page=1&page_size=10&info=xxx&send_source=1

- Request Method: GET

- Request Parameters:

```
URL query parameter format

info: string Optional parameter, fuzzy query, represents push plan name or push identifier, matches if either one is found
page: int Optional parameter, query page number
page_size: int Optional parameter, items per page
send_source: int Optional parameter, creation source, 0 for API, 1 for web (created via console), not passed or non-0/1 value means no distinction

If page and page_size are not passed, default values are used (defaults are 1 and 50)
```

- Response Parameters

```
Response


{
	"code":int,
	"message":string
	"data":{
		"total":int,
		"page":int,
		"page_size":int,
		"detail":[{
			"name":string,
			"description":string,
			"push_count":int,
			"create_time":string,
			"last_used_time":string,
			"send_source":int
		}]
	}
}
send_source: 1 for web, 0 for API
push_count: Number of pushes
name: Plan identifier
description: Plan description
create_time, last_used_time format "2025-01-01 00:00:00", representing plan creation time and last used time respectively
```



## Update Push Plan Description

- API Path: /v3/push_plan/update

- Request Method: PUT

- Request Parameters:

```
{
	"name":string,
	"description":string
}
Used to modify the description of a specified push plan identifier
```

- Response Parameters

```
{
	"code":int,
	"message":string
}
Returns 0, success on success, returns corresponding error code and description on failure
```

## Error Codes

| HTTP Status Code | Error Code | Error Description                   |
| ---------- | ------ | -------------------------- |
| 500        | 1000   | Internal service error               |
| 400        | 1003   | Parameter error, check description for details |
| 401        | 1004   | Authentication failed                   |
| 400        | 1008   | appkey does not exist               |
| 429        | 2002   | Request rate limit exceeded, please try again later   |
| 403        | 2006   | No permission to call this interface           |


## Call Restrictions

+ Only available to Push VIP customers, non-Push VIP customers need to upgrade service to use<br />
+ Maximum of 1000 plans can be created<br />
+ The total frequency of all API-related interfaces above is fixed at 100 times/min
+ All interfaces corresponding to this document are VIP application exclusive interfaces, non-VIP usage will return error code 2006.

