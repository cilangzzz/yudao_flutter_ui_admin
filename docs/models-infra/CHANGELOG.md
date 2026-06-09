# Changelog - models-infra

> 模块变更历史。最新变更在最上方。
> 排查问题时优先阅读本文件。

---

## [2026-06-09] feat(infra): 添加API访问日志和错误日志页面

**类型**: feat
**提交**: 6bb6366
**风险**: LOW

### 变更文件
| 文件 | 变更 | 说明 |
|------|------|------|
| lib/models/infra/api_access_log.dart | 新增 | API访问日志模型 |
| lib/models/infra/api_error_log.dart | 新增 | API错误日志模型 |

### 影响范围
- **API**: 新增对应的 API 文件
- **跨模块**: 无影响
- **数据模型**: 新增 2 个模型
- **配置**: 无变更