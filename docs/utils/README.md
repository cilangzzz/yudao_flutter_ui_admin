# Utils 模块文档

## 模块概述

Utils 模块提供 Flutter 应用的核心工具类，包含日志管理、响应式布局判断和图标映射功能。

## 工具类索引

| 类名 | 职责 | 文件 |
|------|------|------|
| `AppLog` | 统一日志管理，支持调用位置追踪 | `app_log.dart` |
| `DeviceUIMode` | 响应式 UI 模式判断 | `device_ui_mode.dart` |
| `Breakpoints` | 响应式断点配置 | `device_ui_mode.dart` |
| `ResponsiveValue<T>` | 响应式值容器 | `device_ui_mode.dart` |
| `MenuIconHelper` | 图标名称与 IconData 映射 | `menu_icon_helper.dart` |
| `UIMode` | UI 显示模式枚举 | `device_ui_mode.dart` |

## 快速开始

```dart
import 'package:yudao_flutter_ui_admin/utils/utils.dart';
```

---

## AppLog - 日志工具类

统一的日志管理工具，支持自动显示调用位置、多日志级别和网络请求专用格式。

### 日志级别

| 方法 | 级别 | 用途 |
|------|------|------|
| `debug()` | Debug | 开发调试信息 |
| `info()` | Info | 一般性信息 |
| `warning()` | Warning | 警告信息 |
| `error()` | Error | 错误信息 |
| `fatal()` | Fatal | 致命错误 |
| `trace()` | Trace | 执行流程跟踪 |
| `d/i/w/e()` | 简洁版 | 不显示堆栈的简洁输出 |

### 使用示例

```dart
// 基本日志输出
AppLog.debug('用户登录成功');
AppLog.info('页面加载完成');
AppLog.warning('网络连接不稳定');
AppLog.error('请求失败', error: exception);

// 带标签日志
AppLog.tagged('API', '请求响应: 200', level: Level.info);

// 网络请求日志
AppLog.network(
  'POST',
  '/api/login',
  headers: {'Authorization': 'Bearer xxx'},
  body: {'username': 'admin'},
  statusCode: 200,
);

// 控制日志开关
AppLog.setEnabled(false);  // 关闭日志
print(AppLog.isEnabled);   // 查看状态
```

---

## DeviceUIMode - 响应式布局工具

根据屏幕宽度自动判断 UI 模式，支持移动端、平板、桌面三种布局。

### 断点配置

| 模式 | 宽度范围 | 常量 |
|------|----------|------|
| Mobile | < 768px | `Breakpoints.sm` |
| Tablet | 768px - 1200px | `Breakpoints.lg` |
| Desktop | >= 1200px | - |

### 使用示例

```dart
// 获取当前模式
final mode = DeviceUIMode.of(context);
if (mode == UIMode.mobile) { /* 移动端布局 */ }

// 快速判断
if (DeviceUIMode.isMobile(context)) { /* 移动端逻辑 */ }

// 根据模式选择值
final columns = DeviceUIMode.select(
  context,
  mobile: () => 1,
  tablet: () => 2,
  desktop: () => 3,
);

// 构建响应式 Widget
Widget build(BuildContext context) {
  return DeviceUIMode.builder(
    context,
    mobile: (ctx) => MobileLayout(),
    tablet: (ctx) => TabletLayout(),
    desktop: (ctx) => DesktopLayout(),
  );
}

// 使用 LayoutBuilder 响应式构建
DeviceUIMode.layoutBuilder(
  builder: (context, mode) => Text('当前模式: $mode'),
)
```

---

## ResponsiveValue - 响应式值容器

```dart
final padding = ResponsiveValue(
  mobile: EdgeInsets.all(8),
  tablet: EdgeInsets.all(16),
  desktop: EdgeInsets.all(24),
);

// 在 build 方法中使用
final value = padding.of(context);
```

---

## MenuIconHelper - 图标映射工具

根据图标名称字符串获取对应的 `IconData`。

### 支持的图标名称

`settings`, `people`, `admin_panel_settings`, `menu`, `monitor`, `dashboard`, `folder`, `home`, `user`, `role`, `dept`, `post`, `dict`, `config`, `log`, `notice`, `file`, `table`, `chart`, `form`, `list`, `tree`, `search`, `add`, `edit`, `delete`, `refresh`, `export`, `import` 等。

### 使用示例

```dart
Icon icon = Icon(MenuIconHelper.getIconData('settings'));
Icon icon2 = Icon(MenuIconHelper.getIconData('HOME'));  // 不区分大小写

// 未找到时返回默认图标 (folder)
Icon defaultIcon = Icon(MenuIconHelper.getIconData('unknown'));
```

---

## API 速查

### AppLog

| 方法签名 | 说明 |
|----------|------|
| `static void setEnabled(bool enabled)` | 设置日志开关 |
| `static bool get isEnabled` | 获取日志状态 |
| `static void debug(message, {error, stackTrace})` | 调试日志 |
| `static void info(message, {error, stackTrace})` | 信息日志 |
| `static void warning(message, {error, stackTrace})` | 警告日志 |
| `static void error(message, {error, stackTrace})` | 错误日志 |
| `static void fatal(message, {error, stackTrace})` | 致命错误日志 |
| `static void tagged(tag, message, {level})` | 带标签日志 |
| `static void network(method, url, {...})` | 网络日志 |

### DeviceUIMode

| 方法签名 | 说明 |
|----------|------|
| `static UIMode of(BuildContext context)` | 获取当前 UI 模式 |
| `static double widthOf(BuildContext context)` | 获取屏幕宽度 |
| `static double heightOf(BuildContext context)` | 获取屏幕高度 |
| `static bool isMobile(BuildContext context)` | 是否移动端 |
| `static bool isTablet(BuildContext context)` | 是否平板 |
| `static bool isDesktop(BuildContext context)` | 是否桌面端 |
| `static T select<T>(context, {mobile, tablet, desktop})` | 模式选择值 |
| `static Widget builder(context, {mobile, tablet, desktop})` | 构建响应式 Widget |
| `static Widget layoutBuilder({builder})` | 响应式布局构建器 |

### MenuIconHelper

| 方法签名 | 说明 |
|----------|------|
| `static IconData getIconData(String? iconName)` | 根据名称获取图标 |

---

## 注意事项

1. **日志开关**：`AppLog` 在 Debug 模式默认开启，Release 模式仅输出 warning 及以上级别
2. **断点配置**：`Breakpoints` 使用固定断点 (768/1200)，可根据项目需求调整
3. **图标扩展**：`MenuIconHelper` 支持扩展 `_iconMap` 添加更多图标映射
4. **响应式值**：`ResponsiveValue` 的 tablet/desktop 值可选，未设置时回退到 mobile 值

## 详细文档

- [已知坑点](pitfalls.md) - 工具类常见问题与解决方案