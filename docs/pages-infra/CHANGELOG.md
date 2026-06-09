# Changelog - pages-infra

> 模块变更历史。最新变更在最上方。
> 排查问题时优先阅读本文件。

---

## [2026-06-09] feat(ui): 适配移动端 UI 模式

**类型**: feat
**提交**: 5cc22f9
**风险**: HIGH

### 变更文件
| 文件 | 变更 | 说明 |
|------|------|------|
| lib/pages/infra/codegen/codegen_page.dart | +12/-12 | 适配移动端布局 |
| lib/pages/infra/config/*.dart | 多文件 | 适配移动端布局 |
| lib/pages/infra/data_source_config/*.dart | 多文件 | 适配移动端布局 |
| lib/pages/infra/demo/demo01-contact/*.dart | 多文件 | 适配移动端布局 |
| lib/pages/infra/demo/demo02-category/*.dart | 多文件 | 适配移动端布局 |
| lib/pages/infra/demo/demo03-erp/*.dart | 多文件 | 适配移动端布局 |
| lib/pages/infra/demo/demo03-inner/*.dart | 多文件 | 适配移动端布局 |
| lib/pages/infra/demo/demo03-normal/*.dart | 多文件 | 适配移动端布局 |
| lib/pages/infra/file/*.dart | 多文件 | 适配移动端布局 |
| lib/pages/infra/file_config/*.dart | 多文件 | 适配移动端布局 |
| lib/pages/infra/job/*.dart | 多文件 | 适配移动端布局 |
| lib/pages/infra/log/api_access_log/*.dart | 多文件 | 适配移动端布局 |
| lib/pages/infra/log/api_error_log/*.dart | 多文件 | 适配移动端布局 |
| lib/pages/infra/websocket/websocket_page.dart | 多文件 | 适配移动端布局 |

### 影响范围
- **API**: 无变更
- **跨模块**: 新增 utils/device_ui_mode.dart
- **数据模型**: 无变更
- **配置**: 无变更

### 回滚指南
- 回滚: `git revert 5cc22f9`
- 检查文件: 所有 pages/infra/ 目录下的页面文件
- 副作用: 移动端布局功能将丢失

---

## [2026-06-09] feat(infra): 添加API访问日志和错误日志页面

**类型**: feat
**提交**: 6bb6366
**风险**: LOW

### 变更文件
| 文件 | 变更 | 说明 |
|------|------|------|
| lib/pages/infra/log/api_access_log/*.dart | 新增 | API访问日志页面 |
| lib/pages/infra/log/api_error_log/*.dart | 新增 | API错误日志页面 |

### 影响范围
- **API**: 新增 api_access_log_api.dart, api_error_log_api.dart
- **跨模块**: 无影响
- **数据模型**: 新增 api_access_log.dart, api_error_log.dart
- **配置**: 无变更

---

## [2026-06-09] feat(infra): 实现学生管理系统多模式功能

**类型**: feat
**提交**: 27c8192
**风险**: MEDIUM

### 变更文件
| 文件 | 变更 | 说明 |
|------|------|------|
| lib/api/infra/demo03_student_erp_api.dart | +188 | ERP模式API |
| lib/api/infra/demo03_student_inner_api.dart | +104 | 内嵌模式API |
| lib/api/infra/demo03_student_normal_api.dart | +104 | 普通模式API |
| lib/pages/infra/demo/demo03-erp/*.dart | 多文件 | ERP模式页面 |
| lib/pages/infra/demo/demo03-inner/*.dart | 多文件 | 内嵌模式页面 |
| lib/pages/infra/demo/demo03-normal/*.dart | 多文件 | 普通模式页面 |

### 影响范围
- **API**: 新增 3 个 demo API 文件
- **跨模块**: 无影响
- **数据模型**: 新增 demo03_student.dart
- **配置**: 无变更