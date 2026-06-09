# 已知坑点与注意事项

本文档记录 models/common 模块使用中的常见问题和坑点。

## ApiResponse

### 1. fromJsonT 参数可空导致类型推断失败

**问题:**

`fromJsonT` 参数类型为 `T Function(dynamic)?`，传入 `null` 时 `data` 可能未正确解析。

```dart
// 错误示例
final response = ApiResponse<User>.fromJson(json, null);
// response.data 可能是 Map 而非 User
```

**解决:**

始终传入解析函数，或手动处理 `data`:

```dart
// 正确方式
final response = ApiResponse<User>.fromJson(
  json,
  (data) => User.fromJson(data),
);

// 或手动转换
final response = ApiResponse.fromJson(json, null);
final user = User.fromJson(response.data as Map);
```

---

### 2. httpbin 兼容模式的隐式行为

**问题:**

当 JSON 无 `code` 字段时，自动视为成功 (`code=0`)，可能掩盖真实错误。

```dart
// httpbin 响应
final json = {'error': 'something wrong'};
final response = ApiResponse.fromJson(json, null);
// response.isSuccess == true (但实际是错误!)
```

**解决:**

使用 httpbin 测试环境时，确保响应格式正确，或在业务层增加额外校验。

---

### 3. data 字段为 null 时的处理

**问题:**

`data` 为可空类型 `T?`，直接访问可能为 null。

```dart
// 危险示例
final user = response.data.name; // 可能空指针
```

**解决:**

使用空安全操作:

```dart
final name = response.data?.name ?? '默认名称';

// 或先检查
if (response.data != null) {
  final user = response.data!;
}
```

---

## PageParam

### 1. toJson 字段名不一致

**问题:**

属性名为 `pageNum`，但 `toJson()` 输出为 `pageNo`。

```dart
final param = PageParam(pageNum: 2);
param.toJson(); // => { 'pageNo': 2, ... }
```

**原因:**

适配后端接口规范 (使用 `pageNo` 而非 `pageNum`)。

**解决:**

文档中明确说明，或自定义 `toQueryParam()` 方法统一命名。

---

### 2. 默认值硬编码

**问题:**

默认页码和页大小硬编码为 1 和 10，无法全局配置。

```dart
const PageParam(); // pageNum=1, pageSize=10
```

**解决:**

如需全局配置，建议创建工厂方法或配置类:

```dart
class PageConfig {
  static int defaultPageSize = 20;
}

PageParam createPageParam({int? pageNum, int? pageSize}) {
  return PageParam(
    pageNum: pageNum ?? 1,
    pageSize: pageSize ?? PageConfig.defaultPageSize,
  );
}
```

---

### 3. 缺少边界校验

**问题:**

`PageParam` 不校验 `pageNum` 和 `pageSize` 的有效性。

```dart
PageParam(pageNum: -1, pageSize: 0); // 合法但无意义
```

**解决:**

业务层自行校验:

```dart
if (param.pageNum < 1 || param.pageSize < 1) {
  throw ArgumentError('分页参数无效');
}
```

---

## PageResult

### 1. fromJsonT 参数必需

**问题:**

不同于 `ApiResponse`，`PageResult.fromJson` 的 `fromJsonT` 参数不可空。

```dart
factory PageResult.fromJson(
  Map<String, dynamic> json,
  T Function(dynamic) fromJsonT, // 必需
)
```

**原因:**

列表元素必须解析，无法直接推断类型。

**解决:**

确保始终传入解析函数:

```dart
final result = PageResult<User>.fromJson(
  json,
  (data) => User.fromJson(data),
);
```

---

### 2. map 方法不保留原列表的空安全特性

**问题:**

`map` 方法转换后，新列表的元素可能为 null（取决于 mapper 函数）。

```dart
final result = PageResult<User>(list: users, total: 10);
final names = result.map((user) => user.name); // PageResult<String>
```

**解决:**

确保 mapper 返回非空值，或使用可空泛型:

```dart
final names = result.map((user) => user.name); // PageResult<String>
// 或处理可能为 null 的情况
final nullableNames = result.map((user) => user.nickname);
```

---

### 3. total 与 list.length 可能不一致

**问题:**

`total` 和 `list.length` 由后端分别返回，可能存在不一致。

```dart
// 假设后端返回错误数据
// { "list": [...], "total": 999 }
print(result.total);      // 999
print(result.list.length); // 可能是 10
```

**解决:**

业务层不应假设 `total` 与 `list.length` 关系，仅在 UI 展示总数时使用 `total`。

---

### 4. 缺少分页元数据

**问题:**

`PageResult` 仅包含 `list` 和 `total`，缺少总页数、是否有下一页等信息。

**解决:**

在业务层扩展或计算:

```dart
extension PageResultExtension<T> on PageResult<T> {
  int totalPages(int pageSize) => (total / pageSize).ceil();
  bool hasNextPage(int currentPage, int pageSize) =>
      currentPage < totalPages(pageSize);
}
```

---

## 组合使用

### 1. 嵌套泛型解析复杂

**问题:**

`ApiResponse<PageResult<User>>` 的解析嵌套层次多，容易出错。

```dart
final response = ApiResponse<PageResult<User>>.fromJson(
  json,
  (data) => PageResult.fromJson(
    data,
    (e) => User.fromJson(e),
  ),
);
```

**解决:**

封装解析方法:

```dart
ApiResponse<PageResult<T>> parsePageResponse<T>(
  Map<String, dynamic> json,
  T Function(dynamic) fromJsonT,
) {
  return ApiResponse<PageResult<T>>.fromJson(
    json,
    (data) => PageResult.fromJson(data, fromJsonT),
  );
}

// 使用
final response = parsePageResponse(json, (e) => User.fromJson(e));
```

---

## 最佳实践建议

1. **统一错误处理**: 封装 `ApiResponse` 的错误处理逻辑，避免散落各处
2. **分页常量**: 定义全局分页配置，避免魔法数字
3. **类型安全**: 始终提供 `fromJsonT` 函数，避免运行时类型错误
4. **边界校验**: 在 Repository 或 Service 层校验分页参数
5. **文档同步**: 字段名差异（如 `pageNum` vs `pageNo`）需在团队文档中明确
