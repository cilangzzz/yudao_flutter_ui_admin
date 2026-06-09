# models-core 模块

## 概述

models-core 模块提供核心认证相关的数据模型，包含登录、注册、权限等功能的参数和返回值类型定义。该模块是认证系统的基础数据层，被 `api/core/auth_api.dart` 和 `pages/auth/login_page.dart` 等模块依赖。

## 主要类索引

### 请求参数类

| 类名 | 用途 | 对应 API |
|------|------|----------|
| `LoginParams` | 用户名密码登录参数 | POST /system/auth/login |
| `SmsCodeParams` | 短信验证码获取参数 | POST /system/auth/send-sms-code |
| `SmsLoginParams` | 短信验证码登录参数 | POST /system/auth/sms-login |
| `RegisterParams` | 用户注册参数 | POST /system/auth/register |
| `ResetPasswordParams` | 密码重置参数 | POST /system/auth/reset-password |
| `SocialLoginParams` | 社交账号登录参数 | POST /system/auth/social-login |

### 响应数据类

| 类名 | 用途 | 来源 API |
|------|------|----------|
| `LoginResult` | 登录结果（token信息） | 登录相关接口 |
| `TenantResult` | 租户信息 | GET /system/tenant/* |
| `AuthPermissionInfo` | 权限信息（用户、角色、权限、菜单） | GET /system/auth/get-permission-info |
| `UserInfo` | 用户基本信息 | AuthPermissionInfo.user |
| `MenuInfo` | 菜单信息（支持树形结构） | AuthPermissionInfo.menus |

## 使用示例

### 登录流程

```dart
import 'package:yudao_flutter_ui_admin/models/core/auth_models.dart';
import 'package:yudao_flutter_ui_admin/api/core/auth_api.dart';

// 构造登录参数
final params = LoginParams(
  username: 'admin',
  password: '123456',
  captchaVerification: 'xxx',
);

// 调用登录 API
final response = await authApi.login(params);
if (response.isSuccess) {
  final result = response.data;
  print('accessToken: ${result.accessToken}');
  print('userId: ${result.userId}');
}
```

### 获取权限信息

```dart
// 获取用户权限
final response = await authApi.getAuthPermissionInfo();
if (response.isSuccess) {
  final info = response.data;
  final user = info.user;
  final roles = info.roles;          // ['admin', 'editor']
  final permissions = info.permissions; // ['system:user:query', ...]
  final menus = info.menus;          // 菜单树
}
```

### 短信登录

```dart
// 发送验证码
await authApi.sendSmsCode(SmsCodeParams(
  mobile: '13800138000',
  scene: 1, // 登录场景
));

// 验证码登录
final result = await authApi.smsLogin(SmsLoginParams(
  mobile: '13800138000',
  code: '123456',
));
```

## 类详情

### LoginParams

```dart
class LoginParams {
  final String? username;           // 用户名
  final String? password;            // 密码
  final String? captchaVerification; // 验证码凭证
  final int? socialType;             // 社交登录类型（绑定时使用）
  final String? socialCode;          // 社交授权码（绑定时使用）
  final String? socialState;         // 社交状态码（绑定时使用）
}
```

### LoginResult

```dart
class LoginResult {
  final String accessToken;   // 访问令牌（必填）
  final String? refreshToken;  // 刷新令牌
  final int? userId;           // 用户ID
  final int? expiresTime;      // 过期时间戳
}
```

### AuthPermissionInfo

```dart
class AuthPermissionInfo {
  final UserInfo? user;            // 用户信息
  final List<String>? roles;       // 角色代码列表
  final List<String>? permissions; // 权限标识列表
  final List<MenuInfo>? menus;     // 菜单树
}
```

### UserInfo

```dart
class UserInfo {
  final int? id;          // 用户ID
  final String? username; // 用户名
  final String? nickname; // 昵称
  final String? email;    // 邮箱
  final String? mobile;   // 手机号
  final String? avatar;   // 头像URL
  final int? sex;         // 性别
  final int? status;      // 状态
  final int? deptId;      // 部门ID
  final String? deptName; // 部门名称
  final List<int>? postIds; // 岗位ID列表
}
```

### MenuInfo

```dart
class MenuInfo {
  final int? id;              // 菜单ID
  final String? name;         // 菜单名称
  final String? path;         // 路由路径
  final String? component;    // 组件路径
  final String? icon;         // 图标
  final int? sort;            // 排序
  final int? parentId;       // 父菜单ID
  final List<MenuInfo>? children; // 子菜单
}
```

## 依赖关系

```
models-core (auth_models.dart)
    |
    +-- 被依赖
    |   |-- api/core/auth_api.dart (认证 API 层)
    |   |-- pages/auth/login_page.dart (登录页面)
    |
    +-- 依赖
        |-- models/common/api_response.dart (API响应包装)
```

## 文件结构

```
lib/models/core/
  auth_models.dart    # 核心认证模型（单一文件）
```

## 设计说明

1. **不可变对象**: 所有模型类使用 `const` 构造函数，字段为 `final`
2. **序列化**: 提供 `toJson()` 方法用于请求参数，`fromJson()` 工厂构造函数用于响应解析
3. **可空性**: 字段使用 `?` 标记为可空，适应 API 返回的不确定性
4. **树形结构**: `MenuInfo` 通过 `children` 字段支持递归的菜单树结构

## 详细文档

- [认证模型](api-auth_models.md) - 认证相关模型详情
- [数据模型](data-model.md) - 核心数据模型定义
- [已知坑点](pitfalls.md) - 核心模型常见问题