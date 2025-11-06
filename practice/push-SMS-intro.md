# How to Implement SMS Supplementary Service
<style>
img[alt=jpush_ios_v] { width: 500px; }
img[alt=jpush_android_so] { width: 800px; }
</style>
<br/>
<br/>
Provides a push supplementary service for developers to reach users who have not received push messages within a certain period (possibly due to offline status, background restrictions, message delays, etc.) through SMS channels. For businesses with strong delivery requirements, prioritizing push can reduce SMS costs to a certain extent while ensuring final message delivery.

## Advantages
JPush SMS service has the following advantages:

+ Dedicated Channel: Enjoy independent channels with high-speed stability.
+ Tri-Network Integration: Currently supports China Mobile, China Unicom, and China Telecom users, with timely and accurate SMS delivery. (International phone numbers are not currently supported)
+ Ultra-fast and Stable: Powered by JPush's thousand-server infrastructure, with broad coverage to maximize SMS push efficiency.
+ Cost-effective: Low SMS sending costs.
+ Flexibility: Templates and modes can be customized as needed.


## Data Metrics
Delivery Speed: In cooperation with operators, delivery speed is 200 messages/second.
Delivery Time: Controlled by operators, typically delivered within a few seconds under normal circumstances.
SMS Content: Content must comply with national regulations. Normal marketing information can be sent, and mobile users can choose whether to receive it.


## Recharge and Activation
SMS pricing varies based on monthly consumption volume. For detailed price lists, please consult sales.
If you want to activate SMS service, please provide relevant registration information to sales and pre-deposit funds into your JPush account to activate.
[Contact Sales to Activate Service](https://www.jiguang.cn/accounts/business_contact?fromPage=push_doc)


## Usage Guide
Currently, only API-based service is provided. The original App push functionality remains unchanged; only SMS interface is added.

Reference documentation: [Server Side - sms_message](/jpush/server/push/rest_api_v3_push#sms_message：短信)




