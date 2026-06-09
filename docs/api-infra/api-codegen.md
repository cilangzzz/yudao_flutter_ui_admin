# 代码生成 API (Codegen API)

## 概述

代码生成 API 提供基于数据库表结构的代码生成功能，支持 CRUD、树形结构、主子表等多种模板类型。

**源码文件**: `lib/api/infra/codegen_api.dart`  
**模型文件**: `lib/models/infra/codegen.dart`

## API 类: CodegenApi

### 依赖注入

```dart
final codegenApiProvider = Provider<CodegenApi>((ref) {
  return CodegenApi(ref.watch(apiClientProvider));
});
```

## 端点详情

### 1. 分页查询代码生成表定义

```dart
Future<ApiResponse<PageResult<CodegenTable>>> getCodegenTablePage(Map<String, dynamic> params)
```

- **路径**: `/infra/codegen/table/page`
- **方法**: GET
- **参数**: 
  - `pageNo`: 页码
  - `pageSize`: 每页数量
  - `tableName`: 表名 (可选)
  - `tableComment`: 表注释 (可选)

### 2. 查询列表代码生成表定义

```dart
Future<ApiResponse<List<CodegenTable>>> getCodegenTableList(int dataSourceConfigId)
```

- **路径**: `/infra/codegen/table/list`
- **方法**: GET
- **参数**: `dataSourceConfigId` - 数据源配置ID

### 3. 查询详情代码生成表定义

```dart
Future<ApiResponse<CodegenDetail>> getCodegenTable(int tableId)
```

- **路径**: `/infra/codegen/detail`
- **方法**: GET
- **参数**: `tableId` - 表ID
- **返回**: 包含表定义和字段列表

### 4. 修改代码生成表定义

```dart
Future<ApiResponse<void>> updateCodegenTable(CodegenUpdateReq data)
```

- **路径**: `/infra/codegen/update`
- **方法**: PUT
- **请求体**: CodegenUpdateReq

### 5. 同步数据库表结构

```dart
Future<ApiResponse<void>> syncCodegenFromDB(int tableId)
```

- **路径**: `/infra/codegen/sync-from-db`
- **方法**: PUT
- **参数**: `tableId` - 表ID
- **说明**: 基于数据库表结构同步字段定义

### 6. 预览生成代码

```dart
Future<ApiResponse<List<CodegenPreview>>> previewCodegen(int tableId)
```

- **路径**: `/infra/codegen/preview`
- **方法**: GET
- **参数**: `tableId` - 表ID
- **返回**: 代码预览列表 (文件路径 + 代码内容)

### 7. 下载生成代码

```dart
Future<ApiResponse<String>> downloadCodegen(int tableId)
```

- **路径**: `/infra/codegen/download`
- **方法**: GET
- **参数**: `tableId` - 表ID
- **返回**: 下载链接或文件内容

### 8. 获得数据库表定义列表

```dart
Future<ApiResponse<List<DatabaseTable>>> getSchemaTableList(Map<String, dynamic> params)
```

- **路径**: `/infra/codegen/db/table/list`
- **方法**: GET
- **参数**: 
  - `dataSourceConfigId`: 数据源配置ID
  - `name`: 表名 (可选)

### 9. 创建代码生成表定义

```dart
Future<ApiResponse<void>> createCodegenList(CodegenCreateReq data)
```

- **路径**: `/infra/codegen/create-list`
- **方法**: POST
- **请求体**: CodegenCreateReq

### 10. 删除代码生成表定义

```dart
Future<ApiResponse<void>> deleteCodegenTable(int tableId)
```

- **路径**: `/infra/codegen/delete`
- **方法**: DELETE
- **参数**: `tableId` - 表ID

### 11. 批量删除代码生成表定义

```dart
Future<ApiResponse<void>> deleteCodegenTableList(List<int> tableIds)
```

- **路径**: `/infra/codegen/delete-list`
- **方法**: DELETE
- **参数**: `tableIds` - 表ID列表 (逗号分隔)

## 数据模型

### CodegenTable (代码生成表定义)

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int? | 主键ID |
| tableId | int? | 数据库表ID |
| dataSourceConfigId | int? | 数据源配置ID |
| scene | int? | 生成场景 |
| tableName | String? | 表名称 |
| tableComment | String? | 表注释 |
| moduleName | String? | 模块名称 |
| businessName | String? | 业务名称 |
| className | String? | 类名称 |
| classComment | String? | 类注释 |
| author | String? | 作者 |
| templateType | int? | 模板类型 (1=CRUD, 2=树形, 3=主子表) |
| parentMenuId | int? | 父菜单ID |
| frontType | int? | 前端类型 |
| treeParentColumnId | int? | 树形父节点字段ID |
| treeNameColumnId | int? | 树形名称字段ID |
| masterTableId | int? | 主表ID (主子表) |
| subJoinColumnId | int? | 子表关联字段ID |
| subJoinMany | bool? | 子表是否一对多 |

### CodegenColumn (代码生成字段定义)

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int? | 主键ID |
| tableId | int? | 表ID |
| columnName | String? | 字段名称 |
| dataType | String? | 数据类型 |
| columnComment | String? | 字段注释 |
| javaType | String? | Java类型 |
| javaField | String? | Java字段名 |
| dictType | String? | 字典类型 |
| htmlType | String? | HTML类型 |
| listOperation | int? | 是否列表查询 |
| listOperationCondition | String? | 查询条件 |
| createOperation | int? | 是否新增 |
| updateOperation | int? | 是否修改 |

### CodegenDetail (代码生成详情)

| 字段 | 类型 | 说明 |
|------|------|------|
| table | CodegenTable? | 表定义 |
| columns | List<CodegenColumn> | 字段列表 |

### CodegenPreview (代码预览)

| 字段 | 类型 | 说明 |
|------|------|------|
| filePath | String? | 文件路径 |
| code | String? | 代码内容 |

## 使用示例

```dart
// 1. 查询数据库表列表
final tables = await codegenApi.getSchemaTableList({
  'dataSourceConfigId': 1,
});

// 2. 创建代码生成配置
await codegenApi.createCodegenList(CodegenCreateReq(
  dataSourceConfigId: 1,
  tableNames: ['sys_user', 'sys_role'],
));

// 3. 获取生成详情并修改
final detail = await codegenApi.getCodegenTable(1);
// 修改字段配置...

// 4. 预览代码
final preview = await codegenApi.previewCodegen(1);
for (final item in preview.data!) {
  print('${item.filePath}: ${item.code}');
}

// 5. 下载代码
await codegenApi.downloadCodegen(1);
```