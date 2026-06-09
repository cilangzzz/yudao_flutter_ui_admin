# pages-dashboard 变更日志

本文件记录仪表板页面模块的所有重要变更。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)，
版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

---

## [Unreleased]

### 待开发

- 对接后端 API 获取实时数据
- 实现 Shimmer 加载动画效果
- 添加下拉刷新功能
- 快捷操作按钮添加路由跳转
- 点击活动项跳转详情页
- 国际化支持（i18n）
- 单元测试和 Widget 测试

---

## [1.0.0] - 2024-01-01

### 新增

- **DashboardPage 仪表板页面**
  - 页面标题区域，显示"仪表板"标题和欢迎语
  - 统计卡片区域，展示四项核心数据（用户总数、活跃用户、今日访问、系统角色）
  - 快捷操作区域，提供四个常用功能入口
  - 最近活动区域，展示系统操作记录列表

- **响应式布局支持**
  - 使用 `DeviceUIMode.layoutBuilder` 实现三种 UI 模式自适应
  - 移动端（mobile）：单列布局，紧凑间距
  - 平板端（tablet）：双列布局，中等间距
  - 桌面端（desktop）：四列布局，宽松间距

- **加载状态处理**
  - Shimmer 骨架屏占位效果
  - 800ms 模拟加载延迟
  - 加载完成后平滑切换到实际内容

- **内部组件**
  - `_StatCard`：统计数据卡片，支持响应式尺寸
  - `_ActionButton`：快捷操作按钮
  - `_ActivityTile`：活动记录列表项
  - `_ShimmerStatCard`：加载占位卡片

- **数据模型**
  - `_StatItem`：统计数据项模型
  - `_ActivityItem`：活动记录项模型

- **响应式工具**
  - 使用 `ResponsiveValue<T>` 实现响应式数值配置
  - 动态计算统计卡片宽高比防止溢出

### 技术细节

- 使用 `StatefulWidget` 管理加载状态
- `mounted` 检查防止异步回调导致的 setState 异常
- `shrinkWrap: true` + `NeverScrollableScrollPhysics` 解决嵌套滚动冲突
- `LayoutBuilder` 实现组件内部自适应布局

---

## 版本说明

### 版本号规则

- **主版本号（Major）**：不兼容的 API 变更
- **次版本号（Minor）**：向后兼容的功能新增
- **修订号（Patch）**：向后兼容的问题修复

### 变更类型

- **新增（Added）**：新功能
- **变更（Changed）**：对现有功能的变更
- **弃用（Deprecated）**：即将移除的功能
- **移除（Removed）**：已移除的功能
- **修复（Fixed）**：任何 bug 修复
- **安全（Security）**：安全相关的修复