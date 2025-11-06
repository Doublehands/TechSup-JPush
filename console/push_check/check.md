# Audit Records
## Prerequisites
On【Push Settings】-【Security Management】page, push audit function has been enabled.
## Audit Records Description
Audit personnel enter【Message Push】-【Push Audit】-【Audit Records】page, can view audit records of all statuses.
> Pending Audit Quantity: Represents total quantity of messages in "Pending Audit" status. Can judge whether there are messages not audited based on this quantity.

- Pending Audit: Pushes that need to be audited.
- Audit Passed: Pushes determined to meet delivery conditions.
- Audit Failed: Pushes determined to not meet delivery conditions.
- Revoked: Pushes already revoked by creator.
- Expired: Pushes that have passed scheduled sending time.

![](https://img.jiguang.cn/docs/2023/jpush/console/push_check/assets/16432783391417.jpg)

### Audit Passed
In pending audit list, select pushes that meet delivery conditions, click "Audit Passed", this push will be delivered normally. ![](https://img.jiguang.cn/docs/2023/jpush/console/push_check/assets/16432783473590.jpg)

### Audit Failed
In pending audit list, select pushes that do not meet delivery conditions, click "Audit Failed", and fill in reason, this push will not be delivered.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/push_check/assets/16432783560563.jpg)
<br />![](https://img.jiguang.cn/docs/2023/jpush/console/push_check/assets/16432783633832.jpg)
<br />Switch to "Audit Failed" list, click push record to view audit result.<br />![](https://img.jiguang.cn/docs/2023/jpush/console/push_check/assets/16432783716371.jpg)
