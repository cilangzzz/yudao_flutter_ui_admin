# models-system - 系统管理数据模型

## 模块概述

`models/system` 模块包含系统管理相关的数据模型定义，涵盖用户权限、组织架构、消息通知、OAuth2认证等核心业务域。

**路径**: `lib/models/system/`
**文件数**: 28个 Dart 文件
**模型类数**: 43个

---

## 模型类索引表

### 用户权限域

| 类名 | 文件 | 说明 |
|------|------|------|
| `User` | user.dart | 用户模型 |
| `SimpleUser` | user.dart | 精简用户信息 |
| `UserPageParam` | user.dart | 用户查询参数 |
| `UserExportParam` | user.dart | 用户导出参数 |
| `Role` | role.dart | 角色模型 |
| `SimpleRole` | role.dart | 精简角色信息 |
| `RolePageParam` | role.dart | 角色查询参数 |
| `Menu` | menu.dart | 菜单模型 |
| `SimpleMenu` | menu.dart | 精简菜单信息 |
| `Permission` | permission.dart | 权限相关请求模型 |

### 组织架构域

| 类名 | 文件 | 说明 |
|------|------|------|
| `Dept` | dept.dart | 部门模型 |
| `SimpleDept` | dept.dart | 精简部门信息 |
| `Post` | post.dart | 岗位模型 |
| `Area` | area.dart | 地区模型 |

### 字典管理域

| 类名 | 文件 | 说明 |
|------|------|------|
| `DictType` | dict_type.dart | 字典类型模型 |
| `SimpleDictType` | dict_type.dart | 精简字典类型 |
| `DictData` | dict_data.dart | 字典数据模型 |
| `SimpleDictData` | dict_data.dart | 精简字典数据 |

### 租户管理域

| 类名 | 文件 | 说明 |
|------|------|------|
| `Tenant` | tenant.dart | 租户模型 |
| `TenantPackage` | tenant_package.dart | 租户套餐模型 |

### 通知公告域

| 类名 | 文件 | 说明 |
|------|------|------|
| `Notice` | notice.dart | 通知公告模型 |
| `NotifyTemplate` | notify_template.dart | 站内信模板 |
| `NotifySendReq` | notify_template.dart | 站内信发送请求 |
| `NotifyMessage` | notify_message.dart | 站内信消息 |

### 邮件服务域

| 类名 | 文件 | 说明 |
|------|------|------|
| `MailAccount` | mail_account.dart | 邮箱账号模型 |
| `MailTemplate` | mail_template.dart | 邮件模板 |
| `MailSendReqVO` | mail_template.dart | 邮件发送请求 |
| `MailLog` | mail_log.dart | 邮件日志 |

### 短信服务域

| 类名 | 文件 | 说明 |
|------|------|------|
| `SmsChannel` | sms_channel.dart | 短信渠道模型 |
| `SmsTemplate` | sms_template.dart | 短信模板 |
| `SmsSendReqVO` | sms_template.dart | 短信发送请求 |
| `SmsLog` | sms_log.dart | 短信日志 |

### OAuth2认证域

| 类名 | 文件 | 说明 |
|------|------|------|
| `OAuth2Client` | oauth2_client.dart | OAuth2客户端 |
| `OAuth2Token` | oauth2_token.dart | OAuth2令牌 |
| `OAuth2AuthorizeInfo` | oauth2_open.dart | OAuth2授权信息 |
| `OAuth2AuthorizeClient` | oauth2_open.dart | OAuth2授权客户端 |
| `OAuth2AuthorizeScope` | oauth2_open.dart | OAuth2授权范围 |

### 社交登录域

| 类名 | 文件 | 说明 |
|------|------|------|
| `SocialClient` | social_client.dart | 社交客户端模型 |
| `SocialUser` | social_user.dart | 社交用户模型 |
| `SocialUserBindReq` | social_user.dart | 社交绑定请求 |
| `SocialUserUnbindReq` | social_user.dart | 取消社交绑定请求 |

### 日志审计域

| 类名 | 文件 | 说明 |
|------|------|------|
| `LoginLog` | login_log.dart | 登录日志 |
| `OperateLog` | operate_log.dart | 操作日志 |

---

## 设计特点

1. **类型安全**: 所有模型使用 `final` 字段和 `const` 构造函数，支持不可变对象
2. **JSON序列化**: 每个模型提供 `fromJson` 工厂方法和 `toJson` 方法
3. **安全解析**: `fromJson` 方法处理类型转换，避免运行时异常
4. **Simple变体**: 下拉选择场景使用精简模型减少数据传输
5. **树形结构**: 部门、菜单、地区支持 `children` 字段形成树形结构

---

## 使用示例

```dart
// 解析用户数据
final user = User.fromJson(jsonData);
print(user.nickname);

// 构建查询参数
final param = UserPageParam(
  pageNum: 1,
  pageSize: 20,
  status: 0,
  deptId: 100,
);

// 序列化为JSON
final json = user.toJson();
```

---

## 相关文档

- [数据模型详情](./data-model.md) - 完整字段说明
- [注意事项](./pitfalls.md) - 常见问题与最佳实践
