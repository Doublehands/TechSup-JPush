# iOS SDK Debug Guide

## iOS Debug Mind Map

![jpush_ios](https://img.jiguang.cn/docs/2021/jpush/client/image/JPushiOS.png)

## Confirm Certificate

Please go to "Application Settings-Push Settings-iOS Page" to confirm certificate availability:

![jpush_ios_5](https://img.jiguang.cn/docs/2021/jpush/client/image/ios_tut_cert_ok1.png)

+ If certificate status shows revoked, it means you revoked the certificate, please regenerate a valid certificate and upload.
+ Certificate validity period is 1 year, please update certificate in time before expiration. After updating certificate on official website, it will take effect after 5 minutes.

## Development Environment Testing

Before testing JPush iOS development environment, please ensure 3 consistencies:

+ App is packaged in development environment (Development certificate)
+ Uploaded development certificate and passed verification (now supports uploading production certificate and checking "Use production certificate for development environment", so no need to upload development certificate)

## Production Environment Testing

Before testing JPush iOS production environment, please ensure 3 consistencies:

+ App is ad-hoc packaged or App Store version (Production certificate), cannot use Xcode to run directly.
+ Uploaded production certificate and passed verification

## Other Possible Issues

### Message Reception Not Stable Enough

JPush iOS is a supplement to native official APNs push, an encapsulation of it, to help developers use APNs more easily.

Since APNs itself does not promise guaranteed message delivery, client network connectivity with server has a great impact on whether APNs receives messages in time.
