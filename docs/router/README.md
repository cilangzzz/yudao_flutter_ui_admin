# Router 模块文档

## 模块概述

Router 模块是 Yudao Flutter Admin 项目的路由系统核心，基于 `go_router` 实现声明式路由管理，结合 `flutter_riverpod` 提供响应式的路由状态管理。支持静态路由、动态路由、路由守卫、权限控制等功能。

## 路由系统架构

```
+------------------+     +-------------------+     +------------------+
|   app_router.dart|---->|  GoRouter Provider|---->|   Route Guards   |
|  (GoRouter配置)   |     |   (路由提供者)     |     |   (权限验证)      |
+------------------+     +-------------------+     +------------------+
          |                       |                         |
          v                       v                         v
+------------------+     +-------------------+     +------------------+
| route_registry.dart|    |  dynamic_router   |     |   access_store   |
|  (路由注册表)       |---->|  _provider.dart   |---->|   (权限状态)      |
+------------------+     |  (动态路由)        |     +------------------+
          |              +-------------------+
          v                       |
+------------------+              v
|  page_routes.dart|     +-------------------+
|  (页面路由定义)    |     |   menu_provider   |
+------------------+     |   (菜单状态)        |
                         +-------------------+
```

## 主要类索引

| 文件 | 类/Provider | 说明 |
|------|-------------|------|
| `app_router.dart` | `Routes` | 路由路径常量定义 |
| `app_router.dart` | `RouteMeta` | 路由元数据模型 |
| `app_router.dart` | `routerProvider` | GoRouter 实例 Provider |
| `app_router.dart` | `RouterHelper` | 路由导航帮助类 |
| `route_registry.dart` | `PageRouteMeta` | 页面路由元数据 |
| `route_registry.dart` | `RouteRegistry` | 路由注册表(静态类) |
| `page_routes.dart` | `registerAllPageRoutes()` | 注册所有页面路由 |
| `menu_provider.dart` | `NavigationItem` | 导航项数据模型 |
| `menu_provider.dart` | `MenuState` | 菜单状态模型 |
| `menu_provider.dart` | `menuProvider` | 菜单状态 Provider |
| `dynamic_router_provider.dart` | `DynamicRouterState` | 动态路由状态 |
| `dynamic_router_provider.dart` | `dynamicRouterProvider` | 动态路由 Provider |

## 路由守卫

路由守卫通过 `_handleRedirect` 函数实现，按以下顺序执行检查：

### 1. 核心路由检查
```dart
// 核心路由无需认证，直接放行
if (_isCoreRoute(currentPath, currentName)) {
  // 已登录用户访问登录页时重定向到仪表板
  return null;
}
```

### 2. 忽略权限检查
```dart
// 路由元数据标记 ignoreAccess: true 时跳过权限验证
if (meta?.ignoreAccess == true) return null;
```

### 3. 认证状态检查
```dart
// 未认证用户重定向到登录页
if (!accessState.isAuthenticated) {
  return '${Routes.login}?redirect=${Uri.encodeComponent(currentPath)}';
}
```

### 核心路由列表
- `/login` - 登录页
- `/403` - 无权访问页
- `/404` - 页面未找到
- `/auth/*` - 认证相关路由
- `/bpm/mobile/form-preview` - BPM移动端表单

## 使用示例

### 1. 应用启动时初始化路由
```dart
void main() {
  initializeRouter(); // 注册所有页面路由
  runApp(ProviderScope(child: MyApp()));
}
```

### 2. 在 MaterialApp 中使用路由
```dart
class MyApp extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final router = ref.watch(routerProvider);
    return MaterialApp.router(
      routerConfig: router,
    );
  }
}
```

### 3. 页面导航
```dart
// 使用 go_router 导航
context.go(Routes.user);

// 使用 RouterHelper
RouterHelper.goToDashboard(context);

// 带重定向参数的登录
RouterHelper.goToLogin(context, redirect: '/system/user');
```

### 4. 注册新页面路由
```dart
// 在 page_routes.dart 的 registerAllPageRoutes() 中添加
PageRouteMeta(
  path: '/system/new-feature',
  name: 'newFeature',
  title: '新功能',
  icon: 'ant-design:star-outlined',
  permission: 'system:new-feature:list',
  builder: (context) => const NewFeaturePage(),
),
```

### 5. 定义路由路径常量
```dart
// 在 app_router.dart 的 Routes 类中添加
static const String newFeature = '/system/new-feature';
```

## 依赖关系

```
router/
  +-- app_router.dart
  |     +-- go_router (第三方库)
  |     +-- flutter_riverpod (第三方库)
  |     +-- access_store (项目内)
  |     +-- route_registry (同模块)
  |     +-- page_routes (同模块)
  |
  +-- route_registry.dart
  |     +-- flutter (SDK)
  |
  +-- page_routes.dart
  |     +-- route_registry (同模块)
  |     +-- app_router (同模块)
  |     +-- 各页面模块
  |
  +-- menu_provider.dart
  |     +-- flutter_riverpod (第三方库)
  |     +-- access_store (项目内)
  |
  +-- dynamic_router_provider.dart
  |     +-- go_router (第三方库)
  |     +-- flutter_riverpod (第三方库)
  |     +-- access_store (项目内)
  |     +-- route_registry (同模块)
  |
  +-- router.dart (导出文件)
```

## 路由层级结构

```
/ (ShellRoute - BasicLayout)
  +-- / (Dashboard)
  +-- /workspace
  +-- /analytics
  +-- /profile
  +-- /system
  |     +-- /user
  |     +-- /role
  |     +-- /menu
  |     +-- /dept
  |     +-- /dict
  |     +-- /tenant
  |     |     +-- /list
  |     |     +-- /package
  |     +-- /messages
  |     |     +-- /notice
  |     |     +-- /notify
  |     |     +-- /mail
  |     |     +-- /sms
  |     +-- ...
  +-- /infra
        +-- /config
        +-- /log
        +-- /file
        +-- /job
        +-- /monitors
        +-- ...
```

## 权限控制

路由权限通过 `routePermissionMap` 映射路由路径到权限标识：

```dart
Routes.user -> 'system:user:list'
Routes.role -> 'system:role:list'
Routes.menu -> 'system:menu:list'
```

权限验证在 `AccessState.hasPermission()` 中实现，与后端返回的用户权限列表比对。

## 详细文档

- [路由 API](api-routes.md) - 路由 API 详细说明
- [数据模型](data-model.md) - 路由相关数据模型
- [已知坑点](pitfalls.md) - 路由系统常见问题
