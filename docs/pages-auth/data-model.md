# pages-auth 数据模型文档

本文档描述 `pages-auth` 模块相关的数据模型结构。

## 登录相关模型

### LoginParams (登录请求参数)

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| username | String? | 否 | 用户名 |
| password | String? | 否 | 密码 |
| captchaVerification | String? | 否 | 验证码验证标识 |
| socialType | int? | 否 | 社交登录类型 |
| socialCode | String? | 否 | 社交登录授权码 |
| socialState | String? | 否 | 社交登录状态码 |

```dart
class LoginParams {
  final String? username;
  final String? password;
  final String? captchaVerification;
  final int? socialType;
  final String? socialCode;
  final String? socialState;
}
```

### LoginResult (登录响应结果)

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| accessToken | String | 是 | 访问令牌 |
| refreshToken | String? | 否 | 刷新令牌 |
| userId | int? | 否 | 用户ID |
| expiresTime | int? | 否 | 过期时间戳 |

```dart
class LoginResult {
  final String accessToken;
  final String? refreshToken;
  final int? userId;
  final int? expiresTime;
}
```

## 权限信息模型

### AuthPermissionInfo (权限信息)

| 字段 | 类型 | 说明 |
|------|------|------|
| user | UserInfo? | 用户信息 |
| roles | List\<String\>? | 角色代码列表 |
| permissions | List\<String\>? | 权限标识列表 |
| menus | List\<MenuInfo\>? | 菜单列表 |

```dart
class AuthPermissionInfo {
  final UserInfo? user;
  final List<String>? roles;
  final List<String>? permissions;
  final List<MenuInfo>? menus;
}
```

### UserInfo (用户信息 - API 模型)

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int? | 用户ID |
| username | String? | 用户名 |
| nickname | String? | 昵称 |
| email | String? | 邮箱 |
| mobile | String? | 手机号 |
| avatar | String? | 头像URL |
| sex | int? | 性别 |
| status | int? | 状态 |
| deptId | int? | 部门ID |
| deptName | String? | 部门名称 |
| postIds | List\<int\>? | 岗位ID列表 |

```dart
class UserInfo {
  final int? id;
  final String? username;
  final String? nickname;
  final String? email;
  final String? mobile;
  final String? avatar;
  final int? sex;
  final int? status;
  final int? deptId;
  final String? deptName;
  final List<int>? postIds;
}
```

### MenuInfo (菜单信息 - API 模型)

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int? | 菜单ID |
| name | String? | 菜单名称 |
| path | String? | 路由路径 |
| component | String? | 组件名称 |
| icon | String? | 图标名称 |
| sort | int? | 排序号 |
| parentId | int? | 父菜单ID |
| children | List\<MenuInfo\>? | 子菜单列表 |

```dart
class MenuInfo {
  final int? id;
  final String? name;
  final String? path;
  final String? component;
  final String? icon;
  final int? sort;
  final int? parentId;
  final List<MenuInfo>? children;
}
```

## 状态存储模型

### AccessState (认证状态)

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| accessToken | String? | null | 访问令牌 |
| refreshToken | String? | null | 刷新令牌 |
| permissions | Set\<String\> | {} | 权限集合 |
| menus | List\<MenuItem\> | [] | 菜单列表 |
| isAuthenticated | bool | false | 是否已认证 |

```dart
class AccessState {
  final String? accessToken;
  final String? refreshToken;
  final Set<String> permissions;
  final List<MenuItem> menus;
  final bool isAuthenticated;
}
```

### MenuItem (菜单项 - 本地模型)

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | String | 是 | 菜单ID |
| name | String | 是 | 菜单名称 |
| path | String | 是 | 路由路径 |
| icon | String? | 否 | 图标名称 |
| children | List\<MenuItem\> | 否 | 子菜单列表 |

```dart
class MenuItem {
  final String id;
  final String name;
  final String path;
  final String? icon;
  final List<MenuItem> children;
}
```

### UserInfoStore (用户信息 - 本地存储模型)

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | int | 是 | 用户ID |
| username | String | 是 | 用户名 |
| nickname | String | 是 | 昵称 |
| avatar | String? | 否 | 头像URL |
| email | String? | 否 | 邮箱 |
| mobile | String? | 否 | 手机号 |
| deptId | int? | 否 | 部门ID |
| roles | List\<String\> | 否 | 角色列表 |
| permissions | List\<String\> | 否 | 权限列表 |

```dart
class UserInfoStore {
  final int id;
  final String username;
  final String nickname;
  final String? avatar;
  final String? email;
  final String? mobile;
  final int? deptId;
  final List<String> roles;
  final List<String> permissions;
}
```

### UserState (用户状态)

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| userInfo | UserInfoStore? | null | 用户信息 |
| isLoading | bool | false | 加载状态 |

计算属性:
- `isLoggedIn`: 用户是否已登录 (userInfo != null)

```dart
class UserState {
  final UserInfoStore? userInfo;
  final bool isLoading;
  bool get isLoggedIn => userInfo != null;
}
```

## 模型转换关系

```
API 响应模型                    本地存储模型
─────────────────────────────────────────────
UserInfo          ──convert──▶  UserInfoStore
MenuInfo          ──convert──▶  MenuItem
LoginResult       ──store───▶  AccessState
AuthPermissionInfo ──store───▶  UserState + AccessState
```

### 转换方法

**UserInfo -> UserInfoStore** (在 login_page.dart 中):

```dart
UserInfoStore(
  id: user.id ?? 0,
  username: user.username ?? '',
  nickname: user.nickname ?? '',
  avatar: user.avatar,
  email: user.email,
  mobile: user.mobile,
  deptId: user.deptId,
  roles: permissionInfo.roles?.map((r) => r ?? '').toList() ?? [],
  permissions: permissionInfo.permissions ?? [],
)
```

**MenuInfo -> MenuItem** (_convertMenuInfoToMenuItem 方法):

```dart
MenuItem(
  id: menuInfo.id?.toString() ?? '',
  name: menuInfo.name ?? '',
  path: menuInfo.path ?? '',
  icon: menuInfo.icon,
  children: menuInfo.children?.map(_convertMenuInfoToMenuItem).toList() ?? [],
)
```

## 其他登录相关模型

以下模型定义于 auth_models.dart，当前登录页未使用，预留扩展:

### SmsCodeParams (短信验证码请求参数)

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| mobile | String | 是 | 手机号 |
| scene | int | 是 | 场景类型 |

### SmsLoginParams (短信验证码登录参数)

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| mobile | String | 是 | 手机号 |
| code | String | 是 | 验证码 |

### RegisterParams (注册请求参数)

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| username | String | 是 | 用户名 |
| password | String | 是 | 密码 |
| captchaVerification | String | 是 | 验证码验证标识 |

### ResetPasswordParams (重置密码请求参数)

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| password | String | 是 | 新密码 |
| mobile | String | 是 | 手机号 |
| code | String | 是 | 验证码 |

### SocialLoginParams (社交登录参数)

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| type | int | 是 | 社交平台类型 |
| code | String | 是 | 授权码 |
| state | String | 是 | 状态码 |

### TenantResult (租户信息)

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int? | 租户ID |
| name | String? | 租户名称 |
