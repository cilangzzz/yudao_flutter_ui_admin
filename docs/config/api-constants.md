# API 常量配置详情

## 文件位置

`lib/app/core/constants/app_constants.dart`

---

## 完整配置列表

### API 基础配置

| 常量名 | 类型 | 值 | 说明 |
|-------|------|-----|------|
| `baseUrl` | String | `http://localhost:48080/admin-api` | API 基础地址 |

### 租户配置

| 常量名 | 类型 | 值 | 说明 |
|-------|------|-----|------|
| `tenantId` | String | `1` | 默认租户 ID |

### Token 存储键

| 常量名 | 类型 | 值 | 说明 |
|-------|------|-----|------|
| `tokenKey` | String | `access_token` | 访问令牌存储键 |
| `refreshTokenKey` | String | `refresh_token` | 刷新令牌存储键 |

### 用户信息存储键

| 常量名 | 类型 | 值 | 说明 |
|-------|------|-----|------|
| `userInfoKey` | String | `user_info` | 用户信息存储键 |
| `menuInfoKey` | String | `menu_info` | 菜单信息存储键 |

### 超时配置

| 常量名 | 类型 | 值 | 说明 |
|-------|------|-----|------|
| `connectTimeout` | int | `15000` | 连接超时（毫秒） |
| `receiveTimeout` | int | `15000` | 接收超时（毫秒） |

### 分页配置

| 常量名 | 类型 | 值 | 说明 |
|-------|------|-----|------|
| `defaultPageSize` | int | `10` | 默认每页条数 |
| `defaultPageNum` | int | `1` | 默认页码 |

---

## 源码

```dart
/// 应用常量配置
class AppConstants {
  AppConstants._();

  /// API 基础地址
  static const String baseUrl = 'http://localhost:48080/admin-api';

  /// 租户ID
  static const String tenantId = '1';

  /// Token 存储键
  static const String tokenKey = 'access_token';
  static const String refreshTokenKey = 'refresh_token';

  /// 用户信息存储键
  static const String userInfoKey = 'user_info';

  /// 菜单信息存储键
  static const String menuInfoKey = 'menu_info';

  /// 默认超时时间（毫秒）
  static const int connectTimeout = 15000;
  static const int receiveTimeout = 15000;

  /// 分页默认配置
  static const int defaultPageSize = 10;
  static const int defaultPageNum = 1;
}
```

---

## 使用示例

### 在 Dio 中使用超时配置

```dart
final dio = Dio(BaseOptions(
  baseUrl: AppConstants.baseUrl,
  connectTimeout: Duration(milliseconds: AppConstants.connectTimeout),
  receiveTimeout: Duration(milliseconds: AppConstants.receiveTimeout),
));
```

### 添加租户 ID 到请求头

```dart
dio.interceptors.add(InterceptorsWrapper(
  onRequest: (options, handler) {
    options.headers['tenant-id'] = AppConstants.tenantId;
    return handler.next(options);
  },
));
```

### 存储 Token

```dart
await storage.write(key: AppConstants.tokenKey, value: token);
```

---

## 配置项说明

### baseUrl

后端 API 服务地址，需要根据部署环境修改：
- 开发环境：`http://localhost:48080/admin-api`
- 生产环境：需替换为实际服务器地址

### tenantId

多租户系统的租户标识，默认为 `1`。
如需支持多租户，应在登录时动态获取。

### 超时配置

- `connectTimeout`：建立连接的最长等待时间
- `receiveTimeout`：接收响应的最长等待时间

建议根据网络环境调整，移动端可适当增大。

### 分页配置

用于列表页面的默认分页参数，可根据业务需求调整。
