# 注意事项与最佳实践

本文档记录 `models/system` 模块使用过程中的常见问题和最佳实践。

---

## 一、类型转换陷阱

### 1. ID字段类型不一致

后端返回的 ID 字段可能是 `int` 或 `String` 类型，模型采用安全解析策略:

```dart
// 正确: 模型已处理类型转换
id: json['id'] is int ? json['id'] : int.tryParse(json['id']?.toString() ?? '')

// 风险: 直接类型转换可能失败
id: json['id'] as int  // 如果后端返回String会抛异常
```

**建议**: 始终使用模型的 `fromJson` 方法，不要手动解析。

### 2. 时间字段格式差异

部分模型使用 `DateTime` 类型，部分使用 `String` 类型:

| 模型 | 时间字段类型 |
|------|-------------|
| `User` | `DateTime?` |
| `Role` | `DateTime?` |
| `Post` | `String?` |
| `Notice` | `String?` |

**建议**: 使用前需检查字段类型，必要时自行转换:

```dart
// String类型时间字段转换
final createTime = DateTime.tryParse(notice.createTime ?? '');

// DateTime类型直接使用
final loginDate = user.loginDate;
```

---

## 二、空值处理

### 1. 必填字段默认值

`fromJson` 方法对必填字段设置默认值:

```dart
username: json['username']?.toString() ?? '',  // 空字符串而非null
nickname: json['nickname']?.toString() ?? '',
```

**注意**: `User.username` 和 `User.nickname` 声明为非空 `String`，如果后端未返回，将得到空字符串而非 `null`。

### 2. 可选字段null安全

访问可选字段前应检查:

```dart
// 安全访问
if (user.deptId != null) {
  print('部门ID: ${user.deptId}');
}

// 使用操作符
final deptName = user.deptName ?? '未分配部门';
```

---

## 三、树形结构处理

### 1. 递归解析

`Menu`、`Dept`、`Area` 等模型支持树形结构，`fromJson` 递归解析子节点:

```dart
children: json['children'] != null
    ? (json['children'] as List<dynamic>)
        .map((e) => Menu.fromJson(e as Map<String, dynamic>))
        .toList()
    : null,
```

**注意**: 如果后端返回空数组 `[]` 而非 `null`，`children` 将为空列表而非 `null`。

### 2. 遍历树形结构

```dart
// 递归遍历菜单树
void traverseMenu(Menu menu, int depth) {
  print('${'  ' * depth}${menu.name}');
  if (menu.children != null) {
    for (final child in menu.children!) {
      traverseMenu(child, depth + 1);
    }
  }
}
```

---

## 四、序列化注意事项

### 1. toJson选择性输出

`toJson` 方法仅输出非空字段:

```dart
Map<String, dynamic> toJson() {
  return {
    if (id != null) 'id': id,  // 仅当id有值时输出
    'username': username,      // 必填字段始终输出
    ...
  };
}
```

**注意**: 这意味着 `toJson()` 结果可能不包含所有字段，与后端期望可能不一致。

### 2. 时间格式差异

`DateTime` 字段输出 ISO8601 格式:

```dart
if (createTime != null) 'createTime': createTime?.toIso8601String(),
```

后端可能期望其他格式(如 `yyyy-MM-dd HH:mm:ss`)，需要额外转换。

---

## 五、Simple变体使用场景

### 1. 适用场景

| 场景 | 推荐 |
|------|------|
| 下拉选择框 | Simple变体 |
| 列表展示 | 完整模型 |
| 详情页面 | 完整模型 |
| 表单提交 | 完整模型 |

### 2. 类型差异

Simple变体的 `id` 字段为必填 `int`，完整模型为可选 `int?`:

```dart
// SimpleUser - id为必填
final int id;

// User - id为可选
final int? id;
```

**建议**: Simple变体用于显示，完整模型用于数据操作。

---

## 六、copyWith方法

### 1. 使用场景

需要修改部分字段时使用 `copyWith`:

```dart
final updatedUser = user.copyWith(
  nickname: '新昵称',
  status: 0,
);
```

### 2. 未实现的模型

以下模型未提供 `copyWith` 方法:

- `Post`
- `Tenant`
- `TenantPackage`
- `Notice`
- `MailAccount`
- `MailTemplate`
- `MailLog`
- `SmsChannel`
- `SmsTemplate`
- `SmsLog`
- `NotifyTemplate`
- `NotifyMessage`
- `OAuth2Client`
- `OAuth2Token`
- `SocialClient`
- `SocialUser`
- `LoginLog`
- `OperateLog`

**建议**: 如需修改这些模型，手动创建新实例。

---

## 七、请求模型使用

### 1. 仅toJson无fromJson

以下请求模型仅用于发送请求:

- `UserExportParam`
- `MailSendReqVO`
- `SmsSendReqVO`
- `NotifySendReq`
- `AssignUserRoleReq`
- `AssignRoleMenuReq`
- `AssignRoleDataScopeReq`
- `SocialUserBindReq`
- `SocialUserUnbindReq`

**注意**: 这些模型没有 `fromJson` 方法，无法从响应解析。

### 2. 参数验证

请求模型未内置验证逻辑:

```dart
// 需手动验证
if (mailSendReq.toMails.isEmpty) {
  throw ArgumentError('收件人不能为空');
}
```

---

## 八、性能优化

### 1. 避免频繁fromJson

大量数据解析时考虑缓存:

```dart
// 批量解析
final users = jsonList.map((e) => User.fromJson(e)).toList();
```

### 2. 使用const构造函数

模型支持 `const` 构造函数，可用于默认值:

```dart
const defaultUser = User(username: '', nickname: '');
```

---

## 九、扩展建议

### 1. 添加枚举类型

当前状态字段为 `int`，建议添加枚举:

```dart
enum UserStatus { normal(0), disabled(1) }

extension on UserStatus {
  int get value => switch (this) {
    UserStatus.normal => 0,
    UserStatus.disabled => 1,
  };
}
```

### 2. 添加equality方法

模型未实现 `==` 和 `hashCode`，建议使用 `equatable` 包:

```dart
class User extends Equatable {
  @override
  List<Object?> get props => [id, username, nickname];
}
```

---

## 十、常见错误

### 1. NoSuchMethodError

```dart
// 错误: children可能为null
menu.children!.first.name

// 正确
menu.children?.first?.name ?? ''
```

### 2. TypeError

```dart
// 错误: id可能为null
final id = user.id + 1

// 正确
final id = (user.id ?? 0) + 1
```

### 3. 空列表vs null混淆

```dart
// 错误判断
if (user.postIds == null) {  // 空列表[]不等于null
  // 不会进入
}

// 正确判断
if (user.postIds == null || user.postIds!.isEmpty) {
  // 无岗位
}
```