# 已知坑点

> 开发过程中需要注意的问题和最佳实践

## Token 管理

### 1. Token 过期处理

**问题**: accessToken 过期后需要使用 refreshToken 刷新,但刷新逻辑需要开发者自行实现。

**建议**:

```dart
// 在 ApiClient 拦截器中处理 401 响应
class AuthInterceptor extends Interceptor {
  @override
  void onError(DioError err, ErrorInterceptorHandler handler) {
    if (err.response?.statusCode == 401) {
      // 尝试刷新 token
      _refreshTokenAndRetry(err, handler);
      return;
    }
    super.onError(err, handler);
  }
}
```

### 2. Token 存储安全

**问题**: accessToken 和 refreshToken 需要安全存储,避免明文保存。

**建议**: 使用 `flutter_secure_storage` 或类似安全存储方案:

```dart
import 'package:flutter_secure_storage/flutter_secure_storage.dart';

class TokenStorage {
  static const _accessTokenKey = 'access_token';
  static const _refreshTokenKey = 'refresh_token';
  
  final _storage = FlutterSecureStorage();
  
  Future<void> saveTokens(LoginResult result) async {
    await _storage.write(key: _accessTokenKey, value: result.accessToken);
    if (result.refreshToken != null) {
      await _storage.write(key: _refreshTokenKey, value: result.refreshToken);
    }
  }
}
```

---

## 登录流程

### 3. 验证码流程

**问题**: 登录前可能需要先获取并校验验证码,流程较复杂。

**正确流程**:

1. 调用 `getCaptcha()` 获取验证码
2. 用户完成验证码验证
3. 调用 `checkCaptcha()` 校验,获取 `captchaVerification`
4. 携带 `captchaVerification` 调用 `login()`

```dart
// 步骤1: 获取验证码
final captchaData = await authApi.getCaptcha({'type': 'block'});

// 步骤2-3: 用户完成验证并获取结果
// (根据具体验证码类型实现)

// 步骤4: 登录
final result = await authApi.login(LoginParams(
  username: 'admin',
  password: '123456',
  captchaVerification: captchaVerification,
));
```

### 4. 社交登录回调

**问题**: 社交登录的 OAuth 回调处理需要正确解析 URL 参数。

**建议**: 使用 `uni_links` 或类似库处理深层链接:

```dart
// 处理社交登录回调
void handleSocialCallback(Uri uri) {
  final code = uri.queryParameters['code'];
  final state = uri.queryParameters['state'];
  
  if (code != null && state != null) {
    authApi.socialLogin(SocialLoginParams(
      type: socialType, // 需要保存登录时的 type
      code: code,
      state: state,
    ));
  }
}
```

---

## 权限控制

### 5. 权限检查时机

**问题**: 权限信息需要在登录后立即获取,但可能失败或过期。

**建议**: 在应用启动和登录成功后都检查权限:

```dart
Future<void> initApp() async {
  final token = await tokenStorage.getAccessToken();
  if (token != null) {
    final result = await authApi.getAuthPermissionInfo();
    if (result.isSuccess) {
      // 保存权限信息到状态管理
      ref.read(permissionProvider.notifier).set(result.data!);
    } else {
      // Token 无效,清除并跳转登录
      await logout();
    }
  }
}
```

### 6. 菜单权限控制

**问题**: 菜单树可能包含无权限访问的节点。

**建议**: 使用递归过滤或后端返回已过滤的菜单:

```dart
List<MenuInfo> filterMenusByPermission(
  List<MenuInfo> menus,
  Set<String> permissions,
) {
  return menus.where((menu) {
    // 根据业务逻辑过滤
    // 例如检查 menu.permission 是否在 permissions 中
    return true; // 简化示例
  }).map((menu) {
    if (menu.children != null) {
      return MenuInfo(
        ...menu字段,
        children: filterMenusByPermission(menu.children!, permissions),
      );
    }
    return menu;
  }).toList();
}
```

---

## 错误处理

### 7. API 错误码

**问题**: 后端返回的错误码需要统一处理。

**建议**: 创建错误码枚举和处理函数:

```dart
enum ApiErrorCode {
  success(0),
  unauthorized(401),
  forbidden(403),
  notFound(404),
  serverError(500);
  
  final int code;
  const ApiErrorCode(this.code);
  
  static ApiErrorCode? fromCode(int code) {
    return values.firstWhereOrNull((e) => e.code == code);
  }
}

void handleApiError(ApiResponse response) {
  switch (ApiErrorCode.fromCode(response.code)) {
    case ApiErrorCode.unauthorized:
      // 跳转登录页
      break;
    case ApiErrorCode.forbidden:
      // 显示无权限提示
      break;
    default:
      // 显示通用错误
      print('Error: ${response.msg}');
  }
}
```

### 8. 网络异常处理

**问题**: 网络请求可能因网络问题失败,需要重试机制。

**建议**: 使用 `dio` 的重试拦截器或自定义重试逻辑:

```dart
// 使用 dio_retry_plus 或自定义拦截器
dio.interceptors.add(
  RetryInterceptor(
    dio: dio,
    retries: 3,
    retryDelays: const [
      Duration(seconds: 1),
      Duration(seconds: 2),
      Duration(seconds: 3),
    ],
  ),
);
```

---

## 类型安全

### 9. 空值处理

**问题**: 大部分字段可空,需要安全的空值处理。

**建议**: 使用 null-aware 操作符或默认值:

```dart
// 安全访问
final userName = permissionInfo.data?.user?.nickname ?? '未知用户';

// 列表安全访问
final roles = permissionInfo.data?.roles ?? [];
final hasAdmin = roles.contains('admin');
```

### 10. 类型转换

**问题**: API 返回的动态 JSON 需要正确转换。

**建议**: 使用 `fromJson` 工厂构造函数,并在转换时做类型检查:

```dart
factory LoginResult.fromJson(Map<String, dynamic> json) {
  return LoginResult(
    accessToken: json['accessToken'] as String? ?? '',
    // 确保 int 类型的安全转换
    userId: json['userId'] is int 
        ? json['userId'] 
        : int.tryParse(json['userId'].toString()),
  );
}
```

---

## 并发问题

### 11. 多次刷新 Token

**问题**: 多个请求同时 401 时,可能导致重复刷新 Token。

**建议**: 使用锁或标志位防止重复刷新:

```dart
class TokenRefresher {
  bool _isRefreshing = false;
  Completer<String>? _refreshCompleter;
  
  Future<String> refreshToken() async {
    if (_isRefreshing) {
      // 等待正在进行的刷新
      return _refreshCompleter!.future;
    }
    
    _isRefreshing = true;
    _refreshCompleter = Completer();
    
    try {
      final result = await authApi.refreshToken(oldRefreshToken);
      _refreshCompleter!.complete(result.data!.accessToken);
      return result.data!.accessToken;
    } catch (e) {
      _refreshCompleter!.completeError(e);
      rethrow;
    } finally {
      _isRefreshing = false;
      _refreshCompleter = null;
    }
  }
}
```

---

## 最佳实践总结

1. **Token 存储**: 使用安全存储,不要明文保存敏感信息
2. **错误处理**: 统一错误处理逻辑,区分网络错误和业务错误
3. **空值安全**: 始终处理可空字段,提供合理默认值
4. **权限缓存**: 缓存权限信息,避免频繁请求
5. **重试机制**: 对临时性错误实现合理的重试策略
6. **日志记录**: 开发环境记录 API 请求日志,生产环境关闭