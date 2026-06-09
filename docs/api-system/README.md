# API System 模块文档

> 系统管理 API 模块 - 提供用户、角色、菜单、字典、租户、消息、OAuth2、日志等核心管理功能

## 模块概述

| 属性 | 值 |
|------|-----|
| 模块名 | api-system |
| 文件数 | 28 |
| 源码路径 | `lib/api/system/` |
| 技术栈 | Flutter + Riverpod + Dio |

## API 端点索引

### 用户权限管理

| API 类 | 端点前缀 | 文档 |
|--------|----------|------|
| UserApi | `/system/user` | [api-user.md](./api-user.md) |
| RoleApi | `/system/role` | [api-role.md](./api-role.md) |
| MenuApi | `/system/menu` | [api-menu.md](./api-menu.md) |
| DeptApi | `/system/dept` | [api-user.md](./api-user.md) |
| PostApi | `/system/post` | [api-user.md](./api-user.md) |
| PermissionApi | `/system/permission` | [api-role.md](./api-role.md) |

### 字典管理

| API 类 | 端点前缀 | 文档 |
|--------|----------|------|
| DictTypeApi | `/system/dict-type` | [api-dict.md](./api-dict.md) |
| DictDataApi | `/system/dict-data` | [api-dict.md](./api-dict.md) |
| AreaApi | `/system/area` | [api-dict.md](./api-dict.md) |

### 租户管理

| API 类 | 端点前缀 | 文档 |
|--------|----------|------|
| TenantApi | `/system/tenant` | [api-tenant.md](./api-tenant.md) |
| TenantPackageApi | `/system/tenant-package` | [api-tenant.md](./api-tenant.md) |

### 消息管理

| API 类 | 端点前缀 | 文档 |
|--------|----------|------|
| MailAccountApi | `/system/mail-account` | [api-message.md](./api-message.md) |
| MailTemplateApi | `/system/mail-template` | [api-message.md](./api-message.md) |
| MailLogApi | `/system/mail-log` | [api-message.md](./api-message.md) |
| SmsChannelApi | `/system/sms-channel` | [api-message.md](./api-message.md) |
| SmsTemplateApi | `/system/sms-template` | [api-message.md](./api-message.md) |
| SmsLogApi | `/system/sms-log` | [api-message.md](./api-message.md) |
| NotifyTemplateApi | `/system/notify-template` | [api-message.md](./api-message.md) |
| NotifyMessageApi | `/system/notify-message` | [api-message.md](./api-message.md) |
| NoticeApi | `/system/notice` | [api-message.md](./api-message.md) |

### OAuth2 认证

| API 类 | 端点前缀 | 文档 |
|--------|----------|------|
| OAuth2ClientApi | `/system/oauth2-client` | [api-oauth2.md](./api-oauth2.md) |
| OAuth2TokenApi | `/system/oauth2-token` | [api-oauth2.md](./api-oauth2.md) |
| OAuth2OpenApi | `/system/oauth2` | [api-oauth2.md](./api-oauth2.md) |
| SocialClientApi | `/system/social-client` | [api-oauth2.md](./api-oauth2.md) |
| SocialUserApi | `/system/social-user` | [api-oauth2.md](./api-oauth2.md) |

### 日志管理

| API 类 | 端点前缀 | 文档 |
|--------|----------|------|
| LoginLogApi | `/system/login-log` | [api-log.md](./api-log.md) |
| OperateLogApi | `/system/operate-log` | [api-log.md](./api-log.md) |

## 快速开始

### 导入模块

```dart
import 'package:yudao_flutter_ui_admin/api/system/system_api.dart';
```

### 使用示例

```dart
// 通过 Riverpod 获取 API 实例
final userApi = ref.read(userApiProvider);

// 分页查询用户
final response = await userApi.getUserPage(UserPageParam(
  pageNo: 1,
  pageSize: 10,
));

if (response.isSuccess) {
  final users = response.data?.list ?? [];
  // 处理用户列表
}
```

## 架构设计

```
lib/api/system/
  |-- user_api.dart        # 用户管理
  |-- role_api.dart        # 角色管理
  |-- menu_api.dart        # 菜单管理
  |-- dept_api.dart        # 部门管理
  |-- post_api.dart        # 岗位管理
  |-- permission_api.dart  # 权限管理
  |-- dict_type_api.dart   # 字典类型
  |-- dict_data_api.dart   # 字典数据
  |-- area_api.dart        # 地区管理
  |-- tenant_api.dart      # 租户管理
  |-- tenant_package_api.dart  # 租户套餐
  |-- notice_api.dart      # 通知公告
  |-- mail_*.dart          # 邮件相关
  |-- sms_*.dart           # 短信相关
  |-- notify_*.dart        # 站内信相关
  |-- oauth2_*.dart        # OAuth2 相关
  |-- social_*.dart        # 社交登录
  |-- login_log_api.dart   # 登录日志
  |-- operate_log_api.dart # 操作日志
  |-- system_api.dart      # 模块导出
```

## 相关文档

- [数据模型](./data-model.md) - 核心数据模型定义
- [常见问题](./pitfalls.md) - 开发注意事项与陷阱
