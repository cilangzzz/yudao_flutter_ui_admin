# 定时任务 API (Job API)

## 概述

定时任务 API 提供任务的创建、修改、删除、状态管理、手动触发等功能，以及任务执行日志的查询。

**源码文件**: `lib/api/infra/job_api.dart`, `lib/api/infra/job_log_api.dart`  
**模型文件**: `lib/models/infra/job.dart`, `lib/models/infra/job_log.dart`

## API 类: JobApi

### 依赖注入

```dart
final jobApiProvider = Provider<JobApi>((ref) {
  return JobApi(ref.watch(apiClientProvider));
});
```

## 端点详情

### 1. 分页查询定时任务

```dart
Future<ApiResponse<PageResult<Job>>> getJobPage(Map<String, dynamic> params)
```

- **路径**: `/infra/job/page`
- **方法**: GET
- **参数**: 
  - `pageNo`: 页码
  - `pageSize`: 每页数量
  - `name`: 任务名称 (可选)
  - `status`: 任务状态 (可选)
  - `handlerName`: 处理器名称 (可选)

### 2. 查询定时任务详情

```dart
Future<ApiResponse<Job>> getJob(int id)
```

- **路径**: `/infra/job/get`
- **方法**: GET
- **参数**: `id` - 任务ID

### 3. 新增定时任务

```dart
Future<ApiResponse<void>> createJob(Job data)
```

- **路径**: `/infra/job/create`
- **方法**: POST
- **请求体**: Job 对象

### 4. 修改定时任务

```dart
Future<ApiResponse<void>> updateJob(Job data)
```

- **路径**: `/infra/job/update`
- **方法**: PUT
- **请求体**: Job 对象

### 5. 删除定时任务

```dart
Future<ApiResponse<void>> deleteJob(int id)
```

- **路径**: `/infra/job/delete`
- **方法**: DELETE
- **参数**: `id` - 任务ID

### 6. 批量删除定时任务

```dart
Future<ApiResponse<void>> deleteJobList(List<int> ids)
```

- **路径**: `/infra/job/delete-list`
- **方法**: DELETE
- **参数**: `ids` - 任务ID列表 (逗号分隔)

### 7. 更新任务状态

```dart
Future<ApiResponse<void>> updateJobStatus(int id, int status)
```

- **路径**: `/infra/job/update-status`
- **方法**: PUT
- **参数**: 
  - `id`: 任务ID
  - `status`: 状态值 (0=正常, 1=暂停)

### 8. 立即执行任务

```dart
Future<ApiResponse<void>> triggerJob(int id)
```

- **路径**: `/infra/job/trigger`
- **方法**: PUT
- **参数**: `id` - 任务ID
- **说明**: 手动触发一次任务执行

### 9. 获取下 N 次执行时间

```dart
Future<ApiResponse<List<String>>> getJobNextTimes(int id)
```

- **路径**: `/infra/job/get_next_times`
- **方法**: GET
- **参数**: `id` - 任务ID
- **返回**: 下几次执行时间列表

---

## API 类: JobLogApi

### 依赖注入

```dart
final jobLogApiProvider = Provider<JobLogApi>((ref) {
  return JobLogApi(ref.watch(apiClientProvider));
});
```

## 端点详情

### 1. 分页查询任务日志

```dart
Future<ApiResponse<PageResult<JobLog>>> getJobLogPage(Map<String, dynamic> params)
```

- **路径**: `/infra/job-log/page`
- **方法**: GET
- **参数**: 
  - `pageNo`: 页码
  - `pageSize`: 每页数量
  - `jobId`: 任务ID (可选)
  - `status`: 执行状态 (可选)

### 2. 查询任务日志详情

```dart
Future<ApiResponse<JobLog>> getJobLog(int id)
```

- **路径**: `/infra/job-log/get`
- **方法**: GET
- **参数**: `id` - 日志ID

## 数据模型

### Job (定时任务模型)

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int? | 主键ID |
| name | String | 任务名称 |
| status | int | 任务状态 (0=正常, 1=暂停) |
| handlerName | String | 处理器名称 |
| handlerParam | String | 处理器参数 |
| cronExpression | String | Cron表达式 |
| retryCount | int | 重试次数 |
| retryInterval | int | 重试间隔 (毫秒) |
| monitorTimeout | int? | 监控超时时间 |
| createTime | String? | 创建时间 |
| nextTimes | List<String>? | 下次执行时间 |

### JobStatus (任务状态常量)

```dart
class JobStatus {
  static const int normal = 0; // 正常运行
  static const int stop = 1;   // 暂停
}
```

### JobLog (任务日志模型)

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int? | 主键ID |
| jobId | int | 任务ID |
| handlerName | String | 处理器名称 |
| handlerParam | String | 处理器参数 |
| cronExpression | String | Cron表达式 |
| executeIndex | String | 执行序号 |
| beginTime | String? | 开始时间 |
| endTime | String? | 结束时间 |
| duration | String | 执行时长 |
| status | int | 执行状态 (0=成功, 1=失败) |
| result | String? | 执行结果 |

### JobLogStatus (日志状态常量)

```dart
class JobLogStatus {
  static const int success = 0; // 成功
  static const int failure = 1; // 失败
}
```

## 使用示例

### 任务管理

```dart
// 创建定时任务
await jobApi.createJob(Job(
  name: '数据同步任务',
  handlerName: 'dataSyncHandler',
  cronExpression: '0 0 2 * * ?', // 每天凌晨2点
  status: JobStatus.normal,
));

// 查询任务列表
final jobs = await jobApi.getJobPage({
  'pageNo': 1,
  'pageSize': 10,
  'status': JobStatus.normal,
});

// 暂停任务
await jobApi.updateJobStatus(1, JobStatus.stop);

// 立即执行一次
await jobApi.triggerJob(1);

// 查看下次执行时间
final nextTimes = await jobApi.getJobNextTimes(1);
print('下次执行: ${nextTimes.data}');
```

### 日志查询

```dart
// 查询任务执行日志
final logs = await jobLogApi.getJobLogPage({
  'pageNo': 1,
  'pageSize': 20,
  'jobId': 1,
  'status': JobLogStatus.failure, // 只看失败日志
});

// 查看日志详情
final log = await jobLogApi.getJobLog(100);
print('执行结果: ${log.data!.result}');
```

## Cron 表达式说明

格式: `秒 分 时 日 月 周`

常用示例:
- `0 0 2 * * ?` - 每天凌晨2点
- `0 0/5 * * * ?` - 每5分钟
- `0 0 9-17 * * MON-FRI` - 工作日9点到17点每小时
- `0 0 0 1 * ?` - 每月1号零点