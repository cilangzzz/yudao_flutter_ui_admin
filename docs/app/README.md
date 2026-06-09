# App 模块文档

## 模块概述

`app` 模块是 Yudao Flutter Admin 项目的**核心配置层**，负责应用初始化、HTTP 客户端封装、拦截器链、常量配置和主题管理。该模块作为应用的基础设施层，为其他业务模块提供统一的配置和工具支持。

## 主要类索引

| 类名 | 职责 | 文件路径 |
|------|------|----------|
| `App` | 应用根组件，配置路由、主题、国际化 | `lib/app/app.dart` |
| `ApiClient` | HTTP 客户端封装，提供 GET/POST/PUT/DELETE 方法 | `lib/app/core/api_client.dart` |
| `AppConstants` | 应用常量配置（API地址、超时、存储键等） | `lib/app/core/constants/app_constants.dart` |
| `AuthInterceptor` | 认证拦截器，处理 Token 注入和自动刷新 | `lib/app/core/interceptors/auth_interceptor.dart` |
| `ErrorInterceptor` | 错误拦截器，统一错误消息处理 | `lib/app/core/interceptors/error_interceptor.dart` |
| `ApiLogInterceptor` | 日志拦截器，记录请求/响应日志 | `lib/app/core/interceptors/log_interceptor.dart` |
| `AppTheme` | 主题配置，定义浅色/深色主题 | `lib/app/theme/app_theme.dart` |
| `ApiResponse<T>` | API 响应泛型模型 | `lib/models/common/api_response.dart` |

## 核心组件说明

### 1. ApiClient

基于 Dio 封装的 HTTP 客户端，通过 Riverpod Provider 提供单例访问。

**特性：**
- 统一的 JSON 请求/响应处理
- 泛型响应解析 (`ApiResponse<T>`)
- 支持自定义 `fromJsonT` 转换器
- 文件下载支持

**Provider 使用：**
```dart
final apiClient = ref.read(apiClientProvider);
final response = await apiClient.get<UserVO>('/user/info', fromJsonT: UserVO.fromJson);
```

### 2. 拦截器链

拦截器按以下顺序执行：`AuthInterceptor` -> `ErrorInterceptor` -> `ApiLogInterceptor`

| 拦截器 | 功能 |
|--------|------|
| `AuthInterceptor` | 自动注入 `Authorization` 和 `tenant-id` 头；401 时自动刷新 Token 并重试 |
| `ErrorInterceptor` | 将 DioException 转换为友好错误消息 |
| `ApiLogInterceptor` | 通过 `AppLog.network` 记录请求日志 |

### 3. 常量配置 (AppConstants)

```dart
// API 配置
baseUrl: 'http://localhost:48080/admin-api'
tenantId: '1'
connectTimeout: 15000ms
receiveTimeout: 15000ms

// 存储键
tokenKey: 'access_token'
refreshTokenKey: 'refresh_token'
userInfoKey: 'user_info'
menuInfoKey: 'menu_info'
```

### 4. 主题配置 (AppTheme)

- 使用 Material 3 设计
- 主色调：`#1890FF` (蓝色)
- 支持浅色/深色主题自动切换
- 统一圆角 (8px) 和按钮样式

## 使用示例

### 发起 API 请求

```dart
class UserNotifier extends StateNotifier<AsyncValue<UserVO>> {
  final Ref _ref;

  UserNotifier(this._ref) : super(const AsyncValue.loading());

  Future<void> fetchUser() async {
    final api = _ref.read(apiClientProvider);
    final response = await api.get<UserVO>(
      '/system/user/profile',
      fromJsonT: (json) => UserVO.fromJson(json as Map<String, dynamic>),
    );

    if (response.isSuccess) {
      state = AsyncValue.data(response.data!);
    } else {
      state = AsyncValue.error(response.msg, StackTrace.current);
    }
  }
}
```

### 使用主题颜色

```dart
Container(
  color: AppTheme.primaryColor,
  child: Text('Primary Color'),
)
```

## 依赖关系

```
app/
  ├── core/
  │   ├── api_client.dart ──────► dio, flutter_riverpod
  │   ├── constants/
  │   │   └── app_constants.dart
  │   └── interceptors/
  │       ├── auth_interceptor.dart ──► accessStoreProvider, authApiProvider
  │       ├── error_interceptor.dart
  │       └── log_interceptor.dart ───► AppLog
  └── theme/
      └── app_theme.dart ─────────► flutter/material.dart

外部依赖:
  ├── models/common/api_response.dart
  ├── stores/access_store.dart
  ├── api/core/auth_api.dart
  ├── utils/app_log.dart
  └── router/router.dart
```

## 详细文档链接

- [API HTTP 客户端详解](./api-http.md) - ApiClient 完整使用指南
- [数据模型说明](./data-model.md) - ApiResponse 及相关模型
- [已知坑点](./pitfalls.md) - 开发中需要注意的问题
