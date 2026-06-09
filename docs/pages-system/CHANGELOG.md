# Changelog - pages-system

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
| lib/pages/system/area/area_page.dart | +341/-0 | 适配移动端布局 |
| lib/pages/system/dept/dept_page.dart | +341/-0 | 适配移动端布局 |
| lib/pages/system/dict/dict_data_page.dart | +368/-0 | 适配移动端布局 |
| lib/pages/system/dict/dict_type_page.dart | +346/-0 | 适配移动端布局 |
| lib/pages/system/loginlog/login_log_page.dart | +731/-0 | 适配移动端布局 |
| lib/pages/system/menu/menu_page.dart | +299/-0 | 适配移动端布局 |
| lib/pages/system/message/mail/account/*.dart | 多文件 | 适配移动端 |
| lib/pages/system/message/mail/log/*.dart | 多文件 | 适配移动端 |
| lib/pages/system/message/mail/template/*.dart | 多文件 | 适配移动端 |
| lib/pages/system/message/notice/*.dart | 多文件 | 适配移动端 |
| lib/pages/system/message/sms/*.dart | 多文件 | 适配移动端 |
| lib/pages/system/oauth2/*.dart | 多文件 | 适配移动端 |
| lib/pages/system/operatelog/*.dart | 多文件 | 适配移动端 |
| lib/pages/system/post/*.dart | 多文件 | 适配移动端 |
| lib/pages/system/role/*.dart | 多文件 | 适配移动端 |
| lib/pages/system/tenant/*.dart | 多文件 | 适配移动端 |
| lib/pages/system/user/*.dart | 多文件 | 适配移动端 |
| lib/utils/device_ui_mode.dart | +213/-0 | 新增设备UI模式检测工具 |

### 影响范围
- **API**: 无变更
- **跨模块**: 新增 utils/device_ui_mode.dart 工具类
- **数据模型**: 无变更
- **配置**: 无变更

### 回滚指南
- 回滚: `git revert 5cc22f9`
- 检查文件: 所有 pages/system/ 目录下的页面文件
- 副作用: 移动端布局功能将丢失

---

## [2026-06-09] refactor(system): 重构系统管理页面组件结构

**类型**: refactor
**提交**: a385352
**风险**: MEDIUM

### 变更文件
| 文件 | 变更 | 说明 |
|------|------|------|
| lib/pages/system/*/dialogs/*.dart | 多文件 | 组件结构重构 |
| lib/pages/system/*/widgets/*.dart | 多文件 | 组件结构重构 |

### 影响范围
- **API**: 无变更
- **跨模块**: 无影响
- **数据模型**: 无变更
- **配置**: 无变更

---

## [2026-06-09] feat(role): 完善角色权限管理中的父子级联选择功能

**类型**: feat
**提交**: 1770124
**风险**: LOW

### 变更文件
| 文件 | 变更 | 说明 |
|------|------|------|
| lib/pages/system/role/ | 新增 | 角色权限管理功能增强 |

### 影响范围
- **API**: 无变更
- **跨模块**: 无影响
- **数据模型**: 无变更
- **配置**: 无变更