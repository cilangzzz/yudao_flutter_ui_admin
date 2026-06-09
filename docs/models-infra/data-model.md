# 数据模型详细文档

## 1. 代码生成模块 (codegen.dart)

### CodegenTable - 代码生成表定义

存储代码生成配置的表信息。

| 属性 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | int? | 否 | 主键ID |
| tableId | int? | 否 | 关联表ID |
| isParentMenuIdValid | bool? | 否 | 父菜单ID是否有效 |
| dataSourceConfigId | int? | 否 | 数据源配置ID |
| scene | int? | 否 | 生成场景 |
| tableName | String? | 否 | 表名称 |
| tableComment | String? | 否 | 表描述 |
| remark | String? | 否 | 备注 |
| moduleName | String? | 否 | 模块名称 |
| businessName | String? | 否 | 业务名称 |
| className | String? | 否 | 类名称 |
| classComment | String? | 否 | 类描述 |
| author | String? | 否 | 作者 |
| createTime | String? | 否 | 创建时间 |
| updateTime | String? | 否 | 更新时间 |
| templateType | int? | 否 | 模板类型 |
| parentMenuId | int? | 否 | 父菜单ID |
| frontType | int? | 否 | 前端类型 |
| treeParentColumnId | int? | 否 | 树表父列ID |
| treeNameColumnId | int? | 否 | 树表名称列ID |
| masterTableId | int? | 否 | 主表ID |
| subJoinColumnId | int? | 否 | 子表关联列ID |
| subJoinMany | bool? | 否 | 子表是否一对多 |

### CodegenColumn - 代码生成字段定义

| 属性 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | int? | 否 | 主键ID |
| tableId | int? | 否 | 关联表ID |
| columnName | String? | 否 | 列名称 |
| dataType | String? | 否 | 数据类型 |
| columnComment | String? | 否 | 列描述 |
| nullable | int? | 否 | 是否允许空值 |
| primaryKey | int? | 否 | 是否主键 |
| ordinalPosition | int? | 否 | 列位置 |
| javaType | String? | 否 | Java类型 |
| javaField | String? | 否 | Java字段名 |
| dictType | String? | 否 | 字典类型 |
| example | String? | 否 | 示例值 |
| createOperation | int? | 否 | 是否新增操作 |
| updateOperation | int? | 否 | 是否更新操作 |
| listOperation | int? | 否 | 是否列表操作 |
| listOperationCondition | String? | 否 | 列表查询条件 |
| listOperationResult | int? | 否 | 是否列表结果 |
| htmlType | String? | 否 | HTML类型 |

### CodegenDetail - 代码生成详情

| 属性 | 类型 | 必填 | 说明 |
|------|------|------|------|
| table | CodegenTable? | 否 | 表定义 |
| columns | List\<CodegenColumn\> | 是 | 字段列表 |

### CodegenPreview - 代码预览

| 属性 | 类型 | 必填 | 说明 |
|------|------|------|------|
| filePath | String? | 否 | 文件路径 |
| code | String? | 否 | 代码内容 |

---

## 2. 参数配置模块 (config.dart)

### Config - 参数配置模型

| 属性 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| id | int? | 否 | - | 主键ID |
| category | String | 是 | - | 参数分类 |
| name | String | 是 | - | 参数名称 |
| key | String | 是 | - | 参数键名 |
| value | String | 是 | - | 参数键值 |
| type | int | 否 | 0 | 类型 |
| visible | bool | 否 | true | 是否可见 |
| remark | String? | 否 | - | 备注 |
| createTime | String? | 否 | - | 创建时间 |

---

## 3. 文件管理模块 (file.dart)

### File - 文件模型

| 属性 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | int? | 否 | 主键ID |
| configId | int? | 否 | 文件配置ID |
| path | String | 是 | 文件路径 |
| name | String? | 否 | 文件名称 |
| url | String? | 否 | 文件URL |
| size | int? | 否 | 文件大小(字节) |
| type | String? | 否 | 文件MIME类型 |
| createTime | String? | 否 | 创建时间 |

**计算属性：**
- `formattedSize` - 返回格式化文件大小，如 "1.50 MB"
- `isImage` - 判断是否为图片类型
- `isPdf` - 判断是否为PDF类型

---

## 4. 文件存储配置模块 (file_config.dart)

### FileClientConfig - 文件客户端配置

| 属性 | 类型 | 必填 | 说明 |
|------|------|------|------|
| basePath | String | 是 | 基础路径 |
| host | String? | 否 | 主机地址 |
| port | int? | 否 | 端口 |
| username | String? | 否 | 用户名 |
| password | String? | 否 | 密码 |
| mode | String? | 否 | 模式 |
| endpoint | String? | 否 | 端点 |
| bucket | String? | 否 | 存储桶 |
| accessKey | String? | 否 | 访问密钥 |
| accessSecret | String? | 否 | 访问密钥密文 |
| pathStyle | bool? | 否 | 路径样式 |
| enablePublicAccess | bool? | 否 | 是否公开访问 |
| region | String? | 否 | 区域 |
| domain | String | 是 | 域名 |

### FileConfig - 文件配置模型

| 属性 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| id | int? | 否 | - | 主键ID |
| name | String | 是 | - | 配置名称 |
| storage | int? | 否 | - | 存储器类型 |
| master | bool | 否 | false | 是否主配置 |
| visible | bool | 否 | true | 是否可见 |
| config | FileClientConfig? | 否 | - | 客户端配置 |
| remark | String? | 否 | - | 备注 |
| createTime | String? | 否 | - | 创建时间 |

### StorageType - 存储器类型枚举

| 枚举值 | 值 | 标签 |
|--------|-----|------|
| database | 1 | 数据库 |
| db | 10 | DB |
| ftp | 11 | FTP |
| sftp | 12 | SFTP |
| s3 | 20 | S3 |

**方法：**
- `StorageType.fromValue(int? value)` - 根据值获取枚举
- `StorageType.getLabel(int? value)` - 根据值获取标签

---

## 5. 定时任务模块 (job.dart)

### Job - 定时任务模型

| 属性 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| id | int? | 否 | - | 主键ID |
| name | String | 是 | - | 任务名称 |
| status | int | 否 | 0 | 状态 |
| handlerName | String | 是 | - | 处理器名称 |
| handlerParam | String | 否 | '' | 处理器参数 |
| cronExpression | String | 是 | - | Cron表达式 |
| retryCount | int | 否 | 0 | 重试次数 |
| retryInterval | int | 否 | 0 | 重试间隔(毫秒) |
| monitorTimeout | int? | 否 | - | 监控超时时间 |
| createTime | String? | 否 | - | 创建时间 |
| nextTimes | List\<String\>? | 否 | - | 下次执行时间列表 |

### JobStatus - 任务状态常量

| 常量 | 值 | 说明 |
|------|-----|------|
| normal | 0 | 正常 |
| stop | 1 | 暂停 |

---

## 6. 任务执行日志模块 (job_log.dart)

### JobLog - 任务执行日志模型

| 属性 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| id | int? | 否 | - | 主键ID |
| jobId | int | 是 | - | 任务ID |
| handlerName | String | 是 | - | 处理器名称 |
| handlerParam | String | 否 | '' | 处理器参数 |
| cronExpression | String | 否 | '' | Cron表达式 |
| executeIndex | String | 否 | '' | 执行索引 |
| beginTime | String? | 否 | - | 开始时间 |
| endTime | String? | 否 | - | 结束时间 |
| duration | String | 否 | '' | 执行时长 |
| status | int | 否 | 0 | 执行状态 |
| createTime | String? | 否 | - | 创建时间 |
| result | String? | 否 | - | 执行结果 |

### JobLogStatus - 日志状态常量

| 常量 | 值 | 说明 |
|------|-----|------|
| success | 0 | 成功 |
| failure | 1 | 失败 |

---

## 7. Redis监控模块 (redis.dart)

### RedisInfo - Redis信息模型

包含Redis服务器的完整运行信息，约160个属性。关键属性：

| 属性 | 说明 |
|------|------|
| redisVersion | Redis版本 |
| uptimeInSeconds | 运行时间(秒) |
| uptimeInDays | 运行时间(天) |
| connectedClients | 连接客户端数 |
| usedMemory | 已用内存(字节) |
| usedMemoryHuman | 已用内存(可读) |
| usedMemoryPeak | 内存使用峰值 |
| usedMemoryPeakHuman | 内存峰值(可读) |
| maxmemory | 最大内存限制 |
| maxmemoryHuman | 最大内存(可读) |
| maxmemoryPolicy | 内存淘汰策略 |
| memFragmentationRatio | 内存碎片率 |
| totalConnectionsReceived | 累计连接数 |
| totalCommandsProcessed | 累计命令数 |
| instantaneousOpsPerSec | 每秒操作数 |
| keyspaceHits | 缓存命中数 |
| keyspaceMisses | 缓存未命中数 |
| evictedKeys | 驱逐键数量 |
| expiredKeys | 过期键数量 |
| dbSize | 数据库键数量 |

### RedisCommandStats - Redis命令统计

| 属性 | 类型 | 必填 | 说明 |
|------|------|------|------|
| command | String | 是 | 命令名称 |
| calls | int | 是 | 调用次数 |
| usec | int | 是 | 执行耗时(微秒) |

### RedisMonitorInfo - Redis监控信息

| 属性 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| info | RedisInfo? | 否 | - | Redis详细信息 |
| dbSize | int | 否 | 0 | 数据库大小 |
| commandStats | List\<RedisCommandStats\> | 否 | const [] | 命令统计列表 |

---

## 8. 数据源配置模块 (data_source_config.dart)

### DataSourceConfig - 数据源配置模型

| 属性 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | int? | 否 | 主键ID |
| name | String | 是 | 配置名称 |
| url | String | 是 | 数据库URL |
| username | String | 是 | 用户名 |
| password | String | 是 | 密码 |
| createTime | String? | 否 | 创建时间 |

---

## 9. API访问日志模块 (api_access_log.dart)

### ApiAccessLog - API访问日志模型

| 属性 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | int? | 否 | 主键ID |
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
| duration | int? | 否 | 执行时长(ms) |
| resultCode | int? | 否 | 结果码 |
| resultMsg | String? | 否 | 结果消息 |
| createTime | String? | 否 | 创建时间 |

---

## 10. API错误日志模块 (api_error_log.dart)

### ApiErrorLog - API错误日志模型

| 属性 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | int? | 否 | 主键ID |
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
| exceptionRootCauseMessage | String? | 否 | 根本原因消息 |
| exceptionStackTrace | String? | 否 | 堆栈跟踪 |
| exceptionClassName | String? | 否 | 异常类名 |
| exceptionFileName | String? | 否 | 异常文件名 |
| exceptionMethodName | String? | 否 | 异常方法名 |
| exceptionLineNumber | int? | 否 | 异常行号 |
| processUserId | int? | 否 | 处理用户ID |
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

---

## 11. 基础设施配置模块 (infra_config.dart)

### InfraConfig - 基础设施配置模型

与 `Config` 结构相同，用于基础设施专用配置。

| 属性 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| id | int? | 否 | - | 主键ID |
| category | String | 是 | - | 参数分类 |
| name | String | 是 | - | 参数名称 |
| key | String | 是 | - | 参数键名 |
| value | String | 是 | - | 参数键值 |
| type | int | 否 | 0 | 类型 |
| visible | bool | 否 | true | 是否可见 |
| remark | String? | 否 | - | 备注 |
| createTime | String? | 否 | - | 创建时间 |

---

## 12. 示例模块 - Demo01 (demo01_contact.dart)

### Demo01Contact - 示例联系人模型

普通单表结构示例。

| 属性 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| id | int? | 否 | - | 主键ID |
| name | String | 是 | - | 姓名 |
| sex | int | 否 | 1 | 性别 |
| birthday | int? | 否 | - | 生日(时间戳) |
| description | String? | 否 | - | 描述 |
| avatar | String? | 否 | - | 头像 |
| createTime | String? | 否 | - | 创建时间 |

---

## 13. 示例模块 - Demo02 (demo02_category.dart)

### Demo02Category - 示例分类模型(树形结构)

树形结构示例，支持无限级分类。

| 属性 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| id | int? | 否 | - | 主键ID |
| name | String | 是 | - | 分类名称 |
| parentId | int | 否 | 0 | 父分类ID |
| createTime | String? | 否 | - | 创建时间 |
| children | List\<Demo02Category\>? | 否 | - | 子分类列表 |

---

## 14. 示例模块 - Demo03 (demo03_student.dart)

### Demo03Student - 学生模型(主表)

主子表结构示例 - 主表。

| 属性 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| id | int? | 否 | - | 主键ID |
| name | String | 是 | - | 姓名 |
| sex | int | 否 | 1 | 性别 |
| birthday | int? | 否 | - | 生日(时间戳) |
| description | String? | 否 | - | 描述 |
| createTime | String? | 否 | - | 创建时间 |
| demo03Grade | Demo03Grade? | 否 | - | 班级信息(一对一) |
| demo03Courses | List\<Demo03Course\>? | 否 | - | 课程列表(一对多) |

### Demo03Grade - 学生班级模型(子表)

主子表结构示例 - 一对一子表。

| 属性 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | int? | 否 | 主键ID |
| studentId | int? | 否 | 学生ID |
| name | String | 是 | 班级名称 |
| teacher | String | 是 | 班主任 |

### Demo03Course - 学生课程模型(子表)

主子表结构示例 - 一对多子表。

| 属性 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| id | int? | 否 | - | 主键ID |
| studentId | int? | 否 | 学生ID |
| name | String | 是 | - | 课程名称 |
| score | int | 否 | 0 | 分数 |