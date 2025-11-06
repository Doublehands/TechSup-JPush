# Scheduled Push Task API

## Overview

API level support for scheduled functions.  
This is a relatively independent task execution module that maintains a Schedule object.    
**Note:** Scheduled tasks created by calling API can only be retrieved/modified/deleted by calling API.

### API Domain

https://api.jpush.cn/v3/schedules


### Authentication
For details, see the [Authentication Method](/jpush/server/push/server_overview#鉴权方式) description in REST API Overview.


## Schedule Object Definition

Scheduled task:
```
{
   "cid": "7103a4c428a0b98974ec1849-711161d4-5f17-4d2f-b855-5e5a8909b26e",
   "name": "Schedule_Name",
   "enabled": true,
   "trigger": {
        "single":{ 
            "time": "2014-09-17 12:00:00"  //yyyy-MM-dd HH:mm:ss
         }
   },
   "push": {
     "platform": "all",
     "audience": "all",
     "notification": {
          "alert" : "Hello, JPush!"
     },
     "message": {
          "msg_content":"Message!"
     },
     "options": {
          "time_to_live":60
     }
  } 
}
```

Periodic task:
```
{ "cid": "7103a4c428a0b98974ec1849-711161d4-5f17-4d2f-b855-5e5a8909b26e",
  "name": "Schedule_Name",
  "enabled": true,
  "trigger": {
     "periodical": {
          "start":"2014-09-17 12:00:00",
          "end": "2014-09-18 12:00:00", 
          "time": "12:00:00", 
          "time_unit": "WEEK",   //month, week, day, case insensitive
          "frequency": 1,
          "point": ["WED","FRI"]   //When time_unit is day, point cannot exist. WED, FRI case insensitive. month:"01","02"
     }
  }, 
  "push": { 
        "platform": "all", 
        "audience": "all",
        "notification": {"alert" : "Hello, JPush!" }, 
        "message": {"msg_content":"Message!" }, 
        "options": {"time_to_live":60}
   }
}
```

### Field Description

Each schedule task consists of four sections: name, enabled, trigger, and push.

+ cid
	+ Same usage as cid in push api, see [cid description](/jpush/server/push/rest_api_v3_push_advanced#获取推送唯一标识cid). Note: cid field in push field of schedule api payload will be ignored.	
+ push
	+ Scheduled normal push, refer to each field in [push api](rest_api_v3_push).
	+ Scheduled file push, please refer to [File Push](/jpush/server/push/rest_api_v3_push_advanced#文件推送-api) field description.
+ name
	+ Represents the name of the schedule task, returned by schedule-api after the user successfully creates a schedule task, must not exceed 255 bytes, composed of Chinese characters, letters, numbers, and underscores.
+ enabled
	+ Represents the current status of the task, boolean value, must be true or false, must be true when creating a task.
+ trigger 
	+ Represents the trigger condition for the schedule task, currently only supports scheduled tasks (single) and periodic tasks (periodical).
		+ single
			+ Represents scheduled task  
				+ time is a required item and format is "yyyy-MM-dd HH:mm:ss", such as "2014-02-15 13:16:59", cannot be "2014-2-15 13:16:59" or "2014-12-15 13:16", that is, the date and time format must be complete. The latest time for a scheduled task cannot exceed one year.
		+ periodical
			+ Represents periodic task
				+ start represents the effective start time of the periodic task, format must strictly be: "yyyy-MM-dd HH:mm:ss", and time must be in 24-hour format.
				+ end represents the expiration time of the periodic task, format same as above. The maximum span of periodic tasks cannot exceed one year.
				+ time represents the periodic execution time to trigger the periodic task, format strictly: "HH:mm:ss", and in 24-hour format.
				+ time_unit represents the minimum time unit for executing periodic tasks: "day", "week" and "month". Case insensitive, such as "day", "Day", "DAy" are all valid time_unit.
				+ frequency The product of this item and time_unit together represents the execution cycle of the periodic task, frequency currently supports a maximum value of 100. If time_unit is day and frequency is 2, it means triggering a push every two days, with the first execution being the first execution time point 1 day after the start date. If time_unit is week and frequency is 2, it means triggering a push every two weeks, with the first execution being the first execution time point 7 days after the start date.
				+ point A list, this item corresponds to time_unit:

<div class="table-d" align="center" >
	<table border="1" width = "100%">
		<tr  bgcolor="#D3D3D3" >
			<th >time_unit</th>
			<th >point</th>
			<th >Description</th>
		</tr>
		<tr >
			<td>day</td>
			<td>NIL</td>
			<td>When time_unit is day, point is invalid</td>
		</tr>
		<tr >
			<td>week</td>
			<td>"MON","TUE","WED","THU","FRI","SAT","SUN"</td>
			<td>When time_unit is week, point is one or more items from the corresponding items, indicating which day of the week to trigger, values in point are case insensitive</td>
		</tr>
		<tr >
			<td>month</td>
			<td>"01","02","03" .... "31"</td>
			<td>When time_unit is month, point is the date corresponding to the current month, and must be valid, such as if month is February, then 31st or 30th will not be triggered</td>
		</tr>
	</table>
</div>



## Create Scheduled Task
### API Address
```
POST https://api.jpush.cn/v3/schedules
```

### Request Example

**Request Header**

```
POST /v3/schedules
 Authorization: Basic (base64 auth string)
 Content-Type: application/json
 Accept: application/json
```

**Request Data**

```
{
 "name": "Scheduled normal push example", 
 "enabled": true, 
 "trigger": { 
     "periodical": { 
       "start":"2014-09-17 12:00:00", 
       "end": "2014-10-18 12:00:00", 
       "time": "12:00:00", 
       "time_unit": "WEEK", //month, week, day; case insensitive 
       "frequency": 2, 
       "point": ["WED","FRI"] //When time_unit is day, point cannot exist. WED,FRI case insensitive. month:"01","02" 
     }
  },
 "push": {
     "platform": "all",
     "audience": "all", 
     "notification": {
          "ios": {
              "alert":"this a test",
              "sound":"default",
              "badge":"+1"
           }
      },
     "message": {}, 
     "options": {"apns_production":false}
  } 
}
```


```
{
    "name":"Scheduled file push example",
    "enabled":true,
    "trigger":{
        "periodical":{
            "start":"2021-02-19 12:00:00",
            "end":"2021-03-19 18:30:00",
            "time":"18:05:00",
            "time_unit":"day",
            "frequency":1
        }
    },
    "push":{
        "platform":"all",
        "audience":{
            "file":{
                "file_id":"004f2b2c3d8fc649fa60ad2c-15563487-577d-4bb0-806b-56f1a19e06c1"
            }
        },
        "notification":{
            "alert":"Hello, JPush!"
        },
        "message":{
            "msg_content":"Hello, JPush!"
        },
        "options":{
            "time_to_live":600,
            "apns_production":false
        }
    }
}
```

**Request Parameter Description**

+ Since scheduled tasks are relatively simple, we only explain periodic tasks in the example
+ The above scheduled normal push example represents creating a periodic task with start time '2014-09-17 12:00:00', expiration time '2014-10-18 12:00:00', execution time point time "12:00:00", time_unit week, frequency 2, point ["WED","FRI"], which means during the valid period, execute a push at 12:00 noon on Wednesday and Friday every two weeks.
  + The first execution is the first execution time point 7 days after the start date. The start date '2014-09-17' is Wednesday, so the first execution time point is '2014-09-24 12:00:00' (Wednesday 12:00 noon).
+ The first creation trigger time of periodic task must not be later than the time specified in its end. Otherwise creation fails
+ When first creating periodic tasks (including scheduled tasks), their enabled item must be true. Cannot create enabled:false tasks, otherwise creation fails
+ push must be a valid and legal push action, otherwise creation fails.

### Response Example

**Success Response**

```
HTTP/1.1 200 CREATED 
 Content-Type: application/json; charset=utf-8
```

```
{
    "schedule_id":"0eac1b80-c2ac-4b69-948b-c65b34b96512",
    "name":"Scheduled push example"    //Maximum length 255 bytes, numbers, letters, underscores, Chinese characters.
}
```

**Failure Response**

```
HTTP/1.1 400 BAD REQUEST
 Content-Type: application/json; charset=utf-8
```

```
{
  "error":
  {
    "code":8400,
    "message":"error message"
  }
}
```

## Get Valid Scheduled Task List

- Get the currently valid (endtime not expired) schedule list.

### API Address
```
GET https://api.jpush.cn/v3/schedules?page=
```



### Request Example

**Request Header**

```
GET /v3/schedules?page=
 Authorization: Basic (base64 auth string) 
 Content-Type: application/json
 Accept: application/json
```

+ Returns a detailed schedule-task list for the current request page. If page is not specified, page is 1.
+ Sorting rule: creation time, completed by schedule-service.
+ If the requested page number is greater than the total number of pages, then page is the requested value, and schedules is empty.
+ Each page returns up to 50 tasks. If the actual number of tasks on the requested page is less than 50, the actual number of tasks is returned.

### Response Example

**Success Response**

```
HTTP/1.1 200 OK 
 Content-Type: application/json; charset=utf-8
```
```
{
    "total_count":1000,  //Represents total count
    "total_pages":5,      //Total pages.
    "page":4,     //Currently page 4.
    "schedules":[
        {"schedule_id":"0eac1b80-c2ac-4b69-948b-c65b34b96512","name":"","enabled":...},{}, //Detailed information list.
    ]
}
```
+ The above indicates a total of 1000 schedule-tasks, 5 pages in total, currently page 4, containing information for 50 schedule-tasks.
+ The returned schedules is a detailed information list of schedule-tasks.

## Get Scheduled Task Details

+ Get the details of the current user's schedule task with id {schedule_id}.

### API Address
```
 GET https://api.jpush.cn/v3/schedules/{schedule_id}
```

### Request Example

**Request Header**

```
GET /v3/schedules/{schedule_id}
 Authorization: Basic (base64 auth string)
 Content-Type: application/json
 Accept: application/json
```


### Response Example

**Success Response**

```
HTTP/1.1 200 OK 
 Content-Type: application/json; charset=utf-8
```

**Response Data**

```
{ 
      "schedule_id":"0eac1b80-c2ac-4b69-948b-c65b34b96512"
      "name": "Scheduled push example", 
      "enabled": true, 
      "trigger": {
         ...
       },
      "push": { ... }
}
```

+ If schedule_id does not exist, returns 404, otherwise returns actual schedule-task details.


## Get All Message IDs for a Scheduled Task

+ Get the list of all message ids corresponding to the current user's schedule task id {schedule_id}.

### API Address

```
 GET https://api.jpush.cn/v3/schedules/{schedule_id}/msg_ids
```

### Request Example

**Request Header**

```
GET /v3/schedules/{schedule_id}/msg_ids
 Authorization: Basic (base64 auth string)
 Content-Type: application/json
 Accept: application/json
```


### Response Example

**Success Response**

```
HTTP/1.1 200 OK 
 Content-Type: application/json; charset=utf-8
```

**New Response Data**

```
{
	"count":3,
	"msgids":[
    "{"msg_id":"1076080897","error":{"code":0,"message":""},"needRetry":false,"ts":1647331621836}",
    "{"msg_id":"1076080898","error":{"code":0,"message":""},"needRetry":false,"ts":1647331641022}",
    "{"msg_id":"1076080899","error":{"code":0,"message":""},"needRetry":false,"ts":1647331669510}",
	]
}
```

**Old Response Data**

```
{
    "count":3,
    "msgids":["12345567","2234567","3234567"]
}
```
+ The new response data format was launched between September 12 and September 13, 2018. If schedule_id is before the 12th, the old response data format is returned; if schedule_id is after the 13th, the new response data format is returned; developers need to be compatible.
+ The ts field in the new response data format represents the timestamp when the scheduled task was executed successfully, accurate to milliseconds. For scheduled tasks created after March 17, 2022, the returned content will include this field.




## Update Scheduled Task

+ Update the schedule task with the specified id.

### API Address


```
PUT https://api.jpush.cn/v3/schedules/{schedule_id}
```

### Request Example

```
PUT /v3/schedules/{schedule_id}
 Authorization: Basic (base64 auth string) 
 Content-Type: application/x-www-form-urlencoded
 Accept: application/json
```


```
{
   "name": "task", 
   "enabled": true, 
   "trigger": { 
       ... 
    },
   "push": { ... } 
}
```
+ The update operation can be one or more of "name", "enabled", "trigger" or "push".
+ Partial updates are not supported. If the task before update is:

```
{ 
  "name": "Scheduled push example", 
  "enabled": true, 
  "trigger": {
     "periodical": { 
     "start":"2014-09-17 12:00:00", 
     "end": "2014-10-18 12:00:00", 
     "time": "12:00:00", 
     "time_unit": "WEEK",
     "frequency": 2, 
     "point": ["WED","FRI"]
    }
  },
  "push": {
        "platform":"ios",
        "options":{"apns_production":false},
        "audience":"all",
        "notification" : {"alert":"Scheduled task update"}
   }
}
```
+ The following are incorrect update examples and their corresponding correct update examples:

```
## WRONG: Update push platform to Android:
    { 
      "push":{"platform":"android"}
    }
## RIGHT: Update push platform to Android:
    {
      "push":{       
          "platform":"android",
          "options":{"apns_production":false},
          "audience":"all",
          "notification" : {"alert":"Scheduled task update"}
       }
    }
    ## The push here must still be valid after update, otherwise the update will also fail.
 
## WRONG: Update periodical expiration time to one month later:
   {
      "trigger":{
         "end":"2014-11-18 12:00:00"
      }
## RIGHT: Update periodical expiration time to one month later:
   {
      "trigger":{
        "periodical": { 
           "start":"2014-09-17 12:00:00", 
           "end": "2014-11-18 12:00:00", 
           "time": "12:00:00", 
           "time_unit": "WEEK",
           "frequency": 2, 
           "point": ["WED","FRI"]
        }
      }
   }
   ## Updates for time, time_unit, frequency, point are same as above.
   ## The trigger after update must still be valid and legal, otherwise even a complete trigger update will fail. Can update enable:false tasks.
   ## Scheduled tasks (single) and periodic tasks (periodical) cannot be updated to each other, that is, if it was originally a single type task, it cannot be updated to a periodical task, and vice versa.
   ## Cannot update expired schedule tasks
```


### Response Example

**Success Response**

```
HTTP/1.0 200 CREATED
 Content-Type: application/json
```

```
{ 
  "name": "Scheduled push example", 
  "enabled": true, 
  "trigger": { 
    "periodical": { 
    "start":"2014-09-17 12:00:00",
    "end": "2014-11-18 12:00:00",
    "time": "12:00:00",
    "time_unit": "WEEK", 
    "frequency": 2, 
    "point": ["WED","FRI"] }
   }, 
  "push": {
   "platform":"android", 
   "options":{"apns_production":false}, 
   "audience":"all", 
   "notification" : {"alert":"Scheduled task update"}
   }
}
```

**Failure Response**

+ schedule_id is invalid, not a valid uuid.

```
HTTP/1.0 404 Not Found
 Content-Type: application/json
```

+ Update operation is illegal

```
HTTP/1.0 400 BAD REQUEST
 Content-Type: application/json
```

## Delete Scheduled Task

- Delete the task with the specified schedule_id. schedule_id is the id of a created schedule task. If schedule_id is not valid, i.e. not a valid uuid, returns 404.

### API Address
```
DELETE https://api.jpush.cn/v3/schedules/{schedule_id}
```



### Request Example

```
DELETE /v3/schedules/{schedule_id}
 Authorization: Basic (base64 auth string)
 Content-Type: application/json
 Accept: application/json
```

### Response Example

**Success Response**

```
HTTP/1.0 200 
  Content-Type: application/json
  Content-Length: 0
```

**Failure Response**

```
HTTP/1.0 404 Not Found 
  Content-Type: application/json
  Content-Length: 0
```

```
{
  "error":{
    "code":8404,
    "message":"..."
  }
}
```

## Error Code Description

<div class="table-d" align="center" >
	<table border="1" width = "100%">
		<tr  bgcolor="#D3D3D3" >
			<th >Code</th>
			<th >HTTP</th>
			<th >Description</th>
			<th>Error Message</th>
			<th>Detailed Explanation</th>
		</tr>
		<tr >
			<td>8000</td>
			<td>200</td>
			<td>Correct return</td>
			<td>nil</td>
			<td>Success status code</td>
		</tr>
		<tr >
			<td>8104</td>
			<td>404</td>
			<td>Requested schedule task does not exist</td>
			<td>Request schedule operation doesn't exist</td>
			<td>Corresponding task has been sent, or schedule id is incorrect</td>
		</tr>
		<tr >
			<td>8101</td>
			<td>401</td>
			<td>Authentication failed</td>
			<td>Basic authentication failed.</td>
			<td>appkey masterscrect mismatch</td>
		</tr>
		<tr >
			<td>8100</td>
			<td>400</td>
			<td>Invalid parameters</td>
			<td>The schedule-task is invalid：section is invalid;has been at term;expired;request data is not json;update target task;Delete target task;schedule request is not exist</td>
			<td>Parameters are illegal or invalid, or push exceeds limits (such as broadcast push exceeds limit, scheduled task count exceeds limit, scheduled rate task exceeds limit), or parameter body is too long</td>
		</tr>
		<tr >
			<td>8203</td>
			<td>503</td>
			<td>System internal error, recommend retrying later</td>
			<td>Execute action timeout, please try later again</td>
			<td>Communication error with schedule-server</td>
		</tr>
		<tr >
			<td>8200</td>
			<td>500</td>
			<td>System internal error</td>
			<td>Server internal error.</td>
			<td>Unexpected error occurred.</td>
		</tr>
	</table>
</div>

**Error Return Format**

```
{"error":{"code":errcode, "message":"error message"}}
```

## Call Restrictions
+ Maximum valid count for scheduled (current not expired count) and periodic maximum valid count (current not expired count) total 50 (from January 23, 2025, free application limit adjusted to 50), exceeding will fail.
+ VIP customers can apply to increase the total limit, up to a maximum of 2000, [contact sales](https://www.jiguang.cn/accounts/business_contact?fromPage=push) to enable.
+ The latest time for scheduled tasks (single) and the maximum span for periodic tasks (periodical) cannot exceed 1 year.
