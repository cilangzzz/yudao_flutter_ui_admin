# 常见问题与注意事项 (Pitfalls)

## API 使用注意事项

### 1. 参数传递格式

**问题**: 批量删除接口参数格式不一致

```dart
// 正确用法: 使用逗号分隔的字符串
await fileApi.deleteFileList([1, 2, 3]);
// 实际发送: ids=1,2,3 (Query参数)
```

**注意**: 大多数批量删除接口使用逗号分隔的 Query 参数，而非 JSON 数组 Body。

---

### 2. 分页参数命名

**问题**: 分页参数命名可能不一致

```dart
// 后端约定的分页参数
final response = await codegenApi.getCodegenTablePage({
  'pageNo': 1,    // 注意是 pageNo 而非 page
  'pageSize': 10, // 注意是 pageSize 而非 size
});
```

**建议**: 参考 API 文档确认参数命名，常见命名有:
- `pageNo` / `pageSize` (本项目使用)
- `page` / `size`
- `pageNum` / `pageSize`

---

### 3. 文件上传流程

**问题**: 文件上传需要两步操作

```dart
// 错误: 直接调用 createFile
await fileApi.createFile(File(path: 'test.png')); // 这只是创建记录

// 正确流程:
// 1. 获取预签名地址
final presigned = await fileApi.getFilePresignedUrl('test.png');

// 2. 使用预签名地址上传文件到存储服务
await http.put(Uri.parse(presigned.data!.uploadUrl), body: fileBytes);

// 3. 创建文件记录 (可选，某些存储服务自动创建)
await fileApi.createFile(File(
  configId: presigned.data!.configId,
  path: presigned.data!.path,
  url: presigned.data!.url,
));
```

---

### 4. 类型转换问题

**问题**: 后端返回的数值可能是字符串

模型中已处理常见转换:

```dart
// 模型中安全转换示例
id: json['id'] is int ? json['id'] : int.tryParse(json['id']?.toString() ?? ''),
```

**建议**: 
- 使用 `int.tryParse` 而非 `int.parse` 防止异常
- 处理 `null` 情况

---

### 5. 可空字段处理

**问题**: 必填字段与可空字段区分

```dart
// 必填字段: 使用 required 或默认值
class Config {
  final String category;  // 必填
  final int type = 0;     // 有默认值
}

// 可空字段: 使用 ?
class File {
  final String? name;     // 可空
}
```

**建议**: 
- 创建对象时必填字段必须提供
- toJson() 中可空字段使用 `if (field != null)` 过滤

---

## 模型使用注意事项

### 1. toJson() 不包含密码字段

```dart
// DataSourceConfig.toJson() 不包含 password
Map<String, dynamic> toJson() {
  return {
    if (id != null) 'id': id,
    'name': name,
    'url': url,
    'username': username,
    // password 不发送，安全考虑
  };
}
```

**注意**: 更新数据源配置时，密码可能需要特殊处理。

---

### 2. 时间字段格式

**问题**: 时间字段为字符串格式

```dart
class Job {
  final String? createTime;  // 字符串而非 DateTime
  final String? beginTime;
}
```

**建议**: 使用时间工具类转换:

```dart
DateTime? parseTime(String? time) {
  return time != null ? DateTime.tryParse(time) : null;
}
```

---

### 3. 枚举值使用

**问题**: 部分状态使用静态常量而非枚举

```dart
// JobStatus 使用静态常量
class JobStatus {
  static const int normal = 0;
  static const int stop = 1;
}

// StorageType 使用枚举
enum StorageType {
  database(1, '数据库'),
  ...
}
```

**建议**: 根据实际定义选择使用方式:

```dart
// 常量方式
if (job.status == JobStatus.normal) { ... }

// 枚举方式
final type = StorageType.fromValue(fileConfig.storage);
print(type?.label);
```

---

## 性能相关注意事项

### 1. 分页查询优化

**建议**: 
- 合理设置 pageSize，避免过大 (建议 20-50)
- 使用精确查询条件减少数据量
- 避免频繁查询，考虑缓存常用配置

---

### 2. Redis 信息获取

**问题**: RedisInfo 包含大量字段，解析较慢

**建议**: 
- 仅获取需要的关键字段
- 不要频繁轮询 Redis 监控

---

### 3. 日志查询

**建议**: 
- 添加时间范围限制
- 使用 traceId 精确查询
- 导出功能适合大数据量场景

---

## 错误处理注意事项

### 1. ApiResponse 处理

```dart
final response = await jobApi.getJob(1);

// 正确: 检查 success 和 data
if (response.success && response.data != null) {
  final job = response.data!;
}

// 错误: 直接使用 data
final job = response.data; // 可能为 null
```

---

### 2. 异常捕获

```dart
try {
  await jobApi.deleteJob(1);
} catch (e) {
  // 处理网络异常、超时等
  print('删除失败: $e');
}
```

---

## Riverpod 使用注意事项

### 1. Provider 生命周期

```dart
// 在 Widget 中使用
class JobListPage extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final jobApi = ref.watch(jobApiProvider); // 监听变化
    // 或
    final jobApi = ref.read(jobApiProvider);  // 仅读取
  }
}
```

**建议**: 
- `ref.watch`: 数据会随状态变化更新
- `ref.read`: 在回调中使用，避免重建

---

### 2. 多 API 组合使用

```dart
// 在同一页面使用多个 API
final jobApi = ref.watch(jobApiProvider);
final jobLogApi = ref.watch(jobLogApiProvider);
```

**注意**: 多 Provider 同时 watch 可能导致频繁重建。

---

## 其他注意事项

### 1. 主配置唯一性

文件配置中 `master = true` 的配置只能有一个:

```dart
// 设置主配置会取消其他配置的主配置状态
await fileConfigApi.updateFileConfigMaster(1);
```

---

### 2. 任务状态流转

```dart
// 正确的状态流转
JobStatus.normal -> JobStatus.stop (暂停)
JobStatus.stop -> JobStatus.normal (恢复)

// 不能直接删除运行中的任务 (某些后端限制)
// 建议: 先暂停再删除
await jobApi.updateJobStatus(1, JobStatus.stop);
await jobApi.deleteJob(1);
```

---

### 3. 数据源配置关联

代码生成依赖数据源配置:

```dart
// 查询数据库表需要指定数据源
final tables = await codegenApi.getSchemaTableList({
  'dataSourceConfigId': 1, // 必须提供
});
```

---

### 4. Demo API 用途

Demo01/02/03 API 是代码生成示例:

- Demo01: 单表 CRUD 示例
- Demo02: 树形结构示例
- Demo03: 主子表示例 (三种模式: Normal/Inner/ERP)

**建议**: 参考 Demo API 实现自己的业务 API。