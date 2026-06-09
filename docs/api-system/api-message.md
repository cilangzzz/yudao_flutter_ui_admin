# 消息管理 API

> 包含邮件、短信、站内信、通知公告的 API 接口

## 邮件管理

### MailAccountApi - 邮箱账号管理

| 方法 | 端点 | HTTP | 说明 |
|------|------|------|------|
| getMailAccountPage | `/system/mail-account/page` | GET | 分页查询邮箱账号 |
| getMailAccount | `/system/mail-account/get` | GET | 查询邮箱账号详情 |
| createMailAccount | `/system/mail-account/create` | POST | 新增邮箱账号 |
| updateMailAccount | `/system/mail-account/update` | PUT | 修改邮箱账号 |
| deleteMailAccount | `/system/mail-account/delete` | DELETE | 删除邮箱账号 |
| deleteMailAccountList | `/system/mail-account/delete-list` | DELETE | 批量删除邮箱账号 |
| getSimpleMailAccountList | `/system/mail-account/simple-list` | GET | 获取精简邮箱账号列表 |

### MailTemplateApi - 邮件模版管理

| 方法 | 端点 | HTTP | 说明 |
|------|------|------|------|
| getMailTemplatePage | `/system/mail-template/page` | GET | 分页查询邮件模版 |
| getMailTemplate | `/system/mail-template/get` | GET | 查询邮件模版详情 |
| createMailTemplate | `/system/mail-template/create` | POST | 新增邮件模版 |
| updateMailTemplate | `/system/mail-template/update` | PUT | 修改邮件模版 |
| deleteMailTemplate | `/system/mail-template/delete` | DELETE | 删除邮件模版 |
| deleteMailTemplateList | `/system/mail-template/delete-list` | DELETE | 批量删除邮件模版 |
| sendMail | `/system/mail-template/send-mail` | POST | 发送邮件 |

#### sendMail - 发送邮件

```dart
Future<ApiResponse<void>> sendMail(MailSendReqVO data)
```

**参数**: `MailSendReqVO`

| 字段 | 类型 | 说明 |
|------|------|------|
| templateId | int | 模版ID |
| mail | String | 收件人邮箱 |
| templateParams | Map<String, dynamic> | 模版参数 |

### MailLogApi - 邮件日志

| 方法 | 端点 | HTTP | 说明 |
|------|------|------|------|
| getMailLogPage | `/system/mail-log/page` | GET | 分页查询邮件日志 |

---

## 短信管理

### SmsChannelApi - 短信渠道管理

| 方法 | 端点 | HTTP | 说明 |
|------|------|------|------|
| getSmsChannelPage | `/system/sms-channel/page` | GET | 分页查询短信渠道 |
| getSmsChannel | `/system/sms-channel/get` | GET | 查询短信渠道详情 |
| createSmsChannel | `/system/sms-channel/create` | POST | 新增短信渠道 |
| updateSmsChannel | `/system/sms-channel/update` | PUT | 修改短信渠道 |
| deleteSmsChannel | `/system/sms-channel/delete` | DELETE | 删除短信渠道 |
| deleteSmsChannelList | `/system/sms-channel/delete-list` | DELETE | 批量删除短信渠道 |
| getSimpleSmsChannelList | `/system/sms-channel/simple-list` | GET | 获取精简短信渠道列表 |

### SmsTemplateApi - 短信模板管理

| 方法 | 端点 | HTTP | 说明 |
|------|------|------|------|
| getSmsTemplatePage | `/system/sms-template/page` | GET | 分页查询短信模板 |
| getSmsTemplate | `/system/sms-template/get` | GET | 查询短信模板详情 |
| createSmsTemplate | `/system/sms-template/create` | POST | 新增短信模板 |
| updateSmsTemplate | `/system/sms-template/update` | PUT | 修改短信模板 |
| deleteSmsTemplate | `/system/sms-template/delete` | DELETE | 删除短信模板 |
| deleteSmsTemplateList | `/system/sms-template/delete-list` | DELETE | 批量删除短信模板 |
| sendSms | `/system/sms-template/send-sms` | POST | 发送短信 |

#### sendSms - 发送短信

```dart
Future<ApiResponse<void>> sendSms(SmsSendReqVO data)
```

**参数**: `SmsSendReqVO`

| 字段 | 类型 | 说明 |
|------|------|------|
| templateId | int | 模版ID |
| mobile | String | 手机号 |
| templateParams | Map<String, dynamic> | 模版参数 |

### SmsLogApi - 短信日志

| 方法 | 端点 | HTTP | 说明 |
|------|------|------|------|
| getSmsLogPage | `/system/sms-log/page` | GET | 分页查询短信日志 |

---

## 站内信管理

### NotifyTemplateApi - 站内信模板管理

| 方法 | 端点 | HTTP | 说明 |
|------|------|------|------|
| getNotifyTemplatePage | `/system/notify-template/page` | GET | 查询站内信模板列表 |
| getNotifyTemplate | `/system/notify-template/get` | GET | 查询站内信模板详情 |
| createNotifyTemplate | `/system/notify-template/create` | POST | 新增站内信模板 |
| updateNotifyTemplate | `/system/notify-template/update` | PUT | 修改站内信模板 |
| deleteNotifyTemplate | `/system/notify-template/delete` | DELETE | 删除站内信模板 |
| deleteNotifyTemplateList | `/system/notify-template/delete-list` | DELETE | 批量删除站内信模板 |
| sendNotify | `/system/notify-template/send-notify` | POST | 发送站内信 |

#### sendNotify - 发送站内信

```dart
Future<ApiResponse<void>> sendNotify(NotifySendReq data)
```

**参数**: `NotifySendReq`

| 字段 | 类型 | 说明 |
|------|------|------|
| templateId | int | 模版ID |
| userIds | List<int> | 用户ID列表 |
| templateParams | Map<String, dynamic> | 模版参数 |

### NotifyMessageApi - 站内信消息管理

| 方法 | 端点 | HTTP | 说明 |
|------|------|------|------|
| getNotifyMessagePage | `/system/notify-message/page` | GET | 查询站内信消息列表 |
| getMyNotifyMessagePage | `/system/notify-message/my-page` | GET | 获得我的站内信分页 |
| updateNotifyMessageRead | `/system/notify-message/update-read` | PUT | 批量标记已读 |
| updateAllNotifyMessageRead | `/system/notify-message/update-all-read` | PUT | 标记所有站内信为已读 |
| getUnreadNotifyMessageList | `/system/notify-message/get-unread-list` | GET | 获取未读站内信列表 |
| getUnreadNotifyMessageCount | `/system/notify-message/get-unread-count` | GET | 获得未读站内信数量 |

---

## 通知公告

### NoticeApi - 通知公告管理

| 方法 | 端点 | HTTP | 说明 |
|------|------|------|------|
| getNoticePage | `/system/notice/page` | GET | 分页查询公告 |
| getNotice | `/system/notice/get` | GET | 查询公告详情 |
| createNotice | `/system/notice/create` | POST | 新增公告 |
| updateNotice | `/system/notice/update` | PUT | 修改公告 |
| deleteNotice | `/system/notice/delete` | DELETE | 删除公告 |
| deleteNoticeList | `/system/notice/delete-list` | DELETE | 批量删除公告 |
| pushNotice | `/system/notice/push` | POST | 推送公告 |

---

## 使用示例

### 发送邮件

```dart
final mailTemplateApi = ref.read(mailTemplateApiProvider);

await mailTemplateApi.sendMail(MailSendReqVO(
  templateId: 1,
  mail: 'user@example.com',
  templateParams: {'name': '张三', 'code': '123456'},
));
```

### 发送短信

```dart
final smsTemplateApi = ref.read(smsTemplateApiProvider);

await smsTemplateApi.sendSms(SmsSendReqVO(
  templateId: 1,
  mobile: '13800138000',
  templateParams: {'code': '123456'},
));
```

### 发送站内信

```dart
final notifyTemplateApi = ref.read(notifyTemplateApiProvider);

await notifyTemplateApi.sendNotify(NotifySendReq(
  templateId: 1,
  userIds: [1, 2, 3],
  templateParams: {'title': '系统通知', 'content': '内容'},
));
```

### 获取未读消息数量

```dart
final notifyMessageApi = ref.read(notifyMessageApiProvider);

final count = await notifyMessageApi.getUnreadNotifyMessageCount();
if (count.isSuccess) {
  print('未读消息: ${count.data} 条');
}
```

### 标记消息已读

```dart
// 标记指定消息已读
await notifyMessageApi.updateNotifyMessageRead([1, 2, 3]);

// 标记所有消息已读
await notifyMessageApi.updateAllNotifyMessageRead();
```

### 推送公告

```dart
final noticeApi = ref.read(noticeApiProvider);

await noticeApi.pushNotice(1); // 公告ID
```
