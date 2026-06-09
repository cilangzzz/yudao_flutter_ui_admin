# api-core 模块文档

> 核心认证 API 模块 - 提供用户认证、授权、租户管理等核心功能

## 模块概述

`api-core` 模块是 Flutter 项目的核心认证层,封装了与后端系统交互的所有认证相关 API。基于 `ApiClient` 实现,使用 Riverpod 进行依赖注入。

### 文件结构

```
lib/api/core/
  ├── auth_api.dart    # 认证 API 实现
  └── core_api.dart    # 模块导出文件
```

### 依赖关系

| 依赖模块 | 用途 |
|---------|------|
| `flutter_riverpod` | 状态管理与依赖注入 |
| `app/core/api_client` | HTTP 请求客户端 |
| `models/common/api_response` | 统一响应封装 |
| `models/core/auth_models` | 认证相关数据模型 |

## API 端点索引

| 路径 | 方法 | 说明 | 权限 |
|------|------|------|------|
| `/system/auth/login` | POST | 用户登录 | 无 |
| `/system/auth/refresh-token` | POST | 刷新访问令牌 | 无 |
| `/system/auth/logout` | POST | 退出登录 | 需登录 |
| `/system/auth/get-permission-info` | GET | 获取权限信息 | 需登录 |
| `/system/auth/send-sms-code` | POST | 发送短信验证码 | 无 |
| `/system/auth/sms-login` | POST | 短信验证码登录 | 无 |
| `/system/auth/register` | POST | 用户注册 | 无 |
| `/system/auth/reset-password` | POST | 重置密码 | 无 |
| `/system/auth/social-auth-redirect` | GET | 社交授权跳转 | 无 |
| `/system/auth/social-login` | POST | 社交快捷登录 | 无 |
| `/system/tenant/simple-list` | GET | 获取租户列表 | 无 |
| `/system/tenant/get-by-website` | GET | 按域名获取租户 | 无 |
| `/system/captcha/get` | POST | 获取验证码 | 无 |
| `/system/captcha/check` | POST | 校验验证码 | 无 |

## 快速开始

### 1. 注入依赖

```dart
import 'package:yudao_flutter_ui_admin/api/core/auth_api.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

class LoginScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final authApi = ref.watch(authApiProvider);
    // 使用 authApi...
  }
}
```

### 2. 用户登录

```dart
final result = await authApi.login(LoginParams(
  username: 'admin',
  password: '123456',
  captchaVerification: 'xxx',
));

if (result.isSuccess) {
  final token = result.data?.accessToken;
  // 保存 token 并跳转主页
}
```

### 3. 获取权限信息

```dart
final permissionInfo = await authApi.getAuthPermissionInfo();
if (permissionInfo.isSuccess) {
  final user = permissionInfo.data?.user;
  final roles = permissionInfo.data?.roles;
  final menus = permissionInfo.data?.menus;
}
```

## 详细文档

- [API 详情文档](./api-auth.md) - 各 API 端点详细说明
- [数据模型文档](./data-model.md) - 请求/响应数据结构
- [已知坑点](./pitfalls.md) - 开发注意事项