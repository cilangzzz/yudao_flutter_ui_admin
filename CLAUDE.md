# yudao_flutter_ui_admin

芋道管理后台的 Flutter UI 实现，基于 Flutter 3.8+ 构建的后台管理系统前端。

## 构建命令

```bash
# 获取依赖
flutter pub get

# 运行开发环境
flutter run

# 构建生产版本
flutter build web        # Web
flutter build apk        # Android APK
flutter build ios        # iOS
```

## 项目结构

```
lib/
|-- app/           # 核心配置 (7 文件)
|   |-- core/      # API 客户端、常量、拦截器
|   |-- theme/     # 主题配置
|-- models/       # 数据模型 (46 文件)
|   |-- common/   # 通用模型 (ApiResponse, PageParam, PageResult)
|   |-- core/     # 认证模型
|   |-- infra/    # 基础设施模型
|   |-- system/   # 系统模型
|-- api/          # API 调用层 (46 文件)
|   |-- core/     # 核心 API (auth, base)
|   |-- infra/    # 基础设施 API
|   |-- system/   # 系统管理 API
|-- stores/       # Riverpod 状态管理 (5 文件)
|-- router/       # GoRouter 路由系统 (6 文件)
|-- pages/        # UI 页面 (146 文件)
|   |-- auth/     # 登录认证
|   |-- dashboard/# 仪表盘
|   |-- infra/    # 基础设施管理
|   |-- system/   # 系统管理
|-- i18n/         # 国际化
|-- utils/        # 工具类
|-- layout/       # 布局组件
`-- main.dart     # 应用入口
```

## 模块索引

| 模块 | 路径 | 说明 |
|------|------|------|
| 核心 | `lib/app/` | API 客户端、拦截器、主题 |
| 模型 | `lib/models/` | 数据模型定义 |
| API | `lib/api/` | 后端接口调用 |
| 状态 | `lib/stores/` | Riverpod 状态管理 |
| 路由 | `lib/router/` | GoRouter 路由配置 |
| 页面 | `lib/pages/` | UI 界面组件 |

## 核心架构

```
+------------------+
|      Pages       |  UI 层 (Widget)
+------------------+
         |
         v
+------------------+
|     Stores       |  状态管理 (Riverpod)
+------------------+
         |
         v
+------------------+
|      API         |  网络请求 (Dio)
+------------------+
         |
         v
+------------------+
|     Models       |  数据模型
+------------------+
         |
         v
+------------------+
|   Core/ApiClient |  基础设施
+------------------+
```

### 请求流程

```
Page -> Store -> ApiClient -> Dio -> Interceptors -> Backend
         |                              |
         +-- UserStore                  +-- AuthInterceptor (Token)
         +-- AccessStore                +-- ErrorInterceptor
         +-- DictStore                  +-- LogInterceptor
         +-- TabStore
```

## 技术栈

- **Flutter**: 3.8+ (SDK)
- **Riverpod**: 2.6 (状态管理)
- **GoRouter**: 14.6 (路由)
- **Dio**: 5.7 (HTTP 客户端)
- **flutter_secure_storage**: Token 安全存储
- **data_table_2**: 数据表格组件

## 重要坑点

### 1. Token 刷新机制
- `AuthInterceptor` 处理 401 自动刷新
- 刷新期间请求入队等待，避免并发刷新
- 刷新失败需清除本地状态并跳转登录

### 2. 租户隔离
- 所有请求必须携带 `tenant-id` Header
- 默认值在 `AppConstants.tenantId`

### 3. 路由初始化
- 必须在 `main()` 中调用 `initializeRouter()` 初始化
- 路由配置在 `routerProvider` 中响应式管理

### 4. 状态持久化
- `UserStore` 使用 SharedPreferences 持久化用户信息
- `AccessStore` 使用 FlutterSecureStorage 存储 Token

### 5. API 响应格式
- 统一使用 `ApiResponse<T>` 包装
- code=0 表示成功，其他值为错误码
- 分页使用 `PageParam` / `PageResult`

## 文档目录

详细模块文档位于 `docs/` 目录:
- 模块文档按功能域划分
- 包含 API 接口说明和组件用法