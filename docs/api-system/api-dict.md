# 字典管理 API

> 包含字典类型、字典数据、地区管理的 API 接口

## DictTypeApi - 字典类型管理

### 类定义

```dart
class DictTypeApi {
  final ApiClient _client;
  DictTypeApi(this._client);
}
```

### Provider

```dart
final dictTypeApiProvider = Provider<DictTypeApi>((ref) {
  return DictTypeApi(ref.watch(apiClientProvider));
});
```

### API 端点

| 方法 | 端点 | HTTP | 说明 |
|------|------|------|------|
| getDictTypePage | `/system/dict-type/page` | GET | 分页查询字典类型 |
| getDictType | `/system/dict-type/get` | GET | 查询字典类型详情 |
| createDictType | `/system/dict-type/create` | POST | 新增字典类型 |
| updateDictType | `/system/dict-type/update` | PUT | 修改字典类型 |
| deleteDictType | `/system/dict-type/delete` | DELETE | 删除字典类型 |
| deleteDictTypeList | `/system/dict-type/delete-list` | DELETE | 批量删除字典类型 |
| getSimpleDictTypeList | `/system/dict-type/list-all-simple` | GET | 获取精简字典类型列表 |

### 方法详情

#### getDictTypePage - 分页查询字典类型

```dart
Future<ApiResponse<PageResult<DictType>>> getDictTypePage(
  PageParam params, {
  String? name,
  String? type,
  int? status,
})
```

**参数**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| pageNo | int | 是 | 页码 |
| pageSize | int | 是 | 每页条数 |
| name | String? | 否 | 字典名称 |
| type | String? | 否 | 字典类型 |
| status | int? | 否 | 状态 |

#### getSimpleDictTypeList - 获取精简字典类型列表

```dart
Future<ApiResponse<List<SimpleDictType>>> getSimpleDictTypeList()
```

**返回**: `List<SimpleDictType>`

---

## DictDataApi - 字典数据管理

### 类定义

```dart
class DictDataApi {
  final ApiClient _client;
  DictDataApi(this._client);
}
```

### Provider

```dart
final dictDataApiProvider = Provider<DictDataApi>((ref) {
  return DictDataApi(ref.watch(apiClientProvider));
});
```

### API 端点

| 方法 | 端点 | HTTP | 说明 |
|------|------|------|------|
| getDictDataPage | `/system/dict-data/page` | GET | 分页查询字典数据 |
| getDictData | `/system/dict-data/get` | GET | 查询字典数据详情 |
| createDictData | `/system/dict-data/create` | POST | 新增字典数据 |
| updateDictData | `/system/dict-data/update` | PUT | 修改字典数据 |
| deleteDictData | `/system/dict-data/delete` | DELETE | 删除字典数据 |
| deleteDictDataList | `/system/dict-data/delete-list` | DELETE | 批量删除字典数据 |
| getSimpleDictDataList | `/system/dict-data/simple-list` | GET | 获取精简字典数据列表 |
| getDictDataByType | `/system/dict-data/type` | GET | 根据类型获取字典数据 |

### 方法详情

#### getDictDataPage - 分页查询字典数据

```dart
Future<ApiResponse<PageResult<DictData>>> getDictDataPage(
  PageParam params, {
  String? dictType,
  String? label,
  int? status,
})
```

#### getDictDataByType - 根据类型获取字典数据

```dart
Future<ApiResponse<List<DictData>>> getDictDataByType(String dictType)
```

**参数**: `dictType` - 字典类型编码

**返回**: `List<DictData>` - 该类型下的所有字典数据

---

## AreaApi - 地区管理

### 类定义

```dart
class AreaApi {
  final ApiClient _client;
  AreaApi(this._client);
}
```

### Provider

```dart
final areaApiProvider = Provider<AreaApi>((ref) {
  return AreaApi(ref.watch(apiClientProvider));
});
```

### API 端点

| 方法 | 端点 | HTTP | 说明 |
|------|------|------|------|
| getAreaTree | `/system/area/tree` | GET | 获得地区树 |
| getAreaByIp | `/system/area/get-by-ip` | GET | 获得 IP 对应的地区名 |

### 方法详情

#### getAreaTree - 获得地区树

```dart
Future<ApiResponse<List<Area>>> getAreaTree()
```

**返回**: `List<Area>` - 树形结构的地区列表

#### getAreaByIp - 获得 IP 对应的地区名

```dart
Future<ApiResponse<String>> getAreaByIp(String ip)
```

**参数**: `ip` - IP 地址

**返回**: `String` - 地区名称

---

## 数据模型

### DictType 字段

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int | 字典类型ID |
| name | String | 字典名称 |
| type | String | 字典类型编码 |
| status | int | 状态 |
| remark | String? | 备注 |

### DictData 字段

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int | 字典数据ID |
| sort | int | 排序 |
| label | String | 字典标签 |
| value | String | 字典值 |
| dictType | String | 字典类型 |
| status | int | 状态 |
| colorType | String? | 颜色类型 |
| cssClass | String? | CSS类名 |
| remark | String? | 备注 |

### Area 字段

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int | 地区ID |
| name | String | 地区名称 |
| parentId | int? | 父级ID |
| children | List<Area>? | 子级地区 |

---

## 使用示例

### 获取字典数据

```dart
final dictDataApi = ref.read(dictDataApiProvider);

// 获取性别字典
final response = await dictDataApi.getDictDataByType('sys_user_sex');
if (response.isSuccess) {
  final sexOptions = response.data ?? [];
  for (final item in sexOptions) {
    print('${item.label}: ${item.value}');
  }
}
```

### 创建字典类型

```dart
final dictTypeApi = ref.read(dictTypeApiProvider);

await dictTypeApi.createDictType(DictType(
  name: '用户性别',
  type: 'sys_user_sex',
  status: 0,
));
```

### 创建字典数据

```dart
await dictDataApi.createDictData(DictData(
  sort: 1,
  label: '男',
  value: '1',
  dictType: 'sys_user_sex',
  status: 0,
  colorType: 'primary',
));
```

### 获取地区树

```dart
final areaApi = ref.read(areaApiProvider);

final response = await areaApi.getAreaTree();
if (response.isSuccess) {
  // 构建省市区选择器
  buildAreaSelector(response.data ?? []);
}
```

### 根据 IP 获取地区

```dart
final areaName = await areaApi.getAreaByIp('192.168.1.1');
if (areaName.isSuccess) {
  print('IP 所属地区: ${areaName.data}');
}
```
