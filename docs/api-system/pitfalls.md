# 常见问题与陷阱

> API System 模块开发注意事项与常见陷阱

## API 调用陷阱

### 1. 忘记检查响应状态

**错误示例**

```dart
final response = await userApi.getUser(1);
final user = response.data!; // 可能抛出空指针异常
```

**正确做法**

```dart
final response = await userApi.getUser(1);
if (response.isSuccess && response.data != null) {
  final user = response.data!;
  // 处理用户数据
} else {
  // 处理错误
  print('错误: ${response.msg}');
}
```

### 2. 分页参数未正确传递

**错误示例**

```dart
final response = await userApi.getUserPage(UserPageParam(
  pageNo: 0, // 页码从 1 开始
  pageSize: 10,
));
```

**正确做法**

```dart
final response = await userApi.getUserPage(UserPageParam(
  pageNo: 1, // 页码从 1 开始
  pageSize: 10,
));
```

### 3. 批量删除 ID 列表为空

**错误示例**

```dart
await userApi.deleteUserList([]); // 空列表会导致请求失败
```

**正确做法**

```dart
if (ids.isNotEmpty) {
  await userApi.deleteUserList(ids);
}
```

### 4. 树形数据未正确处理

**错误示例**

```dart
final response = await menuApi.getMenuList();
// 直接使用 response.data，但未构建树形结构
```

**正确做法**

```dart
final response = await menuApi.getMenuList();
if (response.isSuccess) {
  final allMenus = response.data ?? [];
  // 构建树形结构
  final menuTree = _buildTree(allMenus, parentId: 0);
}

List<Menu> _buildTree(List<Menu> menus, {required int parentId}) {
  return menus
      .where((m) => m.parentId == parentId)
      .map((m) => m.copyWith(
        children: _buildTree(menus, parentId: m.id),
      ))
      .toList();
}
```

## Provider 使用陷阱

### 1. 在 build 方法中调用 API

**错误示例**

```dart
@override
Widget build(BuildContext context) {
  final userApi = ref.read(userApiProvider);
  userApi.getUserPage(...); // 不应在 build 中调用
  return Container();
}
```

**正确做法**

```dart
@override
void initState() {
  super.initState();
  WidgetsBinding.instance.addPostFrameCallback((_) {
    ref.read(userApiProvider).getUserPage(...);
  });
}
```

### 2. 混淆 read 和 watch

**错误示例**

```dart
// 在事件处理中使用 watch
final userApi = ref.watch(userApiProvider);
await userApi.deleteUser(1);
```

**正确做法**

```dart
// 在事件处理中使用 read
final userApi = ref.read(userApiProvider);
await userApi.deleteUser(1);
```

**说明**:
- `watch` 用于 UI 响应式更新
- `read` 用于事件处理（按钮点击等）

### 3. 未正确释放资源

**错误示例**

```dart
final response = await ref.read(userApiProvider).getUserPage(...);
// 未处理 loading 状态
```

**正确做法**

```dart
try {
  setState(() => _loading = true);
  final response = await ref.read(userApiProvider).getUserPage(...);
  // 处理响应
} finally {
  setState(() => _loading = false);
}
```

## 数据处理陷阱

### 1. 状态值理解错误

**常见状态值**

| 模块 | 状态值 0 | 状态值 1 |
|------|---------|---------|
| 用户/角色/菜单 | 启用 | 禁用 |
| 字典数据 | 启用 | 禁用 |
| 登录日志 | 成功 | 失败 |
| 操作日志 | 成功 | 失败 |

**注意**: 部分模块状态值可能与直觉相反，请查阅具体 API 文档。

### 2. 时间格式问题

**错误示例**

```dart
final expireTime = '2024-12-31'; // 格式不完整
```

**正确做法**

```dart
final expireTime = DateTime(2024, 12, 31, 23, 59, 59);
// 或使用字符串格式
final expireTimeStr = '2024-12-31 23:59:59';
```

### 3. 权限标识命名规范

**推荐格式**: `{模块}:{资源}:{操作}`

```dart
// 菜单权限
'system:user:list'
'system:user:create'
'system:user:update'
'system:user:delete'

// 按钮权限
'system:user:export'
'system:user:import'
```

## 业务逻辑陷阱

### 1. 删除用户前未处理关联数据

**问题**: 删除用户时，可能存在关联数据（如用户角色关联）

**解决方案**: 后端会自动处理关联数据，但前端应提示用户确认

```dart
final confirm = await showConfirmDialog('确定删除该用户？相关数据将被清除');
if (confirm) {
  await userApi.deleteUser(userId);
}
```

### 2. 角色分配菜单权限未考虑父菜单

**问题**: 分配菜单权限时，只勾选子菜单可能导致权限不完整

**解决方案**: 前端应自动勾选父菜单

```dart
Set<int> expandMenuIds(List<Menu> allMenus, Set<int> selectedIds) {
  final result = Set<int>.from(selectedIds);
  for (final menu in allMenus) {
    if (result.contains(menu.id) && menu.parentId != null) {
      result.add(menu.parentId!);
    }
  }
  return result;
}
```

### 3. 租户套餐变更未提示影响

**问题**: 修改租户套餐的菜单权限会影响已关联的租户

**解决方案**: 前端应提示影响范围

```dart
final confirm = await showConfirmDialog(
  '修改套餐将影响关联的租户权限，确定修改？',
);
```

## 性能优化

### 1. 避免重复请求简单列表

**问题**: 多个页面都需要简单列表数据

**解决方案**: 使用 Riverpod 缓存

```dart
final simpleUsersProvider = FutureProvider<List<SimpleUser>>((ref) async {
  final userApi = ref.watch(userApiProvider);
  final response = await userApi.getSimpleUserList();
  return response.data ?? [];
});
```

### 2. 字典数据本地缓存

**问题**: 字典数据频繁请求

**解决方案**: 使用本地缓存

```dart
class DictCache {
  static final Map<String, List<DictData>> _cache = {};

  static Future<List<DictData>> getDictData(
    DictDataApi api,
    String dictType,
  ) async {
    if (_cache.containsKey(dictType)) {
      return _cache[dictType]!;
    }
    final response = await api.getDictDataByType(dictType);
    final data = response.data ?? [];
    _cache[dictType] = data;
    return data;
  }
}
```

### 3. 分页数据预加载

**问题**: 用户翻页时等待响应

**解决方案**: 预加载下一页数据

```dart
// 当前页加载完成后，预加载下一页
Future<void> loadPage(int pageNo) async {
  final response = await userApi.getUserPage(...);
  // 预加载下一页
  if (response.data?.list.isNotEmpty ?? false) {
    userApi.getUserPage(pageNo + 1); // 不等待
  }
}
```

## 错误处理

### 统一错误处理

```dart
extension ApiErrorHandler on ApiResponse {
  void handle({
    required VoidCallback onSuccess,
    VoidCallback? onError,
    String? customErrorMsg,
  }) {
    if (isSuccess) {
      onSuccess();
    } else {
      if (onError != null) {
        onError();
      } else {
        showToast(customErrorMsg ?? msg ?? '操作失败');
      }
    }
  }
}
```

### 网络异常处理

```dart
try {
  final response = await userApi.getUserPage(...);
  // 处理响应
} on DioException catch (e) {
  switch (e.type) {
    case DioExceptionType.connectionTimeout:
      showToast('连接超时');
      break;
    case DioExceptionType.connectionError:
      showToast('网络连接失败');
      break;
    default:
      showToast('请求失败: ${e.message}');
  }
} catch (e) {
  showToast('未知错误: $e');
}
```
