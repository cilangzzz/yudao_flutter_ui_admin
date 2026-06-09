# pages-dashboard 模块文档

## 模块概述

`pages-dashboard` 是 Flutter Admin 系统的仪表板页面模块，提供系统首页的数据概览和快捷操作入口。该模块采用响应式设计，支持移动端、平板和桌面端三种 UI 模式自适应展示。

## 文件结构

```
lib/pages/dashboard/
└── dashboard_page.dart    # 仪表板页面主文件
```

## 页面结构

### DashboardPage (主页面)

仪表板页面是一个 `StatefulWidget`，包含以下主要区域：

| 区域 | 组件 | 说明 |
|------|------|------|
| 页面标题 | `Text` | 显示"仪表板"标题和欢迎语 |
| 统计卡片 | `GridView` | 4个数据统计卡片，响应式网格布局 |
| 快捷操作 | `Card` + `Wrap` | 快捷操作按钮组 |
| 最近活动 | `Card` + `ListView` | 系统活动记录列表 |

### 内部组件

| 组件 | 类型 | 功能 |
|------|------|------|
| `_StatCard` | StatelessWidget | 统计数据卡片，显示数值和变化率 |
| `_ActionButton` | StatelessWidget | 快捷操作按钮 |
| `_ActivityTile` | StatelessWidget | 活动记录列表项 |
| `_ShimmerStatCard` | StatelessWidget | 加载占位卡片 |

## 展示内容

### 统计数据

页面展示四项核心统计数据：

- **用户总数**: 显示系统用户总量，附带增长百分比
- **活跃用户**: 显示活跃用户数量
- **今日访问**: 显示当日访问量统计
- **系统角色**: 显示角色配置数量

每个统计卡片包含：图标、标题、数值、变化率标签。

### 快捷操作

提供四个常用功能的快捷入口：

- 添加用户 (`person_add`)
- 系统设置 (`settings`)
- 数据报表 (`assessment`)
- 权限管理 (`security`)

### 最近活动

展示系统最近三条操作记录，包含：

- 操作用户头像
- 操作描述（用户 + 动作）
- 操作目标
- 时间戳

## 响应式设计

页面使用 `DeviceUIMode.layoutBuilder` 实现响应式布局：

### 断点配置

| UI 模式 | 统计卡片列数 | 页面边距 | 卡片边距 |
|---------|--------------|----------|----------|
| mobile | 1列 | 16px | 12px |
| tablet | 2列 | 20px | 14px |
| desktop | 4列 | 24px | 16px |

### ResponsiveValue 使用

页面通过 `ResponsiveValue<T>` 类实现响应式数值配置：

```dart
final pagePadding = ResponsiveValue<double>(
  mobile: 16.0,
  tablet: 20.0,
  desktop: 24.0,
).of(context);
```

### 动态宽高比

统计卡片使用 `_getChildAspectRatio()` 方法动态计算宽高比，防止高缩放时溢出。

## 加载状态

页面实现了 Shimmer 骨架屏加载效果：

- 初始化时 `_isLoading = true`
- 800ms 延迟后切换为 `false`
- 加载期间显示灰色占位块

## 依赖关系

### 外部依赖

| 依赖 | 用途 |
|------|------|
| `flutter/material.dart` | Material Design 组件库 |
| `utils/device_ui_mode.dart` | 响应式布局工具类 |

### 依赖的工具类

**DeviceUIMode** (`utils/device_ui_mode.dart`):

- `DeviceUIMode.layoutBuilder`: 响应式布局构建器
- `UIMode`: 枚举类型 (`mobile`, `tablet`, `desktop`)
- `ResponsiveValue<T>`: 响应式数值配置类

## 数据模型

### _StatItem

```dart
class _StatItem {
  final String title;   // 标题
  final String value;   // 数值
  final IconData icon;  // 图标
  final Color color;    // 颜色
  final String change;  // 变化率
}
```

### _ActivityItem

```dart
class _ActivityItem {
  final String user;    // 操作用户
  final String action;  // 操作动作
  final String target;  // 操作目标
  final String time;    // 时间戳
}
```

## 扩展建议

1. **数据接口对接**: 当前数据为静态模拟，需对接后端 API
2. **Shimmer 动画**: 可添加 shimmer 动画效果增强加载体验
3. **操作按钮路由**: 为快捷操作按钮添加实际路由跳转
4. **活动详情**: 点击活动项可跳转至详情页
5. **数据刷新**: 添加下拉刷新功能

## 详细文档

- [已知坑点](pitfalls.md) - 仪表板页面常见问题
