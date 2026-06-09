# models-infra - 基础设施数据模型

## 概述

本模块包含基础设施相关的数据模型，涵盖代码生成、配置管理、文件管理、定时任务、Redis监控、API日志及示例数据等14个文件，共定义28个类。

## 模块结构

```
lib/models/infra/
├── codegen.dart          # 代码生成
├── config.dart           # 参数配置
├── file.dart             # 文件管理
├── file_config.dart      # 文件存储配置
├── job.dart              # 定时任务
├── job_log.dart          # 任务执行日志
├── redis.dart            # Redis监控信息
├── data_source_config.dart  # 数据源配置
├── api_access_log.dart   # API访问日志
├── api_error_log.dart    # API错误日志
├── infra_config.dart     # 基础设施配置
├── demo01_contact.dart   # 示例-联系人
├── demo02_category.dart  # 示例-分类(树形)
└── demo03_student.dart   # 示例-学生(主子表)
```

## 模型类索引表

| 类名 | 用途 | 文件 |
|------|------|------|
| CodegenTable | 代码生成表定义 | codegen.dart |
| CodegenColumn | 代码生成字段定义 | codegen.dart |
| DatabaseTable | 数据库表定义 | codegen.dart |
| CodegenDetail | 代码生成详情 | codegen.dart |
| CodegenPreview | 代码预览 | codegen.dart |
| CodegenUpdateReq | 更新代码生成请求 | codegen.dart |
| CodegenCreateReq | 创建代码生成请求 | codegen.dart |
| DataSourceConfig | 数据源配置(复用) | codegen.dart |
| Config | 参数配置模型 | config.dart |
| File | 文件模型 | file.dart |
| FileClientConfig | 文件客户端配置 | file_config.dart |
| FileConfig | 文件配置模型 | file_config.dart |
| StorageType | 存储器类型枚举 | file_config.dart |
| Job | 定时任务模型 | job.dart |
| JobStatus | 任务状态常量 | job.dart |
| JobLog | 任务执行日志模型 | job_log.dart |
| JobLogStatus | 日志状态常量 | job_log.dart |
| RedisInfo | Redis信息模型 | redis.dart |
| RedisCommandStats | Redis命令统计 | redis.dart |
| RedisMonitorInfo | Redis监控信息 | redis.dart |
| DataSourceConfig | 数据源配置模型 | data_source_config.dart |
| ApiAccessLog | API访问日志模型 | api_access_log.dart |
| ApiErrorLog | API错误日志模型 | api_error_log.dart |
| ApiErrorLogProcessStatus | 错误日志处理状态 | api_error_log.dart |
| InfraConfig | 基础设施配置模型 | infra_config.dart |
| Demo01Contact | 示例联系人模型 | demo01_contact.dart |
| Demo02Category | 示例分类模型(树形) | demo02_category.dart |
| Demo03Student | 学生模型(主表) | demo03_student.dart |
| Demo03Grade | 学生班级模型(子表) | demo03_student.dart |
| Demo03Course | 学生课程模型(子表) | demo03_student.dart |

## 设计模式

### JSON序列化
所有模型类实现 `fromJson` 工厂构造函数和 `toJson` 方法，支持：
- 类型安全转换（int/string 自动处理）
- 空值安全处理
- 嵌套对象解析

### 枚举处理
采用两种方式：
- 枚举类：`StorageType` 使用 Dart enum
- 常量类：`JobStatus`、`JobLogStatus`、`ApiErrorLogProcessStatus` 使用 static const

### 计算属性
部分模型提供便捷getter：
- `File.formattedSize` - 格式化文件大小
- `File.isImage` - 判断图片类型
- `File.isPdf` - 判断PDF类型

## 使用示例

```dart
// 解析JSON
final job = Job.fromJson(jsonData);

// 转换为JSON
final json = job.toJson();

// 使用枚举
final storage = StorageType.fromValue(20); // StorageType.s3
final label = StorageType.getLabel(20);    // 'S3'

// 状态判断
if (job.status == JobStatus.normal) {
  // 任务运行中
}
```

## 相关文档

- [data-model.md](./data-model.md) - 详细数据模型文档
- [pitfalls.md](./pitfalls.md) - 常见问题与注意事项