# API HTTP 客户端详解

## 概述

`ApiClient` 是基于 [Dio](https://pub.dev/packages/dio) 封装的 HTTP 客户端，通过 Riverpod Provider 管理生命周期，提供类型安全的请求方法。

## 初始化配置

```dart
final dioProvider = Provider<Dio>((ref) {
  final dio = Dio(
    BaseOptions(
      baseUrl: AppConstants.baseUrl,           // 'http://localhost:48080/admin-api'
      connectTimeout: Duration(milliseconds: 15000),
      receiveTimeout: Duration(milliseconds: 15000),
      headers: {
        'Content-Type': 'application/json',
        'tenant-id': '1',
      },
    ),
  );

  dio.interceptors.addAll([
    AuthInterceptor(ref),    // 认证拦截器
    ErrorInterceptor(),      // 错误处理拦截器
    ApiLogInterceptor(),     // 日志拦截器
  ]);

  return dio;
});
```

## Provider 访问

```dart
// 在 Widget 中
final apiClient = ref.read(apiClientProvider);

// 在 StateNotifier 中
class MyNotifier extends StateNotifier<AsyncValue<Data>> {
  final Ref _ref;

  Future<void> fetchData() async {
    final api = _ref.read(apiClientProvider);
    // ...
  }
}
```

## 请求方法

### GET 请求

```dart
Future<ApiResponse<T>> get<T>(
  String path, {
  Map<String, dynamic>? queryParameters,
  T Function(dynamic)? fromJsonT,
  Options? options,
})
```

**示例：**

```dart
// 获取用户列表
final response = await apiClient.get<List<UserVO>>(
  '/system/user/page',
  queryParameters: {'pageNo': 1, 'pageSize': 10},
  fromJsonT: (json) => (json as List).map((e) => UserVO.fromJson(e)).toList(),
);

// 获取单个用户
final response = await apiClient.get<UserVO>(
  '/system/user/get',
  queryParameters: {'id': 1},
  fromJsonT: (json) => UserVO.fromJson(json as Map<String, dynamic>),
);
```

### POST 请求

```dart
Future<ApiResponse<T>> post<T>(
  String path, {
  dynamic data,
  Map<String, dynamic>? queryParameters,
  T Function(dynamic)? fromJsonT,
  Options? options,
})
```

**示例：**

```dart
// 创建用户
final response = await apiClient.post<UserVO>(
  '/system/user/create',
  data: {'username': 'admin', 'nickname': '管理员'},
  fromJsonT: (json) => UserVO.fromJson(json as Map<String, dynamic>),
);

// 登录
final response = await apiClient.post<LoginResult>(
  '/system/auth/login',
  data: {'username': 'admin', 'password': '123456'},
  fromJsonT: (json) => LoginResult.fromJson(json as Map<String, dynamic>),
);
```

### PUT 请求

```dart
Future<ApiResponse<T>> put<T>(
  String path, {
  dynamic data,
  Map<String, dynamic>? queryParameters,
  T Function(dynamic)? fromJsonT,
  Options? options,
})
```

**示例：**

```dart
// 更新用户
final response = await apiClient.put<void>(
  '/system/user/update',
  data: {'id': 1, 'nickname': '新昵称'},
);
```

### DELETE 请求

```dart
Future<ApiResponse<T>> delete<T>(
  String path, {
  dynamic data,
  Map<String, dynamic>? queryParameters,
  T Function(dynamic)? fromJsonT,
  Options? options,
})
```

**示例：**

```dart
// 删除用户
final response = await apiClient.delete<void>(
  '/system/user/delete',
  queryParameters: {'id': 1},
);
```

### 文件下载

```dart
Future<ApiResponse<void>> download(
  String path, {
  Map<String, dynamic>? queryParameters,
  String? savePath,
  ProgressCallback? onReceiveProgress,
})
```

**示例：**

```dart
final response = await apiClient.download(
  '/system/file/download',
  queryParameters: {'fileId': 'xxx'},
  savePath: '/path/to/save/file.pdf',
  onReceiveProgress: (received, total) {
    print('下载进度: ${(received / total * 100).toStringAsFixed(1)}%');
  },
);
```

## 响应处理

### ApiResponse 结构

```dart
class ApiResponse<T> {
  final int code;      // 状态码，0 表示成功
  final String msg;    // 消息
  final T? data;       // 数据

  bool get isSuccess => code == 0;
}
```

### 处理响应

```dart
final response = await apiClient.get<UserVO>('/user/info', fromJsonT: UserVO.fromJson);

if (response.isSuccess) {
  final user = response.data;
  print('用户名: ${user?.username}');
} else {
  print('请求失败: ${response.msg}');
}
```

### 错误处理

拦截器已将错误转换为友好消息，可直接使用：

```dart
try {
  final response = await apiClient.get<UserVO>('/user/info', fromJsonT: UserVO.fromJson);
  // 处理成功响应
} on DioException catch (e) {
  // e.message 已是友好错误消息
  print('错误: ${e.message}');
}
```

## 拦截器详解

### AuthInterceptor

**功能：**
1. 自动注入 `Authorization: Bearer <token>` 请求头
2. 自动注入 `tenant-id` 请求头
3. 401 响应时自动刷新 Token 并重试请求
4. 多请求并发时，Token 刷新请求会排队等待

**Token 刷新流程：**
```
请求 -> 401 -> 检查 refreshToken
                ├── 无 refreshToken -> 清除登录状态 -> 返回错误
                └── 有 refreshToken -> 刷新 Token
                                      ├── 成功 -> 更新 Token -> 重试原请求
                                      └── 失败 -> 清除登录状态 -> 返回错误
```

### ErrorInterceptor

**错误消息映射：**

| DioExceptionType | 友好消息 |
|------------------|----------|
| connectionTimeout | 网络连接超时 |
| sendTimeout | 网络连接超时 |
| receiveTimeout | 网络连接超时 |
| badResponse | 服务器返回的错误消息或 `服务器错误: ${statusCode}` |
| cancel | 请求已取消 |
| connectionError | 网络连接失败，请检查网络 |
| other | 未知错误 |

### ApiLogInterceptor

通过 `AppLog.network()` 输出日志，包含：
- 请求方法和 URL
- 请求头和请求体
- 响应状态码和响应体
- 错误信息

## 自定义配置

### 修改超时时间

编辑 `lib/app/core/constants/app_constants.dart`：

```dart
static const int connectTimeout = 30000;  // 30秒
static const int receiveTimeout = 30000;  // 30秒
```

### 添加自定义请求头

```dart
final response = await apiClient.get<UserVO>(
  '/user/info',
  options: Options(headers: {'X-Custom-Header': 'value'}),
  fromJsonT: UserVO.fromJson,
);
```

### 跳过认证拦截器

```dart
final response = await apiClient.get<PublicData>(
  '/public/data',
  options: Options(extra: {'skipAuth': true}),
);
```
