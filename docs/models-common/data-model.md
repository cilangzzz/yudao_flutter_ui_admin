# 数据模型详情

本文档详细说明 models/common 模块中各数据类的结构和使用方式。

## ApiResponse<T>

### 类定义

```dart
class ApiResponse<T> {
  final int code;
  final String msg;
  final T? data;
}
```

### 构造函数

```dart
ApiResponse({
  required this.code,
  required this.msg,
  this.data,
})
```

### 工厂构造器

#### fromJson

```dart
factory ApiResponse.fromJson(
  Map<String, dynamic> json,
  T Function(dynamic)? fromJsonT,
)
```

**参数:**

| 参数 | 类型 | 说明 |
|------|------|------|
| `json` | `Map<String, dynamic>` | 原始 JSON 数据 |
| `fromJsonT` | `T Function(dynamic)?` | 泛型数据解析函数，可空 |

**解析逻辑:**

1. 检查是否存在 `code` 字段
2. 存在: 从 `code`/`msg`/`data` 读取
3. 不存在: 视为 httpbin 格式，`code=0`，`msg='success'`，数据从 `json` 字段读取

**示例:**

```dart
// 标准格式
final json = {
  'code': 0,
  'msg': 'success',
  'data': {'id': 1, 'name': 'Test'}
};

final response = ApiResponse<User>.fromJson(
  json,
  (data) => User.fromJson(data),
);

// httpbin 格式 (兼容测试)
final httpbinJson = {
  'json': {'id': 1, 'name': 'Test'}
};

final response2 = ApiResponse<User>.fromJson(
  httpbinJson,
  (data) => User.fromJson(data),
);
// code = 0, msg = 'success'
```

### 实例方法

#### toJson

```dart
Map<String, dynamic> toJson(Map<String, dynamic> Function(T)? toJsonT)
```

将响应对象序列化为 JSON。

```dart
final json = response.toJson((user) => user.toJson());
```

### 计算属性

| 属性 | 返回类型 | 说明 |
|------|----------|------|
| `isSuccess` | `bool` | 等价于 `code == 0` |

---

## PageParam

### 类定义

```dart
class PageParam {
  final int pageNum;
  final int pageSize;
}
```

### 构造函数

```dart
const PageParam({
  this.pageNum = 1,
  this.pageSize = 10,
})
```

**默认值:**

| 参数 | 默认值 |
|------|--------|
| `pageNum` | 1 |
| `pageSize` | 10 |

### 实例方法

#### toJson

```dart
Map<String, dynamic> toJson()
```

返回分页请求参数，**注意字段名映射**:

```dart
PageParam(pageNum: 2, pageSize: 20).toJson()
// => { 'pageNo': 2, 'pageSize': 20 }
```

| 对象字段 | JSON 字段 |
|----------|-----------|
| `pageNum` | `pageNo` |
| `pageSize` | `pageSize` |

#### copyWith

```dart
PageParam copyWith({
  int? pageNum,
  int? pageSize,
})
```

创建副本并修改部分字段:

```dart
final newParam = param.copyWith(pageNum: param.pageNum + 1);
```

---

## PageResult<T>

### 类定义

```dart
class PageResult<T> {
  final List<T> list;
  final int total;
}
```

### 构造函数

```dart
const PageResult({
  required this.list,
  required this.total,
})
```

### 工厂构造器

#### fromJson

```dart
factory PageResult.fromJson(
  Map<String, dynamic> json,
  T Function(dynamic) fromJsonT,
)
```

**参数:**

| 参数 | 类型 | 说明 |
|------|------|------|
| `json` | `Map<String, dynamic>` | 原始 JSON 数据 |
| `fromJsonT` | `T Function(dynamic)` | 列表元素解析函数 (必需) |

**JSON 格式要求:**

```json
{
  "list": [...],
  "total": 100
}
```

**示例:**

```dart
final result = PageResult<User>.fromJson(
  json,
  (data) => User.fromJson(data),
);
```

### 计算属性

| 属性 | 返回类型 | 说明 |
|------|----------|------|
| `isEmpty` | `bool` | `list.isEmpty` |
| `isNotEmpty` | `bool` | `list.isNotEmpty` |

### 实例方法

#### map<R>

```dart
PageResult<R> map<R>(R Function(T) mapper)
```

转换列表元素类型，保留 total:

```dart
final userResult = PageResult<User>(list: users, total: 100);
final dtoResult = userResult.map((user) => UserDto.fromUser(user));
// dtoResult.total == 100
```

### 泛型约束

- `T` 无约束，可以是任意类型
- 列表元素类型必须一致

---

## 类型组合使用

### 分页 API 完整流程

```dart
// 1. 构建请求参数
final param = PageParam(pageNum: 1, pageSize: 10);

// 2. 发送请求 (伪代码)
final response = await api.getUsers(param.toJson());

// 3. 解析外层响应
final apiResponse = ApiResponse<PageResult<User>>.fromJson(
  response.data,
  (json) => PageResult.fromJson(json, (e) => User.fromJson(e)),
);

// 4. 获取分页数据
if (apiResponse.isSuccess) {
  final pageResult = apiResponse.data!;
  print('共 ${pageResult.total} 条');
  for (final user in pageResult.list) {
    print(user.name);
  }
}
```

### 响应嵌套结构

```
ApiResponse<PageResult<User>>
├── code: int
├── msg: String
└── data: PageResult<User>
    ├── list: List<User>
    └── total: int
```
