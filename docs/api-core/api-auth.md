# 认证 API 详情

> AuthApi 类提供的所有 API 端点详细文档

## 用户登录

### login - 用户名密码登录

**路径**: `POST /system/auth/login`

**说明**: 使用用户名密码进行登录,支持验证码和社交登录绑定

**请求参数** (LoginParams):

| 字段 | 类型 | 必填 | 说明 |
|-----|------|-----|------|
| username | String | 否 | 用户名 |
| password | String | 否 | 密码 |
| captchaVerification | String | 否 | 验证码校验结果 |
| socialType | int | 否 | 社交登录类型(绑定社交账号时) |
| socialCode | String | 否 | 社交授权码(绑定社交账号时) |
| socialState | String | 否 | 社交授权状态(绑定社交账号时) |

**返回值** (ApiResponse<LoginResult>):

| 字段 | 类型 | 说明 |
|-----|------|------|
| accessToken | String | 访问令牌(必填) |
| refreshToken | String | 刷新令牌 |
| userId | int | 用户ID |
| expiresTime | int | 过期时间戳 |

**调用示例**:

```dart
final result = await authApi.login(LoginParams(
  username: 'admin',
  password: '123456',
));

if (result.isSuccess) {
  print('Token: ${result.data?.accessToken}');
}
```

---

## 令牌管理

### refreshToken - 刷新访问令牌

**路径**: `POST /system/auth/refresh-token?refreshToken={refreshToken}`

**说明**: 使用刷新令牌获取新的访问令牌

**请求参数**:

| 字段 | 类型 | 必填 | 说明 |
|-----|------|-----|------|
| refreshToken | String | 是 | 刷新令牌(Query参数) |

**返回值**: ApiResponse<LoginResult>

**调用示例**:

```dart
final result = await authApi.refreshToken(oldRefreshToken);
```

### logout - 退出登录

**路径**: `POST /system/auth/logout`

**说明**: 退出当前登录状态

**请求参数**: 无

**返回值**: ApiResponse<void>

**调用示例**:

```dart
await authApi.logout(accessToken);
```

---

## 权限信息

### getAuthPermissionInfo - 获取权限信息

**路径**: `GET /system/auth/get-permission-info`

**说明**: 获取当前用户的权限信息,包括用户信息、角色、权限列表和菜单

**请求参数**: 无

**返回值** (ApiResponse<AuthPermissionInfo>):

| 字段 | 类型 | 说明 |
|-----|------|------|
| user | UserInfo | 用户信息 |
| roles | List<String> | 角色代码列表 |
| permissions | List<String> | 权限标识列表 |
| menus | List<MenuInfo> | 菜单树结构 |

**调用示例**:

```dart
final info = await authApi.getAuthPermissionInfo();
if (info.isSuccess) {
  final user = info.data?.user;
  final roles = info.data?.roles ?? [];
  final permissions = info.data?.permissions ?? [];
  final menus = info.data?.menus ?? [];
}
```

---

## 短信验证码

### sendSmsCode - 发送短信验证码

**路径**: `POST /system/auth/send-sms-code`

**说明**: 向指定手机号发送短信验证码

**请求参数** (SmsCodeParams):

| 字段 | 类型 | 必填 | 说明 |
|-----|------|-----|------|
| mobile | String | 是 | 手机号 |
| scene | int | 是 | 场景类型(1=登录,2=注册,等) |

**返回值**: ApiResponse<void>

**调用示例**:

```dart
await authApi.sendSmsCode(SmsCodeParams(
  mobile: '13800138000',
  scene: 1,
));
```

### smsLogin - 短信验证码登录

**路径**: `POST /system/auth/sms-login`

**说明**: 使用手机号和验证码进行登录

**请求参数** (SmsLoginParams):

| 字段 | 类型 | 必填 | 说明 |
|-----|------|-----|------|
| mobile | String | 是 | 手机号 |
| code | String | 是 | 短信验证码 |

**返回值**: ApiResponse<LoginResult>

**调用示例**:

```dart
final result = await authApi.smsLogin(SmsLoginParams(
  mobile: '13800138000',
  code: '123456',
));
```

---

## 用户注册

### register - 用户注册

**路径**: `POST /system/auth/register`

**说明**: 注册新用户账号

**请求参数** (RegisterParams):

| 字段 | 类型 | 必填 | 说明 |
|-----|------|-----|------|
| username | String | 是 | 用户名 |
| password | String | 是 | 密码 |
| captchaVerification | String | 是 | 验证码校验结果 |

**返回值**: ApiResponse<void>

**调用示例**:

```dart
await authApi.register(RegisterParams(
  username: 'newuser',
  password: 'password123',
  captchaVerification: 'captcha_result',
));
```

---

## 密码重置

### smsResetPassword - 通过短信重置密码

**路径**: `POST /system/auth/reset-password`

**说明**: 通过手机验证码重置用户密码

**请求参数** (ResetPasswordParams):

| 字段 | 类型 | 必填 | 说明 |
|-----|------|-----|------|
| password | String | 是 | 新密码 |
| mobile | String | 是 | 手机号 |
| code | String | 是 | 短信验证码 |

**返回值**: ApiResponse<void>

**调用示例**:

```dart
await authApi.smsResetPassword(ResetPasswordParams(
  password: 'newPassword123',
  mobile: '13800138000',
  code: '123456',
));
```

---

## 社交登录

### socialAuthRedirect - 社交授权跳转

**路径**: `GET /system/auth/social-auth-redirect`

**说明**: 获取第三方社交平台的授权跳转URL

**请求参数**:

| 字段 | 类型 | 必填 | 说明 |
|-----|------|-----|------|
| type | int | 是 | 社交平台类型 |
| redirectUri | String | 是 | 回调地址 |

**返回值**: ApiResponse<dynamic>

**调用示例**:

```dart
final result = await authApi.socialAuthRedirect(
  1, // 微信
  'https://example.com/callback',
);
```

### socialLogin - 社交快捷登录

**路径**: `POST /system/auth/social-login`

**说明**: 使用社交账号授权信息进行登录

**请求参数** (SocialLoginParams):

| 字段 | 类型 | 必填 | 说明 |
|-----|------|-----|------|
| type | int | 是 | 社交平台类型 |
| code | String | 是 | 授权码 |
| state | String | 是 | 状态参数 |

**返回值**: ApiResponse<LoginResult>

**调用示例**:

```dart
final result = await authApi.socialLogin(SocialLoginParams(
  type: 1,
  code: 'auth_code',
  state: 'state_value',
));
```

---

## 租户管理

### getTenantSimpleList - 获取租户列表

**路径**: `GET /system/tenant/simple-list`

**说明**: 获取系统中所有租户的简化列表

**请求参数**: 无

**返回值** (ApiResponse<List<TenantResult>>):

| 字段 | 类型 | 说明 |
|-----|------|------|
| id | int | 租户ID |
| name | String | 租户名称 |

**调用示例**:

```dart
final result = await authApi.getTenantSimpleList();
final tenants = result.data ?? [];
for (final tenant in tenants) {
  print('${tenant.id}: ${tenant.name}');
}
```

### getTenantByWebsite - 按域名获取租户

**路径**: `GET /system/tenant/get-by-website`

**说明**: 根据域名获取对应的租户信息

**请求参数**:

| 字段 | 类型 | 必填 | 说明 |
|-----|------|-----|------|
| website | String | 是 | 域名 |

**返回值**: ApiResponse<TenantResult>

**调用示例**:

```dart
final result = await authApi.getTenantByWebsite('tenant.example.com');
```

---

## 验证码

### getCaptcha - 获取验证码

**路径**: `POST /system/captcha/get`

**说明**: 获取图形验证码或滑动验证码

**请求参数**: Map<String, dynamic> (根据验证码类型不同)

**返回值**: ApiResponse<dynamic>

**调用示例**:

```dart
final result = await authApi.getCaptcha({'type': 'block'});
```

### checkCaptcha - 校验验证码

**路径**: `POST /system/captcha/check`

**说明**: 校验用户提交的验证码是否正确

**请求参数**: Map<String, dynamic>

**返回值**: ApiResponse<dynamic>

**调用示例**:

```dart
final result = await authApi.checkCaptcha({
  'captchaVerification': 'verification_data',
});
```