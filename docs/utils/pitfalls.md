# Utils 模块已知坑点

本文档记录 utils 模块中各工具类的已知问题、注意事项和最佳实践。

---

## AppLog 日志工具类

### 1. Release 模式下日志级别限制

**坑点描述**

在 Release 模式下，Logger 实例的默认级别设置为 `Level.warning`，即使调用 `debug()` 或 `info()` 方法也不会输出日志。

**影响范围**

- `AppLog.debug()`
- `AppLog.info()`
- `AppLog.trace()`
- 简洁方法 `d()`, `i()`, `w()`

**解决方案**

如需在 Release 模式下输出调试日志，需要手动调整日志级别（不推荐）：

```dart
// 不推荐：Release 模式输出调试日志会影响性能
AppLog.setEnabled(true);  // 仅能启用日志，但级别仍受 Logger 限制
```

**最佳实践**

在 Release 模式下仅使用 `warning()`、`error()`、`fatal()` 记录重要信息。

---

### 2. 日志开关对 error/fatal 方法无效

**坑点描述**

`AppLog.error()` 和 `AppLog.fatal()` 方法内部未检查 `_enabled` 标志，即使日志被禁用仍会输出。

**代码位置**

```dart
// app_log.dart 第 218-223 行
static void error(dynamic message, {dynamic error, StackTrace? stackTrace}) {
  _logger.e(message, error: error, stackTrace: stackTrace);  // 未检查 _enabled
}
```

**影响**

- 调用 `AppLog.setEnabled(false)` 后，error 和 fatal 级别日志仍会输出
- 这是有意设计（确保错误信息不被遗漏），但可能与预期行为不符

**解决方案**

如果需要在关闭日志时也禁止 error 输出，需自行判断：

```dart
if (AppLog.isEnabled) {
  AppLog.error('错误信息');
}
```

---

### 3. 简洁方法 e() 不支持简洁输出

**坑点描述**

`AppLog.e()` 方法虽然属于简洁方法系列，但实际上调用的是 `_simpleLogger.e()`，其 `errorMethodCount` 为 5，仍会输出部分堆栈信息。

**行为对比**

| 方法 | methodCount | errorMethodCount | 输出内容 |
|------|-------------|------------------|----------|
| `error()` | 2 | 8 | 完整堆栈 |
| `e()` | 0 | 5 | 部分堆栈 |

**最佳实践**

如果只需要简单错误日志，使用 `e()`；如需完整堆栈追踪，使用 `error()`。

---

### 4. 调用位置追踪可能失败

**坑点描述**

`_getCallerInfo()` 方法通过解析堆栈跟踪来获取调用位置，在某些场景下可能返回 `unknown`。

**触发条件**

- 代码混淆（Release 模式开启混淆）
- AOT 编译优化后堆栈格式变化
- 某些异步回调中调用

**示例**

```dart
Future.delayed(Duration(seconds: 1), () {
  AppLog.debug('异步回调中的日志');  // 可能显示 unknown
});
```

**解决方案**

在关键日志中使用 `tagged()` 方法手动添加标签：

```dart
AppLog.tagged('API', '异步请求完成');
```

---

### 5. 网络日志截断长度固定

**坑点描述**

`AppLog.network()` 方法中，body 和 response 超过 500 字符会被截断，且长度不可配置。

**代码位置**

```dart
// app_log.dart 第 415-420 行
static String _truncate(String text, {int maxLength = 500}) {
  if (text.length > maxLength) {
    return '${text.substring(0, maxLength)}... (truncated)';
  }
  return text;
}
```

**影响**

- 长响应体（如分页列表）被截断，无法完整调试
- 二进制数据转字符串可能超过限制

**解决方案**

需要完整日志时，直接使用 `debug()` 或自定义日志方法。

---

## DeviceUIMode 响应式布局工具

### 1. 依赖 BuildContext 导致的使用限制

**坑点描述**

大部分 `DeviceUIMode` 方法需要传入 `BuildContext`，导致无法在 `build` 方法外部使用。

**限制范围**

- `of(context)`
- `widthOf(context)`
- `heightOf(context)`
- `isMobile(context)`
- `isTablet(context)`
- `isDesktop(context)`
- `select<T>(context, ...)`
- `builder(context, ...)`

**错误示例**

```dart
class MyState extends State<MyWidget> {
  late final int columns;  // 错误：初始化时无 context
  
  @override
  void initState() {
    super.initState();
    columns = DeviceUIMode.select(context, ...);  // 运行时错误
  }
}
```

**解决方案**

在 `build` 方法中使用，或使用 `ResponsiveValue` 类：

```dart
// 方案 1: build 方法中使用
@override
Widget build(BuildContext context) {
  final columns = DeviceUIMode.select(context, mobile: () => 1, desktop: () => 3);
  return ...;
}

// 方案 2: 使用 ResponsiveValue
static const _columns = ResponsiveValue(mobile: 1, desktop: 3);

@override
Widget build(BuildContext context) {
  return GridView.builder(
    gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
      crossAxisCount: _columns.of(context),
    ),
    ...
  );
}
```

---

### 2. 使用 MediaQuery 可能导致过度重建

**坑点描述**

`DeviceUIMode.of(context)` 内部使用 `MediaQuery.of(context)`，当屏幕尺寸变化时会触发 widget 重建。如果上层 widget 频繁重建，可能影响性能。

**代码位置**

```dart
// device_ui_mode.dart 第 57-60 行
static UIMode of(BuildContext context) {
  final width = MediaQuery.of(context).size.width;  // 注册了 MediaQuery 依赖
  return Breakpoints.getUIMode(width);
}
```

**影响**

- 键盘弹出/收起时可能触发重建（因为屏幕可用高度变化）
- 窗口 resize 时触发重建

**解决方案**

使用 `layoutBuilder` 方法，仅在需要时重建：

```dart
// 推荐：仅布局相关 widget 重建
DeviceUIMode.layoutBuilder(
  builder: (context, mode) {
    return Text('当前模式: $mode');
  },
)

// 不推荐：整个 widget 重建
Widget build(BuildContext context) {
  final mode = DeviceUIMode.of(context);  // 每次都重建
  return ...;
}
```

---

### 3. 断点值固定不可动态调整

**坑点描述**

`Breakpoints.sm` (768) 和 `Breakpoints.lg` (1200) 是硬编码常量，无法在运行时动态调整。

**代码位置**

```dart
// device_ui_mode.dart 第 20-23 行
static const double sm = 768;
static const double lg = 1200;
```

**影响**

- 无法根据用户偏好调整布局断点
- 无法针对特殊设备（如折叠屏）动态适配

**解决方案**

如需动态断点，需要自行实现或扩展此类：

```dart
class DynamicBreakpoints {
  static double sm = 768;
  static double lg = 1200;
  
  static void update({double? newSm, double? newLg}) {
    if (newSm != null) sm = newSm;
    if (newLg != null) lg = newLg;
  }
}
```

---

### 4. select() 方法的惰性求值

**坑点描述**

`DeviceUIMode.select<T>()` 方法中，所有分支都会被调用。如果分支中有副作用代码，可能产生意外行为。

**实际行为**

该方法会惰性求值，只调用匹配的分支。但需要注意 `tablet` 和 `desktop` 参数是可选的，不传时会回退到 `mobile`。

**回退逻辑**

```dart
// device_ui_mode.dart 第 103-111 行
switch (mode) {
  case UIMode.mobile:
    return mobile();
  case UIMode.tablet:
    return tablet != null ? tablet() : mobile();  // 回退到 mobile
  case UIMode.desktop:
    return desktop != null ? desktop() : (tablet != null ? tablet() : mobile());  // 依次回退
}
```

**最佳实践**

提供完整的 mobile/tablet/desktop 实现，避免依赖回退行为：

```dart
// 推荐：显式指定所有分支
final columns = DeviceUIMode.select(
  context,
  mobile: () => 1,
  tablet: () => 2,
  desktop: () => 3,
);

// 可接受：当 tablet 和 desktop 相同时
final padding = DeviceUIMode.select(
  context,
  mobile: () => 8.0,
  tablet: () => 16.0,  // desktop 会回退到此值
);
```

---

### 5. ResponsiveValue 默认值行为

**坑点描述**

`ResponsiveValue` 在 tablet 或 desktop 为 null 时，会依次回退到前面的值。

**回退顺序**

```
mobile <- tablet <- desktop
```

**示例**

```dart
final value = ResponsiveValue(
  mobile: 'A',
  tablet: 'B',
  desktop: null,  // 会使用 tablet 的 'B'
);
```

**注意**

如果只提供 mobile 值，所有模式都会返回相同的值：

```dart
final value = ResponsiveValue(mobile: 'A');
// mobile: 'A', tablet: 'A', desktop: 'A'
```

---

## MenuIconHelper 图标映射工具

### 1. 未找到图标时返回默认值

**坑点描述**

`MenuIconHelper.getIconData()` 在找不到匹配图标时，返回 `Icons.folder` 作为默认值，而不是抛出异常或返回 null。

**代码位置**

```dart
// menu_icon_helper.dart 第 46-51 行
static IconData getIconData(String? iconName) {
  if (iconName == null || iconName.isEmpty) {
    return Icons.folder;
  }
  return _iconMap[iconName.toLowerCase()] ?? Icons.folder;
}
```

**影响**

- 后端返回错误的图标名称时，UI 静默显示文件夹图标
- 难以发现配置错误

**解决方案**

在开发阶段验证图标名称：

```dart
void validateIconName(String? iconName) {
  if (iconName == null || iconName.isEmpty) return;
  if (!MenuIconHelper.hasIcon(iconName)) {  // 需要自行扩展此方法
    AppLog.warning('未找到图标: $iconName');
  }
}
```

---

### 2. 图标映射表不完整

**坑点描述**

`_iconMap` 中仅包含 30 个常用图标，实际 Material Icons 有上千个。

**现有图标列表**

settings, people, admin_panel_settings, menu, monitor, online_prediction, history, dashboard, folder, home, user, role, dept, post, dict, config, log, notice, file, table, chart, form, list, tree, search, add, edit, delete, refresh, export, import

**扩展方案**

需要扩展 `_iconMap` 时，只能修改源码添加新映射：

```dart
// 在 _iconMap 中添加
'my_custom_icon': Icons.my_custom_icon,
```

**最佳实践**

建议后端返回的图标名称与 Material Icons 名称保持一致，可减少映射维护成本。

---

### 3. 大小写不敏感的处理方式

**坑点描述**

`getIconData()` 方法会将输入转换为小写后匹配，这意味着 `SETTINGS` 和 `settings` 返回相同图标。

**代码位置**

```dart
return _iconMap[iconName.toLowerCase()] ?? Icons.folder;
```

**影响**

- 支持多种大小写格式，提高容错性
- 但 `_iconMap` 的 key 必须全部小写

**注意**

如果添加自定义映射，确保 key 为小写：

```dart
// 正确
'myicon': Icons.star,

// 错误：无法匹配
'MyIcon': Icons.star,  // getIconData('MyIcon') 会查找 'myicon'
```

---

## 通用注意事项

### 1. Utils 模块不依赖业务层

**设计原则**

utils 模块作为基础工具层，不应依赖项目中其他业务模块。但需要注意：

- `AppLog` 依赖 `logger` 第三方包
- `DeviceUIMode` 依赖 Flutter 框架的 `MediaQuery`
- `MenuIconHelper` 依赖 Flutter 的 `Icons` 组件

### 2. 静态类设计导致测试困难

**坑点描述**

三个工具类都采用私有构造函数 + 静态方法的设计模式，导致单元测试时难以 Mock。

**替代方案**

如需测试中替换实现，考虑使用依赖注入：

```dart
// 可测试的包装
class LogService {
  static void Function(dynamic, {dynamic error, StackTrace? stackTrace}) _errorFn = AppLog.error;
  
  static void error(dynamic message, {dynamic error, StackTrace? stackTrace}) {
    _errorFn(message, error: error, stackTrace: stackTrace);
  }
}

// 测试中替换
LogService._errorFn = (msg, {error, stackTrace}) => print('Mock: $msg');
```