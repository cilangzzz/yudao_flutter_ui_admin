# 数据模型 - pages-infra

> 本文档记录 pages-infra 模块使用的所有数据模型定义。

---

## 配置管理

### Config - 参数配置

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | int? | 否 | 配置ID |
| category | String | 是 | 配置分类 |
| name | String | 是 | 配置名称 |
| key | String | 是 | 配置键名 |
| value | String | 是 | 配置值 |
| type | int | 否 | 配置类型，默认 0 |
| visible | bool | 否 | 是否可见，默认 true |
| remark | String? | 否 | 备注 |
| createTime | String? | 否 | 创建时间 |

**使用场景**: 系统参数配置页面 (`/infra/config`)

**模型文件**: `lib/models/infra/config.dart`

---

### DataSourceConfig - 数据源配置

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | int? | 否 | 配置ID |
| name | String | 是 | 数据源名称 |
| url | String | 是 | 数据库连接URL |
| username | String | 是 | 用户名 |
| password | String | 是 | 密码 |
| createTime | String? | 否 | 创建时间 |

**使用场景**: 多数据源配置页面 (`/infra/data-source-config`)

**模型文件**: `lib/models/infra/data_source_config.dart`

---

## 文件管理

### File - 文件信息

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | int? | 否 | 文件ID |
| configId | int? | 否 | 文件配置ID |
| path | String | 是 | 文件路径 |
| name | String? | 否 | 文件名称 |
| url | String? | 否 | 访问URL |
| size | int? | 否 | 文件大小(字节) |
| type | String? | 否 | MIME类型 |
| createTime | String? | 否 | 创建时间 |

**计算属性**:
- `formattedSize` - 格式化文件大小 (如 "1.5 MB")
- `isImage` - 是否为图片类型
- `isPdf` - 是否为PDF类型

**使用场景**: 文件管理页面 (`/infra/file/file`)

**模型文件**: `lib/models/infra/file.dart`

---

### FileConfig - 文件配置

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | int? | 否 | 配置ID |
| name | String | 是 | 配置名称 |
| storage | int? | 否 | 存储类型 |
| master | bool | 否 | 是否主配置，默认 false |
| visible | bool | 否 | 是否可见，默认 true |
| config | FileClientConfig? | 否 | 客户端配置 |
| remark | String? | 否 | 备注 |
| createTime | String? | 否 | 创建时间 |

### FileClientConfig - 文件客户端配置

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| basePath | String | 是 | 基础径 |
| host | String? | 否 | 主机地址 |
| port | int? | 否 | 端口号 |
| username | String? | 否 | 用户名 |
| password | String? | 否 | 密码 |
| mode | String? | 否 | 模式 |
| endpoint | String? | 否 | S3端点 |
| bucket | String? | 否 | S3桶名 |
| accessKey | String? | 否 | 访问密钥 |
| accessSecret | String? | 否 | 访问密钥密文 |
| pathStyle | bool? | 否 | 路径样式 |
| enablePublicAccess | bool? | 否 | 启用公开访问 |
| region | String? | 否 | 区域 |
| domain | String | 是 | 域名 |

### StorageType - 存储类型枚举

| 值 | 名称 | 说明 |
|----|------|------|
| 1 | database | 数据库存储 |
| 10 | db | DB存储 |
| 11 | ftp | FTP存储 |
| 12 | sftp | SFTP存储 |
| 20 | s3 | S3对象存储 |

**使用场景**: 文件配置页面 (`/infra/file/file-config`)

**模型文件**: `lib/models/infra/file_config.dart`

---

## 定时任务

### Job - 定时任务

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | int? | 否 | 任务ID |
| name | String | 是 | 任务名称 |
| status | int | 否 | 状态，默认 0 |
| handlerName | String | 是 | 处理器名称 |
| handlerParam | String | 否 | 处理器参数，默认空 |
| cronExpression | String | 是 | Cron表达式 |
| retryCount | int | 否 | 重试次数，默认 0 |
| retryInterval | int | 否 | 重试间隔(毫秒)，默认 0 |
| monitorTimeout | int? | 否 | 监控超时时间 |
| createTime | String? | 否 | 创建时间 |
| nextTimes | List<String>? | 否 | 后续执行时间列表 |

### JobStatus - 任务状态常量

| 常量 | 值 | 说明 |
|------|-----|------|
| normal | 0 | 正常/运行中 |
| stop | 1 | 暂停/停止 |

**使用场景**: 定时任务管理页面 (`/infra/job/list`)

**模型文件**: `lib/models/infra/job.dart`

---

### JobLog - 任务执行日志

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | int? | 否 | 日志ID |
| jobId | int | 是 | 任务ID |
| handlerName | String | 是 | 处理器名称 |
| handlerParam | String | 否 | 处理器参数 |
| cronExpression | String | 否 | Cron表达式 |
| executeIndex | String | 否 | 执行序号 |
| beginTime | String? | 否 | 开始时间 |
| endTime | String? | 否 | 结束时间 |
| duration | String | 否 | 执行耗时 |
| status | int | 否 | 执行状态，默认 0 |
| createTime | String? | 否 | 创建时间 |
| result | String? | 否 | 执行结果 |

### JobLogStatus - 日志状态常量

| 常量 | 值 | 说明 |
|------|-----|------|
| success | 0 | 执行成功 |
| failure | 1 | 执行失败 |

**使用场景**: 任务日志页面 (`/infra/job/log`)

**模型文件**: `lib/models/infra/job_log.dart`

---

## 代码生成

### CodegenTable - 代码生成表定义

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | int? | 否 | 生成配置ID |
| tableId | int? | 否 | 数据库表ID |
| isParentMenuIdValid | bool? | 否 | 父菜单ID是否有效 |
| dataSourceConfigId | int? | 否 | 数据源配置ID |
| scene | int? | 否 | 生成场景 |
| tableName | String? | 否 | 表名称 |
| tableComment | String? | 否 | 表注释 |
| remark | String? | 否 | 备注 |
| moduleName | String? | 否 | 模块名称 |
| businessName | String? | 否 | 业务名称 |
| className | String? | 否 | 类名称 |
| classComment | String? | 否 | 类注释 |
| author | String? | 否 | 作者 |
| createTime | String? | 否 | 创建时间 |
| updateTime | String? | 否 | 更新时间 |
| templateType | int? | 否 | 模板类型 |
| parentMenuId | int? | 否 | 父菜单ID |
| frontType | int? | 否 | 前端类型 |
| treeParentColumnId | int? | 否 | 树表父字段ID |
| treeNameColumnId | int? | 否 | 树表名称字段ID |
| masterTableId | int? | 否 | 主表ID(主子表) |
| subJoinColumnId | int? | 否 | 子表关联字段ID |
| subJoinMany | bool? | 否 | 子表是否一对多 |

### CodegenColumn - 代码生成字段定义

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | int? | 否 | 字段ID |
| tableId | int? | 否 | 表ID |
| columnName | String? | 否 | 列名称 |
| dataType | String? | 否 | 数据类型 |
| columnComment | String? | 否 | 列注释 |
| nullable | int? | 否 | 是否可空 |
| primaryKey | int? | 否 | 是否主键 |
| ordinalPosition | int? | 否 | 列序号 |
| javaType | String? | 否 | Java类型 |
| javaField | String? | 否 | Java字段名 |
| dictType | String? | 否 | 字典类型 |
| example | String? | 否 | 示例值 |
| createOperation | int? | 否 | 是否在创建操作中 |
| updateOperation | int? | 否 | 是否在更新操作中 |
| listOperation | int? | 否 | 是否在列表操作中 |
| listOperationCondition | String? | 否 | 列表查询条件 |
| listOperationResult | int? | 否 | 是否在列表结果中 |
| htmlType | String? | 否 | HTML表单类型 |

### CodegenDetail - 代码生成详情

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| table | CodegenTable? | 否 | 表定义 |
| columns | List<CodegenColumn> | 否 | 字段列表 |

### CodegenPreview - 代码预览

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| filePath | String? | 否 | 文件路径 |
| code | String? | 否 | 代码内容 |

### DatabaseTable - 数据库表定义

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | String? | 否 | 表名 |
| comment | String? | 否 | 表注释 |

**使用场景**: 代码生成页面 (`/infra/codegen`)

**模型文件**: `lib/models/infra/codegen.dart`

---

## 日志管理

### ApiAccessLog - API访问日志

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | int? | 否 | 日志ID |
| traceId | String? | 否 | 链路追踪ID |
| userId | int? | 否 | 用户ID |
| userType | int? | 否 | 用户类型 |
| applicationName | String? | 否 | 应用名称 |
| requestMethod | String? | 否 | 请求方法 |
| requestParams | String? | 否 | 请求参数 |
| responseBody | String? | 否 | 响应体 |
| requestUrl | String? | 否 | 请求URL |
| userIp | String? | 否 | 用户IP |
| userAgent | String? | 否 | 用户代理 |
| operateModule | String? | 否 | 操作模块 |
| operateName | String? | 否 | 操作名称 |
| operateType | int? | 否 | 操作类型 |
| beginTime | String? | 否 | 开始时间 |
| endTime | String? | 否 | 结束时间 |
| duration | int? | 否 | 耗时(毫秒) |
| resultCode | int? | 否 | 结果码 |
| resultMsg | String? | 否 | 结果消息 |
| createTime | String? | 否 | 创建时间 |

**使用场景**: API访问日志页面 (`/infra/log/api-access-log`)

**模型文件**: `lib/models/infra/api_access_log.dart`

---

### ApiErrorLog - API错误日志

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | int? | 否 | 日志ID |
| traceId | String? | 否 | 链路追踪ID |
| userId | int? | 否 | 用户ID |
| userType | int? | 否 | 用户类型 |
| applicationName | String? | 否 | 应用名称 |
| requestMethod | String? | 否 | 请求方法 |
| requestParams | String? | 否 | 请求参数 |
| requestUrl | String? | 否 | 请求URL |
| userIp | String? | 否 | 用户IP |
| userAgent | String? | 否 | 用户代理 |
| exceptionTime | String? | 否 | 异常时间 |
| exceptionName | String? | 否 | 异常名称 |
| exceptionMessage | String? | 否 | 异常消息 |
| exceptionRootCauseMessage | String? | 否 | 根因消息 |
| exceptionStackTrace | String? | 否 | 堆栈跟踪 |
| exceptionClassName | String? | 否 | 异常类名 |
| exceptionFileName | String? | 否 | 异常文件名 |
| exceptionMethodName | String? | 否 | 异常方法名 |
| exceptionLineNumber | int? | 否 | 异常行号 |
| processUserId | int? | 否 | 处理人ID |
| processStatus | int? | 否 | 处理状态 |
| processTime | String? | 否 | 处理时间 |
| resultCode | int? | 否 | 结果码 |
| createTime | String? | 否 | 创建时间 |

### ApiErrorLogProcessStatus - 错误日志处理状态

| 常量 | 值 | 说明 |
|------|-----|------|
| init | 0 | 待处理 |
| done | 1 | 已处理 |
| ignore | 2 | 已忽略 |

**使用场景**: API错误日志页面 (`/infra/log/api-error-log`)

**模型文件**: `lib/models/infra/api_error_log.dart`

---

## Redis监控

### RedisInfo - Redis信息

Redis服务器完整状态信息，包含150+字段。常用字段:

| 字段 | 类型 | 说明 |
|------|------|------|
| redisVersion | String? | Redis版本 |
| redisMode | String? | 运行模式 |
| os | String? | 操作系统 |
| archBits | String? | 架构位数 |
| tcpPort | String? | TCP端口 |
| uptimeInSeconds | String? | 运行时间(秒) |
| uptimeInDays | String? | 运行时间(天) |
| connectedClients | String? | 连接客户端数 |
| maxclients | String? | 最大客户端数 |
| usedMemory | String? | 已用内存(字节) |
| usedMemoryHuman | String? | 已用内存(可读) |
| usedMemoryPeak | String? | 内存峰值(字节) |
| usedMemoryPeakHuman | String? | 内存峰值(可读) |
| maxmemory | String? | 最大内存限制 |
| maxmemoryHuman | String? | 最大内存(可读) |
| maxmemoryPolicy | String? | 内存淘汰策略 |
| memFragmentationRatio | String? | 内存碎片率 |
| totalConnectionsReceived | String? | 累计连接数 |
| totalCommandsProcessed | String? | 累计命令数 |
| instantaneousOpsPerSec | String? | 即时OPS |
| keyspaceHits | String? | 缓存命中数 |
| keyspaceMisses | String? | 缓存未命中数 |
| expiredKeys | String? | 过期key数 |
| evictedKeys | String? | 淘汰key数 |
| db0 | String? | db0键值统计 |

### RedisCommandStats - Redis命令统计

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| command | String | 是 | 命令名称 |
| calls | int | 是 | 调用次数 |
| usec | int | 是 | 耗时(微秒) |

### RedisMonitorInfo - Redis监控信息

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| info | RedisInfo? | 否 | Redis信息 |
| dbSize | int | 否 | 数据库大小 |
| commandStats | List<RedisCommandStats> | 否 | 命令统计列表 |

**使用场景**: Redis监控页面 (`/infra/monitors/redis`)

**模型文件**: `lib/models/infra/redis.dart`

---

## WebSocket

### WebSocketMessage - WebSocket消息

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| text | String | 是 | 消息内容 |
| time | DateTime | 是 | 消息时间 |
| type | MessageType | 否 | 消息类型，默认 unknown |
| userId | String? | 否 | 用户ID |

### MessageType - 消息类型枚举

| 值 | 说明 |
|----|------|
| group | 群组消息 |
| single | 单聊消息 |
| system | 系统消息 |
| unknown | 未知类型 |

**使用场景**: WebSocket页面 (`/infra/websocket`)

**模型定义**: `lib/pages/infra/websocket/websocket_page.dart`

---

## 示例模块

### Demo01Contact - 联系人示例

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | int? | 否 | ID |
| name | String | 是 | 姓名 |
| sex | int | 否 | 性别，默认 1 |
| birthday | int? | 否 | 生日(时间戳) |
| description | String? | 否 | 描述 |
| avatar | String? | 否 | 头像URL |
| createTime | String? | 否 | 创建时间 |

**使用场景**: 主子表CRUD示例 (`/infra/demo/demo01-contact`)

**模型文件**: `lib/models/infra/demo01_contact.dart`

---

### Demo02Category - 分类示例(树形结构)

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | int? | 否 | ID |
| name | String | 是 | 分类名称 |
| parentId | int | 否 | 父ID，默认 0 |
| createTime | String? | 否 | 创建时间 |
| children | List<Demo02Category>? | 否 | 子节点列表 |

**使用场景**: 树形表格示例 (`/infra/demo/demo02-category`)

**模型文件**: `lib/models/infra/demo02_category.dart`

---

### Demo03Student - 学生示例(主子表)

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | int? | 否 | ID |
| name | String | 是 | 姓名 |
| sex | int | 否 | 性别，默认 1 |
| birthday | int? | 否 | 生日(时间戳) |
| description | String? | 否 | 描述 |
| createTime | String? | 否 | 创建时间 |
| demo03Grade | Demo03Grade? | 否 | 班级信息(一对一) |
| demo03Courses | List<Demo03Course>? | 否 | 课程列表(一对多) |

### Demo03Grade - 班级示例

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | int? | 否 | ID |
| studentId | int? | 否 | 学生ID |
| name | String | 是 | 班级名称 |
| teacher | String | 是 | 班主任 |

### Demo03Course - 课程示例

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | int? | 否 | ID |
| studentId | int? | 否 | 学生ID |
| name | String | 是 | 课程名称 |
| score | int | 否 | 分数，默认 0 |

**使用场景**: 学生管理多模式示例 (`/infra/demo/demo03-*`)

**模型文件**: `lib/models/infra/demo03_student.dart`

---

## 通用模式

### 分页请求参数

所有列表查询接口统一使用以下分页参数:

```dart
{
  'pageNo': 1,      // 页码，从1开始
  'pageSize': 10,   // 每页条数
  // ... 其他筛选条件
}
```

### 分页响应结构

```dart
class PageResult<T> {
  final List<T> list;   // 数据列表
  final int total;      // 总条数
}
```

### API响应结构

```dart
class ApiResponse<T> {
  final bool isSuccess;  // 是否成功
  final T? data;         // 响应数据
  final String? msg;     // 错误消息
}
```

---

## 模型文件索引

| 文件路径 | 主要模型 |
|----------|----------|
| lib/models/infra/config.dart | Config |
| lib/models/infra/data_source_config.dart | DataSourceConfig |
| lib/models/infra/file.dart | File |
| lib/models/infra/file_config.dart | FileConfig, FileClientConfig, StorageType |
| lib/models/infra/job.dart | Job, JobStatus |
| lib/models/infra/job_log.dart | JobLog, JobLogStatus |
| lib/models/infra/codegen.dart | CodegenTable, CodegenColumn, CodegenDetail, CodegenPreview, DatabaseTable |
| lib/models/infra/api_access_log.dart | ApiAccessLog |
| lib/models/infra/api_error_log.dart | ApiErrorLog, ApiErrorLogProcessStatus |
| lib/models/infra/redis.dart | RedisInfo, RedisCommandStats, RedisMonitorInfo |
| lib/models/infra/demo01_contact.dart | Demo01Contact |
| lib/models/infra/demo02_category.dart | Demo02Category |
| lib/models/infra/demo03_student.dart | Demo03Student, Demo03Grade, Demo03Course |
