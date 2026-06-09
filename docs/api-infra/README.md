# api-infra 模块文档 (基础设施 API)

## 模块概述

api-infra 模块提供基础设施管理相关的 API 接口，涵盖代码生成、文件管理、定时任务、日志管理、配置管理、数据源配置、Redis 监控等功能。

**源码路径**: `lib/api/infra/`  
**模型路径**: `lib/models/infra/`  
**文件数量**: 16 个 API 文件

## API 端点索引表

| 路径 | 方法 | 说明 | 文件 |
|------|------|------|------|
| `/infra/codegen/table/page` | GET | 分页查询代码生成表定义 | codegen_api.dart |
| `/infra/codegen/table/list` | GET | 查询列表代码生成表定义 | codegen_api.dart |
| `/infra/codegen/detail` | GET | 查询详情代码生成表定义 | codegen_api.dart |
| `/infra/codegen/update` | PUT | 修改代码生成表定义 | codegen_api.dart |
| `/infra/codegen/sync-from-db` | PUT | 同步数据库表结构 | codegen_api.dart |
| `/infra/codegen/preview` | GET | 预览生成代码 | codegen_api.dart |
| `/infra/codegen/download` | GET | 下载生成代码 | codegen_api.dart |
| `/infra/codegen/db/table/list` | GET | 获得数据库表定义列表 | codegen_api.dart |
| `/infra/codegen/create-list` | POST | 创建代码生成表定义 | codegen_api.dart |
| `/infra/codegen/delete` | DELETE | 删除代码生成表定义 | codegen_api.dart |
| `/infra/codegen/delete-list` | DELETE | 批量删除代码生成表定义 | codegen_api.dart |
| `/infra/config/page` | GET | 分页查询参数配置 | config_api.dart |
| `/infra/config/get` | GET | 查询参数配置详情 | config_api.dart |
| `/infra/config/get-value-by-key` | GET | 根据键名查询参数值 | config_api.dart |
| `/infra/config/create` | POST | 新增参数配置 | config_api.dart |
| `/infra/config/update` | PUT | 修改参数配置 | config_api.dart |
| `/infra/config/delete` | DELETE | 删除参数配置 | config_api.dart |
| `/infra/config/delete-list` | DELETE | 批量删除参数配置 | config_api.dart |
| `/infra/file/page` | GET | 分页查询文件 | file_api.dart |
| `/infra/file/delete` | DELETE | 删除文件 | file_api.dart |
| `/infra/file/delete-list` | DELETE | 批量删除文件 | file_api.dart |
| `/infra/file/presigned-url` | GET | 获取文件预签名地址 | file_api.dart |
| `/infra/file/create` | POST | 创建文件记录 | file_api.dart |
| `/infra/file-config/page` | GET | 分页查询文件配置 | file_config_api.dart |
| `/infra/file-config/get` | GET | 查询文件配置详情 | file_config_api.dart |
| `/infra/file-config/update-master` | PUT | 更新为主配置 | file_config_api.dart |
| `/infra/file-config/create` | POST | 新增文件配置 | file_config_api.dart |
| `/infra/file-config/update` | PUT | 修改文件配置 | file_config_api.dart |
| `/infra/file-config/delete` | DELETE | 删除文件配置 | file_config_api.dart |
| `/infra/file-config/delete-list` | DELETE | 批量删除文件配置 | file_config_api.dart |
| `/infra/file-config/test` | GET | 测试文件配置 | file_config_api.dart |
| `/infra/job/page` | GET | 分页查询定时任务 | job_api.dart |
| `/infra/job/get` | GET | 查询定时任务详情 | job_api.dart |
| `/infra/job/create` | POST | 新增定时任务 | job_api.dart |
| `/infra/job/update` | PUT | 修改定时任务 | job_api.dart |
| `/infra/job/delete` | DELETE | 删除定时任务 | job_api.dart |
| `/infra/job/delete-list` | DELETE | 批量删除定时任务 | job_api.dart |
| `/infra/job/update-status` | PUT | 更新任务状态 | job_api.dart |
| `/infra/job/trigger` | PUT | 立即执行任务 | job_api.dart |
| `/infra/job/get_next_times` | GET | 获取下N次执行时间 | job_api.dart |
| `/infra/job-log/page` | GET | 分页查询任务日志 | job_log_api.dart |
| `/infra/job-log/get` | GET | 查询任务日志详情 | job_log_api.dart |
| `/infra/api-access-log/page` | GET | 分页查询访问日志 | api_access_log_api.dart |
| `/infra/api-access-log/export-excel` | GET | 导出访问日志 | api_access_log_api.dart |
| `/infra/api-error-log/page` | GET | 分页查询错误日志 | api_error_log_api.dart |
| `/infra/api-error-log/update-status` | PUT | 更新错误日志状态 | api_error_log_api.dart |
| `/infra/api-error-log/export-excel` | GET | 导出错误日志 | api_error_log_api.dart |
| `/infra/data-source-config/list` | GET | 查询数据源配置列表 | data_source_config_api.dart |
| `/infra/data-source-config/get` | GET | 查询数据源配置详情 | data_source_config_api.dart |
| `/infra/data-source-config/create` | POST | 新增数据源配置 | data_source_config_api.dart |
| `/infra/data-source-config/update` | PUT | 修改数据源配置 | data_source_config_api.dart |
| `/infra/data-source-config/delete` | DELETE | 删除数据源配置 | data_source_config_api.dart |
| `/infra/data-source-config/delete-list` | DELETE | 批量删除数据源配置 | data_source_config_api.dart |
| `/infra/redis/get-monitor-info` | GET | 获取Redis监控信息 | redis_api.dart |

## API 类列表

| 类名 | Provider | 说明 |
|------|----------|------|
| `CodegenApi` | `codegenApiProvider` | 代码生成 API |
| `ConfigApi` | `configApiProvider` | 参数配置 API |
| `FileApi` | `fileApiProvider` | 文件管理 API |
| `FileConfigApi` | `fileConfigApiProvider` | 文件配置 API |
| `JobApi` | `jobApiProvider` | 定时任务 API |
| `JobLogApi` | `jobLogApiProvider` | 任务日志 API |
| `ApiAccessLogApi` | `apiAccessLogApiProvider` | API访问日志 API |
| `ApiErrorLogApi` | `apiErrorLogApiProvider` | API错误日志 API |
| `DataSourceConfigApi` | `dataSourceConfigApiProvider` | 数据源配置 API |
| `RedisApi` | `redisApiProvider` | Redis管理 API |
| `InfraConfigApi` | `infraConfigApiProvider` | 基础设施配置 API |
| `Demo01ContactApi` | `demo01ContactApiProvider` | 示例联系人 API |
| `Demo02CategoryApi` | `demo02CategoryApiProvider` | 示例分类 API (树形) |
| `Demo03StudentErpApi` | `demo03StudentErpApiProvider` | 学生 API (ERP模式) |
| `Demo03StudentInnerApi` | `demo03StudentInnerApiProvider` | 学生 API (Inner模式) |
| `Demo03StudentNormalApi` | `demo03StudentNormalApiProvider` | 学生 API (Normal模式) |

## 子文档索引

- [api-codegen.md](./api-codegen.md) - 代码生成 API 详细文档
- [api-file.md](./api-file.md) - 文件管理 API 详细文档
- [api-job.md](./api-job.md) - 定时任务 API 详细文档
- [api-log.md](./api-log.md) - 日志 API 详细文档
- [api-config.md](./api-config.md) - 配置 API 详细文档
- [data-model.md](./data-model.md) - 数据模型详细文档
- [pitfalls.md](./pitfalls.md) - 常见问题与注意事项

## 使用示例

```dart
// 使用 Riverpod 获取 API 实例
final codegenApi = ref.watch(codegenApiProvider);

// 分页查询代码生成表
final response = await codegenApi.getCodegenTablePage({
  'pageNo': 1,
  'pageSize': 10,
});

// 使用文件 API 上传文件
final fileApi = ref.watch(fileApiProvider);
final presignedUrl = await fileApi.getFilePresignedUrl('test.png');
```

## 依赖关系

- `ApiClient` - 核心 HTTP 客户端
- `ApiResponse` - 统一响应封装
- `PageResult` - 分页结果封装
- Flutter Riverpod - 状态管理