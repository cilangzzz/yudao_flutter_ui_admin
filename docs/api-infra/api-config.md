# 配置 API (Config API)

## 概述

配置 API 提供系统参数配置、数据源配置、Redis 监控等基础设施配置管理功能。

**源码文件**: 
- `lib/api/infra/config_api.dart`
- `lib/api/infra/data_source_config_api.dart`
- `lib/api/infra/infra_config_api.dart`
- `lib/api/infra/redis_api.dart`

**模型文件**: 
- `lib/models/infra/config.dart`
- `lib/models/infra/data_source_config.dart`
- `lib/models/infra/infra_config.dart`
- `lib/models/infra/redis.dart`

---

## API 类: ConfigApi

### 依赖注入

```dart
final configApiProvider = Provider<ConfigApi>((ref) {
  return ConfigApi(ref.watch(apiClientProvider));
});
```

## 端点详情

### 1. 分页查询参数配置

```dart
Future<ApiResponse<PageResult<Config>>> getConfigPage(Map<String, dynamic> params)
```

- **路径**: `/infra/config/page`
- **方法**: GET
- **参数**: 
  - `pageNo`: 页码
  - `pageSize`: 每页数量
  - `category`: 配置分类 (可选)
  - `key`: 配置键名 (可选)

### 2. 查询参数配置详情

```dart
Future<ApiResponse<Config>> getConfig(int id)
```

- **路径**: `/infra/config/get`
- **方法**: GET
- **参数**: `id` - 配置ID

### 3. 根据参数键名查询参数值

```dart
Future<ApiResponse<String>> getConfigKey(String configKey)
```

- **路径**: `/infra/config/get-value-by-key`
- **方法**: GET
- **参数**: `key` - 配置键名
- **返回**: 配置值字符串

### 4. 新增参数配置

```dart
Future<ApiResponse<void>> createConfig(Config data)
```

- **路径**: `/infra/config/create`
- **方法**: POST

### 5. 修改参数配置

```dart
Future<ApiResponse<void>> updateConfig(Config data)
```

- **路径**: `/infra/config/update`
- **方法**: PUT

### 6. 删除参数配置

```dart
Future<ApiResponse<void>> deleteConfig(int id)
```

- **路径**: `/infra/config/delete`
- **方法**: DELETE

### 7. 批量删除参数配置

```dart
Future<ApiResponse<void>> deleteConfigList(List<int> ids)
```

- **路径**: `/infra/config/delete-list`
- **方法**: DELETE

---

## API 类: DataSourceConfigApi

### 依赖注入

```dart
final dataSourceConfigApiProvider = Provider<DataSourceConfigApi>((ref) {
  return DataSourceConfigApi(ref.watch(apiClientProvider));
});
```

## 端点详情

### 1. 查询数据源配置列表

```dart
Future<ApiResponse<List<DataSourceConfig>>> getDataSourceConfigList()
```

- **路径**: `/infra/data-source-config/list`
- **方法**: GET

### 2. 查询数据源配置详情

```dart
Future<ApiResponse<DataSourceConfig>> getDataSourceConfig(int id)
```

- **路径**: `/infra/data-source-config/get`
- **方法**: GET

### 3. 新增数据源配置

```dart
Future<ApiResponse<void>> createDataSourceConfig(DataSourceConfig data)
```

- **路径**: `/infra/data-source-config/create`
- **方法**: POST

### 4. 修改数据源配置

```dart
Future<ApiResponse<void>> updateDataSourceConfig(DataSourceConfig data)
```

- **路径**: `/infra/data-source-config/update`
- **方法**: PUT

### 5. 删除数据源配置

```dart
Future<ApiResponse<void>> deleteDataSourceConfig(int id)
```

- **路径**: `/infra/data-source-config/delete`
- **方法**: DELETE

### 6. 批量删除数据源配置

```dart
Future<ApiResponse<void>> deleteDataSourceConfigList(List<int> ids)
```

- **路径**: `/infra/data-source-config/delete-list`
- **方法**: DELETE

---

## API 类: RedisApi

### 依赖注入

```dart
final redisApiProvider = Provider<RedisApi>((ref) {
  return RedisApi(ref.watch(apiClientProvider));
});
```

## 端点详情

### 1. 获取 Redis 监控信息

```dart
Future<ApiResponse<RedisMonitorInfo>> getRedisMonitorInfo()
```

- **路径**: `/infra/redis/get-monitor-info`
- **方法**: GET
- **返回**: RedisMonitorInfo (包含服务器信息、命令统计)

---

## API 类: InfraConfigApi

功能与 ConfigApi 类似，使用 InfraConfig 模型。

```dart
final infraConfigApiProvider = Provider<InfraConfigApi>((ref) {
  return InfraConfigApi(ref.watch(apiClientProvider));
});
```

## 数据模型

### Config (参数配置)

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int? | 主键ID |
| category | String | 配置分类 |
| name | String | 配置名称 |
| key | String | 配置键 |
| value | String | 配置值 |
| type | int | 配置类型 |
| visible | bool | 是否可见 |
| remark | String? | 备注 |
| createTime | String? | 创建时间 |

### DataSourceConfig (数据源配置)

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int? | 主键ID |
| name | String | 数据源名称 |
| url | String | 数据源URL |
| username | String | 用户名 |
| password | String | 密码 |
| createTime | String? | 创建时间 |

### RedisMonitorInfo (Redis监控信息)

| 字段 | 类型 | 说明 |
|------|------|------|
| info | RedisInfo? | Redis服务器信息 |
| dbSize | int | 数据库键数量 |
| commandStats | List<RedisCommandStats> | 命令统计 |

### RedisInfo 关键字段

| 字段 | 说明 |
|------|------|
| redisVersion | Redis版本 |
| uptimeInSeconds | 运行时间(秒) |
| connectedClients | 连接客户端数 |
| usedMemoryHuman | 已用内存(可读) |
| totalCommandsProcessed | 总命令数 |
| keyspaceHits | 缓存命中数 |
| keyspaceMisses | 缓存未命中数 |

### RedisCommandStats (命令统计)

| 字段 | 类型 | 说明 |
|------|------|------|
| command | String | 命令名称 |
| calls | int | 调用次数 |
| usec | int | 执行耗时(微秒) |

## 使用示例

### 参数配置管理

```dart
// 获取特定配置值
final value = await configApi.getConfigKey('sys.file.upload.path');
print('上传路径: ${value.data}');

// 创建配置
await configApi.createConfig(Config(
  category: 'system',
  name: '系统名称',
  key: 'sys.name',
  value: '管理后台',
  visible: true,
));

// 更新配置
final config = await configApi.getConfig(1);
await configApi.updateConfig(Config(
  id: config.data!.id,
  category: config.data!.category,
  name: config.data!.name,
  key: config.data!.key,
  value: '新值',
));
```

### 数据源配置

```dart
// 获取所有数据源
final sources = await dataSourceConfigApi.getDataSourceConfigList();

// 创建新数据源
await dataSourceConfigApi.createDataSourceConfig(DataSourceConfig(
  name: '业务数据库',
  url: 'jdbc:mysql://localhost:3306/business',
  username: 'root',
  password: 'password',
));
```

### Redis 监控

```dart
// 获取 Redis 状态
final monitorInfo = await redisApi.getRedisMonitorInfo();
final info = monitorInfo.data!.info!;

print('版本: ${info.redisVersion}');
print('内存: ${info.usedMemoryHuman}');
print('客户端数: ${info.connectedClients}');
print('命中率: ${(int.parse(info.keyspaceHits ?? '0') / 
  (int.parse(info.keyspaceHits ?? '0') + int.parse(info.keyspaceMisses ?? '0')) * 100).toStringAsFixed(2)}%');
```