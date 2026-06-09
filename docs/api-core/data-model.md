# 数据模型文档

> api-core 模块使用的所有数据模型定义

## 请求参数模型

### LoginParams - 登录参数

用于 `login()` 方法的请求参数。

```dart
class LoginParams {
  final String? username;           // 用户名
  final String? password;           // 密码
  final String? captchaVerification; // 验证码校验结果
  final int? socialType;            // 社交登录类型(绑定社交账号时)
  final String? socialCode;         // 社交授权码
  final String? socialState;        // 社交授权状态
}
```

**使用示例**:

```dart
// 普通登录
LoginParams(username: 'admin', password: '123456');

// 带验证码登录
LoginParams(
  username: 'admin',
  password: '123456',
  captchaVerification: 'captcha_result',
);

// 绑定社交账号登录
LoginParams(
  username: 'admin',
  password: '123456',
  socialType: 1,
  socialCode: 'auth_code',
  socialState: 'state',
);
```

---

### SmsCodeParams - 短信验证码参数

用于 `sendSmsCode()` 方法的请求参数。

```dart
class SmsCodeParams {
  final String mobile;  // 手机号(必填)
  final int scene;      // 场景类型(必填)
}
```

**场景类型枚举**:

| 值 | 说明 |
|---|------|
| 1 | 登录 |
| 2 | 注册 |
| 3 | 修改密码 |
| 其他 | 根据业务定义 |

**使用示例**:

```dart
SmsCodeParams(mobile: '13800138000', scene: 1);
```

---

### SmsLoginParams - 短信登录参数

用于 `smsLogin()` 方法的请求参数。

```dart
class SmsLoginParams {
  final String mobile;  // 手机号(必填)
  final String code;    // 短信验证码(必填)
}
```

**使用示例**:

```dart
SmsLoginParams(mobile: '13800138000', code: '123456');
```

---

### RegisterParams - 注册参数

用于 `register()` 方法的请求参数。

```dart
class RegisterParams {
  final String username;           // 用户名(必填)
  final String password;           // 密码(必填)
  final String captchaVerification; // 验证码校验结果(必填)
}
```

**使用示例**:

```dart
RegisterParams(
  username: 'newuser',
  password: 'password123',
  captchaVerification: 'captcha_result',
);
```

---

### ResetPasswordParams - 重置密码参数

用于 `smsResetPassword()` 方法的请求参数。

```dart
class ResetPasswordParams {
  final String password;  // 新密码(必填)
  final String mobile;     // 手机号(必填)
  final String code;       // 短信验证码(必填)
}
```

**使用示例**:

```dart
ResetPasswordParams(
  password: 'newPassword123',
  mobile: '13800138000',
  code: '123456',
);
```

---

### SocialLoginParams - 社交登录参数

用于 `socialLogin()` 方法的请求参数。

```dart
class SocialLoginParams {
  final int type;      // 社交平台类型(必填)
  final String code;   // 授权码(必填)
  final String state;  // 状态参数(必填)
}
```

**社交平台类型**:

| 值 | 平台 |
|---|------|
| 1 | 微信 |
| 2 | QQ |
| 其他 | 根据业务定义 |

**使用示例**:

```dart
SocialLoginParams(type: 1, code: 'auth_code', state: 'state_value');
```

---

## 响应数据模型

### LoginResult - 登录结果

登录成功后返回的令牌信息。

```dart
class LoginResult {
  final String accessToken;   // 访问令牌(必填)
  final String? refreshToken; // 刷新令牌
  final int? userId;          // 用户ID
  final int? expiresTime;     // 过期时间戳(毫秒)
}
```

**字段说明**:

| 字段 | 类型 | 必填 | 说明 |
|-----|------|-----|------|
| accessToken | String | 是 | 用于 API 请求的身份令牌 |
| refreshToken | String | 否 | 用于刷新 accessToken |
| userId | int | 否 | 用户唯一标识 |
| expiresTime | int | 否 | accessToken 过期的 Unix 时间戳 |

**使用示例**:

```dart
final result = await authApi.login(params);
if (result.isSuccess && result.data != null) {
  final token = result.data!.accessToken;
  final expiresAt = result.data!.expiresTime;
}
```

---

### TenantResult - 租户信息

租户基础信息。

```dart
class TenantResult {
  final int? id;     // 租户ID
  final String? name; // 租户名称
}
```

**使用示例**:

```dart
final tenants = await authApi.getTenantSimpleList();
for (final t in tenants.data ?? []) {
  print('租户: ${t.name} (ID: ${t.id})');
}
```

---

### AuthPermissionInfo - 权限信息

用户权限信息,包含用户详情、角色、权限和菜单。

```dart
class AuthPermissionInfo {
  final UserInfo? user;              // 用户信息
  final List<String>? roles;          // 角色代码列表
  final List<String>? permissions;    // 权限标识列表
  final List<MenuInfo>? menus;        // 菜单树结构
}
```

**使用示例**:

```dart
final info = await authApi.getAuthPermissionInfo();
if (info.isSuccess && info.data != null) {
  final user = info.data!.user;
  final hasAdminRole = info.data!.roles?.contains('admin') ?? false;
  final canDelete = info.data!.permissions?.contains('system:user:delete') ?? false;
}
```

---

### UserInfo - 用户信息

用户详细信息模型。

```dart
class UserInfo {
  final int? id;           // 用户ID
  final String? username;  // 用户名
  final String? nickname;  // 昵称
  final String? email;     // 邮箱
  final String? mobile;    // 手机号
  final String? avatar;    // 头像URL
  final int? sex;          // 性别(0=女,1=男,2=未知)
  final int? status;       // 状态(0=正常,1=禁用)
  final int? deptId;       // 部门ID
  final String? deptName;  // 部门名称
  final List<int>? postIds; // 岗位ID列表
}
```

**性别枚举**:

| 值 | 说明 |
|---|------|
| 0 | 女 |
| 1 | 男 |
| 2 | 未知 |

**状态枚举**:

| 值 | 说明 |
|---|------|
| 0 | 正常 |
| 1 | 禁用 |

---

### MenuInfo - 菜单信息

菜单树节点模型,支持递归嵌套。

```dart
class MenuInfo {
  final int? id;               // 菜单ID
  final String? name;          // 菜单名称
  final String? path;          // 路由路径
  final String? component;     // 组件路径
  final String? icon;          // 图标
  final int? sort;             // 排序值
  final int? parentId;         // 父菜单ID
  final List<MenuInfo>? children; // 子菜单列表
}
```

**使用示例 - 构建菜单树**:

```dart
void buildMenuTree(List<MenuInfo>? menus, int level) {
  if (menus == null) return;
  for (final menu in menus) {
    print('${'  ' * level}${menu.name}');
    buildMenuTree(menu.children, level + 1);
  }
}

final info = await authApi.getAuthPermissionInfo();
buildMenuTree(info.data?.menus, 0);
```

---

## 通用响应模型

### ApiResponse<T>

所有 API 方法的返回值类型。

```dart
class ApiResponse<T> {
  final int code;         // 状态码
  final String msg;       // 消息
  final T? data;          // 数据
  
  bool get isSuccess => code == 0;  // 是否成功
}
```

**状态码说明**:

| 码 | 说明 |
|---|------|
| 0 | 成功 |
| 非0 | 失败(具体含义参考后端定义) |

**使用示例**:

```dart
final result = await authApi.login(params);
if (result.isSuccess) {
  // 处理成功逻辑
  final data = result.data;
} else {
  // 处理失败逻辑
  print('错误: ${result.msg}');
}
```