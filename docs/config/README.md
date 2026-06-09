# 配置层文档

## 概述

本文档描述 Yudao Flutter Admin 项目的配置层架构，包括 API 常量配置、国际化配置和依赖管理。

## 配置文件索引

| 文件路径 | 用途 | 文档 |
|---------|------|------|
| `lib/app/core/constants/app_constants.dart` | API 常量、超时配置、租户 ID | [api-constants.md](./api-constants.md) |
| `assets/i18n/zh.json` | 中文国际化 | [i18n.md](./i18n.md) |
| `assets/i18n/en.json` | 英文国际化 | [i18n.md](./i18n.md) |
| `pubspec.yaml` | 依赖配置 | 本文档 |

---

## 如何修改 API 地址

API 基础地址定义在 `lib/app/core/constants/app_constants.dart`：

```dart
static const String baseUrl = 'http://localhost:48080/admin-api';
```

### 修改步骤

1. 打开 `lib/app/core/constants/app_constants.dart`
2. 修改 `baseUrl` 常量为目标服务器地址
3. 确保地址以 `/admin-api` 结尾（后端 API 路径）

### 常见环境配置示例

| 环境 | baseUrl |
|-----|---------|
| 本地开发 | `http://localhost:48080/admin-api` |
| 测试环境 | `http://test.example.com/admin-api` |
| 生产环境 | `https://api.example.com/admin-api` |

---

## 如何添加新语言

### 步骤 1：创建语言文件

在 `assets/i18n/` 目录下创建新的 JSON 文件，如 `ja.json`（日语）。

### 步骤 2：复制并翻译

复制 `en.json` 的内容到新文件，翻译所有 value 值。

### 步骤 3：注册语言

在 `pubspec.yaml` 的 `assets` 部分添加新文件：

```yaml
flutter:
  assets:
    - assets/i18n/zh.json
    - assets/i18n/en.json
    - assets/i18n/ja.json  # 新增
```

### 步骤 4：更新语言切换逻辑

在语言切换的代码中添加新语言选项。

---

## 环境区分说明

当前项目使用单一配置文件，通过修改常量实现环境切换。

### 推荐的多环境配置方案

对于需要多环境支持的项目，建议采用以下方案：

**方案一：使用 Dart 定义环境类**

```dart
class Environment {
  static const String baseUrl = String.fromEnvironment(
    'API_BASE_URL',
    defaultValue: 'http://localhost:48080/admin-api',
  );
}
```

编译时指定：
```bash
flutter build --dart-define=API_BASE_URL=https://api.example.com/admin-api
```

**方案二：使用 flavors**

通过 `flutter_flavorizr` 包配置多环境。

---

## 依赖配置

### 核心依赖

| 包名 | 版本 | 用途 |
|-----|------|------|
| `flutter_riverpod` | ^2.6.1 | 状态管理 |
| `go_router` | ^14.6.2 | 路由管理 |
| `dio` | ^5.7.0 | HTTP 请求 |
| `intl` | ^0.20.2 | 国际化支持 |

### 存储依赖

| 包名 | 版本 | 用途 |
|-----|------|------|
| `flutter_secure_storage` | ^9.2.2 | 安全存储（Token） |
| `shared_preferences` | ^2.3.3 | 本地存储 |

### 开发依赖

| 包名 | 版本 | 用途 |
|-----|------|------|
| `build_runner` | ^2.4.13 | 代码生成 |
| `json_serializable` | ^6.8.0 | JSON 序列化 |
| `freezed` | ^2.5.7 | 不可变数据类 |

---

## 相关文档

- [API 常量配置详情](./api-constants.md)
- [国际化配置详情](./i18n.md)
