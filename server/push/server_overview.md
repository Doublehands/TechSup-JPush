# REST API Overview

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px; ">
<p>Special reminder: It is recommended not to call Rest API directly in the client. JPush private information can easily be exposed to others, and people who obtain Appkey and MasterSecret information may conduct malicious pushes.</p>
<br>
<p>The recommended usage is: place the code that calls JPush Rest API on the developer's application server. The developer's application server provides interfaces for its own client, and the developer's server calls JPush API after receiving requests from the client.</p>
</div>

JPush provides HTTP API that complies with REST specifications for developers to remotely call services provided by JPush.

At the same time, to facilitate developers' use of JPush API, [development packages (SDK) for multiple commonly used programming languages](/jpush/resources#服务器端-sdk-下载) are also provided.

## API Basic Constraints

- APIs are designed to comply with HTTP and REST specifications. For example: query requests use the Get method, submit requests use the Post method. If a request is not the corresponding HTTP method, an error will be returned.
- Unless otherwise specified, the calling parameter values should be encoded as: UTF-8, [URL encoded](http://zh.wikipedia.org/wiki/%E7%99%BE%E5%88%86%E5%8F%B7%E7%BC%96%E7%A0%81).
- API requests have [frequency limits](#api-频率控制).
- API requests have a [blacklist mechanism](#blacklist-黑名单).

## API Resource List

<div class="table-d" align="center" >
        <table border="1" width = "100%">
                <tr  bgcolor="#D3D3D3" >
                        <th>Name</th>
                        <th>Resource</th>
                        <th>Base URL</th>
                        <th>Description</th>
                </tr>
                <tr >
                        <td><a href="./rest_api_v3_push">Push API</a></td>
                        <td>POST /v3/push</td>
                        <td>https://api.jpush.cn</td>
                        <td>Push message API</td>
                </tr>
                <tr >
                        <td><a href="./rest_api_v3_report">Report API</a></td>
                        <td>GET /v3/received</td>
                        <td>https://report.jpush.cn</td>
                        <td>Get statistics data</td>
                </tr>
                <tr >
                        <td><a href="./rest_api_v3_device">Tag and Alias API</a></td>
                        <td>/v3/devices</td>
                        <td>https://device.jpush.cn</td>
                        <td>Operate tag, alias </td>
                </tr>
        </table>
</div>

## Authentication Method

JPush REST API uses [HTTP Basic Authentication](http://zh.wikipedia.org/wiki/HTTP%E5%9F%BA%E6%9C%AC%E8%AE%A4%E8%AF%81) for verification.

The basic approach is to add Authorization to the HTTP Header:

    Authorization: Basic ${base64_auth_string}
That is, the generation algorithm for the above base64_auth_string is: `base64(appKey:masterSecret)`

- The Header name is "Authorization", and the value is base64 converted "username:password" pair (with a colon in the middle).
- In the JPush API scenario, username is appKey, and password is masterSecret. These two can be viewed in the console [Application Settings](https://www.jiguang.cn/console/dev/#/dev/overview/appList).
![](https://img.jiguang.cn/docs/2023/jpush/server/push/assets/16838783432408.jpg)
![](https://img.jiguang.cn/docs/2023/jpush/server/push/assets/16838783753139.jpg)



### Authentication Example

If your appKey is "7d431e42dfa6a6d693ac2d04" and masterSecret is "5e987ac6d2e04d95a9d8f0d1", when calling Push API v3, use the curl command as follows:

```
curl --insecure -X POST -v https://api.jpush.cn/v3/push -H "Content-Type: application/json"
-u "7d431e42dfa6a6d693ac2d04:5e987ac6d2e04d95a9d8f0d1"
-d  '{"platform":"all","audience":"all","notification":{"alert":"Hi,JPush!"}}'
```

The HTTP request sent is:

```
> POST /v3/push HTTP/1.1
> Authorization: Basic N2Q0MzFlNDJkZmE2YTZkNjkzYWMyZDA0OjVlOTg3YWM2ZDJlMDRkOTVhOWQ4ZjBkMQ==
```

## API Frequency Control

JPush API has frequency control on the number of visits. That is, within a certain time window, the number of times the API can be called is limited.

<div style="font-size:13px;background: #E0EFFE;border: 1px solid #ACBFD7;border-radius: 3px;padding: 8px 16px;  padding-bottom: 0;margin-bottom: 0;">
<p>Please note:</p>
	<br>
	<p>API frequency has limits, which does not mean there is control over the number and speed of pushes to end users. Simply put, one API call can be a broadcast, pushing to all users of your application.</p>
</div>

### Frequency Definition

Within a time window, currently defined as: 1 minute. The number of API calls for each AppKey.

Free version API frequencies are as follows:

<div class="table-d" align="center" >
        <table border="1" width = "100%">
                <tr  bgcolor="#D3D3D3" >
                        <th>API Type</th>
                        <th>Frequency (times/minute)</th>
                </tr>
                <tr >
                        <td><a href="./rest_api_v3_push">Push API</a></td>
                        <td>Shared channel</td>
                </tr>
                <tr >
                        <td><a href="./rest_api_v3_report">Report API</a></td>
                        <td>Shared channel</td>
                </tr>
                <tr >
                        <td><a href="./rest_api_v3_device">Tag and Alias API</a></td>
                        <td>Shared channel</td>
                </tr>
        </table>
</div>

Based on business optimization needs, JPush limited the frequency of [「Broadcast Push」](/jpush/server/push/rest_api_v3_push#all) to 10 times per day on 2020/03/10. Exceeding the call limit will return error code 2008. The official website console will be adjusted synchronously with Push API.

Note: This adjustment only limits broadcast (i.e. when Audience is all), and does not affect pushes other than broadcast.

Paid versions have different levels of frequency depending on the scale of end users. If needed, please [contact sales](https://www.jiguang.cn/accounts/business_contact?fromPage=push_doc).

### Get Frequency Information

All HTTP API Response Headers have three frequency control information items:

- X-Rate-Limit-Limit: Number of times the current AppKey can be called within a time window.
- X-Rate-Limit-Remaining: Remaining available times in the current time window.
- X-Rate-Limit-Reset: Remaining seconds until time window reset.

### Exceeding Frequency Limit

When a request encounters a frequency limit, the HTTP return code returned by JPush API is 429, which means: too many requests.
At this time, the returned content contains the following information:

    {
      "error": {
           "code": 2002, 
           "message": "Rate limit exceeded"
       }
    }

### Frequency Optimization Suggestions

- Evenly distribute requests across time windows.
- When making a large number of requests based on alias, avoid invalid aliases.
- If a large number of requests for alias, registrationId have the same content, multiple recipients can be filled in each call. Please refer to the Push API description for details.

## Blacklist

If an application is considered to be maliciously pushing, or its API calls are illegal, its AppKey will be added to the blacklist.
API calls for AppKeys in the blacklist will be directly rejected, and the return code is 403 (request rejected). The return content format is:

    {
      "error": {
           "code": 2003,
           "message": "The appKey is in black list."
       }
    }

If your application is added to the blacklist, please send an email to [support@jiguang.cn](mailto:support@jiguang.cn) for further communication and coordination.

## Reference

- [HTTP Error Code 429 - WikiPedia Definition](http://en.wikipedia.org/wiki/List_of_HTTP_status_codes#4xx_Client_Error)
- [Twitter API Frequency Control Definition](https://developer.twitter.com/en/docs/basics/rate-limiting)
