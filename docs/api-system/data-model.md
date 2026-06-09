# 数据模型

> API System 模块核心数据模型定义

## 用户权限模型

### User - 用户

```dart
class User {
  final int id;
  final String username;
  final String nickname;
  final String? avatar;
  final String? email;
  final String? mobile;
  final int? deptId;
  final List<int>? postIds;
  final List<int>? roleIds;
  final int status;
  final DateTime? createTime;
}
```

### SimpleUser - 精简用户

```dart
class SimpleUser {
  final int id;
  final String username;
  final String nickname;
}
```

### Role - 角色

```dart
class Role {
  final int id;
  final String name;
  final String code;
  final int sort;
  final int dataScope;
  final int status;
  final DateTime? createTime;
}
```

### Menu - 菜单

```dart
class Menu {
  final int id;
  final String name;
  final String? permission;
  final int type;
  final int sort;
  final int? parentId;
  final String? path;
  final String? icon;
  final String? component;
  final int status;
  final bool visible;
  final bool keepAlive;
  final List<Menu>? children;
}
```

### Dept - 部门

```dart
class Dept {
  final int id;
  final String name;
  final int? parentId;
  final int sort;
  final String? leader;
  final String? phone;
  final String? email;
  final int status;
  final List<Dept>? children;
}
```

### Post - 岗位

```dart
class Post {
  final int id;
  final String name;
  final String code;
  final int sort;
  final int status;
}
```

## 字典模型

### DictType - 字典类型

```dart
class DictType {
  final int id;
  final String name;
  final String type;
  final int status;
  final String? remark;
}
```

### DictData - 字典数据

```dart
class DictData {
  final int id;
  final int sort;
  final String label;
  final String value;
  final String dictType;
  final int status;
  final String? colorType;
  final String? cssClass;
  final String? remark;
}
```

### Area - 地区

```dart
class Area {
  final int id;
  final String name;
  final int? parentId;
  final List<Area>? children;
}
```

## 租户模型

### Tenant - 租户

```dart
class Tenant {
  final int id;
  final String name;
  final String? contactName;
  final String? contactMobile;
  final int? packageId;
  final String? username;
  final int? accountCount;
  final DateTime? expireTime;
  final int status;
  final String? website;
}
```

### TenantPackage - 租户套餐

```dart
class TenantPackage {
  final int id;
  final String name;
  final int status;
  final List<int> menuIds;
  final String? remark;
}
```

## 消息模型

### MailAccount - 邮箱账号

```dart
class MailAccount {
  final int id;
  final String mail;
  final String username;
  final String password;
  final String host;
  final int port;
  final int sslEnable;
}
```

### MailTemplate - 邮件模版

```dart
class MailTemplate {
  final int id;
  final String name;
  final String code;
  final int accountId;
  final String nickname;
  final String title;
  final String content;
  final int status;
}
```

### MailSendReqVO - 发送邮件请求

```dart
class MailSendReqVO {
  final int templateId;
  final String mail;
  final Map<String, dynamic> templateParams;
}
```

### SmsChannel - 短信渠道

```dart
class SmsChannel {
  final int id;
  final String signature;
  final int code;
  final String apiKey;
  final String apiSecret;
  final int status;
}
```

### SmsTemplate - 短信模板

```dart
class SmsTemplate {
  final int id;
  final String name;
  final int channelId;
  final String code;
  final String content;
  final int status;
}
```

### NotifyTemplate - 站内信模板

```dart
class NotifyTemplate {
  final int id;
  final String name;
  final String code;
  final String nickname;
  final String title;
  final String content;
  final int type;
  final int status;
}
```

### NotifyMessage - 站内信消息

```dart
class NotifyMessage {
  final int id;
  final int userId;
  final int templateId;
  final String title;
  final String content;
  final int readStatus;
  final DateTime readTime;
  final DateTime createTime;
}
```

### Notice - 通知公告

```dart
class Notice {
  final int id;
  final String title;
  final String content;
  final int type;
  final int status;
  final DateTime? createTime;
}
```

## OAuth2 模型

### OAuth2Client - OAuth2 客户端

```dart
class OAuth2Client {
  final int id;
  final String clientId;
  final String secret;
  final String name;
  final String? logo;
  final List<String> authorizedGrantTypes;
  final List<String> scopes;
  final List<String> autoApproveScopes;
  final List<String> redirectUris;
  final int accessTokenValiditySeconds;
  final int refreshTokenValiditySeconds;
}
```

### OAuth2Token - OAuth2 令牌

```dart
class OAuth2Token {
  final int id;
  final String accessToken;
  final String refreshToken;
  final int userId;
  final String clientId;
  final DateTime expiresTime;
  final DateTime createTime;
}
```

### OAuth2AuthorizeInfo - 授权信息

```dart
class OAuth2AuthorizeInfo {
  final String clientId;
  final String clientName;
  final String? logo;
  final bool autoApprove;
  final List<OAuth2Scope> scopes;
}
```

### SocialClient - 社交客户端

```dart
class SocialClient {
  final int id;
  final String name;
  final int socialType;
  final String clientId;
  final String clientSecret;
  final String? agentId;
  final int status;
}
```

### SocialUser - 社交用户

```dart
class SocialUser {
  final int id;
  final int type;
  final String openid;
  final String nickname;
  final String? avatar;
  final int? userId;
}
```

## 日志模型

### LoginLog - 登录日志

```dart
class LoginLog {
  final int id;
  final int logType;
  final String traceId;
  final String username;
  final int result;
  final String ip;
  final String userAgent;
  final DateTime createTime;
}
```

### OperateLog - 操作日志

```dart
class OperateLog {
  final int id;
  final String traceId;
  final int userId;
  final String module;
  final String name;
  final int type;
  final String content;
  final String requestMethod;
  final String requestUrl;
  final String requestParams;
  final String responseBody;
  final int status;
  final String ip;
  final String userAgent;
  final int duration;
  final DateTime createTime;
}
```

## 通用模型

### ApiResponse - API 响应

```dart
class ApiResponse<T> {
  final int code;
  final String msg;
  final T? data;

  bool get isSuccess => code == 0;
}
```

### PageResult - 分页结果

```dart
class PageResult<T> {
  final List<T> list;
  final int total;

  int get pageNo => list.length;
}
```

### PageParam - 分页参数

```dart
class PageParam {
  final int pageNo;
  final int pageSize;

  Map<String, dynamic> toJson() => {
    'pageNo': pageNo,
    'pageSize': pageSize,
  };
}
```

## 权限请求模型

### AssignRoleMenuReq - 分配角色菜单

```dart
class AssignRoleMenuReq {
  final int roleId;
  final List<int> menuIds;
}
```

### AssignRoleDataScopeReq - 分配角色数据权限

```dart
class AssignRoleDataScopeReq {
  final int roleId;
  final int dataScope;
  final List<int> dataScopeDeptIds;
}
```

### AssignUserRoleReq - 分配用户角色

```dart
class AssignUserRoleReq {
  final int userId;
  final List<int> roleIds;
}
```

### SocialUserBindReq - 社交绑定请求

```dart
class SocialUserBindReq {
  final int type;
  final String redirectUri;
  final String state;
}
```

### SocialUserUnbindReq - 社交解绑请求

```dart
class SocialUserUnbindReq {
  final int type;
}
```

### NotifySendReq - 发送站内信请求

```dart
class NotifySendReq {
  final int templateId;
  final List<int> userIds;
  final Map<String, dynamic> templateParams;
}
```

### SmsSendReqVO - 发送短信请求

```dart
class SmsSendReqVO {
  final int templateId;
  final String mobile;
  final Map<String, dynamic> templateParams;
}
```
