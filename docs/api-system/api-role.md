# 角色管理 API

> 包含角色管理、权限分配的 API 接口

## RoleApi - 角色管理

### 类定义

```dart
class RoleApi {
  final ApiClient _client;
  RoleApi(this._client);
}
```

### Provider

```dart
final roleApiProvider = Provider<RoleApi>((ref) {
  return RoleApi(ref.watch(apiClientProvider));
});
```

### API 端点

| 方法 | 端点 | HTTP | 说明 |
|------|------|------|------|
| getRolePage | `/system/role/page` | GET | 分页查询角色 |
| getRole | `/system/role/get` | GET | 查询角色详情 |
| createRole | `/system/role/create` | POST | 新增角色 |
| updateRole | `/system/role/update` | PUT | 修改角色 |
| deleteRole | `/system/role/delete` | DELETE | 删除角色 |
| deleteRoleList | `/system/role/delete-list` | DELETE | 批量删除角色 |
| getSimpleRoleList | `/system/role/simple-list` | GET | 获取精简角色列表 |

### 方法详情

#### getRolePage - 分页查询角色

```dart
Future<ApiResponse<PageResult<Role>>> getRolePage(PageParam params)
```

**参数**: `PageParam` 分页参数

**返回**: `PageResult<Role>`

#### getRole - 查询角色详情

```dart
Future<ApiResponse<Role>> getRole(int id)
```

**参数**: `id` - 角色ID

**返回**: `Role`

#### createRole - 新增角色

```dart
Future<ApiResponse<void>> createRole(Role data)
```

**参数**: `Role` 对象

#### updateRole - 修改角色

```dart
Future<ApiResponse<void>> updateRole(Role data)
```

**参数**: `Role` 对象（需包含 id）

#### deleteRole - 删除角色

```dart
Future<ApiResponse<void>> deleteRole(int id)
```

#### deleteRoleList - 批量删除角色

```dart
Future<ApiResponse<void>> deleteRoleList(List<int> ids)
```

#### getSimpleRoleList - 获取精简角色列表

```dart
Future<ApiResponse<List<Role>>> getSimpleRoleList()
```

**返回**: `List<Role>` - 用于下拉选择等场景

---

## PermissionApi - 权限管理

### 类定义

```dart
class PermissionApi {
  final ApiClient _client;
  PermissionApi(this._client);
}
```

### Provider

```dart
final permissionApiProvider = Provider<PermissionApi>((ref) {
  return PermissionApi(ref.watch(apiClientProvider));
});
```

### API 端点

| 方法 | 端点 | HTTP | 说明 |
|------|------|------|------|
| getRoleMenuList | `/system/permission/list-role-menus` | GET | 查询角色菜单权限 |
| assignRoleMenu | `/system/permission/assign-role-menu` | POST | 赋予角色菜单权限 |
| assignRoleDataScope | `/system/permission/assign-role-data-scope` | POST | 赋予角色数据权限 |
| getUserRoleList | `/system/permission/list-user-roles` | GET | 查询用户角色列表 |
| assignUserRole | `/system/permission/assign-user-role` | POST | 赋予用户角色 |

### 方法详情

#### getRoleMenuList - 查询角色菜单权限

```dart
Future<ApiResponse<List<int>>> getRoleMenuList(int roleId)
```

**参数**: `roleId` - 角色ID

**返回**: `List<int>` - 菜单ID列表

#### assignRoleMenu - 赋予角色菜单权限

```dart
Future<ApiResponse<void>> assignRoleMenu(AssignRoleMenuReq data)
```

**参数**: `AssignRoleMenuReq`

| 字段 | 类型 | 说明 |
|------|------|------|
| roleId | int | 角色ID |
| menuIds | List<int> | 菜单ID列表 |

#### assignRoleDataScope - 赋予角色数据权限

```dart
Future<ApiResponse<void>> assignRoleDataScope(AssignRoleDataScopeReq data)
```

**参数**: `AssignRoleDataScopeReq`

| 字段 | 类型 | 说明 |
|------|------|------|
| roleId | int | 角色ID |
| dataScope | int | 数据范围 |
| dataScopeDeptIds | List<int> | 部门ID列表 |

**数据范围枚举**

| 值 | 说明 |
|----|------|
| 1 | 全部数据权限 |
| 2 | 指定部门数据权限 |
| 3 | 本部门数据权限 |
| 4 | 本部门及以下数据权限 |
| 5 | 仅本人数据权限 |

#### getUserRoleList - 查询用户角色列表

```dart
Future<ApiResponse<List<int>>> getUserRoleList(int userId)
```

**参数**: `userId` - 用户ID

**返回**: `List<int>` - 角色ID列表

#### assignUserRole - 赋予用户角色

```dart
Future<ApiResponse<void>> assignUserRole(AssignUserRoleReq data)
```

**参数**: `AssignUserRoleReq`

| 字段 | 类型 | 说明 |
|------|------|------|
| userId | int | 用户ID |
| roleIds | List<int> | 角色ID列表 |

---

## 使用示例

### 分页查询角色

```dart
final roleApi = ref.read(roleApiProvider);

final response = await roleApi.getRolePage(PageParam(
  pageNo: 1,
  pageSize: 10,
));

if (response.isSuccess) {
  final roles = response.data?.list ?? [];
  for (final role in roles) {
    print('角色: ${role.name}');
  }
}
```

### 创建角色

```dart
final response = await roleApi.createRole(Role(
  name: '测试角色',
  code: 'test_role',
  sort: 1,
  status: 0,
));
```

### 分配角色菜单权限

```dart
final permissionApi = ref.read(permissionApiProvider);

await permissionApi.assignRoleMenu(AssignRoleMenuReq(
  roleId: 1,
  menuIds: [1, 2, 3, 100, 101],
));
```

### 分配用户角色

```dart
await permissionApi.assignUserRole(AssignUserRoleReq(
  userId: 1,
  roleIds: [1, 2],
));
```

### 查询角色拥有的菜单

```dart
final menuIds = await permissionApi.getRoleMenuList(1);
if (menuIds.isSuccess) {
  print('菜单ID: ${menuIds.data}');
}
```
