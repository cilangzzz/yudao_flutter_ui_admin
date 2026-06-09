# 路由 API 详情

## Routes 类 - 路由路径常量

定义所有路由路径常量，避免硬编码字符串。

### 核心路由

| 常量 | 值 | 说明 |
|------|-----|------|
| `login` | `/login` | 登录页 |
| `dashboard` | `/` | 仪表板(首页) |
| `forbidden` | `/403` | 无权访问页 |
| `notFound` | `/404` | 页面未找到 |

### 认证路由

| 常量 | 值 | 说明 |
|------|-----|------|
| `auth` | `/auth` | 认证模块根路径 |
| `codeLogin` | `/auth/code-login` | 验证码登录 |
| `qrCodeLogin` | `/auth/qrcode-login` | 二维码登录 |
| `forgetPassword` | `/auth/forget-password` | 忘记密码 |
| `register` | `/auth/register` | 注册 |
| `socialLogin` | `/auth/social-login` | 社交登录 |
| `ssoLogin` | `/auth/sso-login` | SSO登录 |

### 系统管理路由

| 常量 | 值 | 说明 |
|------|-----|------|
| `system` | `/system` | 系统管理根路径 |
| `user` | `/system/user` | 用户管理 |
| `role` | `/system/role` | 角色管理 |
| `menu` | `/system/menu` | 菜单管理 |
| `dept` | `/system/dept` | 部门管理 |
| `dict` | `/system/dict` | 字典管理 |
| `dictType` | `/system/dict-type` | 字典类型 |
| `dictData` | `/system/dict-data` | 字典数据 |
| `area` | `/system/area` | 地区管理 |
| `post` | `/system/post` | 岗位管理 |

### 租户管理路由

| 常量 | 值 | 说明 |
|------|-----|------|
| `tenant` | `/system/tenant` | 租户管理根路径 |
| `tenantList` | `/system/tenant/list` | 租户列表 |
| `tenantPackage` | `/system/tenant/package` | 租户套餐 |

### 消息管理路由

| 常量 | 值 | 说明 |
|------|-----|------|
| `messages` | `/system/messages` | 消息管理根路径 |
| `notice` | `/system/messages/notice` | 通知公告 |
| `notifyTemplate` | `/system/messages/notify/notify-template` | 通知模板 |
| `notifyMessage` | `/system/messages/notify/notify-message` | 我的站内信 |
| `mailAccount` | `/system/messages/mail/mail-account` | 邮箱账号 |
| `mailTemplate` | `/system/messages/mail/mail-template` | 邮件模板 |
| `mailLog` | `/system/messages/mail/mail-log` | 邮件日志 |
| `smsChannel` | `/system/messages/sms/sms-channel` | 短信渠道 |
| `smsTemplate` | `/system/messages/sms/sms-template` | 短信模板 |
| `smsLog` | `/system/messages/sms/sms-log` | 短信日志 |

### 基础设施路由

| 常量 | 值 | 说明 |
|------|-----|------|
| `infra` | `/infra` | 基础设施根路径 |
| `config` | `/infra/config` | 参数配置 |
| `dataSourceConfig` | `/infra/data-source-config` | 数据源配置 |
| `apiAccessLog` | `/infra/log/api-access-log` | API访问日志 |
| `apiErrorLog` | `/infra/log/api-error-log` | API错误日志 |
| `file` | `/infra/file/file` | 文件管理 |
| `fileConfig` | `/infra/file/file-config` | 文件配置 |
| `job` | `/infra/job/list` | 定时任务 |
| `jobLog` | `/infra/job/log` | 任务日志 |
| `codegen` | `/infra/codegen` | 代码生成 |
| `druid` | `/infra/monitors/druid` | Druid监控 |
| `redis` | `/infra/monitors/redis` | Redis监控 |
| `server` | `/infra/monitors/admin-server` | 服务器监控 |
| `swagger` | `/infra/swagger` | API文档 |
| `websocket` | `/infra/websocket` | WebSocket |
| `build` | `/infra/build` | 表单构建 |

---

## RouteMeta 类 - 路由元数据

```dart
class RouteMeta {
  final String title;          // 页面标题
  final String? icon;          // 图标标识
  final bool hideInMenu;       // 是否在菜单中隐藏
  final bool hideInTab;        // 是否在标签页中隐藏
  final bool hideInBreadcrumb; // 是否在面包屑中隐藏
  final bool ignoreAccess;     // 是否忽略权限检查
  final bool affixTab;         // 是否固定标签页
  final int? order;            // 排序权重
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

---

## RouterHelper 类 - 路由导航帮助

### 静态方法

| 方法 | 签名 | 说明 |
|------|------|------|
| `goToLogin` | `void goToLogin(BuildContext context, {String? redirect})` | 跳转到登录页 |
| `goToAfterLogin` | `void goToAfterLogin(BuildContext context, {String? redirect})` | 登录后跳转 |
| `goToForbidden` | `void goToForbidden(BuildContext context)` | 跳转到403页 |
| `goToDashboard` | `void goToDashboard(BuildContext context)` | 跳转到仪表板 |
| `canAccess` | `bool canAccess(String path, AccessState accessState)` | 检查是否有权限访问 |
| `getRouteMeta` | `RouteMeta? getRouteMeta(String path)` | 获取路由元数据 |
| `getRequiredPermission` | `String? getRequiredPermission(String path)` | 获取路由所需权限 |
| `isCoreRoute` | `bool isCoreRoute(String path)` | 是否为核心路由 |

---

## RouteRegistry 类 - 路由注册表

静态类，管理所有页面路由元数据。

### 静态方法

| 方法 | 签名 | 说明 |
|------|------|------|
| `register` | `void register(PageRouteMeta meta)` | 注册单个路由 |
| `registerAll` | `void registerAll(List<PageRouteMeta> routes)` | 批量注册路由 |
| `getRoute` | `PageRouteMeta? getRoute(String path)` | 获取指定路径的路由 |
| `getAllRoutes` | `List<PageRouteMeta> getAllRoutes()` | 获取所有已注册路由 |
| `getStaticRoutes` | `List<PageRouteMeta> getStaticRoutes()` | 获取静态路由 |
| `getDynamicRoutes` | `List<PageRouteMeta> getDynamicRoutes()` | 获取动态路由 |
| `matchDynamicRoute` | `PageRouteMeta? matchDynamicRoute(String path)` | 匹配动态路由 |
| `getRouteOrMatch` | `PageRouteMeta? getRouteOrMatch(String path)` | 获取或匹配路由 |
| `extractPathParameters` | `Map<String, String> extractPathParameters(String pattern, String path)` | 提取路径参数 |
| `clear` | `void clear()` | 清除所有路由 |
| `hasRoute` | `bool hasRoute(String path)` | 检查路由是否存在 |

### 属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `routeCount` | `int` | 已注册路由数量 |

---

## PageRouteMeta 类 - 页面路由元数据

```dart
class PageRouteMeta {
  final String path;           // 路由路径
  final String name;           // 路由名称
  final String title;          // 页面标题
  final String? icon;          // 图标标识
  final String? permission;    // 所需权限
  final bool hideInMenu;       // 是否在菜单中隐藏
  final bool ignoreAccess;     // 是否忽略权限检查
  final List<String> aliases;  // 路由别名列表
  final WidgetBuilder builder; // 页面构建器
}
```

### 计算属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `isDynamic` | `bool` | 是否为动态路由(包含 `:param` 参数) |

---

## Providers

### routerProvider

```dart
final routerProvider = Provider<GoRouter>((ref) { ... });
```

GoRouter 实例的 Provider，提供完整的路由配置。

### menuProvider

```dart
final menuProvider = NotifierProvider<MenuNotifier, MenuState>((ref) { ... });
```

菜单状态 Provider，管理导航菜单数据。

### flatMenuItemsProvider

```dart
final flatMenuItemsProvider = Provider<List<NavigationItem>>((ref) { ... });
```

扁平化菜单项 Provider，用于简单的单层菜单显示。

### dynamicRouterProvider

```dart
final dynamicRouterProvider = NotifierProvider<DynamicRouterNotifier, DynamicRouterState>((ref) { ... });
```

动态路由 Provider，根据菜单数据动态生成路由配置。
