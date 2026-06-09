# Changelog - api-system

> 模块变更历史。最新变更在最上方。
> 排查问题时优先阅读本文件。

---

## [2026-06-09] refactor(core): 调整项目目录结构并优化API客户端实现

**类型**: refactor
**提交**: 88045dc
**风险**: MEDIUM

### 变更文件
| 文件 | 变更 | 说明 |
|------|------|------|
| area_api.dart | +6/-6 | 导入路径调整 |
| dept_api.dart | +6/-6 | 导入路径调整 |
| dict_data_api.dart | +10/-10 | 导入路径调整 |
| dict_type_api.dart | +10/-10 | 导入路径调整 |
| login_log_api.dart | +8/-8 | 导入路径调整 |
| mail_account_api.dart | +8/-8 | 导入路径调整 |
| menu_api.dart | +6/-6 | 导入路径调整 |
| role_api.dart | +10/-10 | 导入路径调整 |
| user_api.dart | +8/-8 | 导入路径调整 |
| 其他 19 个 API 文件 | 各 +8/-8 | 导入路径调整 |

### 影响范围
- **API**: 所有 API 导入路径从 `lib/core/` 变为 `lib/app/core/`
- **跨模块**: 影响 stores、pages 的导入
- **数据模型**: 无变更
- **配置**: 无变更

### 回滚指南
- 回滚: `git revert 88045dc`
- 检查文件: 导入语句中的 `lib/core/` 路径
- 副作用: 需同步更新所有引用模块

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
- **API**: role_api.dart 无变更
- **跨模块**: 无影响
- **数据模型**: 无变更
- **配置**: 无变更