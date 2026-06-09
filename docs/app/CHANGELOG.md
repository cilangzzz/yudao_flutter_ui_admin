# Changelog - app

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
| lib/api/core/auth_api.dart | +6/-6 | 调整导入路径 |
| lib/api/infra/*.dart | 多文件 | 调整导入路径 |
| lib/api/system/*.dart | 多文件 | 调整导入路径 |
| lib/core/api_client.dart → lib/app/core/api_client.dart | 移动 | API客户端移动到app目录 |
| lib/core/constants → lib/app/core/constants | 移动 | 常量配置移动 |
| lib/core/interceptors → lib/app/core/interceptors | 移动 | 拦截器移动 |

### 影响范围
- **API**: 所有 API 文件导入路径变更
- **跨模块**: 所有依赖 `lib/core/` 的模块需要更新导入
- **数据模型**: 无变更
- **配置**: 文件位置变更，内容不变

### 回滚指南
- 回滚: `git revert 88045dc`
- 检查文件: lib/core/ → lib/app/core/
- 副作用: 需同步更新所有导入路径

---

## [2026-06-09] docs(readme): 更新项目文档完善功能介绍和开发指南

**类型**: docs
**提交**: cd6e6ea
**风险**: LOW

### 变更文件
| 文件 | 变更 | 说明 |
|------|------|------|
| README.md | +308/-10 | 添加完整功能介绍和开发指南 |

### 影响范围
- **API**: 无变更
- **跨模块**: 无影响
- **数据模型**: 无变更
- **配置**: 无变更