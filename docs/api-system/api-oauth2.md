# OAuth2 API

> 包含 OAuth2 客户端、令牌、开放接口、社交登录的 API 接口

## OAuth2ClientApi - OAuth2.0 客户端管理

### 类定义

```dart
class OAuth2ClientApi {
  final ApiClient _client;
  OAuth2ClientApi(this._client);
}
```

### Provider

```dart
final oauth2ClientApiProvider = Provider<OAuth2ClientApi>((ref) {
  return OAuth2ClientApi(ref.watch(apiClientProvider));
});
```

### API 端点

| 方法 | 端点 | HTTP | 说明 |
|------|------|------|------|
| getOAuth2ClientPage | `/system/oauth2-client/page` | GET | 查询客户端列表 |
| getOAuth2Client | `/system/oauth2-client/get` | GET | 查询客户端详情 |
| createOAuth2Client | `/system/oauth2-client/create` | POST | 新增客户端 |
| updateOAuth2Client | `/system/oauth2-client/update` | PUT | 修改客户端 |
| deleteOAuth2Client | `/system/oauth2-client/delete` | DELETE | 删除客户端 |
| deleteOAuth2ClientList | `/system/oauth2-client/delete-list` | DELETE | 批量删除客户端 |

---

## OAuth2TokenApi - OAuth2.0 令牌管理

### 类定义

```dart
class OAuth2TokenApi {
  final ApiClient _client;
  OAuth2TokenApi(this._client);
}
```

### Provider

```dart
final oauth2TokenApiProvider = Provider<OAuth2TokenApi>((ref) {
  return OAuth2TokenApi(ref.watch(apiClientProvider));
});
```

### API 端点

| 方法 | 端点 | HTTP | 说明 |
|------|------|------|------|
| getOAuth2TokenPage | `/system/oauth2-token/page` | GET | 查询令牌列表 |
| deleteOAuth2Token | `/system/oauth2-token/delete` | DELETE | 删除令牌（强制下线） |

### 方法详情

#### deleteOAuth2Token - 删除令牌

```dart
Future<ApiResponse<void>> deleteOAuth2Token(String accessToken)
```

**参数**: `accessToken` - 访问令牌

**说明**: 删除令牌会强制用户下线

---

## OAuth2OpenApi - OAuth2.0 开放接口

### 类定义

```dart
class OAuth2OpenApi {
  final ApiClient _client;
  OAuth2OpenApi(this._client);
}
```

### Provider

```dart
final oauth2OpenApiProvider = Provider<OAuth2OpenApi>((ref) {
  return OAuth2OpenApi(ref.watch(apiClientProvider));
});
```

### API 端点

| 方法 | 端点 | HTTP | 说明 |
|------|------|------|------|
| getAuthorize | `/system/oauth2/authorize` | GET | 获得授权信息 |
| authorize | `/system/oauth2/authorize` | POST | 发起授权 |

### 方法详情

#### getAuthorize - 获得授权信息

```dart
Future<ApiResponse<OAuth2AuthorizeInfo>> getAuthorize(String clientId)
```

**参数**: `clientId` - 客户端ID

**返回**: `OAuth2AuthorizeInfo` - 授权信息

#### authorize - 发起授权

```dart
Future<ApiResponse<String>> authorize({
  required String responseType,
  required String clientId,
  required String redirectUri,
  required String state,
  required bool autoApprove,
  required List<String> checkedScopes,
  required List<String> uncheckedScopes,
})
```

**参数**

| 字段 | 类型 | 说明 |
|------|------|------|
| responseType | String | 响应类型 (code) |
| clientId | String | 客户端ID |
| redirectUri | String | 回调地址 |
| state | String | 状态参数 |
| autoApprove | bool | 自动授权 |
| checkedScopes | List<String> | 已选权限范围 |
| uncheckedScopes | List<String> | 未选权限范围 |

**返回**: `String` - 授权码或重定向URL

---

## SocialClientApi - 社交客户端管理

### 类定义

```dart
class SocialClientApi {
  final ApiClient _client;
  SocialClientApi(this._client);
}
```

### Provider

```dart
final socialClientApiProvider = Provider<SocialClientApi>((ref) {
  return SocialClientApi(ref.watch(apiClientProvider));
});
```

### API 端点

| 方法 | 端点 | HTTP | 说明 |
|------|------|------|------|
| getSocialClientPage | `/system/social-client/page` | GET | 查询社交客户端列表 |
| getSocialClient | `/system/social-client/get` | GET | 查询社交客户端详情 |
| createSocialClient | `/system/social-client/create` | POST | 新增社交客户端 |
| updateSocialClient | `/system/social-client/update` | PUT | 修改社交客户端 |
| deleteSocialClient | `/system/social-client/delete` | DELETE | 删除社交客户端 |
| deleteSocialClientList | `/system/social-client/delete-list` | DELETE | 批量删除社交客户端 |

---

## SocialUserApi - 社交用户管理

### 类定义

```dart
class SocialUserApi {
  final ApiClient _client;
  SocialUserApi(this._client);
}
```

### Provider

```dart
final socialUserApiProvider = Provider<SocialUserApi>((ref) {
  return SocialUserApi(ref.watch(apiClientProvider));
});
```

### API 端点

| 方法 | 端点 | HTTP | 说明 |
|------|------|------|------|
| getSocialUserPage | `/system/social-user/page` | GET | 查询社交用户列表 |
| getSocialUser | `/system/social-user/get` | GET | 查询社交用户详情 |
| socialBind | `/system/social-user/bind` | POST | 社交绑定 |
| socialUnbind | `/system/social-user/unbind` | DELETE | 取消社交绑定 |
| getBindSocialUserList | `/system/social-user/get-bind-list` | GET | 获得绑定社交用户列表 |

### 方法详情

#### socialBind - 社交绑定

```dart
Future<ApiResponse<bool>> socialBind(SocialUserBindReq data)
```

**参数**: `SocialUserBindReq`

| 字段 | 类型 | 说明 |
|------|------|------|
| type | int | 社交平台类型 |
| redirectUri | String | 回调地址 |
| state | String | 状态参数 |

#### socialUnbind - 取消社交绑定

```dart
Future<ApiResponse<bool>> socialUnbind(SocialUserUnbindReq data)
```

**参数**: `SocialUserUnbindReq`

| 字段 | 类型 | 说明 |
|------|------|------|
| type | int | 社交平台类型 |

#### getBindSocialUserList - 获得绑定社交用户列表

```dart
Future<ApiResponse<List<SocialUser>>> getBindSocialUserList()
```

**返回**: 当前用户已绑定的社交账号列表

---

## 数据模型

### OAuth2Client 字段

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int | 客户端ID |
| clientId | String | 客户端标识 |
| secret | String | 客户端密钥 |
| name | String | 客户端名称 |
| logo | String? | Logo |
| authorizedGrantTypes | List<String> | 授权类型 |
| scopes | List<String> | 权限范围 |
| autoApproveScopes | List<String> | 自动授权范围 |
| redirectUris | List<String> | 回调地址 |
| accessTokenValiditySeconds | int | 访问令牌有效期 |
| refreshTokenValiditySeconds | int | 刷新令牌有效期 |

### OAuth2Token 字段

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int | 令牌ID |
| accessToken | String | 访问令牌 |
| refreshToken | String | 刷新令牌 |
| userId | int | 用户ID |
| clientId | String | 客户端ID |
| expiresTime | DateTime | 过期时间 |
| createTime | DateTime | 创建时间 |

### SocialUser 字段

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int | 社交用户ID |
| type | int | 社交平台类型 |
| openid | String | 社交平台 openid |
| nickname | String | 昵称 |
| avatar | String | 头像 |
| userId | int? | 绑定用户ID |

---

## 使用示例

### 创建 OAuth2 客户端

```dart
final clientApi = ref.read(oauth2ClientApiProvider);

await clientApi.createOAuth2Client(OAuth2Client(
  clientId: 'test-client',
  secret: 'test-secret',
  name: '测试应用',
  authorizedGrantTypes: ['authorization_code', 'refresh_token'],
  scopes: ['read', 'write'],
  redirectUris: ['http://localhost:8080/callback'],
  accessTokenValiditySeconds: 3600,
  refreshTokenValiditySeconds: 86400,
));
```

### OAuth2 授权流程

```dart
final openApi = ref.read(oauth2OpenApiProvider);

// 1. 获取授权信息
final authInfo = await openApi.getAuthorize('test-client');

// 2. 用户同意授权
final result = await openApi.authorize(
  responseType: 'code',
  clientId: 'test-client',
  redirectUri: 'http://localhost:8080/callback',
  state: 'random_state',
  autoApprove: false,
  checkedScopes: ['read'],
  uncheckedScopes: ['write'],
);
```

### 强制用户下线

```dart
final tokenApi = ref.read(oauth2TokenApiProvider);

await tokenApi.deleteOAuth2Token('access_token_xxx');
```

### 绑定社交账号

```dart
final socialUserApi = ref.read(socialUserApiProvider);

await socialUserApi.socialBind(SocialUserBindReq(
  type: 1, // 微信
  redirectUri: 'http://localhost:8080/bind-callback',
  state: 'bind_state',
));
```

### 解绑社交账号

```dart
await socialUserApi.socialUnbind(SocialUserUnbindReq(
  type: 1, // 微信
));
```
