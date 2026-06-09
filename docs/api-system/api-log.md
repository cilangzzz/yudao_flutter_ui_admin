# 日志 API

> 包含登录日志、操作日志的 API 接口

## LoginLogApi - 登录日志

### 类定义

```dart
class LoginLogApi {
  final ApiClient _client;
  LoginLogApi(this._client);
}
```

### Provider

```dart
final loginLogApiProvider = Provider<LoginLogApi>((ref) {
  return LoginLogApi(ref.watch(apiClientProvider));
});
```

### API 端点

| 方法 | 端点 | HTTP | 说明 |
|------|------|------|------|
| getLoginLogPage | `/system/login-log/page` | GET | 分页查询登录日志 |

### 方法详情

#### getLoginLogPage - 分页查询登录日志

```dart
Future<ApiResponse<PageResult<LoginLog>>> getLoginLogPage(Map<String, dynamic> params)
```

**参数**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| pageNo | int | 是 | 页码 |
| pageSize | int | 是 | 每页条数 |
| username | String? | 否 | 用户名 |
| status | int? | 否 | 登录状态 |
| ip | String? | 否 | IP地址 |
| createTime | List<String>? | 否 | 时间范围 |

---

## OperateLogApi - 操作日志

### 类定义

```dart
class OperateLogApi {
  final ApiClient _client;
  OperateLogApi(this._client);
}
```

### Provider

```dart
final operateLogApiProvider = Provider<OperateLogApi>((ref) {
  return OperateLogApi(ref.watch(apiClientProvider));
});
```

### API 端点

| 方法 | 端点 | HTTP | 说明 |
|------|------|------|------|
| getOperateLogPage | `/system/operate-log/page` | GET | 分页查询操作日志 |

### 方法详情

#### getOperateLogPage - 分页查询操作日志

```dart
Future<ApiResponse<PageResult<OperateLog>>> getOperateLogPage(Map<String, dynamic> params)
```

**参数**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| pageNo | int | 是 | 页码 |
| pageSize | int | 是 | 每页条数 |
| module | String? | 否 | 模块名称 |
| name | String? | 否 | 操作名称 |
| type | int? | 否 | 操作类型 |
| status | int? | 否 | 操作状态 |
| userId | int? | 否 | 用户ID |
| createTime | List<String>? | 否 | 时间范围 |

---

## 数据模型

### LoginLog 字段

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int | 日志ID |
| logType | int | 日志类型 |
| traceId | String | 链路追踪ID |
| username | String | 用户名 |
| result | int | 登录结果 |
| ip | String | IP地址 |
| userAgent | String | 用户代理 |
| createTime | DateTime | 登录时间 |

**登录结果枚举**

| 值 | 说明 |
|----|------|
| 0 | 成功 |
| 1 | 失败 |

### OperateLog 字段

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int | 日志ID |
| traceId | String | 链路追踪ID |
| userId | int | 用户ID |
| module | String | 模块名称 |
| name | String | 操作名称 |
| type | int | 操作类型 |
| content | String | 操作内容 |
| exts | Map<String, dynamic>? | 扩展数据 |
| requestMethod | String | 请求方法 |
| requestUrl | String | 请求地址 |
| requestParams | String | 请求参数 |
| responseBody | String | 响应结果 |
| status | int | 操作状态 |
| ip | String | IP地址 |
| userAgent | String | 用户代理 |
| duration | int | 执行时长(ms) |
| createTime | DateTime | 创建时间 |

**操作类型枚举**

| 值 | 说明 |
|----|------|
| 1 | 新增 |
| 2 | 修改 |
| 3 | 删除 |
| 4 | 导入 |
| 5 | 导出 |
| 6 | 其他 |

**操作状态枚举**

| 值 | 说明 |
|----|------|
| 0 | 成功 |
| 1 | 失败 |

---

## 使用示例

### 查询登录日志

```dart
final loginLogApi = ref.read(loginLogApiProvider);

final response = await loginLogApi.getLoginLogPage({
  'pageNo': 1,
  'pageSize': 10,
  'username': 'admin',
  'status': 0, // 成功
});

if (response.isSuccess) {
  final logs = response.data?.list ?? [];
  for (final log in logs) {
    print('用户 ${log.username} 于 ${log.createTime} 登录');
  }
}
```

### 查询操作日志

```dart
final operateLogApi = ref.read(operateLogApiProvider);

final response = await operateLogApi.getOperateLogPage({
  'pageNo': 1,
  'pageSize': 10,
  'module': '用户管理',
  'type': 2, // 修改
});

if (response.isSuccess) {
  final logs = response.data?.list ?? [];
  for (final log in logs) {
    print('${log.module} - ${log.name} - ${log.duration}ms');
  }
}
```

### 按时间范围查询

```dart
final response = await operateLogApi.getOperateLogPage({
  'pageNo': 1,
  'pageSize': 10,
  'createTime': ['2024-01-01 00:00:00', '2024-01-31 23:59:59'],
});
```

### 查询失败的操作日志

```dart
final response = await operateLogApi.getOperateLogPage({
  'pageNo': 1,
  'pageSize': 10,
  'status': 1, // 失败
});

if (response.isSuccess) {
  final failedLogs = response.data?.list ?? [];
  // 分析失败原因
  for (final log in failedLogs) {
    print('操作失败: ${log.name}');
    print('请求参数: ${log.requestParams}');
    print('响应结果: ${log.responseBody}');
  }
}
```

### 分析用户操作行为

```dart
final response = await operateLogApi.getOperateLogPage({
  'pageNo': 1,
  'pageSize': 100,
  'userId': 1, // 指定用户
});

if (response.isSuccess) {
  final logs = response.data?.list ?? [];

  // 统计操作类型
  final typeCount = <int, int>{};
  for (final log in logs) {
    typeCount[log.type] = (typeCount[log.type] ?? 0) + 1;
  }

  print('新增: ${typeCount[1] ?? 0} 次');
  print('修改: ${typeCount[2] ?? 0} 次');
  print('删除: ${typeCount[3] ?? 0} 次');
}
```
