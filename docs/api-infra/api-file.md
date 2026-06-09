# 文件管理 API (File API)

## 概述

文件管理 API 提供文件的上传、删除、查询等功能，支持多种存储方式 (数据库、FTP、SFTP、S3 等)。

**源码文件**: `lib/api/infra/file_api.dart`, `lib/api/infra/file_config_api.dart`  
**模型文件**: `lib/models/infra/file.dart`, `lib/models/infra/file_config.dart`

## API 类: FileApi

### 依赖注入

```dart
final fileApiProvider = Provider<FileApi>((ref) {
  return FileApi(ref.watch(apiClientProvider));
});
```

## 端点详情

### 1. 分页查询文件

```dart
Future<ApiResponse<PageResult<File>>> getFilePage(Map<String, dynamic> params)
```

- **路径**: `/infra/file/page`
- **方法**: GET
- **参数**: 
  - `pageNo`: 页码
  - `pageSize`: 每页数量
  - `path`: 文件路径 (可选)
  - `type`: 文件类型 (可选)

### 2. 删除文件

```dart
Future<ApiResponse<void>> deleteFile(int id)
```

- **路径**: `/infra/file/delete`
- **方法**: DELETE
- **参数**: `id` - 文件ID

### 3. 批量删除文件

```dart
Future<ApiResponse<void>> deleteFileList(List<int> ids)
```

- **路径**: `/infra/file/delete-list`
- **方法**: DELETE
- **参数**: `ids` - 文件ID列表 (逗号分隔)

### 4. 获取文件预签名地址

```dart
Future<ApiResponse<FilePresignedUrl>> getFilePresignedUrl(String name, {String? directory})
```

- **路径**: `/infra/file/presigned-url`
- **方法**: GET
- **参数**: 
  - `name`: 文件名
  - `directory`: 目录路径 (可选)
- **返回**: FilePresignedUrl (包含上传地址和访问地址)

### 5. 创建文件记录

```dart
Future<ApiResponse<void>> createFile(File data)
```

- **路径**: `/infra/file/create`
- **方法**: POST
- **请求体**: File 对象

---

## API 类: FileConfigApi

### 依赖注入

```dart
final fileConfigApiProvider = Provider<FileConfigApi>((ref) {
  return FileConfigApi(ref.watch(apiClientProvider));
});
```

## 端点详情

### 1. 分页查询文件配置

```dart
Future<ApiResponse<PageResult<FileConfig>>> getFileConfigPage(Map<String, dynamic> params)
```

- **路径**: `/infra/file-config/page`
- **方法**: GET

### 2. 查询文件配置详情

```dart
Future<ApiResponse<FileConfig>> getFileConfig(int id)
```

- **路径**: `/infra/file-config/get`
- **方法**: GET
- **参数**: `id` - 配置ID

### 3. 更新为主配置

```dart
Future<ApiResponse<void>> updateFileConfigMaster(int id)
```

- **路径**: `/infra/file-config/update-master`
- **方法**: PUT
- **参数**: `id` - 配置ID
- **说明**: 将指定配置设置为默认存储配置

### 4. 新增文件配置

```dart
Future<ApiResponse<void>> createFileConfig(FileConfig data)
```

- **路径**: `/infra/file-config/create`
- **方法**: POST

### 5. 修改文件配置

```dart
Future<ApiResponse<void>> updateFileConfig(FileConfig data)
```

- **路径**: `/infra/file-config/update`
- **方法**: PUT

### 6. 删除文件配置

```dart
Future<ApiResponse<void>> deleteFileConfig(int id)
```

- **路径**: `/infra/file-config/delete`
- **方法**: DELETE

### 7. 批量删除文件配置

```dart
Future<ApiResponse<void>> deleteFileConfigList(List<int> ids)
```

- **路径**: `/infra/file-config/delete-list`
- **方法**: DELETE

### 8. 测试文件配置

```dart
Future<ApiResponse<String>> testFileConfig(int id)
```

- **路径**: `/infra/file-config/test`
- **方法**: GET
- **参数**: `id` - 配置ID
- **返回**: 测试结果消息

## 数据模型

### File (文件模型)

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int? | 主键ID |
| configId | int? | 存储配置ID |
| path | String | 文件路径 |
| name | String? | 文件名 |
| url | String? | 访问URL |
| size | int? | 文件大小 (字节) |
| type | String? | MIME类型 |
| createTime | String? | 创建时间 |

**便捷方法**:
- `formattedSize`: 格式化文件大小 (如 "1.5 MB")
- `isImage`: 判断是否为图片
- `isPdf`: 判断是否为 PDF

### FilePresignedUrl (预签名地址)

| 字段 | 类型 | 说明 |
|------|------|------|
| configId | int | 存储配置ID |
| uploadUrl | String | 上传地址 |
| url | String | 访问地址 |
| path | String | 文件路径 |

### FileConfig (文件配置)

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int? | 主键ID |
| name | String | 配置名称 |
| storage | int? | 存储类型 |
| master | bool | 是否主配置 |
| visible | bool | 是否可见 |
| config | FileClientConfig? | 客户端配置 |
| remark | String? | 备注 |

### StorageType (存储类型枚举)

| 值 | 说明 |
|----|------|
| database (1) | 数据库存储 |
| db (10) | DB存储 |
| ftp (11) | FTP存储 |
| sftp (12) | SFTP存储 |
| s3 (20) | S3对象存储 |

### FileClientConfig (客户端配置)

| 字段 | 类型 | 说明 |
|------|------|------|
| basePath | String | 基础路径 |
| host | String? | 主机地址 |
| port | int? | 端口 |
| username | String? | 用户名 |
| password | String? | 密码 |
| domain | String | 访问域名 |
| endpoint | String? | S3端点 |
| bucket | String? | S3桶名 |
| accessKey | String? | S3访问密钥 |
| accessSecret | String? | S3访问密钥密文 |

## 使用示例

### 文件上传流程

```dart
// 1. 获取预签名地址
final presignedUrl = await fileApi.getFilePresignedUrl(
  'avatar.png',
  directory: 'user/avatar',
);

// 2. 使用预签名地址上传文件 (HTTP PUT)
final uploadUrl = presignedUrl.data!.uploadUrl;
final fileBytes = await File('avatar.png').readAsBytes();
await http.put(Uri.parse(uploadUrl), body: fileBytes);

// 3. 创建文件记录
await fileApi.createFile(File(
  configId: presignedUrl.data!.configId,
  path: presignedUrl.data!.path,
  name: 'avatar.png',
  url: presignedUrl.data!.url,
));
```

### 文件管理

```dart
// 查询文件列表
final files = await fileApi.getFilePage({
  'pageNo': 1,
  'pageSize': 20,
  'type': 'image',
});

// 删除文件
await fileApi.deleteFile(1);

// 批量删除
await fileApi.deleteFileList([1, 2, 3]);
```

### 文件配置管理

```dart
// 测试配置是否可用
final result = await fileConfigApi.testFileConfig(1);
print(result.data); // "测试成功"

// 设置主配置
await fileConfigApi.updateFileConfigMaster(2);
```