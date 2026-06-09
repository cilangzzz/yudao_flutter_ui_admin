# Router 模块已知坑点

## 1. 路由重定向循环

### 问题
在 `_handleRedirect` 中，如果重定向逻辑不正确，可能导致无限重定向循环。

### 示例场景
```dart
// 错误示例：已登录用户访问登录页时没有正确处理
if (currentPath == Routes.login && accessState.isAuthenticated) {
  return Routes.dashboard; // 正确
}
// 但如果 dashboard 又重定向到 login，就会循环
```

### 解决方案
确保重定向逻辑完整：
```dart
// 正确做法：检查是否为核心路由时，已登录用户访问登录页重定向到仪表板
if (_isCoreRoute(currentPath, currentName)) {
  if (currentPath == Routes.login && accessState.isAuthenticated) {
    final redirect = state.uri.queryParameters['redirect'];
    if (redirect != null && redirect.isNotEmpty) {
      return Uri.decodeComponent(redirect);
    }
    return Routes.dashboard;
  }
  return null;
}
```

---

## 2. 路由路径不匹配

### 问题
GoRouter 的路径匹配是精确的，子路由路径需要使用相对路径。

### 示例场景
```dart
// 错误示例：子路由使用绝对路径
GoRoute(
  path: '/system',  // 父路由
  routes: [
    GoRoute(path: '/system/user', ...), // 错误：应该使用相对路径
  ],
)
```

### 解决方案
```dart
// 正确做法：子路由使用相对路径
GoRoute(
  path: '/system',
  routes: [
    GoRoute(path: 'user', ...), // 正确：相对路径
  ],
)
```

---

## 3. ShellRoute 中的布局重建

### 问题
ShellRoute 的 builder 在每次路由变化时都会调用，可能导致不必要的布局重建。

### 示例场景
```dart
ShellRoute(
  builder: (context, state, child) {
    // 这里每次路由变化都会执行
    return BasicLayout(child: child);
  },
  routes: [...],
)
```

### 解决方案
确保 `BasicLayout` 使用 `const` 构造函数或实现 `shouldNotifyClients`：
```dart
class BasicLayout extends StatelessWidget {
  final Widget child;
  const BasicLayout({super.key, required this.child}); // 使用 const

  @override
  Widget build(BuildContext context) {
    // ...
  }
}
```

---

## 4. 动态路由参数丢失

### 问题
使用 `context.go()` 导航到带参数的路由时，参数可能丢失。

### 示例场景
```dart
// 注册动态路由
GoRoute(
  path: 'user/:id',
  builder: (context, state) {
    final id = state.pathParameters['id']; // 可能为 null
    return UserDetailPage(id: id);
  },
)

// 错误导航方式
context.go('/system/user/123'); // 可能无法正确匹配
```

### 解决方案
确保路径格式正确，使用 `state.pathParameters` 获取参数：
```dart
// 正确导航
context.go('/system/user/123');

// 在 builder 中安全获取参数
builder: (context, state) {
  final id = state.pathParameters['id'];
  if (id == null) {
    return const ErrorPage(message: '缺少用户ID');
  }
  return UserDetailPage(id: id);
}
```

---

## 5. Provider 依赖循环

### 问题
`routerProvider` 依赖 `accessStoreProvider`，如果在 `accessStore` 中使用路由可能导致循环依赖。

### 示例场景
```dart
// access_store.dart 中
class AccessNotifier extends Notifier<AccessState> {
  void logout() {
    context.go(Routes.login); // 错误：可能导致循环
  }
}
```

### 解决方案
在 UI 层处理导航：
```dart
// 正确做法：在 UI 组件中处理
ElevatedButton(
  onPressed: () {
    ref.read(accessStoreProvider.notifier).logout();
    context.go(Routes.login);
  },
  child: Text('退出登录'),
)
```

---

## 6. 路由刷新不触发

### 问题
`GoRouterRefreshStream` 监听 `accessStoreProvider`，但如果状态变化方式不正确，可能不会触发刷新。

### 示例场景
```dart
// 错误示例：直接修改状态属性
state.isAuthenticated = true; // 不会触发 notifyListeners
```

### 解决方案
使用 `state = state.copyWith(isAuthenticated: true)` 方式更新状态：
```dart
// 正确做法
state = state.copyWith(
  isAuthenticated: true,
  accessToken: newToken,
);
```

---

## 7. 菜单路径拼接错误

### 问题
`_convertMenuItem` 中路径拼接逻辑复杂，可能导致路径重复或缺失。

### 示例场景
后端返回：
```json
{
  "path": "/user",
  "children": [
    { "path": "/user/list" }  // 已经包含父路径
  ]
}
```

### 解决方案
检查路径拼接逻辑：
```dart
String fullPath = menu.path;
if (parentPath != null && parentPath.isNotEmpty) {
  if (menu.path.startsWith('/')) {
    if (!menu.path.startsWith(parentPath)) {
      fullPath = '$parentPath${menu.path}';
    }
  } else {
    fullPath = '$parentPath/${menu.path}';
  }
}
```

---

## 8. 路由权限缓存问题

### 问题
用户权限变更后，路由权限映射 `routePermissionMap` 不会自动更新。

### 解决方案
权限检查使用 `AccessState.hasPermission()` 动态判断：
```dart
static bool canAccess(String path, AccessState accessState) {
  final permission = routePermissionMap[path];
  if (permission == null) return true;
  return accessState.hasPermission(permission);
}
```

---

## 9. 路由元数据未注册

### 问题
新添加的路由如果在 `routeMetaMap` 中未注册元数据，可能导致标题、图标等显示问题。

### 解决方案
添加新路由时，同步更新：
1. `Routes` 类中的路径常量
2. `routeMetaMap` 中的元数据
3. `routePermissionMap` 中的权限映射
4. `page_routes.dart` 中的 `PageRouteMeta` 注册

---

## 10. GoRouter 版本兼容性

### 问题
不同版本的 go_router API 可能有变化。

### 当前版本注意事项
- 使用 `GoRouterState` 获取路由参数
- `ShellRoute` 的 builder 签名为 `(context, state, child)`
- 使用 `refreshListenable` 实现认证状态刷新

### 建议
升级 go_router 版本时，检查 breaking changes 并更新代码。

---

## 最佳实践总结

1. **始终使用路由常量**：避免硬编码路径字符串
2. **同步更新所有映射**：添加路由时更新所有相关映射表
3. **处理空值情况**：在 builder 中检查参数是否为 null
4. **避免循环依赖**：不在 Provider 中直接使用路由导航
5. **使用 const 构造函数**：减少不必要的 widget 重建
6. **测试路由守卫**：确保认证/权限逻辑正确
7. **调试模式开启日志**：`debugLogDiagnostics: true` 帮助排查问题
