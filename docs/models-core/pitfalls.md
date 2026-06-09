# models-core 常见陷阱

本文档记录使用 models-core 模块时可能遇到的常见问题和解决方案。

## 1. 空值处理

### 问题

`LoginParams` 的字段均为可空类型，但实际调用 API 时某些字段必填。

```dart
// 错误：缺少必填字段
final params = LoginParams(); // 所有字段为 null
await authApi.login(params); // API 返回 400 错误
```

### 解决方案

参考 API 文档确认必填字段，或查看 `AuthApi` 的使用说明。

```dart
// 正确：填写必填字段
final params = LoginParams(
  username: 'admin',
  password: '123456',
);
```

## 2. toJson() 仅包含非空字段

### 问题

`LoginParams.toJson()` 仅序列化非空字段，这可能导致后端期望接收 `null` 值时出错。

```dart
final params = LoginParams(username: 'admin');
// toJson() => {'username': 'admin'}
// 而非 {'username': 'admin', 'password': null, ...}
```

### 解决方案

这是设计行为，减少不必要的字段传输。如果后端需要明确传递 `null`，需修改 `toJson()` 实现。

## 3. MenuInfo 树形结构解析

### 问题

`MenuInfo` 的 `children` 字段需要递归解析，如果手动处理可能遗漏。

```dart
// 错误：仅处理第一层
for (final menu in permissionInfo.menus ?? []) {
  print(menu.name); // 遗漏子菜单
}
```

### 解决方案

使用递归函数遍历菜单树。

```dart
void traverseMenus(List<MenuInfo>? menus, int depth) {
  for (final menu in menus ?? []) {
    print('${'  ' * depth}${menu.name}');
    traverseMenus(menu.children, depth + 1);
  }
}

traverseMenus(permissionInfo.menus, 0);
```

## 4. LoginResult.accessToken 必填

### 问题

`LoginResult.accessToken` 是唯一必填字段，如果 API 返回异常数据可能导致空字符串。

```dart
factory LoginResult.fromJson(Map<String, dynamic> json) {
  return LoginResult(
    accessToken: json['accessToken'] as String? ?? '', // 默认空字符串
    // ...
  );
}
```

### 解决方案

使用前检查有效性。

```dart
final result = response.data;
if (result.accessToken.isEmpty) {
  // 处理异常情况
  throw Exception('登录失败：未获取到访问令牌');
}
```

## 5. 角色和权限为字符串列表

### 问题

`AuthPermissionInfo.roles` 和 `permissions` 是 `List<String>` 类型，不是对象列表。

```dart
// 错误：尝试访问 role.id
for (final role in permissionInfo.roles ?? []) {
  print(role.id); // 编译错误：String 没有 id 属性
}

// 正确：直接使用角色代码
for (final roleCode in permissionInfo.roles ?? []) {
  print(roleCode); // 'admin', 'editor', ...
}
```

## 6. 社交登录参数组合

### 问题

`LoginParams` 的社交登录字段 (`socialType`, `socialCode`, `socialState`) 需要同时提供。

```dart
// 错误：仅提供部分字段
final params = LoginParams(
  username: 'user',
  socialType: 1, // 缺少 socialCode 和 socialState
);
```

### 解决方案

社交登录参数应完整提供或全部省略。

```dart
// 普通登录
final params = LoginParams(
  username: 'admin',
  password: '123456',
);

// 社交绑定登录（完整）
final params = LoginParams(
  username: 'admin',
  password: '123456',
  socialType: 1,
  socialCode: 'auth_code_xxx',
  socialState: 'state_xxx',
);
```

## 7. 短信场景值

### 问题

`SmsCodeParams.scene` 使用整数枚举，需参照业务约定。

```dart
// 场景值由后端定义
await authApi.sendSmsCode(SmsCodeParams(
  mobile: '13800138000',
  scene: 1, // 登录场景，其他场景值需查看后端文档
));
```

## 8. UserInfo 可空字段

### 问题

`UserInfo` 所有字段均可空，访问时需做空值判断。

```dart
// 错误：直接使用可能为 null
final avatarUrl = user.avatar.toString(); // avatar 为 null 时报错

// 正确：使用空值合并或判断
final avatarUrl = user.avatar ?? '/default-avatar.png';
// 或
if (user.avatar != null) {
  // 使用 avatar
}
```

## 9. 类型转换风险

### 问题

`fromJson` 方法中使用 `as` 进行类型转换，如果 API 返回类型不匹配会抛出异常。

```dart
// 如果后端返回字符串 "123" 而非整数
userId: json['userId'] as int?, // 抛出 TypeError
```

### 解决方案

在 API 层或模型层增加类型容错处理，或确保后端返回类型一致。

```dart
// 容错处理示例
userId: json['userId'] is int ? json['userId'] as int : int.tryParse(json['userId'].toString()),
```