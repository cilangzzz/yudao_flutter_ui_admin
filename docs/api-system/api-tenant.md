# 租户管理 API

> 包含租户、租户套餐管理的 API 接口

## TenantApi - 租户管理

### 类定义

```dart
class TenantApi {
  final ApiClient _client;
  TenantApi(this._client);
}
```

### Provider

```dart
final tenantApiProvider = Provider<TenantApi>((ref) {
  return TenantApi(ref.watch(apiClientProvider));
});
```

### API 端点

| 方法 | 端点 | HTTP | 说明 |
|------|------|------|------|
| getTenantPage | `/system/tenant/page` | GET | 分页查询租户 |
| getTenant | `/system/tenant/get` | GET | 查询租户详情 |
| createTenant | `/system/tenant/create` | POST | 新增租户 |
| updateTenant | `/system/tenant/update` | PUT | 修改租户 |
| deleteTenant | `/system/tenant/delete` | DELETE | 删除租户 |
| deleteTenantList | `/system/tenant/delete-list` | DELETE | 批量删除租户 |
| getTenantSimpleList | `/system/tenant/simple-list` | GET | 获取租户精简信息列表 |

### 方法详情

#### getTenantPage - 分页查询租户

```dart
Future<ApiResponse<PageResult<Tenant>>> getTenantPage(Map<String, dynamic> params)
```

**参数**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| pageNo | int | 是 | 页码 |
| pageSize | int | 是 | 每页条数 |
| name | String? | 否 | 租户名称 |
| contactName | String? | 否 | 联系人 |
| status | int? | 否 | 状态 |

#### getTenant - 查询租户详情

```dart
Future<ApiResponse<Tenant>> getTenant(int id)
```

**参数**: `id` - 租户ID

**返回**: `Tenant`

#### createTenant - 新增租户

```dart
Future<ApiResponse<void>> createTenant(Tenant data)
```

#### updateTenant - 修改租户

```dart
Future<ApiResponse<void>> updateTenant(Tenant data)
```

#### getTenantSimpleList - 获取租户精简信息列表

```dart
Future<ApiResponse<List<Tenant>>> getTenantSimpleList()
```

---

## TenantPackageApi - 租户套餐管理

### 类定义

```dart
class TenantPackageApi {
  final ApiClient _client;
  TenantPackageApi(this._client);
}
```

### Provider

```dart
final tenantPackageApiProvider = Provider<TenantPackageApi>((ref) {
  return TenantPackageApi(ref.watch(apiClientProvider));
});
```

### API 端点

| 方法 | 端点 | HTTP | 说明 |
|------|------|------|------|
| getTenantPackagePage | `/system/tenant-package/page` | GET | 分页查询租户套餐 |
| getTenantPackage | `/system/tenant-package/get` | GET | 查询租户套餐详情 |
| createTenantPackage | `/system/tenant-package/create` | POST | 新增租户套餐 |
| updateTenantPackage | `/system/tenant-package/update` | PUT | 修改租户套餐 |
| deleteTenantPackage | `/system/tenant-package/delete` | DELETE | 删除租户套餐 |
| deleteTenantPackageList | `/system/tenant-package/delete-list` | DELETE | 批量删除租户套餐 |
| getTenantPackageSimpleList | `/system/tenant-package/get-simple-list` | GET | 获取租户套餐精简信息列表 |

### 方法详情

#### getTenantPackagePage - 分页查询租户套餐

```dart
Future<ApiResponse<PageResult<TenantPackage>>> getTenantPackagePage(Map<String, dynamic> params)
```

**参数**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| pageNo | int | 是 | 页码 |
| pageSize | int | 是 | 每页条数 |
| name | String? | 否 | 套餐名称 |
| status | int? | 否 | 状态 |

#### getTenantPackageSimpleList - 获取租户套餐精简信息列表

```dart
Future<ApiResponse<List<TenantPackage>>> getTenantPackageSimpleList()
```

---

## 数据模型

### Tenant 字段

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int | 租户ID |
| name | String | 租户名称 |
| contactName | String? | 联系人 |
| contactMobile | String? | 联系手机 |
| packageId | int? | 套餐ID |
| username | String? | 管理员账号 |
| password | String? | 管理员密码 |
| expireTime | DateTime? | 过期时间 |
| accountCount | int? | 账号数量 |
| status | int | 状态 |
| website | String? | 网站地址 |
| remark | String? | 备注 |

### TenantPackage 字段

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int | 套餐ID |
| name | String | 套餐名称 |
| status | int | 状态 |
| remark | String? | 备注 |
| menuIds | List<int> | 关联菜单ID |
| createTime | DateTime? | 创建时间 |

---

## 使用示例

### 分页查询租户

```dart
final tenantApi = ref.read(tenantApiProvider);

final response = await tenantApi.getTenantPage({
  'pageNo': 1,
  'pageSize': 10,
  'name': '测试',
});

if (response.isSuccess) {
  final tenants = response.data?.list ?? [];
  for (final tenant in tenants) {
    print('租户: ${tenant.name}');
  }
}
```

### 创建租户

```dart
final response = await tenantApi.createTenant(Tenant(
  name: '新租户',
  contactName: '联系人',
  contactMobile: '13800138000',
  packageId: 1,
  username: 'admin',
  password: '123456',
  accountCount: 100,
  expireTime: DateTime.now().add(Duration(days: 365)),
  status: 0,
));
```

### 获取套餐列表

```dart
final packageApi = ref.read(tenantPackageApiProvider);

final packages = await packageApi.getTenantPackageSimpleList();
if (packages.isSuccess) {
  // 用于租户创建时的套餐选择
  showPackageSelector(packages.data ?? []);
}
```

### 创建租户套餐

```dart
await tenantPackageApi.createTenantPackage(TenantPackage(
  name: '标准套餐',
  status: 0,
  menuIds: [1, 2, 3, 100, 101, 102],
  remark: '包含基础功能',
));
```
