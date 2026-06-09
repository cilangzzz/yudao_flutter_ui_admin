# 数据模型说明

## ApiResponse<T>

API 统一响应模型，支持泛型数据解析。

### 类定义

```dart
class ApiResponse<T> {
  final int code;      // 状态码
  final String msg;    // 消息
  final T? data;       // 数据

  ApiResponse({
    required this.code,
    required this.msg,
    this.data,
  });

  bool get isSuccess => code == 0;
}
```

### 字段说明

| 字段 | 类型 | 说明 |
|------|------|------|
| `code` | `int` | 业务状态码，`0` 表示成功 |
| `msg` | `String` | 响应消息 |
| `data` | `T?` | 响应数据，可为任意类型 |

### 工厂构造函数

```dart
factory ApiResponse.fromJson(
  Map<String, dynamic> json,
  T Function(dynamic)? fromJsonT,
)
```

**解析逻辑：**

1. 标准 Yudao 响应格式：
   ```json
   {
     "code": 0,
     "msg": "success",
     "data": { ... }
   }
   ```

2. 兼容 httpbin 响应格式（无 code/msg 字段时视为成功）：
   ```json
   {
     "json": { ... }
   }
   ```

### 使用示例

#### 解析简单类型

```dart
final response = ApiResponse<String>.fromJson(
  {'code': 0, 'msg': 'success', 'data': 'hello'},
  null,
);
print(response.data); // 'hello'
```

#### 解析对象类型

```dart
class UserVO {
  final int id;
  final String username;

  UserVO({required this.id, required this.username});

  factory UserVO.fromJson(Map<String, dynamic> json) {
    return UserVO(
      id: json['id'] as int,
      username: json['username'] as String,
    );
  }
}

// 通过 ApiClient 调用
final response = await apiClient.get<UserVO>(
  '/system/user/get',
  queryParameters: {'id': 1},
  fromJsonT: (json) => UserVO.fromJson(json as Map<String, dynamic>),
);
```

#### 解析列表类型

```dart
final response = await apiClient.get<List<UserVO>>(
  '/system/user/list',
  fromJsonT: (json) => (json as List)
      .map((e) => UserVO.fromJson(e as Map<String, dynamic>))
      .toList(),
);
```

### toJson 方法

```dart
Map<String, dynamic> toJson(Map<String, dynamic> Function(T)? toJsonT)
```

将 ApiResponse 序列化为 JSON，支持自定义数据序列化：

```dart
final user = UserVO(id: 1, username: 'admin');
final response = ApiResponse(code: 0, msg: 'success', data: user);
final json = response.toJson((u) => {'id': u.id, 'username': u.username});
// {'code': 0, 'msg': 'success', 'data': {'id': 1, 'username': 'admin'}}
```

## 相关模型示例

### 分页响应

后端返回的分页数据结构：

```json
{
  "code": 0,
  "msg": "success",
  "data": {
    "list": [...],
    "total": 100
  }
}
```

建议创建分页模型：

```dart
class PageResult<T> {
  final List<T> list;
  final int total;

  PageResult({required this.list, required this.total});

  factory PageResult.fromJson(
    Map<String, dynamic> json,
    T Function(dynamic) fromJsonT,
  ) {
    return PageResult(
      list: (json['list'] as List).map(fromJsonT).toList(),
      total: json['total'] as int,
    );
  }
}

// 使用
final response = await apiClient.get<PageResult<UserVO>>(
  '/system/user/page',
  queryParameters: {'pageNo': 1, 'pageSize': 10},
  fromJsonT: (json) => PageResult.fromJson(
    json as Map<String, dynamic>,
    (e) => UserVO.fromJson(e as Map<String, dynamic>),
  ),
);
```

### 登录响应

```dart
class LoginResult {
  final String accessToken;
  final String refreshToken;
  final int expiresTime;

  LoginResult({
    required this.accessToken,
    required this.refreshToken,
    required this.expiresTime,
  });

  factory LoginResult.fromJson(Map<String, dynamic> json) {
    return LoginResult(
      accessToken: json['accessToken'] as String,
      refreshToken: json['refreshToken'] as String,
      expiresTime: json['expiresTime'] as int,
    );
  }
}
```

## 类型安全最佳实践

### 1. 为每个 API 响应创建模型类

```dart
// Good
final response = await apiClient.get<UserVO>(
  '/user/info',
  fromJsonT: (json) => UserVO.fromJson(json as Map<String, dynamic>),
);

// Bad
final response = await apiClient.get<Map<String, dynamic>>('/user/info', fromJsonT: null);
final username = response.data?['username']; // 不安全
```

### 2. 使用 freezed 或 json_serializable 生成代码

添加依赖：

```yaml
dependencies:
  freezed_annotation: ^2.4.0

dev_dependencies:
  build_runner: ^2.4.0
  freezed: ^2.4.0
  json_serializable: ^6.7.0
```

创建模型：

```dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'user_vo.freezed.dart';
part 'user_vo.g.dart';

@freezed
class UserVO with _$UserVO {
  const factory UserVO({
    required int id,
    required String username,
    String? nickname,
    String? avatar,
  }) = _UserVO;

  factory UserVO.fromJson(Map<String, dynamic> json) => _$UserVOFromJson(json);
}
```

运行代码生成：

```bash
flutter pub run build_runner build
```
