# pages-system 数据模型文档

## 核心模型

### User (用户)

```dart
class User {
  final int? id;
  final String username;        // 用户名 (必填)
  final String nickname;        // 昵称 (必填)
  final int? deptId;           // 部门ID
  final String? deptName;      // 部门名称
  final List<int>? postIds;    // 岗位ID列表
  final String? email;         // 邮箱
  final String? mobile;        // 手机号
  final int? sex;              // 性别 (0女 1男 2未知)
  final String? avatar;        // 头像URL
  final String? loginIp;       // 登录IP
  final DateTime? loginDate;   // 登录时间
  final int? status;           // 状态 (0启用 1禁用)
  final String? remark;        // 备注
  final DateTime? createTime;  // 创建时间
}
```

**关联模型**:
- `SimpleUser`: 精简用户信息 (id, username, nickname)
- `UserPageParam`: 查询参数
- `UserExportParam`: 导出参数

### Role (角色)

```dart
class Role {
  final int? id;
  final String name;           // 角色名称 (必填)
  final String code;           // 角色标识 (必填)
  final int? sort;             // 排序
  final int? status;           // 状态 (0启用 1禁用)
  final int? type;             // 类型
  final int? dataScope;        // 数据权限范围
  final List<int>? dataScopeDeptIds; // 数据权限部门ID
  final DateTime? createTime;  // 创建时间
}
```

**数据权限类型** (`dataScope`):
- `1`: 全部数据权限
- `2`: 自定数据权限
- `3`: 本部门数据权限
- `4`: 本部门及以下数据权限
- `5`: 仅本人数据权限

**关联模型**:
- `SimpleRole`: 精简角色信息
- `RolePageParam`: 查询参数

### Menu (菜单)

```dart
class Menu {
  final int? id;
  final String name;           // 菜单名称 (必填)
  final String? permission;    // 权限标识
  final int? type;             // 类型 (1目录 2菜单 3按钮)
  final int? sort;             // 排序
  final int? parentId;         // 父菜单ID
  final String? path;          // 路由路径
  final String? icon;          // 图标
  final String? component;     // 组件路径
  final String? componentName; // 组件名称
  final int? status;           // 状态 (0启用 1禁用)
  final bool? visible;         // 是否可见
  final bool? keepAlive;       // 是否缓存
  final bool? alwaysShow;      // 是否总是显示
  final DateTime? createTime;  // 创建时间
  final List<Menu>? children;  // 子菜单
}
```

**菜单类型** (`type`):
- `1`: 目录 - 包含子菜单的容器
- `2`: 菜单 - 实际页面
- `3`: 按钮 - 操作权限

**关联模型**:
- `SimpleMenu`: 精简菜单信息 (树形结构)

### Dept (部门)

```dart
class Dept {
  final int? id;
  final String name;           // 部门名称 (必填)
  final int? parentId;         // 父部门ID
  final int? status;           // 状态 (0启用 1禁用)
  final int? sort;             // 排序
  final int? leaderUserId;     // 负责人ID
  final String? phone;         // 电话
  final String? email;         // 邮箱
  final DateTime? createTime;  // 创建时间
  final List<Dept>? children;  // 子部门
}
```

**关联模型**:
- `SimpleDept`: 精简部门信息 (树形结构)

### Post (岗位)

```dart
class Post {
  final int? id;
  final String name;           // 岗位名称 (必填)
  final String code;           // 岗位编码 (必填)
  final int? sort;             // 排序
  final int? status;           // 状态 (0正常 1停用)
  final String? remark;        // 备注
  final DateTime? createTime;  // 创建时间
}
```

## 字典模型

### DictType (字典类型)

```dart
class DictType {
  final int? id;
  final String name;           // 字典名称 (必填)
  final String type;           // 字典类型 (必填)
  final int? status;           // 状态 (0正常 1停用)
  final String? remark;        // 备注
  final DateTime? createTime;  // 创建时间
}
```

### DictData (字典数据)

```dart
class DictData {
  final int? id;
  final String dictType;       // 字典类型 (必填)
  final String label;          // 字典标签 (必填)
  final String value;          // 字典值 (必填)
  final int? sort;             // 排序
  final int? status;           // 状态 (0正常 1停用)
  final String? colorType;     // 颜色类型
  final String? cssClass;      // CSS样式
  final String? remark;        // 备注
  final DateTime? createTime;  // 创建时间
}
```

## 租户模型

### Tenant (租户)

```dart
class Tenant {
  final int? id;
  final String name;           // 租户名称 (必填)
  final int? packageId;        // 租户套餐ID
  final String? contactName;   // 联系人
  final String? contactMobile; // 联系手机
  final int? accountCount;     // 账号额度
  final String? expireTime;    // 过期时间
  final List<String>? websites; // 绑定域名
  final int? status;           // 状态 (0开启 1禁用)
  final DateTime? createTime;  // 创建时间
}
```

### TenantPackage (租户套餐)

```dart
class TenantPackage {
  final int? id;
  final String name;           // 套餐名称
  final int? status;           // 状态
  final List<int>? menuIds;    // 菜单ID列表
  final DateTime? createTime;  // 创建时间
}
```

## 日志模型

### LoginLog (登录日志)

```dart
class LoginLog {
  final int? id;
  final int? logType;          // 日志类型 (1登录 2登出)
  final String? username;      // 用户名
  final String? userIp;        // 登录IP
  final String? userAgent;     // 浏览器信息
  final int? result;           // 登录结果 (0成功 1失败)
  final String? createTime;    // 登录时间
}
```

### OperateLog (操作日志)

```dart
class OperateLog {
  final int? id;
  final String? traceId;       // 链路ID
  final int? userId;           // 用户ID
  final int? userType;         // 用户类型 (1管理员 2会员)
  final String? userName;      // 用户名
  final String? userIp;        // 用户IP
  final String? userAgent;     // 浏览器信息
  final String? type;          // 操作模块
  final String? subType;       // 操作名称
  final String? action;        // 操作内容
  final String? extra;         // 扩展信息
  final String? requestMethod; // 请求方法
  final String? requestUrl;    // 请求URL
  final int? bizId;            // 业务ID
  final String? createTime;    // 操作时间
}
```

## 消息模型

### Notice (公告)

```dart
class Notice {
  final int? id;
  final String title;          // 公告标题
  final int type;              // 类型 (1通知 2公告)
  final String? content;       // 公告内容
  final int? status;           // 状态 (0启用 1禁用)
  final String? creator;       // 创建者
  final String? remark;        // 备注
  final String? createTime;    // 创建时间
}
```

### MailAccount (邮箱账号)

```dart
class MailAccount {
  final int? id;
  final String? mail;          // 邮箱
  final String? username;      // 用户名
  final String? password;      // 密码
  final String? host;          // SMTP服务器
  final int? port;             // 端口
  final int? sslEnable;        // 是否SSL
  final int? starttlsEnable;   // 是否STARTTLS
}
```

### SmsChannel (短信渠道)

```dart
class SmsChannel {
  final int? id;
  final String? signature;     // 短信签名
  final String? code;          // 渠道编码
  final int? status;           // 状态
  final String? remark;        // 备注
  final String? apiKey;        // API密钥
  final String? apiSecret;     // API密钥
}
```

### NotifyTemplate (站内信模板)

```dart
class NotifyTemplate {
  final int? id;
  final String? name;          // 模板名称
  final String? code;          // 模板编码
  final String? nickname;      // 发送人名称
  final int? type;             // 类型 (1站内信 2邮件 3短信)
  final String? content;       // 模板内容
  final int? status;           // 状态
}
```

## OAuth2 模型

### OAuth2Client (OAuth2客户端)

```dart
class OAuth2Client {
  final int? id;
  final String? clientId;      // 客户端ID
  final String? clientSecret;  // 客户端密钥
  final String? name;          // 客户端名称
  final String? logo;          // 客户端图标
  final int? status;           // 状态
  final List<String>? authorizedGrantTypes; // 授权类型
  final List<String>? scopes;  // 权限范围
}
```

### OAuth2Token (OAuth2令牌)

```dart
class OAuth2Token {
  final int? id;
  final int? accessToken;      // 访问令牌
  final String? refreshToken;  // 刷新令牌
  final int? userId;           // 用户ID
  final String? userName;      // 用户名
  final String? clientId;      // 客户端ID
  final DateTime? createTime;  // 创建时间
  final DateTime? expiresTime; // 过期时间
}
```

## 社交模型

### SocialClient (社交客户端)

```dart
class SocialClient {
  final int? id;
  final String? name;          // 客户端名称
  final int? socialType;       // 社交平台类型
  final String? clientId;      // 客户端ID
  final String? clientSecret;  // 客户端密钥
  final int? status;           // 状态
}
```

### SocialUser (社交用户)

```dart
class SocialUser {
  final int? id;
  final int? socialType;       // 社交平台类型
  final String? openid;        // 社交openid
  final int? userId;           // 关联用户ID
  final String? nickname;      // 用户昵称
  final String? avatar;        // 用户头像
}
```

## 地区模型

### Area (地区)

```dart
class Area {
  final int? id;
  final String name;           // 地区名称
  final int? parentId;         // 父级ID
  final int? level;            // 层级 (0省 1市 2区)
  final List<Area>? children;  // 子地区
}
```

## 查询参数基类

```dart
class PageParam {
  final int pageNum;           // 页码 (默认1)
  final int pageSize;          // 每页数量 (默认10)

  Map<String, dynamic> toJson() => {
    'pageNo': pageNum,
    'pageSize': pageSize,
  };
}
```

## 分页响应模型

```dart
class PageResult<T> {
  final List<T> list;          // 数据列表
  final int total;             // 总数量

  factory PageResult.fromJson(
    Map<String, dynamic> json,
    T Function(Map<String, dynamic>) fromJsonT,
  ) => ...
}
```

## 模型文件索引

| 文件 | 模型类 |
|------|--------|
| `user.dart` | User, SimpleUser, UserPageParam, UserExportParam |
| `role.dart` | Role, SimpleRole, RolePageParam |
| `menu.dart` | Menu, SimpleMenu |
| `dept.dart` | Dept, SimpleDept |
| `post.dart` | Post |
| `dict_type.dart` | DictType |
| `dict_data.dart` | DictData |
| `tenant.dart` | Tenant |
| `tenant_package.dart` | TenantPackage |
| `login_log.dart` | LoginLog |
| `operate_log.dart` | OperateLog |
| `notice.dart` | Notice |
| `mail_account.dart` | MailAccount |
| `mail_template.dart` | MailTemplate |
| `mail_log.dart` | MailLog |
| `sms_channel.dart` | SmsChannel |
| `sms_template.dart` | SmsTemplate |
| `sms_log.dart` | SmsLog |
| `notify_template.dart` | NotifyTemplate |
| `notify_message.dart` | NotifyMessage |
| `oauth2_client.dart` | OAuth2Client |
| `oauth2_token.dart` | OAuth2Token |
| `social_client.dart` | SocialClient |
| `social_user.dart` | SocialUser |
| `area.dart` | Area |