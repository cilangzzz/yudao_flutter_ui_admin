# 数据模型文档 (Data Model)

## 概述

本文档描述 api-infra 模块使用的所有数据模型，包括基础模型和示例模型。

**模型路径**: `lib/models/infra/`

## 基础模型

### Config (参数配置)

系统参数配置模型，用于存储系统运行参数。

```dart
class Config {
  final int? id;
  final String category;     // 配置分类
  final String name;         // 配置名称
  final String key;          // 配置键 (唯一标识)
  final String value;        // 配置值
  final int type;            // 配置类型
  final bool visible;        // 是否可见
  final String? remark;      // 备注
  final String? createTime;
}
```

### DataSourceConfig (数据源配置)

多数据源配置模型，用于代码生成等场景。

```dart
class DataSourceConfig {
  final int? id;
  final String name;         // 数据源名称
  final String url;          // JDBC URL
  final String username;     // 用户名
  final String password;     // 密码
  final String? createTime;
}
```

### File (文件)

文件记录模型，存储已上传文件的元数据。

```dart
class File {
  final int? id;
  final int? configId;       // 存储配置ID
  final String path;         // 文件路径
  final String? name;        // 文件名
  final String? url;         // 访问URL
  final int? size;           // 文件大小(字节)
  final String? type;        // MIME类型
  final String? createTime;
  
  // 便捷方法
  String get formattedSize;  // 格式化大小
  bool get isImage;          // 是否图片
  bool get isPdf;            // 是否PDF
}
```

### FileConfig (文件配置)

文件存储配置模型，支持多种存储方式。

```dart
class FileConfig {
  final int? id;
  final String name;         // 配置名称
  final int? storage;        // 存储类型 (StorageType枚举)
  final bool master;         // 是否主配置
  final bool visible;        // 是否可见
  final FileClientConfig? config;  // 客户端配置
  final String? remark;
  final String? createTime;
}
```

### FileClientConfig (文件客户端配置)

```dart
class FileClientConfig {
  final String basePath;     // 基础路径
  final String? host;        // FTP/SFTP主机
  final int? port;           // 端口
  final String? username;    // 用户名
  final String? password;    // 密码
  final String? endpoint;    // S3端点
  final String? bucket;      // S3桶名
  final String? accessKey;   // S3访问密钥
  final String? accessSecret;// S3密钥密文
  final String domain;       // 访问域名
}
```

### StorageType (存储类型枚举)

```dart
enum StorageType {
  database(1, '数据库'),
  db(10, 'DB'),
  ftp(11, 'FTP'),
  sftp(12, 'SFTP'),
  s3(20, 'S3');
}
```

---

## 定时任务模型

### Job (定时任务)

```dart
class Job {
  final int? id;
  final String name;             // 任务名称
  final int status;              // 状态 (JobStatus)
  final String handlerName;      // 处理器名称
  final String handlerParam;     // 处理器参数(JSON)
  final String cronExpression;   // Cron表达式
  final int retryCount;          // 重试次数
  final int retryInterval;       // 重试间隔(毫秒)
  final int? monitorTimeout;     // 监控超时
  final String? createTime;
  final List<String>? nextTimes; // 下次执行时间
}
```

### JobStatus (任务状态)

```dart
class JobStatus {
  static const int normal = 0;  // 正常
  static const int stop = 1;    // 暂停
}
```

### JobLog (任务日志)

```dart
class JobLog {
  final int? id;
  final int jobId;               // 任务ID
  final String handlerName;      // 处理器名称
  final String handlerParam;     // 处理器参数
  final String cronExpression;   // Cron表达式
  final String executeIndex;     // 执行序号
  final String? beginTime;       // 开始时间
  final String? endTime;         // 结束时间
  final String duration;         // 执行时长
  final int status;              // 执行状态
  final String? result;          // 执行结果
}
```

### JobLogStatus (日志状态)

```dart
class JobLogStatus {
  static const int success = 0;  // 成功
  static const int failure = 1;  // 失败
}
```

---

## 日志模型

### ApiAccessLog (API访问日志)

```dart
class ApiAccessLog {
  final int? id;
  final String? traceId;         // 链路追踪ID
  final int? userId;             // 用户ID
  final int? userType;           // 用户类型
  final String? applicationName; // 应用名称
  final String? requestMethod;   // 请求方法
  final String? requestParams;   // 请求参数
  final String? responseBody;    // 响应体
  final String? requestUrl;      // 请求URL
  final String? userIp;          // 用户IP
  final String? userAgent;       // 用户代理
  final String? beginTime;       // 开始时间
  final String? endTime;         // 结束时间
  final int? duration;           // 执行时长(毫秒)
  final int? resultCode;         // 结果码
  final String? resultMsg;       // 结果消息
}
```

### ApiErrorLog (API错误日志)

```dart
class ApiErrorLog {
  final int? id;
  final String? traceId;
  final int? userId;
  final int? userType;
  final String? applicationName;
  final String? requestMethod;
  final String? requestParams;
  final String? requestUrl;
  final String? userIp;
  final String? userAgent;
  final String? exceptionTime;           // 异常时间
  final String? exceptionName;           // 异常名称
  final String? exceptionMessage;        // 异常消息
  final String? exceptionRootCauseMessage;// 根因消息
  final String? exceptionStackTrace;     // 异常堆栈
  final String? exceptionClassName;      // 异常类名
  final String? exceptionFileName;       // 异常文件名
  final String? exceptionMethodName;     // 异常方法名
  final int? exceptionLineNumber;        // 异常行号
  final int? processUserId;              // 处理人ID
  final int? processStatus;              // 处理状态
  final String? processTime;             // 处理时间
}
```

### ApiErrorLogProcessStatus (处理状态)

```dart
class ApiErrorLogProcessStatus {
  static const int init = 0;     // 待处理
  static const int done = 1;     // 已处理
  static const int ignore = 2;   // 已忽略
}
```

---

## Redis 模型

### RedisMonitorInfo (Redis监控信息)

```dart
class RedisMonitorInfo {
  final RedisInfo? info;               // Redis服务器信息
  final int dbSize;                    // 数据库键数量
  final List<RedisCommandStats> commandStats; // 命令统计
}
```

### RedisInfo (Redis信息)

包含 Redis 服务器的所有运行信息，关键字段:

- `redisVersion` - Redis版本
- `uptimeInSeconds` / `uptimeInDays` - 运行时间
- `connectedClients` - 连接客户端数
- `usedMemory` / `usedMemoryHuman` - 已用内存
- `usedMemoryPeak` / `usedMemoryPeakHuman` - 内存峰值
- `totalCommandsProcessed` - 总命令数
- `keyspaceHits` - 缓存命中
- `keyspaceMisses` - 缓存未命中
- `instantaneousOpsPerSec` - 当前QPS

### RedisCommandStats (命令统计)

```dart
class RedisCommandStats {
  final String command;   // 命令名称
  final int calls;        // 调用次数
  final int usec;         // 执行耗时(微秒)
}
```

---

## 代码生成模型

### CodegenTable (代码生成表定义)

```dart
class CodegenTable {
  final int? id;
  final int? tableId;
  final int? dataSourceConfigId;
  final int? scene;              // 生成场景
  final String? tableName;       // 数据库表名
  final String? tableComment;    // 表注释
  final String? moduleName;      // 模块名
  final String? businessName;    // 业务名
  final String? className;      // 类名
  final String? classComment;    // 类注释
  final String? author;          // 作者
  final int? templateType;       // 模板类型
  final int? parentMenuId;       // 父菜单ID
  final int? frontType;          // 前端类型
  final int? treeParentColumnId; // 树父节点字段
  final int? treeNameColumnId;   // 树名称字段
  final int? masterTableId;      // 主表ID(主子表)
  final int? subJoinColumnId;    // 子表关联字段
  final bool? subJoinMany;       // 是否一对多
}
```

### CodegenColumn (代码生成字段定义)

```dart
class CodegenColumn {
  final int? id;
  final int? tableId;
  final String? columnName;      // 数据库字段名
  final String? dataType;        // 数据类型
  final String? columnComment;   // 字段注释
  final String? javaType;        // Java类型
  final String? javaField;       // Java字段名
  final String? dictType;        // 字典类型
  final String? htmlType;        // HTML类型
  final int? listOperation;      // 是否列表查询
  final String? listOperationCondition; // 查询条件
  final int? createOperation;    // 是否新增
  final int? updateOperation;    // 是否修改
}
```

### CodegenDetail / CodegenPreview / CodegenCreateReq / CodegenUpdateReq

详见 [api-codegen.md](./api-codegen.md)

---

## 示例模型 (Demo)

### Demo01Contact (单表示例)

```dart
class Demo01Contact {
  final int? id;
  final String name;       // 姓名
  final int sex;           // 性别
  final int? birthday;     // 生日(时间戳)
  final String? description; // 描述
  final String? avatar;    // 头像
}
```

### Demo02Category (树形示例)

```dart
class Demo02Category {
  final int? id;
  final String name;       // 分类名称
  final int parentId;      // 父分类ID
  final String? createTime;
  List<Demo02Category>? children; // 子分类
}
```

### Demo03Student / Demo03Course / Demo03Grade (主子表示例)

详见 Demo03 相关 API 文档。

---

## 公共模型引用

以下模型在多个模块中复用:

- `ApiResponse<T>` - 统一响应封装 (`models/common/api_response.dart`)
- `PageResult<T>` - 分页结果 (`models/common/page_result.dart`)