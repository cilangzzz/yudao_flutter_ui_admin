# models-common 模块

通用数据模型模块，提供 API 响应和分页相关的核心数据结构。

## 模块概述

| 项目 | 说明 |
|------|------|
| 路径 | `lib/models/common/` |
| 文件数 | 3 |
| 主要用途 | API 响应封装、分页参数与结果处理 |

## 类索引

| 类名 | 文件 | 用途 |
|------|------|------|
| `ApiResponse<T>` | api_response.dart | API 统一响应格式 |
| `PageParam` | page_param.dart | 分页请求参数 |
| `PageResult<T>` | page_result.dart | 分页响应结果 |

## ApiResponse 结构

泛型响应包装类，用于统一处理 API 返回数据。

```dart
class ApiResponse<T> {
  final int code;    // 状态码，0 表示成功
  final String msg;  // 消息
  final T? data;     // 业务数据
}
```

**主要成员:**

| 成员 | 类型 | 说明 |
|------|------|------|
| `code` | `int` | 状态码，0=成功，非0=失败 |
| `msg` | `String` | 响应消息 |
| `data` | `T?` | 业务数据，可空 |
| `isSuccess` | `bool` | 快捷判断 `code == 0` |
| `fromJson()` | factory | 从 JSON 解析，支持泛型 |
| `toJson()` | method | 序列化为 JSON |

**特殊兼容:**

`fromJson` 方法兼容两种响应格式：
- 标准格式: `{ "code": 0, "msg": "success", "data": {...} }`
- httpbin 格式: 无 code/msg 字段时视为成功，数据从 `json` 字段读取

## PageParam 结构

分页请求参数类。

```dart
class PageParam {
  final int pageNum;   // 页码，从 1 开始
  final int pageSize;  // 每页数量，默认 10
}
```

**主要成员:**

| 成员 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `pageNum` | `int` | 1 | 当前页码 |
| `pageSize` | `int` | 10 | 每页条数 |
| `toJson()` | method | - | 转为请求参数，字段名为 `pageNo` |

**注意:** `toJson()` 输出字段为 `pageNo` 而非 `pageNum`，适配后端接口规范。

## PageResult 结构

分页响应结果类。

```dart
class PageResult<T> {
  final List<T> list;  // 数据列表
  final int total;     // 总记录数
}
```

**主要成员:**

| 成员 | 类型 | 说明 |
|------|------|------|
| `list` | `List<T>` | 当前页数据列表 |
| `total` | `int` | 总记录数 |
| `isEmpty` | `bool` | 列表是否为空 |
| `isNotEmpty` | `bool` | 列表是否非空 |
| `fromJson()` | factory | 从 JSON 解析，支持泛型转换 |
| `map<R>()` | method | 转换列表元素类型 |

## 使用示例

### 1. 处理 API 响应

```dart
// 解析响应
final response = ApiResponse<User>.fromJson(
  jsonData,
  (json) => User.fromJson(json),
);

// 判断成功并获取数据
if (response.isSuccess) {
  final user = response.data;
  print('用户: ${user?.name}');
} else {
  print('错误: ${response.msg}');
}
```

### 2. 构建分页请求

```dart
// 默认分页
final param = PageParam();

// 自定义分页
final param = PageParam(pageNum: 2, pageSize: 20);

// 转为请求参数
final queryParams = param.toJson();
// => { "pageNo": 2, "pageSize": 20 }
```

### 3. 处理分页结果

```dart
// 解析分页结果
final result = PageResult<User>.fromJson(
  jsonData,
  (json) => User.fromJson(json),
);

// 使用数据
print('共 ${result.total} 条记录');
for (final user in result.list) {
  print(user.name);
}

// 类型转换
final dtos = result.map((user) => UserDto.fromUser(user));
```

## 依赖关系

```
models/common/
├── api_response.dart  (独立，无依赖)
├── page_param.dart    (独立，无依赖)
└── page_result.dart   (独立，无依赖)
```

三个类相互独立，无内部依赖关系，可单独引用。

## 相关文档

- [data-model.md](./data-model.md) - 数据模型详细说明
- [pitfalls.md](./pitfalls.md) - 已知坑点与注意事项
