# pages-infra 模块

## 模块概述

pages-infra 是 Flutter Admin 项目的基础设施页面模块，包含 80 个 Dart 文件，提供系统基础设施管理的完整 UI 实现。涵盖文件管理、定时任务、代码生成、日志管理、系统监控等功能。

**模块定位**: 内部页面模块，不对外暴露 API。

## 功能模块

### 配置管理
- **参数配置** (`/infra/config`) - 系统参数增删改查
- **数据源配置** (`/infra/data-source-config`) - 多数据源配置

### 文件管理
- **文件配置** (`/infra/file/file-config`) - 文件存储配置，支持多种存储类型
- **文件管理** (`/infra/file/file`) - 文件上传、浏览、删除

### 定时任务
- **任务管理** (`/infra/job/list`) - 定时任务 CRUD、启停控制、立即执行
- **任务日志** (`/infra/job/log`) - 任务执行日志查看

### 代码生成
- **代码生成** (`/infra/codegen`) - 数据库表导入、代码预览、代码下载

### 日志管理
- **API 访问日志** (`/infra/log/api-access-log`) - API 调用记录查询、导出
- **API 错误日志** (`/infra/log/api-error-log`) - API 异常记录查询

### 监控管理
- **Druid 监控** (`/infra/monitors/druid`) - 数据库连接池监控
- **Redis 监控** (`/infra/monitors/redis`) - Redis 内存、命令统计可视化
- **服务器监控** (`/infra/monitors/admin-server`) - Spring Boot Admin 监控
- **Skywalking** (`/infra/monitors/skywalking`) - APM 链路追踪

### 其他功能
- **API 文档** (`/infra/swagger`) - Swagger API 文档
- **WebSocket** (`/infra/websocket`) - WebSocket 连接测试、消息发送
- **表单构建** (`/infra/build`) - 可视化表单设计器

### 示例模块
- **demo01-contact** - 主子表 CRUD 示例
- **demo02-category** - 树形结构表格示例
- **demo03-normal/erp/inner** - 学生管理多种表格形态示例

## 主要类索引

### 页面类
| 类名 | 说明 |
|------|------|
| ConfigPage | 参数配置管理 |
| DataSourceConfigPage | 数据源配置 |
| FileConfigPage | 文件配置管理 |
| FilePage | 文件管理 |
| JobPage | 定时任务管理 |
| JobLogPage | 任务日志 |
| CodegenPage | 代码生成 |
| ApiAccessLogPage | API 访问日志 |
| ApiErrorLogPage | API 错误日志 |
| RedisPage | Redis 监控 |
| ServerPage | 服务器监控 |
| SwaggerPage | API 文档 |
| WebSocketPage | WebSocket 监控 |
| BuildPage | 表单构建器 |

### 辅助类
| 类名 | 说明 |
|------|------|
| ComponentType | 表单组件类型定义 |
| FormFieldConfig | 表单字段配置模型 |
| WebSocketMessage | WebSocket 消息模型 |
| IframePlaceholderPage | iframe 嵌入页面通用组件 |

## 使用示例

### 页面布局模式

统一采用"搜索-工具栏-表格"三段式布局:

```dart
Scaffold(
  body: Column(
    children: [
      XxxSearchForm(...),      // 搜索栏
      Divider(height: 1),
      XxxActionButtons(...),   // 工具栏
      Divider(height: 1),
      Expanded(child: XxxDataTable(...)), // 数据表格
    ],
  ),
)
```

### 状态管理

使用 Riverpod:

```dart
class _ConfigPageState extends ConsumerState<ConfigPage> {
  Future<void> _loadData() async {
    final api = ref.read(configApiProvider);
    final response = await api.getConfigPage({'pageNo': 1, 'pageSize': 10});
  }
}
```

### 分页参数

```dart
params = {
  'pageNo': _currentPage,
  'pageSize': _pageSize,
  // 筛选条件...
};
```

## 目录结构

```
lib/pages/infra/
├── build/           # 表单构建
├── codegen/         # 代码生成
├── config/          # 参数配置
├── data_source_config/  # 数据源配置
├── file/            # 文件管理
├── file_config/     # 文件配置
├── job/             # 定时任务
├── log/             # 日志管理
├── monitors/        # 监控管理
├── swagger/         # API 文档
├── websocket/       # WebSocket
├── common/widgets/  # 共享组件
└── demo/            # 示例模块
```

每个功能模块包含:
- `*_page.dart` - 主页面
- `widgets/` - 搜索表单、数据表格、操作按钮
- `dialogs/` - 编辑对话框、详情对话框

## 依赖关系

### 内部依赖
- `api/infra/` - API 调用层
- `models/infra/` - 数据模型
- `i18n/` - 国际化
- `utils/` - 工具类

### 外部依赖
- `flutter_riverpod` - 状态管理
- `go_router` - 路由导航

### API Provider
configApiProvider, fileApiProvider, jobApiProvider, codegenApiProvider, redisApiProvider 等。

## 权限控制

权限在 `routePermissionMap` 中定义，格式为 `infra:模块:list`:
- `infra:config:list` - 参数配置
- `infra:file:list` - 文件管理
- `infra:job:list` - 定时任务
- `infra:codegen:list` - 代码生成

## 响应式设计

使用 `DeviceUIMode.isMobile(context)` 检测设备类型，部分页面提供移动端适配布局。

## 详细文档

- [数据模型](data-model.md) - 基础设施页面数据模型
- [已知坑点](pitfalls.md) - 基础设施页面常见问题与解决方案
