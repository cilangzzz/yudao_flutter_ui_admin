# Yudao Flutter UI Admin

## 概述

芋道管理后台的 Flutter UI 实现，基于 Flutter 3.8+ 开发的跨平台后台管理系统客户端。支持 Android、iOS、Web、Windows、macOS、Linux 多平台运行。

## 构建

```bash
# 环境要求
Flutter SDK ^3.8.0
Dart SDK ^3.8.0

# 安装依赖
flutter pub get

# 运行项目
flutter run

# 构建
flutter build apk --release    # Android
flutter build web --release    # Web
flutter build windows --release # Windows
```

## 测试环境

```dart
// lib/app/core/constants/app_constants.dart
baseUrl: 'http://localhost:48080/admin-api'
tenantId: '1'
```

## 项目结构

```
lib/
├── api/                    # API 调用层 (46 文件)
│   ├── core/               # 核心 API (认证)
│   ├── infra/              # 基础设施 API (文件/任务/代码生成/日志)
│   └── system/             # 系统管理 API (用户/角色/菜单/字典)
├── app/                    # 应用配置 (7 文件)
│   ├── core/               # 核心配置 (ApiClient/拦截器/常量)
│   └── theme/              # 主题配置
├── i18n/                   # 国际化 (1 文件)
├── layout/                 # 主布局组件 (1 文件)
├── models/                 # 数据模型 (46 文件)
│   ├── common/             # 通用模型 (ApiResponse/PageResult)
│   ├── core/               # 核心模型 (认证相关)
│   ├── infra/              # 基础设施模型
│   └── system/             # 系统管理模型
├── pages/                  # UI 页面 (146 文件)
│   ├── auth/               # 认证页面 (登录)
│   ├── dashboard/          # 仪表板
│   ├── infra/              # 基础设施模块
│   └── system/             # 系统管理模块
├── router/                 # 路由系统 (6 文件)
├── stores/                 # 状态管理 (5 文件)
└── utils/                  # 工具类 (4 文件)
```

## 模块索引

### 基础层

| 模块 | 描述 | 文件数 | 文档 |
|------|------|--------|------|
| app | 核心配置、HTTP客户端、拦截器、主题 | 7 | [docs/app/](docs/app/README.md) |
| models-common | 通用数据模型 (ApiResponse/PageResult) | 3 | [docs/models-common/](docs/models-common/README.md) |
| utils | 工具类 | 4 | [docs/utils/](docs/utils/README.md) |

### 数据层

| 模块 | 描述 | 文件数 | 文档 |
|------|------|--------|------|
| models-core | 核心认证模型 | 1 | [docs/models-core/](docs/models-core/README.md) |
| models-infra | 基础设施数据模型 | 14 | [docs/models-infra/](docs/models-infra/README.md) |
| models-system | 系统管理数据模型 | 28 | [docs/models-system/](docs/models-system/README.md) |

### 业务层

| 模块 | 描述 | 文件数 | 文档 |
|------|------|--------|------|
| api-core | 核心认证 API | 2 | [docs/api-core/](docs/api-core/README.md) |
| api-infra | 基础设施 API | 16 | [docs/api-infra/](docs/api-infra/README.md) |
| api-system | 系统管理 API | 28 | [docs/api-system/](docs/api-system/README.md) |
| stores | 状态管理 (Riverpod) | 5 | [docs/stores/](docs/stores/README.md) |
| router | 路由系统 (GoRouter) | 6 | [docs/router/](docs/router/README.md) |
| pages-auth | 认证页面 | 1 | [docs/pages-auth/](docs/pages-auth/README.md) |
| pages-dashboard | 仪表板页面 | 1 | [docs/pages-dashboard/](docs/pages-dashboard/README.md) |
| pages-infra | 基础设施页面 | 80 | [docs/pages-infra/](docs/pages-infra/README.md) |
| pages-system | 系统管理页面 | 64 | [docs/pages-system/](docs/pages-system/README.md) |

### 配置层

| 模块 | 描述 | 文件数 | 文档 |
|------|------|--------|------|
| config | 配置常量、国际化 | - | [docs/config/](docs/config/README.md) |

## 核心架构

```
┌─────────────────────────────────────────────────────────┐
│                      UI Layer                            │
│              (pages/ - Widget 组件)                      │
├─────────────────────────────────────────────────────────┤
│                  State Management                        │
│           (stores/ - Riverpod Provider)                  │
├─────────────────────────────────────────────────────────┤
│                     API Layer                            │
│            (api/ - ApiClient 封装)                       │
├─────────────────────────────────────────────────────────┤
│                   Data Models                            │
│          (models/ - 数据模型、JSON序列化)                │
├─────────────────────────────────────────────────────────┤
│                   Core/Config                            │
│        (app/core/ - 常量、拦截器、主题)                  │
└─────────────────────────────────────────────────────────┘
```

### 请求流程

```
Widget → Store.method() → ApiClient.get/post() → Dio → 后端
                ↓
          更新 State
                ↓
          UI 自动刷新
```

## 模块依赖关系

```
pages/*  →  stores  →  api/*  →  models/*
    ↓          ↓         ↓          ↓
    └──────────┴─────────┴──────────┘
                      ↓
              app/core (ApiClient, Constants)
```

## 环境配置

| 配置项 | 文件 | 说明 |
|--------|------|------|
| API 地址 | app/core/constants/app_constants.dart | baseUrl |
| 租户ID | app/core/constants/app_constants.dart | tenantId |
| 超时时间 | app/core/constants/app_constants.dart | connectTimeout/receiveTimeout |
| 国际化 | assets/i18n/*.json | 中英文翻译 |

## 重要坑点

1. **Token 存储**: 使用 FlutterSecureStorage，需处理读取异常
2. **分页参数**: pageNo 从 1 开始，不是 0
3. **JSON 序列化**: POST/PUT 请求需要 `jsonEncode(data)`
4. **权限检查**: 使用 `accessStore.hasPermission('system:user:create')`
5. **路由守卫**: 未登录自动跳转 `/login`，需权限但无权限显示 403
6. **租户头**: 所有请求必须带 `tenant-id` 头
7. **响应格式**: 统一 `{code, msg, data}` 结构，code=0 表示成功

## 模块变更日志

各模块变更历史见 `docs/{模块}/CHANGELOG.md`，排查问题时优先阅读。

## 文档索引

| 模块 | README | API文档 | 数据模型 | 坑点 |
|------|--------|---------|----------|------|
| app | ✅ | ✅ | ✅ | ✅ |
| models-common | ✅ | - | ✅ | ✅ |
| models-core | ✅ | ✅ | ✅ | ✅ |
| api-core | ✅ | ✅ | ✅ | ✅ |
| api-infra | ✅ | ✅ | ✅ | ✅ |
| api-system | ✅ | ✅ | ✅ | ✅ |
| stores | ✅ | - | ✅ | ✅ |
| router | ✅ | ✅ | ✅ | ✅ |
| pages-system | ✅ | - | ✅ | ✅ |
| pages-infra | ✅ | - | ✅ | ✅ |
| config | ✅ | ✅ | - | - |
