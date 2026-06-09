# 路由数据模型

## NavigationItem - 导航项数据模型

用于菜单显示的导航项数据结构。

```dart
class NavigationItem {
  final String id;                    // 唯一标识
  final String label;                 // 显示标签
  final String path;                  // 路由路径
  final IconData? icon;               // 图标(未选中)
  final IconData? selectedIcon;       // 图标(选中)
  final List<NavigationItem> children; // 子菜单
  final bool isExpanded;              // 是否展开
}
```

### 构造函数

```dart
const NavigationItem({
  required this.id,
  required this.label,
  required this.path,
  this.icon,
  this.selectedIcon,
  this.children = const [],
  this.isExpanded = false,
});
```

### 方法

| 方法 | 返回类型 | 说明 |
|------|----------|------|
| `hasChildren` | `bool` | 是否有子菜单(getter) |
| `copyWith(...)` | `NavigationItem` | 复制并修改属性 |

### 使用示例

```dart
final item = NavigationItem(
  id: 'user',
  label: '用户管理',
  path: '/system/user',
  icon: Icons.people_outline,
  selectedIcon: Icons.people,
);

// 判断是否有子菜单
if (item.hasChildren) {
  // 渲染子菜单
}

// 复制并修改
final updatedItem = item.copyWith(isExpanded: true);
```

---

## MenuState - 菜单状态模型

管理菜单的整体状态。

```dart
class MenuState {
  final List<NavigationItem> menuItems; // 菜单项列表
  final Set<String> expandedIds;        // 展开的菜单ID集合
  final String? selectedPath;           // 当前选中的路径
}
```

### 构造函数

```dart
const MenuState({
  this.menuItems = const [],
  this.expandedIds = const {},
  this.selectedPath,
});
```

### 方法

| 方法 | 返回类型 | 说明 |
|------|----------|------|
| `copyWith(...)` | `MenuState` | 复制并修改属性 |

---

## RouteMeta - 路由元数据模型

定义路由的显示和权限属性。

```dart
class RouteMeta {
  final String title;          // 页面标题
  final String? icon;          // 图标标识(如 'ant-design:user-outlined')
  final bool hideInMenu;       // 是否在菜单中隐藏
  final bool hideInTab;        // 是否在标签页中隐藏
  final bool hideInBreadcrumb; // 是否在面包屑中隐藏
  final bool ignoreAccess;     // 是否忽略权限检查
  final bool affixTab;         // 是否固定在标签栏
  final int? order;            // 排序权重(越小越靠前)
}
```

### 构造函数

```dart
const RouteMeta({
  required this.title,
  this.icon,
  this.hideInMenu = false,
  this.hideInTab = false,
  this.hideInBreadcrumb = false,
  this.ignoreAccess = false,
  this.affixTab = false,
  this.order,
});
```

### 使用示例

```dart
// 定义路由元数据
final meta = RouteMeta(
  title: '用户管理',
  icon: 'ant-design:user-outlined',
  hideInMenu: false,
);

// 在路由映射中使用
final Map<String, RouteMeta> routeMetaMap = {
  Routes.user: const RouteMeta(
    title: '用户管理',
    icon: 'ant-design:user-outlined',
  ),
};
```

---

## PageRouteMeta - 页面路由元数据

用于 RouteRegistry 注册的路由完整信息。

```dart
class PageRouteMeta {
  final String path;           // 路由路径
  final String name;           // 路由名称(GoRoute的name参数)
  final String title;          // 页面标题
  final String? icon;          // 图标标识
  final String? permission;    // 所需权限标识
  final bool hideInMenu;       // 是否在菜单中隐藏
  final bool ignoreAccess;     // 是否忽略权限检查
  final List<String> aliases;  // 路由别名列表
  final WidgetBuilder builder; // 页面构建器
}
```

### 构造函数

```dart
const PageRouteMeta({
  required this.path,
  required this.name,
  required this.title,
  this.icon,
  this.permission,
  this.hideInMenu = false,
  this.ignoreAccess = false,
  this.aliases = const [],
  required this.builder,
});
```

### 计算属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `isDynamic` | `bool` | 是否为动态路由(路径包含 `:param`) |

### 使用示例

```dart
// 注册页面路由
RouteRegistry.register(
  PageRouteMeta(
    path: '/system/user',
    name: 'user',
    title: '用户管理',
    icon: 'ant-design:user-outlined',
    permission: 'system:user:list',
    builder: (context) => const UserPage(),
  ),
);

// 动态路由示例
RouteRegistry.register(
  PageRouteMeta(
    path: '/user/:id',
    name: 'userDetail',
    title: '用户详情',
    builder: (context) => const UserDetailPage(),
  ),
);
// isDynamic 将返回 true
```

---

## DynamicRouterState - 动态路由状态模型

管理动态生成的路由配置。

```dart
class DynamicRouterState {
  final List<RouteBase> routes;         // 所有路由列表
  final Map<String, RouteMeta> metaMap; // 路由元数据映射
  final Map<String, String> permissionMap; // 路由权限映射
  final bool isInitialized;             // 是否已初始化
}
```

### 构造函数

```dart
const DynamicRouterState({
  this.routes = const [],
  this.metaMap = const {},
  this.permissionMap = const {},
  this.isInitialized = false,
});
```

### 方法

| 方法 | 返回类型 | 说明 |
|------|----------|------|
| `copyWith(...)` | `DynamicRouterState` | 复制并修改属性 |

---

## 图标映射表

`menu_provider.dart` 中定义了图标名称到 Flutter Icons 的映射：

```dart
final Map<String, IconData> _iconMap = {
  'dashboard': Icons.dashboard_outlined,
  'user': Icons.people_outline,
  'role': Icons.admin_panel_settings_outlined,
  'menu': Icons.menu_outlined,
  'dept': Icons.account_tree_outlined,
  'dict': Icons.book_outlined,
  'notify': Icons.notifications_outlined,
  'mail': Icons.mail_outlined,
  'sms': Icons.sms_outlined,
  'log': Icons.description_outlined,
  'settings': Icons.settings_outlined,
  'tenant': Icons.business_outlined,
  // ...更多映射
};
```

### 使用示例

```dart
// 从后端获取的图标名称转换为 Flutter IconData
final iconName = 'user';
final icon = _iconMap[iconName] ?? _iconMap['default'];

// 选中状态图标
final selectedIcon = _iconMap['${iconName}-filled'] ?? _iconMap[iconName];
```

---

## 数据流关系

```
API Response (MenuItem[])
        |
        v
  accessStoreProvider
        |
        +---> menuProvider (NavigationItem[])
        |           |
        |           v
        |     菜单渲染组件
        |
        +---> dynamicRouterProvider (RouteBase[])
                    |
                    v
              GoRouter 配置
```

### MenuItem (来自 access_store)

后端返回的菜单数据结构(推断)：

```dart
class MenuItem {
  final String id;
  final String name;
  final String path;
  final String? icon;
  final List<MenuItem> children;
}
```
