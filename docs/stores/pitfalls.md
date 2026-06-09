# 已知坑点

本文档记录 stores 模块使用中需要注意的问题和常见陷阱。

## AccessStore 坑点

### 1. Token 刷新时不要调用 setAccess

**问题：** 调用 `setAccess()` 会同时设置 accessToken 和 refreshToken，但刷新 Token 时通常只需要更新 accessToken。

**建议：** 使用 `setAccessToken()` 方法仅更新访问令牌。

```dart
// 错误：刷新时调用 setAccess 可能导致 refreshToken 被覆盖
await accessStore.setAccess(accessToken: newToken);

// 正确：仅更新 accessToken
await accessStore.setAccessToken(newToken);
```

### 2. clearAccess 需要配合 clearUser

**问题：** `clearAccess()` 只清除 Token 和菜单，不会清除用户信息，可能导致状态不一致。

**建议：** 退出登录时同时调用两个清除方法。

```dart
Future<void> logout() async {
  await ref.read(accessStoreProvider.notifier).clearAccess();
  await ref.read(userStoreProvider.notifier).clearUser();
}
```

### 3. 权限检查的时机

**问题：** 在 Token 加载完成前检查权限会返回 false，即使实际有权限。

**建议：** 在需要权限控制的场景，先判断 `isAuthenticated`。

```dart
// 可能有问题
if (accessStore.hasPermission('system:user:create')) {
  // ...
}

// 更安全的方式
if (accessState.isAuthenticated && accessStore.hasPermission('system:user:create')) {
  // ...
}
```

---

## UserStore 坑点

### 1. UserInfoStore.fromJson 的数据格式

**问题：** `fromJson` 期望的数据格式是芋道后台 `get-permission-info` 接口的响应格式，不是通用的用户信息格式。

**数据结构要求：**
```json
{
  "user": {
    "id": 1,
    "username": "admin",
    "nickname": "管理员"
  },
  "roles": ["admin"],
  "permissions": ["*:*:*"]
}
```

### 2. 用户信息的加载时机

**问题：** `build()` 方法中调用 `_loadStoredUser()` 是异步的，初始状态 userInfo 为 null。

**建议：** 在 UI 中使用 `isLoading` 状态或提供默认值。

```dart
final userState = ref.watch(userStoreProvider);
if (userState.isLoading || userState.userInfo == null) {
  return CircularProgressIndicator();
}
```

---

## DictStore 坑点

### 1. 字典缓存不会自动失效

**问题：** 字典数据持久化到 SharedPreferences，不会自动失效。如果后台字典数据更新，前端可能显示旧数据。

**建议：** 在关键操作（如登录成功、刷新页面）时调用 `clearCache()` 清除旧缓存，或重新加载字典。

```dart
// 登录成功后清除旧字典缓存
await ref.read(dictStoreProvider.notifier).clearCache();
// 重新加载需要的字典
await loadDictionaries();
```

### 2. getLabel 的默认返回值

**问题：** 当找不到匹配的字典项时，`getLabel()` 返回 `-`，而不是空字符串或原始值。

**建议：** 如果需要不同的默认行为，需要自行处理。

```dart
final label = dictState.getLabel('status', 'unknown');
// 如果找不到，返回 '-'

// 如果需要返回原始值
final customLabel = dictState.getDict('status')
    .firstWhere((e) => e.value == 'unknown', orElse: () => DictData(value: 'unknown', label: 'unknown'))
    .label;
```

---

## TabNotifier 坑点

### 1. 固定 Tab (affix) 不能关闭

**问题：** 调用 `closeTab()` 对 affix=true 的 Tab 无效，方法内部直接 return。

**建议：** 如果需要动态移除固定的 Tab，需要直接操作 state.tabs（不推荐），或设计时考虑清楚哪些 Tab 需要固定。

### 2. 关闭当前激活 Tab 的激活逻辑

**问题：** 关闭当前激活的 Tab 时，会激活前一个或后一个 Tab，逻辑基于索引位置，不是最近访问顺序。

**激活规则：** `tabIndex.clamp(0, newTabs.length - 1)`

```dart
// 假设 tabs: [A, B, C, D]，activePath: C（index 2）
// 关闭 C 后，激活的是 index 2 的 Tab，即 D
// 结果：tabs: [A, B, D]，activePath: D
```

### 3. Tab 唯一标识是 path

**问题：** `TabItem` 的相等性判断只基于 `path`，相同 path 不同 title 的 Tab 会被视为同一个。

**建议：** 确保不同页面的路由路径唯一，避免冲突。

```dart
// 这两个 Tab 被视为相同
TabItem(path: '/user/1', title: '用户详情');
TabItem(path: '/user/1', title: '编辑用户');

// 建议：使用包含 ID 的唯一路径
TabItem(path: '/user/detail/1', title: '用户详情');
TabItem(path: '/user/edit/1', title: '编辑用户');
```

### 4. restoreFromJson 不会合并初始化的固定 Tab

**问题：** `restoreFromJson()` 直接替换所有 tabs，不会保留初始化时的固定 Tab（如仪表板）。

**建议：** 如果需要合并，需要自行处理。

```dart
// 当前实现
void restoreFromJson(List<dynamic>? jsonList, String? activePath) {
  // 直接替换，不保留原有的固定 Tab
  state = restoredState;
}

// 如果需要保留固定 Tab，应该这样处理
void restoreFromJsonWithAffix(List<dynamic>? jsonList, String? activePath) {
  final restoredState = TabState.fromJsonList(jsonList, activePath);
  final affixTabs = state.tabs.where((t) => t.affix).toList();
  final newTabs = [...affixTabs];
  for (final tab in restoredState.tabs) {
    if (!newTabs.any((t) => t.path == tab.path)) {
      newTabs.add(tab);
    }
  }
  state = TabState(tabs: newTabs, activePath: activePath);
}
```

---

## 通用坑点

### 1. SharedPreferences 初始化时机

**问题：** 所有使用 SharedPreferences 的 Store 都在 `build()` 中异步初始化，但 `build()` 本身不是 async 方法。

**建议：** 不要假设首次读取时数据已加载完成。

```dart
// build() 方法签名
@override
AccessState build() {
  _storage = const FlutterSecureStorage();
  _loadStoredData(); // 异步调用，不等待
  return const AccessState();
}

// state 可能在异步加载完成前就被使用
```

### 2. Provider 的 read vs watch

**问题：** 在事件处理器中错误使用 `watch`，可能导致不必要的重建。

**建议：**
- 在 Widget build 方法中使用 `watch` 监听状态变化
- 在事件处理器（如 onPressed）中使用 `read` 获取 Notifier

```dart
// 正确用法
class MyWidget extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // 使用 watch 监听状态
    final state = ref.watch(accessStoreProvider);
    
    return ElevatedButton(
      onPressed: () {
        // 使用 read 获取 notifier
        ref.read(accessStoreProvider.notifier).clearAccess();
      },
      child: Text('退出'),
    );
  }
}
```
