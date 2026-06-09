# 日志 API (Log API)

## 概述

日志 API 提供 API 访问日志和错误日志的查询、导出、状态管理等功能。

**源码文件**: `lib/api/infra/api_access_log_api.dart`, `lib/api/infra/api_error_log_api.dart`  
**模型文件**: `lib/models/infra/api_access_log.dart`, `lib/models/infra/api_error_log.dart`

## API 类: ApiAccessLogApi

### 依赖注入

```dart
final apiAccessLogApiProvider = Provider<ApiAccessLogApi>((ref) {
  return ApiAccessLogApi(ref.watch(apiClientProvider));
});
```

## 端点详情

### 1. 分页查询 API 访问日志

```dart
Future<ApiResponse<PageResult<ApiAccessLog>>> getApiAccessLogPage(Map<String, dynamic> params)
```

- **路径**: `/infra/api-access-log/page`
- **方法**: GET
- **参数**: 
  - `pageNo`: 页码
  - `pageSize`: 每页数量
  - `traceId`: 链路追踪ID (可选)
  - `userId`: 用户ID (可选)
  - `applicationName`: 应用名称 (可选)
  - `requestMethod`: 请求方法 (可选)
  - `requestUrl`: 请求URL (可选)
  - `beginTime`: 开始时间范围 (可选)
  - `endTime`: 结束时间范围 (可选)
  - `resultCode`: 结果码 (可选)

### 2. 导出 API 访问日志

```dart
Future<ApiResponse<void>> exportApiAccessLog(Map<String, dynamic> params)
```

- **路径**: `/infra/api-access-log/export-excel`
- **方法**: GET
- **说明**: 导出 Excel 文件

---

## API 类: ApiErrorLogApi

### 依赖注入

```dart
final apiErrorLogApiProvider = Provider<ApiErrorLogApi>((ref) {
  return ApiErrorLogApi(ref.watch(apiClientProvider));
});
```

## 端点详情

### 1. 分页查询 API 错误日志

```dart
Future<ApiResponse<PageResult<ApiErrorLog>>> getApiErrorLogPage(Map<String, dynamic> params)
```

- **路径**: `/infra/api-error-log/page`
- **方法**: GET
- **参数**: 
  - `pageNo`: 页码
  - `pageSize`: 每页数量
  - `traceId`: 链路追踪ID (可选)
  - `userId`: 用户ID (可选)
  - `applicationName`: 应用名称 (可选)
  - `requestMethod`: 请求方法 (可选)
  - `requestUrl`: 请求URL (可选)
  - `exceptionTime`: 异常时间范围 (可选)
  - `processStatus`: 处理状态 (可选)

### 2. 更新错误日志处理状态

```dart
Future<ApiResponse<void>> updateApiErrorLogStatus(int id, int processStatus)
```

- **路径**: `/infra/api-error-log/update-status`
- **方法**: PUT
- **参数**: 
  - `id`: 日志ID
  - `processStatus`: 处理状态 (0=待处理, 1=已处理, 2=已忽略)

### 3. 导出 API 错误日志

```dart
Future<ApiResponse<void>> exportApiErrorLog(Map<String, dynamic> params)
```

- **路径**: `/infra/api-error-log/export-excel`
- **方法**: GET

## 数据模型

### ApiAccessLog (API 访问日志)

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int? | 主键ID |
| traceId | String? | 链路追踪ID |
| userId | int? | 用户ID |
| userType | int? | 用户类型 |
| applicationName | String? | 应用名称 |
| requestMethod | String? | 请求方法 (GET/POST等) |
| requestParams | String? | 请求参数 |
| responseBody | String? | 响应体 |
| requestUrl | String? | 请求URL |
| userIp | String? | 用户IP |
| userAgent | String? | 用户代理 |
| operateModule | String? | 操作模块 |
| operateName | String? | 操作名称 |
| operateType | int? | 操作类型 |
| beginTime | String? | 开始时间 |
| endTime | String? | 结束时间 |
| duration | int? | 执行时长 (毫秒) |
| resultCode | int? | 结果码 |
| resultMsg | String? | 结果消息 |
| createTime | String? | 创建时间 |

### ApiErrorLog (API 错误日志)

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int? | 主键ID |
| traceId | String? | 链路追踪ID |
| userId | int? | 用户ID |
| userType | int? | 用户类型 |
| applicationName | String? | 应用名称 |
| requestMethod | String? | 请求方法 |
| requestParams | String? | 请求参数 |
| requestUrl | String? | 请求URL |
| userIp | String? | 用户IP |
| userAgent | String? | 用户代理 |
| exceptionTime | String? | 异常时间 |
| exceptionName | String? | 异常名称 |
| exceptionMessage | String? | 异常消息 |
| exceptionRootCauseMessage | String? | 根因异常消息 |
| exceptionStackTrace | String? | 异常堆栈 |
| exceptionClassName | String? | 异常类名 |
| exceptionFileName | String? | 异常文件名 |
| exceptionMethodName | String? | 异常方法名 |
| exceptionLineNumber | int? | 异常行号 |
| processUserId | int? | 处理人ID |
| processStatus | int? | 处理状态 |
| processTime | String? | 处理时间 |
| resultCode | int? | 结果码 |

### ApiErrorLogProcessStatus (处理状态常量)

```dart
class ApiErrorLogProcessStatus {
  static const int init = 0;    // 待处理
  static const int done = 1;    // 已处理
  static const int ignore = 2;  // 已忽略
}
```

## 使用示例

### 访问日志查询

```dart
// 查询今日访问日志
final logs = await apiAccessLogApi.getApiAccessLogPage({
  'pageNo': 1,
  'pageSize': 50,
  'beginTime': [DateTime.now().toString()],
});

// 根据链路ID追踪
final traceLogs = await apiAccessLogApi.getApiAccessLogPage({
  'traceId': 'abc123',
});

// 导出日志
await apiAccessLogApi.exportApiAccessLog({
  'beginTime': ['2024-01-01'],
  'endTime': ['2024-01-31'],
});
```

### 错误日志处理

```dart
// 查询未处理的错误日志
final errors = await apiErrorLogApi.getApiErrorLogPage({
  'pageNo': 1,
  'pageSize': 20,
  'processStatus': ApiErrorLogProcessStatus.init,
});

// 标记为已处理
await apiErrorLogApi.updateApiErrorLogStatus(
  errors.data!.list.first.id!,
  ApiErrorLogProcessStatus.done,
);

// 标记为已忽略
await apiErrorLogApi.updateApiErrorLogStatus(1, ApiErrorLogProcessStatus.ignore);
```

## 日志分析建议

1. **性能分析**: 关注 `duration` 字段，找出慢请求
2. **错误追踪**: 使用 `traceId` 关联访问日志和错误日志
3. **用户行为**: 通过 `userId` + `requestUrl` 分析用户操作路径
4. **异常定位**: 查看 `exceptionStackTrace` 定位代码问题