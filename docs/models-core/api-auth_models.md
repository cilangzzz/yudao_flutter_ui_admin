# models-core API 参考

本文档详细描述 models-core 模块各数据类的字段和序列化方法。

## LoginParams - 登录参数

用于用户名密码登录，支持绑定社交账号。

### 字段

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| username | String? | 否 | 用户名 |
| password | String? | 否 | 密码 |
| captchaVerification | String? | 否 | 验证码验证凭证 |
| socialType | int? | 否 | 社交登录类型（绑定时使用） |
| socialCode | String? | 否 | 社交授权码（绑定时使用） |
| socialState | String? | 否 | 社交状态码（绑定时使用） |

### 方法

- `Map<String, dynamic> toJson()` - 序列化为 JSON，仅包含非空字段

---

## LoginResult - 登录结果

登录成功后返回的 token 信息。

### 字段

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| accessToken | String | 是 | 访问令牌 |
| refreshToken | String? | 否 | 刷新令牌 |
| userId | int? | 否 | 用户 ID |
| expiresTime | int? | 否 | 过期时间戳（毫秒） |

### 方法

- `factory LoginResult.fromJson(Map<String, dynamic> json)` - 从 JSON 反序列化

---

## TenantResult - 租户信息

租户基本信息。

### 字段

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | int? | 否 | 租户 ID |
| name | String? | 否 | 租户名称 |

### 方法

- `factory TenantResult.fromJson(Map<String, dynamic> json)` - 从 JSON 反序列化

---

## SmsCodeParams - 短信验证码参数

发送短信验证码的请求参数。

### 字段

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| mobile | String | 是 | 手机号码 |
| scene | int | 是 | 场景类型（1:登录, 2:注册, 3:重置密码等） |

### 方法

- `Map<String, dynamic> toJson()` - 序列化为 JSON

---

## SmsLoginParams - 短信登录参数

使用短信验证码登录的请求参数。

### 字段

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| mobile | String | 是 | 手机号码 |
| code | String | 是 | 短信验证码 |

### 方法

- `Map<String, dynamic> toJson()` - 序列化为 JSON

---

## RegisterParams - 注册参数

用户注册请求参数。

### 字段

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| username | String | 是 | 用户名 |
| password | String | 是 | 密码 |
| captchaVerification | String | 是 | 验证码验证凭证 |

### 方法

- `Map<String, dynamic> toJson()` - 序列化为 JSON

---

## ResetPasswordParams - 重置密码参数

通过短信验证码重置密码的请求参数。

### 字段

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| password | String | 是 | 新密码 |
| mobile | String | 是 | 手机号码 |
| code | String | 是 | 短信验证码 |

### 方法

- `Map<String, dynamic> toJson()` - 序列化为 JSON

---

## SocialLoginParams - 社交登录参数

第三方社交账号快捷登录的请求参数。

### 字段

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| type | int | 是 | 社交平台类型 |
| code | String | 是 | 授权码 |
| state | String | 是 | 状态码 |

### 方法

- `Map<String, dynamic> toJson()` - 序列化为 JSON

---

## AuthPermissionInfo - 权限信息

用户权限信息，包含用户详情、角色、权限和菜单。

### 字段

| 字段 | 类型 | 说明 |
|------|------|------|
| user | UserInfo? | 用户信息 |
| roles | List\<String\>? | 角色代码列表 |
| permissions | List\<String\>? | 权限标识列表 |
| menus | List\<MenuInfo\>? | 菜单树 |

### 方法

- `factory AuthPermissionInfo.fromJson(Map<String, dynamic> json)` - 从 JSON 反序列化

---

## UserInfo - 用户信息

用户详细信息。

### 字段

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int? | 用户 ID |
| username | String? | 用户名 |
| nickname | String? | 昵称 |
| email | String? | 邮箱 |
| mobile | String? | 手机号 |
| avatar | String? | 头像 URL |
| sex | int? | 性别 |
| status | int? | 状态 |
| deptId | int? | 部门 ID |
| deptName | String? | 部门名称 |
| postIds | List\<int\>? | 岗位 ID 列表 |

### 方法

- `factory UserInfo.fromJson(Map<String, dynamic> json)` - 从 JSON 反序列化

---

## MenuInfo - 菜单信息

菜单项信息，支持树形嵌套结构。

### 字段

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int? | 菜单 ID |
| name | String? | 菜单名称 |
| path | String? | 路由路径 |
| component | String? | 组件路径 |
| icon | String? | 图标名称 |
| sort | int? | 排序值 |
| parentId | int? | 父菜单 ID |
| children | List\<MenuInfo\>? | 子菜单列表 |

### 方法

- `factory MenuInfo.fromJson(Map<String, dynamic> json)` - 从 JSON 反序列化（递归解析 children）