# pages-dashboard 已知坑点

本文档记录仪表板页面开发和使用过程中遇到的常见问题及解决方案。

## 响应式布局问题

### 1. 统计卡片宽高比溢出

**问题描述**：在某些屏幕尺寸或高缩放比例下，统计卡片内容可能溢出或显示不完整。

**原因**：`GridView` 使用固定的 `childAspectRatio`，未考虑卡片内容实际高度需求。

**解决方案**：使用 `_getChildAspectRatio()` 方法动态计算宽高比。

```dart
double _getChildAspectRatio(double width, int crossAxisCount) {
  final cardWidth = (width - (crossAxisCount - 1) * 16) / crossAxisCount;
  final cardHeight = cardWidth * 0.42;
  return cardWidth / cardHeight.clamp(80.0, 120.0);
}
```

**注意事项**：
- `clamp(80.0, 120.0)` 限制卡片高度范围，避免极端情况
- 需根据实际内容调整 `0.42` 这个比例系数

### 2. 移动端统计卡片布局问题

**问题描述**：移动端屏幕较窄，统计卡片内的数值和变化率标签可能被截断。

**解决方案**：在 `_StatCard` 中使用 `LayoutBuilder` 检测可用宽度，紧凑模式下减小字体和图标尺寸。

```dart
final isCompact = constraints.maxWidth < 200;
```

**注意事项**：
- `200` 是经验阈值，可根据实际测试调整
- 紧凑模式下图标从 28 缩小到 22，字体也有相应调整

---

## 状态管理问题

### 3. Widget disposed 后调用 setState

**问题描述**：异步加载完成后调用 `setState` 时可能抛出异常：`setState() called after dispose()`。

**原因**：`Future.delayed` 回调执行时，Widget 可能已被销毁。

**解决方案**：在调用 `setState` 前检查 `mounted` 状态。

```dart
Future.delayed(const Duration(milliseconds: 800), () {
  if (mounted) {
    setState(() => _isLoading = false);
  }
});
```

**注意事项**：
- 所有异步回调中的 `setState` 都需要此检查
- 适用于 `Future`、`Stream`、`Timer` 等异步操作

### 4. 加载状态未重置

**问题描述**：页面切换后再返回时，数据未重新加载，仍显示旧状态。

**原因**：`initState` 只在 Widget 首次创建时调用一次。

**解决方案**：
- 使用 `AutomaticKeepAliveClientMixin` 保持页面状态
- 或在 `didChangeDependencies` / `didPopNext` 回调中刷新数据

```dart
class _DashboardPageState extends State<DashboardPage>
    with AutomaticKeepAliveClientMixin {
  @override
  bool get wantKeepAlive => true;
}
```

---

## 性能问题

### 5. GridView 嵌套滚动冲突

**问题描述**：`GridView` 嵌套在 `SingleChildScrollView` 中时，滚动行为异常。

**原因**：内外两层滚动组件产生冲突。

**解决方案**：设置 `GridView` 的 `shrinkWrap: true` 和 `physics: NeverScrollableScrollPhysics()`。

```dart
GridView.builder(
  shrinkWrap: true,
  physics: const NeverScrollableScrollPhysics(),
  // ...
)
```

**注意事项**：
- `shrinkWrap: true` 会使 GridView 只占用必要空间
- 适用于内容较少的情况，大量数据时可能影响性能

### 6. ListView 嵌套滚动冲突

**问题描述**：最近活动列表嵌套在外层滚动组件中时，滚动行为异常。

**解决方案**：与 GridView 相同，设置 `shrinkWrap` 和禁用滚动。

```dart
ListView.separated(
  shrinkWrap: true,
  physics: const NeverScrollableScrollPhysics(),
  // ...
)
```

---

## Shimmer 加载占位问题

### 7. Shimmer 无动画效果

**问题描述**：加载占位卡片只显示灰色块，没有闪烁动画效果。

**原因**：当前实现仅为静态占位，未使用 Shimmer 动画库。

**现状**：使用 `Colors.grey[300]` 作为静态占位颜色。

**改进建议**：引入 `shimmer` 包实现真正的 Shimmer 动画。

```yaml
dependencies:
  shimmer: ^3.0.0
```

```dart
Shimmer.fromColors(
  baseColor: Colors.grey[300]!,
  highlightColor: Colors.grey[100]!,
  child: _ShimmerStatCard(),
)
```

---

## 数据问题

### 8. 静态模拟数据

**问题描述**：仪表板显示的数据为硬编码的静态数据，未对接后端 API。

**影响**：
- 数据不会更新
- 无法反映真实系统状态
- 生产环境不可用

**解决方案**：需要实现数据接口对接。

**扩展建议**：
- 创建 `DashboardRepository` 数据仓库
- 使用状态管理方案（如 Provider、Riverpod、Bloc）
- 添加错误处理和重试机制
- 实现下拉刷新功能

---

## 快捷操作问题

### 9. 操作按钮无响应

**问题描述**：点击快捷操作按钮（添加用户、系统设置等）无任何响应。

**原因**：`_ActionButton` 的 `onPressed` 回调为空实现。

```dart
OutlinedButton.icon(
  onPressed: () {}, // 空实现
  icon: Icon(icon, size: 18),
  label: Text(label),
)
```

**解决方案**：添加路由跳转或功能实现。

```dart
OutlinedButton.icon(
  onPressed: () => context.go('/users/add'), // 使用路由跳转
  icon: Icon(icon, size: 18),
  label: Text(label),
)
```

---

## 响应式断点问题

### 10. 断点不一致

**问题描述**：不同组件使用的断点值可能不一致，导致布局突变位置不统一。

**当前实现**：使用 `DeviceUIMode.layoutBuilder` 和 `ResponsiveValue` 统一管理断点。

**注意事项**：
- 确保所有响应式数值使用 `ResponsiveValue` 获取
- 不要在代码中硬编码断点值
- 新增响应式配置时，需在 `mobile`、`tablet`、`desktop` 三种模式都定义

---

## 国际化问题

### 11. 硬编码中文字符串

**问题描述**：所有文案直接硬编码在代码中，未使用国际化方案。

**影响**：
- 无法切换语言
- 文案修改需要重新编译

**解决方案**：使用 `flutter_localizations` 和 `intl` 包实现国际化。

```dart
Text(AppLocalizations.of(context)!.dashboardTitle)
```

---

## 测试覆盖问题

### 12. 缺少单元测试和 Widget 测试

**问题描述**：当前模块无测试代码覆盖。

**建议测试场景**：
- `_StatItem` 数据模型创建
- `_ActivityItem` 数据模型创建
- `_StatCard` 在不同宽度下的渲染
- `_ActivityTile` 在移动端/桌面端的渲染
- Shimmer 加载状态的显示
- 加载完成后内容切换