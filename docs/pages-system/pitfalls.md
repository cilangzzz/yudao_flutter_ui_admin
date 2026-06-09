# pages-system 常见问题与陷阱

## 状态管理陷阱

### 1. Riverpod Provider 使用错误

**问题**: 在 `StatefulWidget` 中直接使用 `ref.read()` 而非 `ref.watch()`。

```dart
// 错误示例
class _UserPageState extends ConsumerState<UserPage> {
  @override
  void initState() {
    super.initState();
    final api = ref.read(userApiProvider); // 正确 - initState 中只能用 read
    _loadData(api);
  }

  Widget build(BuildContext context) {
    final data = ref.read(userApiProvider); // 错误 - build 中应该用 watch
    return Text(data.toString());
  }
}

// 正确示例
Widget build(BuildContext context) {
  final data = ref.watch(userApiProvider); // 正确 - 自动响应状态变化
  return Text(data.toString());
}
```

**解决方案**:
- `initState`/`dispose` 中使用 `ref.read()`
- `build` 中使用 `ref.watch()` 监听状态变化
- 异步操作中使用 `ref.read()`

### 2. 状态更新后未清空选中项

**问题**: 删除数据后，选中项 `Set<int>` 未清空导致界面异常。

```dart
// 错误示例
Future<void> _deleteSelected() async {
  await api.deleteList(_selectedIds.toList());
  _loadData(); // 未清空 _selectedIds
}

// 正确示例
Future<void> _deleteSelected() async {
  await api.deleteList(_selectedIds.toList());
  setState(() {
    _selectedIds.clear(); // 清空选中项
  });
  _loadData();
}
```

## 响应式布局陷阱

### 1. 移动端布局溢出

**问题**: 固定宽度组件在移动端导致溢出。

```dart
// 错误示例
SizedBox(
  width: 400, // 固定宽度可能溢出
  child: TextField(...),
)

// 正确示例
LayoutBuilder(
  builder: (context, constraints) {
    final isMobile = constraints.maxWidth < 768;
    return SizedBox(
      width: isMobile ? constraints.maxWidth : 400,
      child: TextField(...),
    );
  },
)
```

**推荐方案**: 使用 `DeviceUIMode.layoutBuilder` 或 `DeviceUIMode.isMobile(context)`。

### 2. 搜索栏布局适配不足

**问题**: 搜索字段过多时移动端布局混乱。

```dart
// 推荐方案: 使用 Wrap + 响应式字段
Wrap(
  spacing: 12,
  runSpacing: 8,
  children: [
    SizedBox(
      width: DeviceUIMode.select(context, mobile: constraints.maxWidth, desktop: 200.0),
      child: TextField(...),
    ),
    // 移动端隐藏部分搜索字段
    if (!DeviceUIMode.isMobile(context))
      SizedBox(width: 200, child: TextField(...)),
  ],
)
```

## 数据加载陷阱

### 1. 重复加载问题

**问题**: 多次快速触发加载导致数据覆盖或请求冲突。

```dart
// 错误示例
Future<void> _loadData() async {
  setState(() => _isLoading = true);
  final response = await api.getData(); // 未防止重复请求
  setState(() => _dataList = response.data);
}

// 正确示例
Future<void> _loadData() async {
  if (_isLoading && _dataList.isNotEmpty) return; // 防止重复加载
  setState(() => _isLoading = true);
  try {
    final response = await api.getData();
    setState(() => _dataList = response.data);
  } finally {
    setState(() => _isLoading = false);
  }
}
```

### 2. 加载状态未正确处理

**问题**: `setState` 在异步操作后调用，可能 `mounted` 为 false。

```dart
// 错误示例
Future<void> _loadData() async {
  final response = await api.getData();
  setState(() => _dataList = response.data); // 可能 mounted 为 false
}

// 正确示例
Future<void> _loadData() async {
  final response = await api.getData();
  if (mounted) { // 检查 mounted 状态
    setState(() => _dataList = response.data);
  }
}
```

## 树形结构陷阱

### 1. 树形数据构建错误

**问题**: 递归构建树时遗漏根节点判断。

```dart
// 错误示例
List<Dept> _buildTree(List<Dept> all) {
  return all.map((d) => d.copyWith(children: _buildChildren(d.id))).toList();
  // 未过滤根节点，导致重复
}

// 正确示例
List<Dept> _buildTree(List<Dept> all) {
  final roots = all.where((d) => d.parentId == null || d.parentId == 0);
  return roots.map((d) => d.copyWith(children: _buildChildren(d.id))).toList();
}
```

### 2. 树节点展开状态丢失

**问题**: 刷新数据后展开状态 `_expandedMap` 丢失。

```dart
// 解决方案: 数据刷新时保留展开状态
Future<void> _loadDeptList() async {
  final response = await api.getDeptList();
  setState(() {
    _deptList = response.data;
    _deptTree = _buildTree(response.data);
    // 不清空 _expandedMap，保留展开状态
  });
}
```

### 3. 子节点删除检查缺失

**问题**: 删除有子节点的树节点时未检查。

```dart
// 错误示例
Future<void> _deleteDept(Dept dept) async {
  await api.deleteDept(dept.id!); // 未检查子节点
}

// 正确示例
Future<void> _deleteDept(Dept dept) async {
  if (dept.children != null && dept.children!.isNotEmpty) {
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(content: Text('存在子部门，无法删除')),
    );
    return;
  }
  await api.deleteDept(dept.id!);
}
```

## 表单验证陷阱

### 1. 表单验证时机错误

**问题**: 弹窗表单验证在 `StatefulBuilder` 中无法触发。

```dart
// 错误示例
showDialog(
  builder: (context) => StatefulBuilder(
    builder: (context, setState) {
      return AlertDialog(
        actions: [
          ElevatedButton(
            onPressed: () {
              if (!formKey.currentState!.validate()) return; // formKey 可能未关联
            },
          ),
        ],
      );
    },
  ),
);

// 正确示例: 确保 Form 包含 GlobalKey
showDialog(
  builder: (context) => StatefulBuilder(
    builder: (context, setState) {
      return AlertDialog(
        content: Form(
          key: formKey, // 关联 GlobalKey
          child: ...,
        ),
      );
    },
  ),
);
```

### 2. 必填字段判断不足

**问题**: 新增时必填字段验证与编辑时混淆。

```dart
// 正确示例: 区分新增/编辑验证
TextFormField(
  validator: (value) {
    if (!isEdit && (value == null || value.isEmpty)) {
      return '请输入用户名'; // 新增时必填
    }
    return null;
  },
)
```

## 异步操作陷阱

### 1. 操作结果未正确提示

**问题**: API 失败时未显示错误消息。

```dart
// 错误示例
Future<void> _deleteUser(User user) async {
  final response = await api.deleteUser(user.id!);
  if (response.isSuccess) {
    ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text('删除成功')));
  }
  // 失败时无提示
}

// 正确示例
Future<void> _deleteUser(User user) async {
  final response = await api.deleteUser(user.id!);
  if (mounted) {
    if (response.isSuccess) {
      ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text('删除成功')));
      _loadData();
    } else {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text(response.msg.isNotEmpty ? response.msg : '删除失败')),
      );
    }
  }
}
```

### 2. 异步回调中未检查 mounted

**问题**: 异步操作完成时 Widget 已销毁，调用 `setState` 报错。

```dart
// 错误示例
Future<void> _loadData() async {
  final response = await api.getData();
  setState(() => ...); // Widget 可能已销毁
}

// 正确示例
Future<void> _loadData() async {
  final response = await api.getData();
  if (mounted) {
    setState(() => ...);
  }
}
```

## 国际化陷阱

### 1. 硬编码文本

**问题**: 直接使用中文字符串而非国际化。

```dart
// 错误示例
Text('用户管理');
AlertDialog(title: Text('确认删除'));

// 正确示例
Text(S.current.userManagement);
AlertDialog(title: Text(S.current.confirmDelete));
```

### 2. 国际化资源未加载

**问题**: 页面加载前国际化资源未初始化。

```dart
// 解决方案: 在 MaterialApp 中配置
MaterialApp(
  localizationsDelegates: [
    S.delegate,
    GlobalMaterialLocalizations.delegate,
    GlobalWidgetsLocalizations.delegate,
  ],
  supportedLocales: S.supportedLocales,
)
```

## 导出功能陷阱

### 1. 导出参数格式错误

**问题**: 导出时时间参数格式与查询不一致。

```dart
// 错误示例
params['createTime'] = _dateRange!.start.toString(); // 格式不正确

// 正确示例
params['createTime'] = [
  _dateRange!.start.toIso8601String(),
  _dateRange!.end.toIso8601String(),
];
```

### 2. 导出响应类型未指定

**问题**: 导出 Excel 时未指定 `ResponseType.bytes`。

```dart
// 错误示例
await dio.get('/system/user/export-excel', queryParameters: params);

// 正确示例
await dio.get<List<int>>(
  '/system/user/export-excel',
  queryParameters: params,
  options: Options(responseType: ResponseType.bytes),
);
```

## 内存泄漏陷阱

### 1. TextEditingController 未释放

**问题**: 页面销毁时 Controller 未 dispose。

```dart
// 错误示例
class _UserPageState extends ConsumerState<UserPage> {
  final _searchController = TextEditingController();
  // 未 dispose
}

// 正确示例
class _UserPageState extends ConsumerState<UserPage> {
  final _searchController = TextEditingController();

  @override
  void dispose() {
    _searchController.dispose();
    super.dispose();
  }
}
```

### 2. StreamSubscription 未取消

**问题**: 订阅 Stream 后未在 dispose 中取消。

```dart
// 正确示例
StreamSubscription? _subscription;

@override
void dispose() {
  _subscription?.cancel();
  super.dispose();
}
```

## 性能陷阱

### 1. 大数据量树形渲染慢

**问题**: 菜单/部门树默认全展开导致性能问题。

```dart
// 解决方案: 默认折叠，按需展开
bool _isExpanded = false; // 默认折叠
final Map<int, bool> _expandedMap = {}; // 展开状态记录
```

### 2. ListView 未使用 builder

**问题**: 大列表使用 `ListView(children: [...])` 而非 `ListView.builder`。

```dart
// 错误示例 - 大数据量
ListView(children: _items.map((e) => Tile(e)).toList());

// 正确示例
ListView.builder(
  itemCount: _items.length,
  itemBuilder: (context, index) => Tile(_items[index]),
);
```

## 权限陷阱

### 1. 权限检查缺失

**问题**: 页面未正确配置权限标识。

```dart
// 正确示例: 路由定义中配置权限
final userPageRoute = PageRouteMeta(
  path: '/system/user',
  permission: 'system:user:list', // 权限标识
  builder: (context) => const UserPage(),
);
```

### 2. 操作按钮权限未校验

**问题**: 删除/导出按钮未检查对应权限。

```dart
// 解决方案: 根据权限显示按钮
if (hasPermission('system:user:delete'))
  ElevatedButton.icon(
    onPressed: _deleteSelected,
    icon: Icon(Icons.delete),
    label: Text(S.current.deleteBatch),
  ),
```

## 最佳实践总结

1. **状态管理**: 使用 Riverpod，区分 `read`/`watch` 使用场景
2. **响应式布局**: 使用 `DeviceUIMode.layoutBuilder` 适配
3. **异步安全**: 操作前检查条件，完成后检查 `mounted`
4. **表单验证**: 使用 `GlobalKey<FormState>`，区分新增/编辑逻辑
5. **国际化**: 所有 UI 文本使用 `S.current.xxx`
6. **内存管理**: Controller/Subscription 在 dispose 中释放
7. **树形数据**: 保留展开状态，删除前检查子节点
8. **错误提示**: API 失败时显示具体错误消息