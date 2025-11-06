# How to Use Alias and Tags
## Alias and Tags
Alias: Can be approximately considered as a nickname in a user account. Using alias push means sending messages to a specific user.
<br />Tags: Similar to tagging articles in a blog, i.e., categorizing a resource. Using tag push means sending messages to a specific group of people.
## Why Use Alias and Tags
When pushing messages, you need to specify the push target: everyone, a specific person, or a specific group.
<br />Everyone means "broadcasting to all" for a specific application. Both console and API support broadcasting messages to specified AppKeys.
<br />To target a specific person or a specific group is relatively complex. This is because for JPush, a person is identified by a Registration ID, which has no relationship or meaning to the developer's App.
<br />To push messages to a meaningful specific user in the developer's App, you need to: bind JPush registered users with the developer's App users.
<br />There are two basic approaches to this binding:

- Save the binding relationship to JPush server
- Save the binding relationship to the developer's application server

The former is what we discuss here: the Alias and Tags functionality. This mechanism is simple and easy to use, suitable for most developers.
<br />The latter is another set of Registration ID mechanisms provided by JPush. This mechanism requires developers to have an application server to maintain the binding relationship, and is not suitable for ordinary developers. Android SDK has supported this since version 1.6.0.
## Usage
The alias and tags mechanism works as follows:

- The client developer App calls the setAlias or setTags API to set the relationship between registered users and App users.
- JPush SDK saves this relationship to JPush Server.
- When pushing messages on the server side, specify pushing to previously set aliases or tags.

### Client Settings
For Alias and Tags interfaces supported by SDK, please refer to the respective documentation: [Alias and Tags API (Android)](/jpush/client/Android/android_api#别名与标签-api), [Tags and Alias API (iOS)](/jpush/client/iOS/ios_api#标签与别名-api（ios）). Some interfaces are as follows:
#### Set Alias
> This interface uses overwrite logic, not append logic. Calling this interface will overwrite previously set aliases.

Android interface:

```
public static void setAlias(Context context, int sequence, String alias);
```

iOS interface:

```
+ (void)setAlias:(NSString *)alias
  completion:(JPUSHAliasOperationCompletion)completion
         seq:(NSInteger)seq;
```

#### Set Tags
> This interface uses overwrite logic, not append logic. Calling this interface will overwrite all previously set tags.

Android interface:

```
public static void setTags(Context context, int sequence,Set<String> tags);
```

iOS interface:

```
+ (void)setTags:(NSSet<NSString *> *)tags
 completion:(JPUSHTagsOperationCompletion)completion
        seq:(NSInteger)seq;
```

#### Notes

-  The old tag and alias setting interfaces provided since version 1.5.0 are no longer maintained. Developers are recommended to use the new tag and alias interfaces provided since version 3.0.7, which support adding, deleting, modifying, and querying aliases and tags.
   - Setting directly after init has a high probability of failure, and may return 6022, 6002, etc. in the callback. During testing, you can add a delay of 7-8 seconds. In actual business, this is usually used with user registration, and the delay is generally sufficient.
   - If 6002 (timeout) or 6014 (service busy) is returned in the callback result, retrying is recommended. For specific error code definitions, please refer to [Error Code Definition](/jpush/client/Android/android_code).
-  **JPush imposed limits on the upper limit of "Alias Settings" on 2020/03/10, allowing a maximum of 10 devices to be bound. For higher limits, please [**contact sales**](https://www.jiguang.cn/accounts/business_contact?fromPage=push). For details, please read the [**announcement**](https://community.jiguang.cn/notice/197).**
   - JPush Android v3.5.8 and above, JPush iOS v3.3.2 and above will return error code: 6027.
   - JPush Android below v3.5.8, JPush iOS below v3.3.2 will return error code: 6017.
- When pushing to aliases or tags on the console or via API call, an error may occur: displaying "1011" error code or prompting "No push target meets the conditions". This error indicates that there is no user binding relationship on JPush Server for the alias or tag you are pushing to, so there is no push target. At this time, developers should check and confirm whether the developer App has correctly called the alias and tags API, and whether the JPush SDK temporarily failed to save successfully due to poor network conditions during the call.

### Query Binding Status
#### Console Query
Query Alias: Go to [JPush] - [Alias Management] page, select "Alias/Registration ID", select the corresponding alias and click "Details" to see if the current Registration ID has bound this alias.
<br />Query Tag: Go to [JPush] - [Tag Management] page, select "Tag/Registration ID", select the corresponding tag and click "Details" to see if the current Registration ID has bound this tag.
> Registration ID acquisition method: [Android](/jpush/client/Android/android_api#获取-registrationid-api), [iOS](https://docs.jiguang.cn/jpush/client/iOS/ios_api/#registrationid).

![](https://img.jiguang.cn/docs/2023/jpush/practice/assets/16512158666795.jpg)
![](https://img.jiguang.cn/docs/2023/jpush/practice/assets/16512159171011.jpg)

#### Rest API Query
Call address: `https://device.jpush.cn`<br />This interface can get all properties of the current device, including tags, alias, and mobile phone number. For details, refer to [Query Device Alias and Tags](/jpush/server/push/rest_api_v3_device#查询设备的别名与标签).<br />**Request Header**

```
GET /v3/devices/{registration_id}
  Authorization: Basic (base64 auth string)
  Accept: application/json
```

**Response Data**

```
{
    "tags": [
        "1122"
    ],
    "alias": "112233",
    "mobile": "13333333333"
}
```

### Push Using Alias/Tags
#### Console Push
Alias Push: Select "Device Alias" in Target Audience, add alias and press Enter to finish.
<br />![](https://img.jiguang.cn/docs/2023/jpush/practice/assets/16512175038510.jpg)<br />Tag Push: Select "Device Tag" in Target Audience, select tag rules and add tags, press Enter to finish.
<br />![](https://img.jiguang.cn/docs/2023/jpush/practice/assets/16512159966495.jpg)

#### Rest API Push
When [API Push](/jpush/server/push/rest_api_v3_push), fill in tags/aliases in the push target audience field for delivery. Detailed parameter descriptions are as follows:

| Key | Type | Meaning | Description | Remarks |
| --- | --- | --- | --- | --- |
| tag | JSON Array | Tag OR | Array. Multiple tags have an OR relationship, i.e., union. | <li>Use tags for large-scale device property and user property segmentation. This is a VIP user feature.<li>Maximum 20 per push.<li>Valid tag composition: letters (case-sensitive), numbers, underscores, Chinese characters, special characters @!#$&*+=.\|￥.<li>Limit: Each tag length is limited to 40 bytes. (Length determination should use UTF-8 encoding)<br /> |
| tag_and | JSON Array | Tag AND | Array. Multiple tags have an AND relationship, i.e., intersection. | <li>This is a VIP user feature. Note the distinction from tag.<li>Maximum 20 per push.<br /> |
| tag_not | JSON Array | Tag NOT | Array. For multiple tags, first take the union of multiple tags, then take the complement of this result. | <li>This is a VIP user feature.<li>Maximum 20 per push.<br /> |
| alias | JSON Array | Alias | Array. Multiple aliases have an OR relationship, i.e., union. | <li>Use alias to identify a user. One device can only bind one alias, but multiple devices can bind the same alias.<li>Maximum 1000 per push.<li>Valid alias composition: letters (case-sensitive), numbers, underscores, Chinese characters, special characters @!#$&*+=.\|￥.<li>Limit: Each alias length is limited to 40 bytes. (Length determination should use UTF-8 encoding)<br /> |

- Push to multiple tags (satisfied by being in any one tag range): in Shenzhen, Guangzhou, or Beijing

```
{
    "audience" : {"tag" : [ "深圳", "广州", "北京"]
    }
}
```

- Push to multiple tags (need to be in multiple tag ranges simultaneously): in Shenzhen and is "female"

```
{
    "audience" : {"tag_and" : [ "深圳", "女"]
    }
}
```

- Push to multiple aliases:

```
{
    "audience" : {"alias" : [ "4314", "892", "4531"]
    }
}
```
 
## Advanced Scenarios
### Dynamic Tags
The API for setting tags provided by JPush is on the client side. How can developers dynamically set groups on their own server side? For example, in an enterprise OA system, department personnel groups often need to be changed. Here is the general approach:

- Design a custom message format (business protocol). After the App parses it, it can call the JPush SDK setTags API to reset tags (groups). Starting from version 3.0.7, adding, deleting, modifying, and querying tags are supported, making it easier to update tags. 
   - For example: {"action":"resetTags", "newTags":["dep_level_1":"Company A", "dep_level_2":"Technology Department", "dep_level_3":"Android Development Group", "address":"Shenzhen", "lang":"zh"]}
- When you need to dynamically set groups, push this custom message to the specified users.
   - Use the alias mechanism to push to specified users.
- The client App calls JPush SDK API to set new tags.

## Exception Handling for Alias and Tag Settings
Due to unstable network connections, there is a certain probability that JPush SDK alias and tag settings will fail.
<br />If App developers handle setting failures reasonably, occasional failures have limited impact on normal JPush usage.
<br />The following uses Android SDK as an example. For more details, please refer to the example.<br />Basic approach:

- When setting is successful, write status to SharePreference, and no need to set again in the future.
- When encountering 6002 timeout, retry with a slight delay.

```
// This is code from the alias setting Activity in JPush Example. For more detailed examples, please refer to JPush Example. Generally, the setting entry point in an App can be called anywhere convenient.
private void handleAction(int sequence,TagAliasBean tagAliasBean) {
    if(tagAliasBean == null){
		Log.w(TAG,"tagAliasBean was null");
		return;
	}
	if(tagAliasBean.isAliasAction){
		switch (tagAliasBean.action){
			case ACTION_GET:
				JPushInterface.getAlias(getApplicationContext(),sequence);
				break;
			case ACTION_DELETE:
				JPushInterface.deleteAlias(getApplicationContext(),sequence);
				break;
			case ACTION_SET:
				JPushInterface.setAlias(getApplicationContext(),sequence,tagAliasBean.alias);
				break;
			default:
				Log.w(TAG,"unsupport alias action type");
				return;
		}
	}else {
	//tag operation
	}
}
```
