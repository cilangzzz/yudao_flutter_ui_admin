# 状态模型

本文档详细描述 stores 模块中各状态模型的数据结构。

## AccessStore 状态模型

### AccessState

认证状态模型，存储用户的认证信息。

| 字段 | 类型 | 默认值 | 说明 |
|-----|------|--------|------|
| `accessToken` | `String?` | `null` | 访问令牌 |
| `refreshToken` | `String?` | `null` | 刷新令牌 |
| `permissions` | `Set<String>` | `{}` | 权限集合 |
| `menus` | `List<MenuItem>` | `[]` | 菜单列表 |
| `isAuthenticated` | `bool` | `false` | 是否已认证 |

**方法：**
- `copyWith()` - 创建副本，支持 `clearToken` 参数清除 Token
- `hasPermission(String)` - 检查是否拥有指定权限

### MenuItem

菜单项模型。

| 字段 | 类型 | 默认值 | 说明 |
|-----|------|--------|------|
| `id` | `String` | 必填 | 菜单 ID |
| `name` | `String` | 必填 | 菜单名称 |
| `path` | `String` | 必填 | 路由路径 |
| `icon` | `String?` | `null` | 图标标识 |
| `children` | `List<MenuItem>` | `[]` | 子菜单 |

---

## UserStore 状态模型

### UserState

用户状态模型。

| 字段 | 类型 | 默认值 | 说明 |
|-----|------|--------|------|
| `userInfo` | `UserInfoStore?` | `null` | 用户信息 |
| `isLoading` | `bool` | `false` | 加载状态 |

**Getter：**
- `isLoggedIn` - 判断是否已登录（userInfo != null）

### UserInfoStore

用户信息模型，从后台接口解析。

| 字段 | 类型 | 默认值 | 说明 |
|-----|------|--------|------|
| `id` | `int` | 必填 | 用户 ID |
| `username` | `String` | 必填 | 用户名 |
| `nickname` | `String` | 必填 | 昵称 |
| `avatar` | `String?` | `null` | 头像 URL |
| `email` | `String?` | `null` | 邮箱 |
| `mobile` | `String?` | `null` | 手机号 |
| `deptId` | `int?` | `null` | 部门 ID |
| `roles` | `List<String>` | `[]` | 角色列表 |
| `permissions` | `List<String>` | `[]` | 权限列表 |

---

## DictStore 状态模型

### DictState

字典状态模型。

| 字段 | 类型 | 默认值 | 说明 |
|-----|------|--------|------|
| `dictMap` | `Map<String, List<DictData>>` | `{}` | 字典映射表 |
| `isLoading` | `bool` | `false` | 加载状态 |

**方法：**
- `getDict(String)` - 获取指定类型的字典列表
- `getLabel(String, String)` - 根据字典类型和值获取显示标签

### DictData

字典数据项模型。

| 字段 | 类型 | 默认值 | 说明 |
|-----|------|--------|------|
| `value` | `String` | 必填 | 字典值 |
| `label` | `String` | 必填 | 显示标签 |
| `sort` | `int` | `0` | 排序号 |
| `colorType` | `String?` | `null` | 颜色类型（用于样式） |

---

## TabNotifier 状态模型

### TabState

Tab 状态模型。

| 字段 | 类型 | 默认值 | 说明 |
|-----|------|--------|------|
| `tabs` | `List<TabItem>` | `[]` | Tab 列表 |
| `activePath` | `String?` | `null` | 当前激活的路径 |

**Getter：**
- `visibleTabs` - 获取可见的 Tab（排除 hideInTab）
- `activeTab` - 获取当前激活的 TabItem

**方法：**
- `hasPath(String)` - 检查路径是否已打开
- `copyWith()` - 创建副本
- `toJsonList()` - 转换为 JSON 列表（持久化）
- `fromJsonList()` - 从 JSON 列表恢复

### TabItem

Tab 项数据模型。

| 字段 | 类型 | 默认值 | 说明 |
|-----|------|--------|------|
| `path` | `String` | 必填 | 路由路径（唯一标识） |
| `title` | `String` | 必填 | Tab 标题 |
| `icon` | `String?` | `null` | 图标标识 |
| `affix` | `bool` | `false` | 是否固定（不可关闭） |
| `hideInTab` | `bool` | `false` | 是否隐藏 |

**注意：** `TabItem` 重写了 `==` 和 `hashCode`，仅比较 `path` 字段。

---

## 存储键名

| 键名 | 存储位置 | 说明 |
|-----|---------|------|
| `AppConstants.tokenKey` | FlutterSecureStorage | 访问令牌 |
| `AppConstants.refreshTokenKey` | FlutterSecureStorage | 刷新令牌 |
| `AppConstants.menuInfoKey` | SharedPreferences | 菜单数据 |
| `AppConstants.userInfoKey` | SharedPreferences | 用户信息 |
| `dict_cache` | SharedPreferences | 字典缓存 |
