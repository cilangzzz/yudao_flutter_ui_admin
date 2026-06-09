# pages-auth 模块文档

## 模块概述

`pages-auth` 是 yudao_flutter_ui_admin 项目的认证页面模块，提供用户登录功能入口。该模块基于 Flutter 和 Riverpod 状态管理实现，支持响应式布局，适配移动端、平板和桌面端多种设备。

## 文件结构

```
lib/pages/auth/
└── login_page.dart    # 登录页面
```

## 页面结构

### LoginPage (登录页面)

| 属性 | 类型 | 说明 |
|------|------|------|
| formKey | GlobalKey\<FormState\> | 表单状态键 |
| usernameController | TextEditingController | 用户名输入控制器，默认值: 'admin' |
| passwordController | TextEditingController | 密码输入控制器，默认值: 'admin123' |
| obscurePassword | bool | 密码是否隐藏，默认: true |
| isLoading | bool | 登录加载状态，默认: false |

### 响应式布局参数

| 参数 | 移动端 | 平板 | 桌面端 |
|------|--------|------|--------|
| 容器宽度 | 100% | 420px | 480px |
| 内边距 | 20px | 28px | 32px |
| 图标大小 | 48px | 56px | 64px |
| 标题字号 | 22px | 26px | 28px |
| 字段间距 | 12px | 14px | 16px |
| 按钮高度 | 44px | 48px | 48px |

## 登录流程说明

### 流程图

```
用户点击登录
    │
    ▼
表单验证 (FormState.validate)
    │
    ▼ (验证通过)
调用 AuthApi.login 发送登录请求
    │
    ├── 失败 ──▶ 显示错误 SnackBar
    │
    ▼ (成功)
保存 Token 到 AccessStore
(accessToken, refreshToken)
    │
    ▼
调用 AuthApi.getAuthPermissionInfo
获取用户权限信息
    │
    ▼
保存用户信息到 UserStore
保存菜单到 AccessStore
保存权限到 AccessStore
    │
    ▼
导航至 Dashboard 页面
(context.go(Routes.dashboard))
```

### 核心方法

#### _handleLogin()

异步处理登录逻辑:

1. 验证表单字段
2. 调用登录 API
3. 存储 Token
4. 获取并存储权限信息
5. 跳转至首页

#### _convertMenuInfoToMenuItem()

将 API 返回的 `MenuInfo` 转换为本地 `MenuItem` 模型，支持递归处理子菜单。

## 表单字段

### 用户名输入框

| 属性 | 值 |
|------|------|
| 控制器 | _usernameController |
| 标签 | S.current.username |
| 前缀图标 | Icons.person_outline |
| 边框 | OutlineInputBorder |
| 验证规则 | 非空校验 |
| 禁用条件 | _isLoading == true |

### 密码输入框

| 属性 | 值 |
|------|------|
| 控制器 | _passwordController |
| 标签 | S.current.password |
| 前缀图标 | Icons.lock_outline |
| 后缀图标 | 密码可见性切换按钮 |
| 边框 | OutlineInputBorder |
| 验证规则 | 非空校验 |
| 禁用条件 | _isLoading == true |
| 提交动作 | 触发 _handleLogin() |

## 依赖关系

### 外部依赖

| 包名 | 用途 |
|------|------|
| flutter | UI 框架 |
| flutter_riverpod | 状态管理 |
| go_router | 路由导航 |

### 内部模块依赖

| 模块 | 导入路径 | 用途 |
|------|----------|------|
| 路由 | router/router.dart | 页面路由定义 |
| 状态存储 | stores/stores.dart | 认证状态、用户状态 |
| 认证 API | api/core/auth_api.dart | 登录接口 |
| 认证模型 | models/core/auth_models.dart | 数据模型 |
| 国际化 | i18n/i18n.dart | 多语言支持 |
| 设备模式 | utils/device_ui_mode.dart | 响应式布局工具 |

### Provider 依赖

| Provider | 类型 | 用途 |
|----------|------|------|
| authApiProvider | Provider | 认证 API 实例 |
| accessStoreProvider | NotifierProvider | 访问状态管理 |
| userStoreProvider | NotifierProvider | 用户状态管理 |

## 错误处理

- 登录失败时显示 SnackBar，内容为 API 返回的错误信息
- 异常情况显示国际化错误提示: `${S.current.loginFailed}: $e`
- 使用 `mounted` 检查避免 Widget 销毁后操作状态
- 使用 `addPostFrameCallback` 确保状态稳定后再导航

## 设计特点

1. **响应式布局**: 通过 `DeviceUIMode.layoutBuilder` 和 `ResponsiveValue` 实现多端适配
2. **状态隔离**: 异步操作前获取所有 Notifier 引用，避免 disposed 异常
3. **安全存储**: Token 使用 `FlutterSecureStorage` 加密存储
4. **加载反馈**: 登录中显示 CircularProgressIndicator 加载动画

## 详细文档

- [数据模型](data-model.md) - 认证页面相关数据模型
- [已知坑点](pitfalls.md) - 认证页面常见问题与解决方案
