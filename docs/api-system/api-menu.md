# 菜单管理 API

> 菜单资源管理，用于构建系统导航和权限控制

## MenuApi - 菜单管理

### 类定义

```dart
class MenuApi {
  final ApiClient _client;
  MenuApi(this._client);
}
```

### Provider

```dart
final menuApiProvider = Provider<MenuApi>((ref) {
  return MenuApi(ref.watch(apiClientProvider));
});
```

### API 端点

| 方法 | 端点 | HTTP | 说明 |
|------|------|------|------|
| getMenuList | `/system/menu/list` | GET | 查询菜单列表 |
| getMenu | `/system/menu/get` | GET | 获取菜单详情 |
| createMenu | `/system/menu/create` | POST | 新增菜单 |
| updateMenu | `/system/menu/update` | PUT | 修改菜单 |
| deleteMenu | `/system/menu/delete` | DELETE | 删除菜单 |
| deleteMenuList | `/system/menu/delete-list` | DELETE | 批量删除菜单 |
| getSimpleMenusList | `/system/menu/simple-list` | GET | 获取精简菜单列表 |

### 方法详情

#### getMenuList - 查询菜单列表

```dart
Future<ApiResponse<List<Menu>>> getMenuList({Map<String, dynamic>? params})
```

**可选参数**

| 字段 | 类型 | 说明 |
|------|------|------|
| name | String | 菜单名称 |
| status | int | 状态 |

**返回**: `List<Menu>` - 菜单列表（树形结构）

#### getMenu - 获取菜单详情

```dart
Future<ApiResponse<Menu>> getMenu(int id)
```

**参数**: `id` - 菜单ID

**返回**: `Menu`

#### createMenu - 新增菜单

```dart
Future<ApiResponse<void>> createMenu(Menu data)
```

**参数**: `Menu` 对象

#### updateMenu - 修改菜单

```dart
Future<ApiResponse<void>> updateMenu(Menu data)
```

**参数**: `Menu` 对象（需包含 id）

#### deleteMenu - 删除菜单

```dart
Future<ApiResponse<void>> deleteMenu(int id)
```

**注意**: 删除菜单时会级联删除子菜单

#### deleteMenuList - 批量删除菜单

```dart
Future<ApiResponse<void>> deleteMenuList(List<int> ids)
```

#### getSimpleMenusList - 获取精简菜单列表

```dart
Future<ApiResponse<List<SimpleMenu>>> getSimpleMenusList()
```

**返回**: `List<SimpleMenu>` - 用于菜单选择器等场景

---

## Menu 数据模型

### Menu 字段

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int | 菜单ID |
| name | String | 菜单名称 |
| permission | String? | 权限标识 |
| type | int | 菜单类型 |
| sort | int | 排序 |
| parentId | int? | 父菜单ID |
| path | String? | 路由路径 |
| icon | String? | 图标 |
| component | String? | 组件路径 |
| status | int | 状态 |
| visible | bool | 是否可见 |
| keepAlive | bool | 是否缓存 |
| children | List<Menu>? | 子菜单 |

### 菜单类型

| 值 | 说明 |
|----|------|
| 1 | 目录 |
| 2 | 菜单 |
| 3 | 按钮 |

### SimpleMenu 字段

| 字段 | 类型 | 说明 |
|------|------|------|
| id | int | 菜单ID |
| name | String | 菜单名称 |
| parentId | int? | 父菜单ID |

---

## 使用示例

### 获取菜单树

```dart
final menuApi = ref.read(menuApiProvider);

final response = await menuApi.getMenuList();
if (response.isSuccess) {
  final menus = response.data ?? [];
  // 构建菜单树
  buildMenuTree(menus);
}
```

### 创建目录菜单

```dart
await menuApi.createMenu(Menu(
  name: '系统管理',
  type: 1, // 目录
  sort: 1,
  parentId: 0,
  path: '/system',
  icon: 'system',
  status: 0,
));
```

### 创建页面菜单

```dart
await menuApi.createMenu(Menu(
  name: '用户管理',
  type: 2, // 菜单
  sort: 1,
  parentId: 1, // 父菜单ID
  path: 'user',
  component: 'system/user/index',
  permission: 'system:user:list',
  status: 0,
));
```

### 创建按钮权限

```dart
await menuApi.createMenu(Menu(
  name: '用户创建',
  type: 3, // 按钮
  sort: 1,
  parentId: 100, // 所属菜单ID
  permission: 'system:user:create',
  status: 0,
));
```

### 构建菜单树

```dart
List<Menu> buildMenuTree(List<Menu> menus, {int parentId = 0}) {
  return menus
      .where((menu) => menu.parentId == parentId)
      .map((menu) => menu.copyWith(
        children: buildMenuTree(menus, parentId: menu.id),
      ))
      .toList();
}
```
