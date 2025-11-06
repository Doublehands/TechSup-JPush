# Privacy Compliance Issue Handling
## Main Handling Approach
- 1. Update SDK to [latest version](/jpush/jpush_changelog/updates_Android).
- 2. Include [JiGuang Privacy Policy](/jpush/practice/compliance#privacy-policy) in privacy terms.
- 3. Add compliance authorization related interface calls, interface details refer to [Privacy Policy and Compliance Guidance](https://docs.jiguang.cn/jpush/client/jghgzy_a_i_h).<br/>

- Call requirements before enabling push service function
  - Before user agrees to privacy terms:
    - If user has not agreed to privacy terms yet, must call JCollectionAuth.setAuth(context, false) to inform SDK not to enable push service function.
    - (**JCore 5.0.4 and above versions no longer require mandatory call of setAuth(context, false), but still need to ensure no SDK interface is called before user agrees.**)
    - Do not call any interface of JiGuang SDK. Including JPushInterface, JCoreInterface, JCollectionAuth class and vendor related interfaces, for example: JPluginPlatformInterface. And for Huawei cannot configure `<meta-data android:name="push_kit_auto_init_enabled" android:value="true"/>`.
  - After user agrees to privacy terms:
    - If user has agreed to privacy terms, or user triggered agree operation, must call JCollectionAuth.setAuth(context, true) to enable push service function.
    - If setAuth(context, false) was not called (for example, in JCore 5.0.4 and later versions without explicitly setting false), no need to additionally call setAuth(context, true), SDK will automatically handle authorization status.

Code example as follows:
```java

// Adjustment point 1: Add setAuth call before calling code to enable push service function
boolean isPrivacyReady; // app assigns value based on whether privacy authorization pop-up has been obtained
if(!isPrivacyReady){
	// Versions before JCore 5.0.4 need to explicitly set false
    if (JCoreInterface.getJCoreSDKVersionInt() < 504) { // Version 5.0.4 corresponds to number 504
        JCollectionAuth.setAuth(context, false);
    }
    // All versions should not initialize SDK when not authorized
    return;
}
JPushInterface.init();
  

// Adjustment point 2: Called after App user agrees to privacy policy authorization, and developer determines to enable push service
// JCore 5.0.4+ automatically handles authorization status, no need to explicitly set true
JCollectionAuth.setAuth(context, true);

```

## Privacy Policy

### JiGuang SDK Privacy Policy
After developers integrate JiGuang Push SDK in App, normal operation of JiGuang Push SDK will collect necessary end-user information for information push. Please developers according to actual situation of integrating JiGuang Push SDK, disclose in your App's privacy policy JiGuang Push SDK name, company name, types and purposes of personal information processing, collection methods, privacy policy link and other content. **Suggestion: Confirm the JiGuang Push SDK version and function modules you access, determine data content interacting with JiGuang Push SDK from privacy policy and compliance guidance; in your App's privacy policy, disclose JiGuang Push SDK related information to the public in text or list format.**<br/>
Disclosure content see details: [JiGuang Push SDK Privacy Policy Disclosure Requirements and Examples](https://docs.jiguang.cn/jpush/client/jghgzy_a_i_h#sdk%E9%9A%90%E7%A7%81%E6%94%BF%E7%AD%96%E6%8A%AB%E9%9C%B2%E8%A6%81%E6%B1%82%E4%B8%8E%E7%A4%BA%E4%BE%8B)


### Third-party SDK Privacy Policy
If vendor channels are also integrated through JiGuang Push SDK (Android version), please add vendor channel privacy policy explanation in "Privacy Policy".<br/>
Disclosure content see details: [Third-party Privacy Policy Disclosure Reference](https://docs.jiguang.cn/jpush/client/jghgzy_a_i_h#%E7%AC%AC%E4%B8%89%E6%96%B9%E9%9A%90%E7%A7%81%E6%94%BF%E7%AD%96%E6%8A%AB%E9%9C%B2%E5%8F%82%E8%80%83)


## Common MIIT Issue Handling


| MIIT Notification Issue Type | MIIT Notification Issue Type Detailed Description | JiGuang Recommendation |
| --- | --- | --- |
| Illegal Collection of Personal Information | Exists behavior of reading device mac address without user consent, and privacy policy does not clearly indicate mac address, software installation list and IMEI collection usage rules | 1. Need to check whether privacy policy completely discloses relevant personal information types collected, purposes and other information. <br /><br />2. Need to check whether started calling interfaces and collecting personal information before user agrees to privacy policy. <br /><br />**3. One-click login essentially is mobile number login, requires obtaining IMEI, IMSI information; is behavior after user authorization and does not affect privacy compliance**. |
| - | Registration login link defaults to checking agree to privacy policy | Change to user actively clicking form to "agree" to privacy policy |
| - | APP does not provide rejection button at agree to privacy policy link | Add "rejection" or "disagree" option at agree to privacy policy link |
| Exceeding Scope Collection of Personal Information | Without informing user and without user consent, exists behavior of reading location information once every 1 hour when running in background, not necessary for service and no reasonable application scenario, exceeds direct or associated scope with stated purpose when collecting personal information | 1. Clarify purpose of collecting personal information in privacy policy, reflect that collected personal information is for providing service. <br /><br />2. If no reasonable usage scenario, then suggest according to MIIT requirements, close related ports, stop collecting personal information beyond reasonable scope. |
| Illegal Use of Personal Information | APP without informing user and without user consent, exists behavior of sending "IMEI, IMSI, device MAC address" personal information to third-party SDK| Details refer to [Main Handling Approach](/jpush/practice/compliance#main-handling-approach)|
| APP Frequent Auto-start and Associated Start | APP without informing user, without user consent, and without reasonable usage scenario, exists frequent auto-start and associated start behavior | 1. Clarify reasonable scenarios for auto-start and associated start in privacy policy (To improve message delivery rate and timely remind you of messages, we will enable associated start function for you by default to maintain application activity. If you don't want to enable this function, we recommend you manually turn it off, general close path: Settings - Application - Application startup management - Select application "Sohu Video" - Turn off associated start function)<br />2. Close related startup ports |
| Forced, Frequent, Excessive Permission Request | APP when first launched, requests storage permission, after user refuses authorization, application falls into pop-up loop, unable to use normally | Remove permission request at first launch, only request related permissions when using features |
| - | Click APP "My", no corresponding product or service found for permission used | Don't request related permissions unrelated to providing service. If indeed necessary for providing service, suggest explaining in detail in privacy policy |
| Force User to Use Targeted Push Function | Indicates targeted push function exists, but no option found to exit or close personalized display mode, such as refusing to receive targeted push messages, or mechanism to stop, exit, close corresponding function | Set corresponding close option for end users in APP interface |


