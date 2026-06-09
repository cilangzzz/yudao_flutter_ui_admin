# Utils 模块变更日志

本文档记录 utils 模块的所有重要变更。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)，
版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

---

## [Unreleased]

### 新增

- 待添加：日志文件输出支持
- 待添加：可配置的响应式断点

---

## [1.0.0] - 2024-01-15

### 新增

#### AppLog 日志工具类

- 统一日志管理，支持多种日志级别（debug, info, warning, error, fatal, trace）
- 自动显示调用位置（文件名:行号）
- 支持简洁输出方法（d, i, w, e）
- 支持带标签日志输出 `tagged()`
- 支持网络请求专用格式 `network()`
- Debug/Release 模式自动切换日志级别
- 日志开关控制 `setEnabled()`

#### DeviceUIMode 响应式布局工具

- 响应式 UI 模式判断（mobile, tablet, desktop）
- 固定断点配置：768px (sm)、1200px (lg)
- 快速判断方法：`isMobile()`, `isTablet()`, `isDesktop()`
- 响应式值选择 `select<T>()`
- 响应式 Widget 构建 `builder()`
- LayoutBuilder 包装器 `layoutBuilder()`

#### ResponsiveValue 响应式值容器

- 支持存储不同 UI 模式下的值
- 自动回退机制（desktop -> tablet -> mobile）
- 支持通过 BuildContext 或宽度值获取

#### MenuIconHelper 图标映射工具

- 图标名称字符串到 IconData 的映射
- 支持 30 个常用图标
- 大小写不敏感匹配
- 默认返回文件夹图标

---

## [0.2.0] - 2024-01-10

### 新增

- `DeviceUIMode.layoutBuilder()` 方法，支持响应式布局构建
- `ResponsiveValue` 类，简化响应式值管理
- `Breakpoints` 类，统一管理断点常量

### 变更

- 重构 `DeviceUIMode`，提取断点逻辑到 `Breakpoints` 类
- 优化 `select()` 方法的回退逻辑

---

## [0.1.0] - 2024-01-05

### 新增

- `AppLog` 日志工具类初始实现
- `DeviceUIMode` 响应式布局工具初始实现
- `MenuIconHelper` 图标映射工具初始实现
- `utils.dart` 导出文件，统一模块导出

---

## 版本说明

### 版本号规则

- **主版本号 (MAJOR)**：不兼容的 API 变更
- **次版本号 (MINOR)**：向下兼容的功能新增
- **修订号 (PATCH)**：向下兼容的问题修正

### 变更类型

- **新增 (Added)**：新功能
- **变更 (Changed)**：对现有功能的变更
- **弃用 (Deprecated)**：即将移除的功能
- **移除 (Removed)**：已移除的功能
- **修复 (Fixed)**：任何 bug 修复
- **安全 (Security)**：安全相关的修复

---

## 升级指南

### 从 0.2.0 升级到 1.0.0

**无破坏性变更**，可直接升级。

主要变更：
- `Breakpoints` 类成为公开 API，可直接使用 `Breakpoints.sm`、`Breakpoints.lg`

### 从 0.1.0 升级到 0.2.0

**破坏性变更**：

1. `DeviceUIMode` 的断点常量已迁移

   ```dart
   // 旧版本
   DeviceUIMode.mobileBreakpoint  // 已移除
   DeviceUIMode.desktopBreakpoint // 已移除
   
   // 新版本
   Breakpoints.sm  // 移动/平板分界点
   Breakpoints.lg  // 平板/桌面分界点
   ```

2. 新增 `ResponsiveValue` 类，推荐使用

   ```dart
   // 旧版本
   final columns = DeviceUIMode.select(context, mobile: () => 1, desktop: () => 3);
   
   // 新版本（推荐用于静态值）
   static const _columns = ResponsiveValue(mobile: 1, desktop: 3);
   // 在 build 中使用
   _columns.of(context);
   ```

---

## 路线图

### v1.1.0 计划

- [ ] `AppLog` 支持日志文件输出
- [ ] `AppLog` 支持日志级别动态配置
- [ ] `Breakpoints` 支持运行时断点调整
- [ ] `MenuIconHelper` 扩展图标映射（支持自定义图标集）

### v1.2.0 计划

- [ ] `AppLog` 支持日志上传到远程服务器
- [ ] `DeviceUIMode` 支持屏幕方向判断
- [ ] `ResponsiveValue` 支持 `fromConstraints()` 方法

### v2.0.0 远期规划

- [ ] 工具类接口化，支持依赖注入和 Mock 测试
- [ ] `AppLog` 插件化架构，支持自定义输出器
- [ ] `DeviceUIMode` 支持自定义响应式规则

---

## 贡献指南

### 报告问题

如发现问题，请在项目 Issue 中提交，包含：

1. utils 模块版本号
2. Flutter/Dart 版本
3. 问题描述和复现步骤
4. 期望行为和实际行为

### 提交变更

1. Fork 项目仓库
2. 创建功能分支 (`git checkout -b feature/utils-new-feature`)
3. 提交变更 (`git commit -m 'feat(utils): add new feature'`)
4. 推送分支 (`git push origin feature/utils-new-feature`)
5. 创建 Pull Request

### Commit 规范

使用 [Conventional Commits](https://www.conventionalcommits.org/) 规范：

- `feat(utils): 新功能`
- `fix(utils): bug 修复`
- `docs(utils): 文档更新`
- `refactor(utils): 代码重构`
- `test(utils): 测试相关`
- `chore(utils): 构建/工具相关`