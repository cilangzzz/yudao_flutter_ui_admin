# 已知坑点

## 1. Token 刷新并发问题

### 问题描述

当多个请求同时返回 401 时，每个请求都可能尝试刷新 Token，导致重复刷新或 Token 失效。

### 解决方案

`AuthInterceptor` 已实现请求队列机制：

```dart
// 拦截器内部实现
bool _isRefreshing = false;
final List<_PendingRequest> _pendingRequests = [];

// 第一个 401 请求触发刷新
if (_isRefreshing) {
  // 后续请求加入等待队列
  _pendingRequests.add(_PendingRequest(err.requestOptions, handler));
  return;
}

_isRefreshing = true;
// 刷新成功后重试所有等待的请求
```

### 注意事项

- 确保 `refreshToken` 只使用一次
- 刷新失败后应清除登录状态并跳转登录页

---

## 2. JSON 序列化类型问题

### 问题描述

Dio 默认将响应解析为动态类型，直接使用可能导致类型错误：

```dart
// 问题代码
final response = await dio.get('/user/info');
final username = response.data['username']; // 可能报错
```

### 解决方案

使用 `ApiClient` 的泛型方法并提供 `fromJsonT`：

```dart
final response = await apiClient.get<UserVO>(
  '/user/info',
  fromJsonT: (json) => UserVO.fromJson(json as Map<String, dynamic>),
);
if (response.isSuccess && response.data != null) {
  final username = response.data!.username; // 类型安全
}
```

---

## 3. 超时时间设置

### 问题描述

默认超时时间为 15 秒，某些接口（如文件上传、报表导出）可能需要更长时间。

### 解决方案

针对特定请求设置超时：

```dart
final response = await apiClient.post<ExportResult>(
  '/report/export',
  data: params,
  options: Options(
    sendTimeout: Duration(minutes: 5),
    receiveTimeout: Duration(minutes: 5),
  ),
);
```

---

## 4. 租户 ID 遗漏

### 问题描述

后端要求请求头携带 `tenant-id`，遗漏会导致 400 错误。

### 解决方案

`AuthInterceptor` 已自动注入：

```dart
@override
void onRequest(RequestOptions options, RequestInterceptorHandler handler) {
  // 确保有租户ID
  options.headers['tenant-id'] ??= AppConstants.tenantId;
  handler.next(options);
}
```

但如果使用 `Options` 覆盖请求头，可能覆盖租户 ID：

```dart
// 错误：覆盖了默认请求头
final response = await apiClient.get(
  '/user/info',
  options: Options(headers: {'X-Custom': 'value'}), // 会丢失 tenant-id
);

// 正确：合并请求头
final response = await apiClient.get(
  '/user/info',
  options: Options(headers: {'X-Custom': 'value', 'tenant-id': '1'}),
);
```

---

## 5. 错误消息国际化

### 问题描述

`ErrorInterceptor` 返回的错误消息是硬编码的中文，不支持多语言。

### 当前实现

```dart
message = '网络连接超时';
message = '网络连接失败，请检查网络';
```

### 建议

使用国际化方案：

```dart
// 在 ErrorInterceptor 中
message = S.current.networkTimeout;
message = S.current.networkError;
```

---

## 6. baseUrl 硬编码

### 问题描述

`baseUrl` 硬编码在 `AppConstants` 中，切换环境需要修改代码。

### 当前实现

```dart
static const String baseUrl = 'http://localhost:48080/admin-api';
```

### 建议

使用环境变量或配置文件：

```dart
// 方案1: 使用 dotenv
static String get baseUrl => dotenv.env['API_BASE_URL'] ?? 'http://localhost:48080/admin-api';

// 方案2: 使用 --dart-define
static const String baseUrl = String.fromEnvironment(
  'API_BASE_URL',
  defaultValue: 'http://localhost:48080/admin-api',
);
```

运行时指定：

```bash
flutter run --dart-define=API_BASE_URL=https://api.example.com/admin-api
```

---

## 7. 深色主题适配不完整

### 问题描述

部分硬编码颜色在深色模式下显示异常。

### 示例

```dart
// 问题代码
Container(color: Colors.grey[50]) // 深色模式下太亮
```

### 解决方案

使用 `Theme.of(context)` 获取主题颜色：

```dart
Container(
  color: Theme.of(context).colorScheme.surfaceContainerLow,
)
```

---

## 8. 日志拦截器性能影响

### 问题描述

生产环境不应输出详细请求日志，可能影响性能和安全性。

### 建议

根据构建模式控制日志级别：

```dart
class ApiLogInterceptor extends Interceptor {
  @override
  void onRequest(RequestOptions options, RequestInterceptorHandler handler) {
    if (kDebugMode) {
      AppLog.network(...);
    }
    handler.next(options);
  }
}
```

---

## 9. 取消请求未处理

### 问题描述

页面销毁时未取消进行中的请求，可能导致内存泄漏或 setState 错误。

### 解决方案

使用 `CancelToken`：

```dart
class _MyPageState extends State<MyPage> {
  final CancelToken _cancelToken = CancelToken();

  @override
  void dispose() {
    _cancelToken.cancel('页面已销毁');
    super.dispose();
  }

  Future<void> fetchData() async {
    final response = await apiClient.get(
      '/data',
      options: Options(extra: {'cancelToken': _cancelToken}),
    );
  }
}
```

---

## 10. Material 3 兼容性

### 问题描述

`AppTheme` 使用 Material 3，部分第三方组件可能未适配。

### 解决方案

如遇兼容问题，可降级到 Material 2：

```dart
static ThemeData lightTheme = ThemeData(
  useMaterial3: false, // 禁用 Material 3
  primarySwatch: Colors.blue,
  // ...
);
```
