# Report API

## Overview

JPush Report API V3 provides various statistical data query functions.  

### API Domain

https://report.jpush.cn/v3

### Authentication
For details, see the [Authentication Method](/jpush/server/push/server_overview#鉴权方式) description in REST API Overview.

## Delivery Statistics Details

Received API uses msg_id as a parameter to obtain the delivery statistics data for that msg_id.  
If one API call pushes to many targets (such as a broadcast push), the statistics returned by this API will continue to increase as clients continue to receive.

This interface will distinguish statistical data according to whether messages are delivered through JPush's own channel or Android vendor channels. It is recommended to switch to this interface as soon as possible.

Delivery statistics data for each push message is kept for up to one month. That is, starting from the time point of the last push delivery record after initiating a push request, it is kept for one month. If there is a new delivery during the retention period, it will be kept for another month from the time point of this new delivery.

### API Address

GET /v3/received/detail

### Request Example

```
curl -v https://report.jpush.cn/v3/received/detail?msg_ids=1613113584,1229760629 -u "7d431e42dfa6a6d693ac2d04:5e987ac6d2e04d95a9d8f0d1"

< GET /v3/received/detail?msg_ids=1613113584,1229760629 HTTP/1.1
< Authorization: Basic N2Q0MzFlNDJkZmE2YTZkNjkzYWMyZDA0OjVlOTg3YWM2ZDJlMDRkOTVhOWQ4ZjBkMQ==
```

**Request Parameters**

+ msg_ids List of msg_id returned by Push API, multiple msg_ids separated by commas, supports up to 100 msg_ids.

### Response Example

```
< HTTP/1.1 200 OK 
< Content-Type: application/json
<
[
   {"msg_id":"1613113584",
    "jpush_received":62,
    "android_pns_sent":12,
    "android_pns_received":12, 
    "ios_apns_sent":11,
    "ios_apns_received":5,
    "ios_msg_received": 3,
    "live_acivity_sent":0,
    "live_acivity_received":0,
    "wp_mpns_sent" : 3,
    "quickapp_jpush_received":1,
    "quickapp_pns_sent": 1,
    "hmos_hmpns_received": 1,       // Added on 2024.08.13
    "hmos_hmpns_sent": 1,           // Added on 2024.08.13
    "hmos_msg_received": 1,          // Added on 2024.08.13
    "hmos_msg_sent": 1              // Added on 2024.08.13
    },

   {"msg_id":"1229760629",
    "jpush_received":56,
    "android_pns_sent":12,
    "android_pns_received":12,
    "ios_apns_sent":33,
    "ios_apns_received":17,
    "ios_msg_received": 3,
    "live_acivity_sent":0,
    "live_acivity_received":0, 
    "wp_mpns_sent" : null,
    "quickapp_jpush_received": 1,
    "quickapp_pns_sent": 1,
    "hmos_hmpns_received": 1,       // Added on 2024.08.13
    "hmos_hmpns_sent": 1,           // Added on 2024.08.13
    "hmos_msg_received": 1,         // Added on 2024.08.13
    "hmos_msg_sent": 1              // Added on 2024.08.13
    }
]
```

**Response Parameters**

JSON Array.

+ jpush_received JPush channel user delivery count; includes notification + custom message delivery for regular Android users, and custom message delivery for iOS users; if no data for this item, then null.
+ android\_pns_sent Android vendor user push to vendor server success count, calculated the same as Android vendor success count; if no data for this item, then null.
+ android_pns_received Android vendor user push reached device count, calculated based on vendor callback data; if no data for this item, then null. New metric added on 20200324.
+ ios\_apns_sent iOS notification push to APNs successful. If no data for this item, then null.
+ ios\_apns_received iOS notification delivered to device and successfully displayed. If no data for this item, then null. To collect this statistic, refer to [Integration Guide Advanced Features - Notification Display Statistics](/jpush/client/iOS/ios_guide_new#通知展示统计).
+ ios\_msg_received iOS custom message delivery count. If no data for this item, then null.
+ quickapp\_jpush_received Number of users for QuickApp push delivered via JPush channel successfully to devices.
+ quickapp\_pns_sent Number of users for QuickApp push requested via vendor channel successfully.
+ live\_acivity\_sent Number of users for live activity message pushed to APNs successfully.
+ live\_acivity\_received Number of users for live activity message delivered successfully.
+ hmos_hmpns_sent HarmonyOS notification push to vendor server success count. New metric added on 20240813.
+ hmos_hmpns_received HarmonyOS notification reached device count, calculated based on vendor callback data. New metric added on 20240813.
+ hmos_msg_sent HarmonyOS custom message push to vendor server success count. New metric added on 20240813.
+ hmos_msg_received HarmonyOS custom message reached device count, calculated based on vendor callback data. New metric added on 20240813.

## Delivery Statistics (Old)

Received API uses msg_id as a parameter to obtain the delivery statistics data for that msg_id.  
If one API call pushes to many targets (such as a broadcast push), the statistics returned by this API will continue to increase as clients continue to receive.

This interface will not be maintained in the future, it is recommended to switch to the "Delivery Statistics Details" new interface as soon as possible.

Delivery statistics data for each push message is kept for up to one month. That is, starting from the time point of the last push delivery record after initiating a push request, it is kept for one month. If there is a new delivery during the retention period, it will be kept for another month from the time point of this new delivery.

### API Address

GET /received

### Request Example

```
curl -v https://report.jpush.cn/v3/received?msg_ids=1613113584,1229760629 -u "7d431e42dfa6a6d693ac2d04:5e987ac6d2e04d95a9d8f0d1"

< GET /v3/received?msg_ids=1613113584,1229760629 HTTP/1.1
< Authorization: Basic N2Q0MzFlNDJkZmE2YTZkNjkzYWMyZDA0OjVlOTg3YWM2ZDJlMDRkOTVhOWQ4ZjBkMQ==
```

**Request Parameters**

+ msg_ids List of msg_id returned by Push API, multiple msg_ids separated by commas, supports up to 100 msg_ids.

### Response Example

```
< HTTP/1.1 200 OK 
< Content-Type: application/json
< 
[  {"msg_id":"1613113584",
    "android_received":62,
    "ios_apns_sent":11,
    "ios_apns_received":5,
    "ios_msg_received": 3, 
    "wp_mpns_sent" : 3},

   {"msg_id":"1229760629",
    "android_received":56,
    "ios_apns_sent":33,
    "ios_apns_received":17,
    "ios_msg_received": 3,  
    "wp_mpns_sent" : null}
]
```

**Response Parameters**

JSON Array.

+ android_received Android delivery. If no data for this item, then null.
+ ios\_apns_sent iOS notification push to APNs successful. If no data for this item, then null.
+ ios\_apns_received iOS notification delivered to device and successfully displayed. If no data for this item, then null. To collect this statistic, refer to [Integration Guide Advanced Features - Notification Display Statistics](/jpush/client/iOS/ios_guide_new#通知展示统计).
+ ios\_msg_received iOS custom message delivery count. If no data for this item, then null.

## Delivery Status Query (VIP)

This API is used to query the delivery status of a pushed message on a group of devices. It is recommended to use only as a troubleshooting tool. For more real-time user delivery/undelivered situations, you can use the "Delivery/Undelivered" receipt advanced feature. Please [contact sales](https://www.jiguang.cn/accounts/business_contact?fromPage=push_doc) for details.

### API Address

POST /status/message

### Request Example

```
curl --insecure -X POST -v https://report.jpush.cn/v3/status/message -H "Content-Type: application/json" -u "29ea851419f747be7b5785a0:79f486970ec5c41bfe381bc3" -d '{ "msg_id": 327640176, "registration_ids":["1506bfd3a7c568d4761", "02078f0f1b8", "0207870a9b8"]}'

> POST /v3/status/message HTTP/1.1
> Host: report.jpush.cn
> Authorization: Basic MjllYTg1MTQxOWY3NDdiZTdiNTc4NWEwOjc5ZjQ4Njk3MGVjNMM0MWJmZTM4MWJjMw==
```

**Request Parameters**

JSON Object

+ msg_id Required. Message id, only supports querying one message id per call.
+ registration_ids Required. JSON Array type, multiple registration ids separated by commas, up to 1000 per call.
+ date Optional. Specified date to query, format yyyy-mm-dd, defaults to current day.

### Response Example

**Success Response**

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
```

**Response Data**

```
{
    "02078f0f1b8": {
        "status": 2
    },
    "1507bfd3a7c568d4761": {
        "status": 0
    },
    "0207870a9b8": {
        "status": 2
    }
}
```

**status Meaning:**

+ 0: Delivered;
+ 1: Not delivered;
+ 2: registration_id does not belong to this application;
+ 3: registration_id belongs to this application, but is not a push target for this message;
+ 4: System exception.




## Message Statistics Details (VIP-New)

Different from the "Delivery Statistics" API, this API provides more statistical data for a msgid.

Compared to the "Message Statistics" old interface, this interface obtains more detailed data. It is recommended to switch to this interface as soon as possible.

If you need to activate this interface, please contact: [Sales Service](https://www.jiguang.cn/accounts/business_contact?fromPage=push_doc)

### API Address

GET /messages/detail

### Request Example

```
curl -v https://report.jpush.cn/v3/messages/detail?msg_ids=269978303 -u "7d431e42dfa6a6d693ac2d04:5e987ac6d2e04d95a9d8f0d1"

> GET /v3/messages/detail?msg_ids=269978303 HTTP/1.1
> Authorization: Basic N2Q0MzFlNDJkZmE2YTZkNjkzYWMyZDA0OjVlOTg3YWM2ZDJlMDRkOTVhOWQ4ZjBkMQ==
```

**Request Parameters**

+ msg_ids Multiple msg_ids separated by commas, supports up to 100 msg_ids.

### Response Example

```
< HTTP/1.1 200 OK
< Content-Type: application/json
<
[
    {
        "msg_id": "123456789",
        "details": {//New system metrics added on 2021.09.01
            "notification": {//Notification message summary statistics
                "target": 1600,
                "sent": 1440,
                "received": 1280,
                "display": 1120,
                "click": 0,
                "sub_android": { //Android platform channel statistics
                    "jg_android": {
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    },
                    "huawei": {
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    },
                    "xiaomi": {
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    },
                    "oppo": {
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    },
                    "vivo": {
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    },
                    "meizu": {
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    },
                    "fcm": {
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    },
                    "asus": {
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    },
                    "tuibida": {
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    },
                    "honor": {
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    },
                    "nio": { 			//20250113
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    }
                },
                "sub_ios": {
                    "voip": {
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    },
                    "apns": {
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    }
                },
                "sub_hmos": {             // Added HarmonyOS platform statistics on 20240813
                    "hmpns": {
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    },
                    "jg_hmos": {		// Added HarmonyOS JPush on 20250804
                    	"target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    }
                },
                "sub_quickapp": {
                    "quick_jg": {
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    },
                    "quick_huawei": {
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    },
                    "quick_xiaomi": {
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    },
                    "quick_oppo": {
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    }
                }
            },
            "message": {//Custom message summary statistics
                "target": 700,
                "sent": 630,
                "received": 560,
                "display": 490,
                "click": 0,
                "sub_android": {//Android platform channel statistics
                    "jg_android": {
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    },
                    "huawei": {
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    },
                    "xiaomi": {
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    },
                    "fcm": {
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    },
                    "honor": {
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    },
                    "nio": {			//20250113
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    }
                },
                "sub_ios": {//iOS platform statistics
                    "jg_ios": {
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0    // Due to its specificity, iOS custom messages have no click metric statistics, but this field will be returned
                    }
                },
                "sub_hmos": {        Added HarmonyOS platform statistics on 20240813
                    "hmpns": {
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    },
                    "jg_hmos": {		// Added HarmonyOS JPush on 20250804
                    	"target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    }
                },
                "sub_quickapp": {//QuickApp platform channel statistics
                    "quick_jg": {
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    }
                }
            },
            "inapp": {//In-app message summary statistics
                "target": 200,
                "sent": 180,
                "received": 160,
                "display": 140,
                "click": 0,
                "sub_android": {//Android platform channel statistics
                    "jg_android": {
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    }
                },
                "sub_ios": {//iOS platform channel statistics
                    "jg_ios": {
                        "target": 100,
                        "sent": 90,
                        "received": 80,
                        "display": 70,
                        "click": 0
                    }
                }
            }
        },

//Old system metrics before 2021.09.01
        "jpush": {
            "target": 100,
            "online_push": 90,// This field became invalid on 2021.09.01
            "received": 80,
            "display": 70,// Added display count on 20210817
            "click": 0,
            "msg_click": 0
        },
        "android_pns": {
            "pns_target": 800,
            "pns_sent": 720,
            "pns_received": 640,
            "pns_display": 560,// Added display count on 20210817

            "xm_detail": {
                "target": 100,
                "sent": 90,
                "received": 80,
                "display": 70 // Added display count on 20210817
            },
            "hw_detail": {
                "target": 100,
                "sent": 90,
                "received": 80,
                "display": 70 // Added display count on 20210817
            },
            "mz_detail": {
                "target": 100,
                "sent": 90,
                "received": 80,
                "display": 70 // Added display count on 20210817
            },
            "oppo_detail": {
                "target": 100,
                "sent": 90,
                "received": 80,
                "display": 70 // Added display count on 20210817
            },
            "vivo_detail": {
                "target": 100,
                "sent": 90,
                "received": 80,
                "display": 70 // Added display count on 20210817
            },
            "fcm_detail": {
                "target": 100,
                "sent": 90,
                "received": 80,
                "display": 70 // Added display count on 20210817
            },
            "asus_detail": {
                "target": 100,
                "sent": 90,
                "received": 80,
                "display": 70 // Added display count on 20210817
            },
            "honor_detail": {// Added on 20220620
                "target": 100,
                "sent": 90,
                "received": 80,
                "display": 70 
            },
            "nio_detail": {// Added on 20250113
                "target": 100,
                "sent": 90,
                "received": 80,
                "display": 70 
            }
        },
        "ios": {
            "apns_target": 100,
            "apns_sent": 90,
            "apns_received": 80,
            "apns_click": 70,
            "apns_display": 60,// Added display count on 20210817
            "msg_target": 100,
            "msg_received": 90,
            "msg_click": 0,  // Due to its specificity, iOS custom messages have no click metric statistics, but this field will be returned
            "msg_display": 90 // Added display count on 20210817
        },
        "quickapp_jpush": {// QuickApp push delivered via JPush channel statistics: target count, online count, delivery count, click count, custom click count
            "target": 100,
            "online_push": 0,// This field became invalid on 2021.09.01
            "received": 80,
            "click": 0,
            "msg_click": 0
        },
        "quickapp_pns": {// QuickApp push delivered via vendor channel statistics: target count, success count
            "pns_target": 0,
            "pns_sent": 0
        }
    }
]

Live activity message return fields:
[
	{
		"msg_id": "1613113584",
        "details": {
			"live_activity": {
				"target": 0,
				"sent": 0,
				"received": 0,
				"display": 0,
				"click": 0,
				"sub_ios": {
					"target": 0,
					"sent": 0,
					"received": 0,
					"display": 0,
					"click": 0
				}
			}
		}
	}
]

```

### Response Example Definition Explanation
> 2022.12.22 Live activity metrics

+ msg_id Queried message ID
+ details  
    + live_activity: Live activity message lifecycle status definition
        + target: Valid target summary, the number of target devices after the target population selected by the push task is screened for validity
        + sent: Sent count summary, among valid target devices, the number of devices for which JPush server actually successfully created a send task
        + received: Delivered count summary, after notification message is sent, the actual count delivered to device terminals, delivery count after 5 days will not be counted, Huawei, Honor, Meizu, and iOS need to configure callback delivery data for more accuracy
        + display: Display count summary, after notification message is delivered, the actual count successfully displayed on device terminals, display count after 5 days will not be counted
        + click: Click count summary, after notification message is successfully displayed, the actual count clicked by users, click count after 5 days will not be counted.
        + sub_ios: iOS platform statistics
            + target: Valid target, the number of target devices after the target population selected by the push task is screened for validity
            + sent: Sent count, among valid target devices, the number of devices for which JPush server actually successfully created a send task
            + received: Delivered count, after notification message is sent, the actual count delivered to device terminals, delivery count after 5 days will not be counted, Huawei, Honor, Meizu, and iOS need to configure callback delivery data for more accuracy
            + display: Display count, after notification message is delivered, the actual count successfully displayed on device terminals, display count after 5 days will not be counted
            + click: Click count, after notification message is successfully displayed, the actual count clicked by users, click count after 5 days will not be counted.

> New system metrics added on 2021.09.01

+ msg_id Queried message ID
+ details The same message may contain different types such as notification messages, custom messages, and in-app messages 
    + notification: Data summary statistics for notification message type
	+ message: Data summary statistics for custom messages
	+ inapp: Data summary statistics for in-app messages
      	+ sub: Summary statistics by platform and send channel for different types of messages
    + Message lifecycle status definition
        + target: Valid target, the number of target devices after the target population selected by the push task is screened for validity
        + sent: Sent count, among valid target devices, the number of devices for which JPush server actually successfully created a send task
        + received: Delivered count, after notification message is sent, the actual count delivered to device terminals, delivery count after 5 days will not be counted, Huawei, Honor, Meizu, and iOS need to configure callback delivery data for more accuracy
        + display: Display count, after notification message is delivered, the actual count successfully displayed on device terminals, display count after 5 days will not be counted
        + click: Click count, after notification message is successfully displayed, the actual count clicked by users, click count after 5 days will not be counted.
    
> Old system metrics before 2021.09.01

+ jpush JPush channel statistics, overall situation of notifications/custom messages for regular Android users delivered via JPush channel and custom messages for iOS users
    + target Valid target
	+ sent Sent count
	+ received Delivered count
	+ display Display count
	+ click Notification message click count
	+ msg_click Custom message click count (Due to its specificity, iOS custom messages have no click metric statistics, but this field will be returned)    

+ android_pns Android vendor channel statistics, delivered via vendor channel statistics
  + pns_target   Target count for vendor channel push
  + pns_sent     Success count for push to vendor channel
  + pns_received   Vendor push delivered to device count, new metric added on 20200324
  + pns_display Display count
  + xm_detail    Push to Xiaomi channel details
      + target  Xiaomi user target count
      + sent     Success count for push to Xiaomi platform
      + received  Xiaomi channel delivered to device count, new metric added on 20200324   
      + display Display count
  + hw_detail    Push to Huawei channel details
      + target  Huawei user target count
      + sent     Success count for push to Huawei platform
      + received  Huawei channel delivered to device count, new metric added on 20200324   
      + display Display count
  + honor_detail    Push to Honor channel details, new metric added on 20220620
      + target  Honor user target count
      + sent     Success count for push to Honor platform
      + received  Honor channel delivered to device count  
      + display Display count
  + mz_detail    Push to Meizu channel details
      + target  Meizu user target count
      + sent     Success count for push to Meizu platform
      + received  Meizu channel delivered to device count, new metric added on 20200324
      + display Display count   
  + oppo_detail    Push to OPPO channel details
      + target  OPPO user target count
      + sent     Success count for push to OPPO platform
      + received  OPPO channel delivered to device count, new metric added on 20200324   
      + display Display count
  + vivo_detail    Push to VIVO channel details
      + target  VIVO user target count
      + sent     Success count for push to VIVO platform
      + received  VIVO channel delivered to device count, new metric added on 20200324   
      + display Display count
  + fcm_detail    Push to FCM channel details
      + target  FCM user target count
      + sent     Success count for push to FCM platform
      + received  FCM channel delivered to device count, new metric added on 20200324        
      + display Display count

  + nio_detail    Push to NIO channel details, new metric added on 20250113
      + target  NIO user target count
      + sent     Success count for push to NIO platform
      + received  NIO channel delivered to device count  
      + display Display count

+ ios iOS statistics
	+ apns_target APNs notification push target count    
	+ apns_sent  APNs notification successfully pushed count, successfully sent to APNs server
	+ apns_received APNs notification display count, delivered by APNs server to device and successfully displayed. To collect this statistic, refer to [Integration Guide Advanced Features - Notification Display Statistics](/jpush/client/iOS/ios_guide_new#通知展示统计) 
	+ apns_display Display count
	+ apns_click Notification click count
	+ msg_target Custom message target count
	+ msg_received    Custom message delivery count
	+ msg_click Custom message click count, Due to its specificity, iOS custom messages have no click metric statistics, but this field will be returned
	+ msg_display Display count
	
+ quickapp_jpush QuickApp statistics
	+ target Push target count
	+ online_push Online push count
	+ received Push delivery count
	+ click User click count
	+ msg_click Custom message click count    
	
+ quickapp_pns QuickApp statistics
	+ pns_target   Target count for vendor channel push
	+ pns_sent     Success count for push to vendor channel

## Message Statistics (VIP-Old)

Different from the "Delivery Statistics" API, this API provides more statistical data for a msgid.

This interface will not be maintained in the future. It is recommended to switch to the "Message Statistics Details" new interface as soon as possible.

### API Address

GET /messages

### Request Example

```
curl -v https://report.jpush.cn/v3/messages?msg_ids=269978303 -u "7d431e42dfa6a6d693ac2d04:5e987ac6d2e04d95a9d8f0d1"

> GET /v3/messages?msg_ids=269978303 HTTP/1.1
> Authorization: Basic N2Q0MzFlNDJkZmE2YTZkNjkzYWMyZDA0OjVlOTg3YWM2ZDJlMDRkOTVhOWQ4ZjBkMQ==
```

**Request Parameters**

+ msg_ids Multiple msg_ids separated by commas, supports up to 100 msg_ids.

### Response Example

```
< HTTP/1.1 200 OK
< Content-Type: application/json
<
[
  {
   "android":
      {"received":1,"target":4,"online_push":1,"click":null,"msg_click":null},

   "ios":
      {"apns_sent":2,"apns_target":2,"apns_received":1,"click":null,"target":10,"received":8,"msg_click": 50},

   "msg_id":"269978303"
  }
]
```

**Response Parameters**

JSON Array

+ msg_id Queried message ID

+ android Android statistics  
	+ target Push target count
	+ online_push Online push count
	+ received Push delivery count
	+ click User click count
	+ msg_click Custom message click count

+ ios iOS statistics  
	+ apns_target APNs notification push target count    
	+ apns_sent APNS notification push success count    
	+ apns_received APNs notification display count, to collect this statistic, refer to [Integration Guide Advanced Features - Notification Display Statistics](/jpush/client/iOS/ios_guide_new#通知展示统计) 
	+ click User click count
	+ target Custom message target count
	+ received Custom message delivery count
	+ msg_click Custom message click count, Due to its specificity, iOS custom messages have no click metric statistics, but this field will be returned


## User Statistics (VIP)

Provides user-related statistics for a certain time period within the past 2 months: new users, online users, active users.  
Time unit supports: HOUR (hour), DAY (day), MONTH (month).

If you need to activate this interface, please contact: [Sales Service](https://www.jiguang.cn/accounts/business_contact?fromPage=push_doc) 

### API Address

GET /users

### Request Example

```
curl -v "https://report.jpush.cn/v3/users?time_unit=DAY&start=2014-06-10&duration=3" -u "dd1066407b044738b6479275:2b38ce69b1de2a7fa95706ea"

> GET /v3/users?time_unit=DAY&start=2014-06-10&duration=3 HTTP/1.1
> Authorization: Basic ZGQxMDY2NDA3YjA0NDczOGI2NDc5Mjc1OjJiMzhjZTY5YjFkZTJhN2ZhOTU3MDZlYQ==
```

**Request Parameters**

+ time_unit Time unit. Has three values:
	+ HOUR Hour
	+ DAY Day
	+ MONTH Month
+ start Start time.
	+ If unit is hour, start time is hour (including day), format example: 2014-06-11 09
	+ If unit is day, start time is date (day), format example: 2014-06-11
	+ If unit is month, start time is date (month), format example: 2014-06
+ duration Duration.
	+ If unit is day, it is the number of days. And so on.
	+ Only supports querying user information within 60 days. For time_unit of HOUR, only supports outputting statistics for the current day.

### Response Example

```
< HTTP/1.1 200 OK
<
{"time_unit":"DAY","start":"2014-06-10","duration":3,"items":[{"time":"2024-08-13","hmos": {"active": 7,"new": 5,"online": 11}},{"time":"2014-06-11","android":{"active":1}},{"time":"2014-06-12","android":{"active":1,"online":2}}]}
```

**Response Parameters**

JSON Object

+ time_unit Time unit at request time.

+ start Start time at request time.

+ duration Duration at request time.

+ items Obtained statistical data items. Is a JSON Array.
  
	    + new New users
	    + online Online users
	    + active Active users

## Group Statistics - Message Statistics (VIP)

Different from the "Message Statistics Details (VIP exclusive interface, new)" API, this API mainly provides direct statistical data results for group push based on group_msgids.

If you need to activate this interface, please contact: [Sales Service](https://www.jiguang.cn/accounts/business_contact?fromPage=push_doc)

***Note:*** This interface authentication uses base64(groupkey:group_secret)

The groupkey can be obtained from the created group information. It is used similar to appkey, but when used, it needs to be prefixed with "group-". group_secret corresponds to the Group Master Secret in the group information.

### API Address

GET /group/messages/detail

### Request Example

```
curl --insecure -X GET -v "https://report.jpush.cn/v3/group/messages/detail?group_msgids=bsp54sn8bpn8hc3etq40" -H "Content-Type: application/json" -u "group-9439ee12e91bd4c895d1b0f5:01bad4e44cecb42b36ea370a"
```

**Request Parameters**

- group_msgids   Unique identifier for group push, multiple group_msgids separated by English commas, supports up to 10 group_msgids.
- Only supports querying push information within 30 days.

### Response Example

```
< HTTP/2 200 
< server: nginx
< date: Tue, 11 Aug 2020 08:35:38 GMT
< content-type: application/json
[{"android_pns":{"fcm_detail":{"received":0,"sent":0,"target":0},"hw_detail":{"received":0,"sent":0,"target":0},"honor_detail":{"received":0,"sent":0,"target":0},"mz_detail":{"received":0,"sent":0,"target":0},"oppo_detail":{"received":0,"sent":0,"target":0},"pns_received":1,"pns_sent":1,"pns_target":1,"vivo_detail":{"received":0,"sent":0,"target":0},"xm_detail":{"received":1,"sent":1,"target":1},"nio_detail":{"received":0,"sent":0,"target":0}},"group_msgid":"bsp54sn8bpn8hc3etq40","ios":{"apns_click":0,"apns_received":0,"apns_sent":0,"apns_target":0,"msg_click":0,"msg_received":0,"msg_target":0},"jpush":{"click":0,"msg_click":0,"online_push":2,"received":2,"target":14}}]
```

**Response Parameters**

JSON Array

- group_msgids Queried group push message ID
- jpush JPush channel statistics, overall situation of notifications/custom messages for regular Android users delivered via JPush channel, custom messages for iOS users, and notifications/custom messages for HarmonyOS users delivered via JPush channel
	- target Push target count
	- online_push Online push count
	- received Push delivery count
	- click User click count
	- msg_click Custom message click count
- android_pns Android vendor channel statistics, delivered via vendor channel statistics
	- pns_target Target count for vendor channel push
	- pns_sent Success count for push to vendor channel
	- pns_received Vendor push delivered to device count
	- xm_detail Push to Xiaomi channel details
	    - target Xiaomi user target count
	    - sent Success count for push to Xiaomi platform
	    - received Xiaomi channel delivered to device count
	- hw_detail Push to Huawei channel details
	    - target Huawei user target count
	    - sent Success count for push to Huawei platform
	    - received Huawei channel delivered to device count
	- honor_detail Push to Honor channel details
	    - target Honor user target count
	    - sent Success count for push to Honor platform
	    - received Honor channel delivered to device count
	- mz_detail Push to Meizu channel details
	    - target Meizu user target count
	    - sent Success count for push to Meizu platform
	    - received Meizu channel delivered to device count
	- oppo_detail Push to OPPO channel details
	    - target OPPO user target count
	    - sent Success count for push to OPPO platform
	    - received OPPO channel delivered to device count
	- vivo_detail Push to VIVO channel details
	    - target VIVO user target count
	    - sent Success count for push to VIVO platform
	    - received VIVO channel delivered to device count
	- fcm_detail Push to FCM channel details
	    - target FCM user target count
	    - sent Success count for push to FCM platform
	    - received FCM channel delivered to device count
	- nio_detail    Push to NIO channel details, new metric added on 20250113
	    + target  NIO user target count
	    + sent     Success count for push to NIO platform
	    + received  NIO channel delivered to device count  
- ios iOS statistics
	- apns_target APNs notification push target count
	- apns_sent APNs notification successfully pushed count, successfully sent to APNs server
	- apns_received APNs notification display count, delivered by APNs server to device and successfully displayed. To collect this statistic, refer to [Integration Guide Advanced Features - Notification Display Statistics](/jpush/client/iOS/ios_guide_new#通知展示统计)
	- apns_click Notification click count
	- msg_target Custom message target count
	- msg_received Custom message delivery count
	- msg_click Custom message click count, Due to its specificity, iOS custom messages have no click metric statistics, but this field will be returned
- hmos statistics, new metric added on 20240813
	- hmpns_target HarmonyOS notification push target count
	- hmpns_sent HarmonyOS notification successfully pushed count, successfully sent to APNs server
	- hmpns_received HarmonyOS notification delivery count, delivered by APNs server to device and successfully displayed. To collect this statistic, refer to [Integration Guide Advanced Features - Notification Display Statistics](/jpush/client/iOS/ios_guide_new#通知展示统计)
	- hmpns_click HarmonyOS notification click count
	- msg_target HarmonyOS custom message target count
	- msg_received HarmonyOS custom message delivery count
	- msg_click HarmonyOS custom message click count, Due to its specificity, iOS custom messages have no click metric statistics, but this field will be returned

## Group Statistics - User Statistics (VIP)

For group applications, provides user-related statistics for a certain time period within the past 1 month: new users, online users, active users.  
Time unit supports: HOUR (hour), DAY (day), MONTH (month).

If you need to activate this interface, please contact: [Sales Service](https://www.jiguang.cn/accounts/business/form)

***Note:*** This interface authentication uses base64(groupkey:group_secret)

The groupkey can be obtained from the created group information. It is used similar to appkey, but when used, it needs to be prefixed with "group-". group_secret corresponds to the Group Master Secret in the group information.

### API Address

GET /group/users

### Request Example

```
curl -v "https://report.jpush.cn/v3/group/users?time_unit=day&start=2020-08-06&duration=2" -u "group-9439ee12e91bd4c895d1b0f5:01bad4e44cecb42b36ea370a"
```

**Request Parameters**

- time_unit Time unit. Has three values:
	- HOUR Hour
	- DAY Day
	- MONTH Month
- start Start time.
	- If unit is hour, start time is hour (including day), format example: 2020-08-11 09
	- If unit is day, start time is date (day), format example: 2020-08-11
	- If unit is month, start time is date (month), format example: 2020-08
- duration Duration.
	- If unit is day, it is the number of days. And so on.
	- Only supports querying user information within 30 days. For time_unit of HOUR, only supports outputting statistics for the current day.

### Response Example

```
< HTTP/2 200 
< server: nginx
< date: Tue, 11 Aug 2020 08:26:53 GMT
< content-type: application/json
{"duration":2,"items":[{"android":{"active":7,"new":5,"online":11},"time":"2020-08-06"},{"android":{"active":6,"new":2,"online":8},"time":"2020-08-07"},{"hmos": {"active": 7,"new": 5,"online": 11},"time": "2020-08-06"}],"start":"2020-08-06","time_unit":"day"}
```

**Response Parameters**

JSON Object

- time_unit Time unit at request time.

- start Start time at request time.

- duration Duration at request time.

- items Obtained statistical data items. Is a JSON Array.
  
	- new New users
  
	- online Online users
  
	- active Active users

## Error Codes

### Error Code Definitions

<div class="table-d" align="center" >
  <table border="1" width = "100%">
    <tr  bgcolor="#D3D3D3" >
      <th >Code</th>
      <th >Description</th>
      <th >Detailed Explanation</th>
    </tr>
    <tr >
      <td>10</td>
      <td>System internal error</td>
      <td>System internal error</a></td>
    </tr>
    <tr >
      <td>2003</td>
      <td>No permission to use this interface</td>
      <td>Must be corrected</td>
    </tr>
    <tr >
      <td>3001</td>
      <td>HTTP Basic authorization failed.</td>
      <td>Please check <a href="/jpush/server/push/server_overview#鉴权方式">Authentication</a>, Appkey and MasterSecret correctness</td>
    </tr>
    <tr >
      <td>3004</td>
      <td>time_unit and start parameter values do not match</td>
      <td>Must be corrected</td>
    </tr>
    <tr >
      <td>3005</td>
      <td>For a single application, only supports querying user information within 60 days; for group applications, only supports querying user information within 30 days.</td>
      <td></td>
    </tr>
    <tr >
      <td>3006</td>
      <td>Parameter error</td>
      <td>Missing start_date field</td>
    </tr>
    <tr >
      <td>3007</td>
      <td>Parameter illegal</td>
      <td>Check if time field format is correct; end time must be later than start time; end time does not support future time.</td>
    </tr>
  </table>
</div>

### Response Example

```
< HTTP/1.1 401 Unauthorized
< Content-Type: application/json
<
{ 
  "error": {
        "code": 3001, 
        "message": "Basic authentication failed"
     }
}
```

Reference documentation: [HTTP-Status-Code](http_status_code)

