# Stores 模块 - 状态管理

## 模块概述

Stores 模块是应用的状态管理中心，基于 **Flutter Riverpod** 实现，负责管理应用的全局状态，包括认证信息、用户信息、字典数据和 Tab 页签。

该模块采用 `Notifier` 模式，提供响应式状态管理，支持状态持久化到本地存储。

## Provider 索引表

| Provider 名 | 类型 | 职责 | 文件 |
|------------|------|------|------|
| `accessStoreProvider` | `NotifierProvider<AccessStore, AccessState>` | Token、权限、菜单管理 | `access_store.dart` |
| `userStoreProvider` | `NotifierProvider<UserStore, UserState>` | 用户信息管理 | `user_store.dart` |
| `dictStoreProvider` | `NotifierProvider<DictStore, DictState>` | 字典数据缓存 | `dict_store.dart` |
| `tabProvider` | `NotifierProvider<TabNotifier, TabState>` | Tab 页签管理 | `tab_store.dart` |

## 各 Store 说明

### AccessStore - 认证状态管理

管理用户认证相关的核心状态，包括访问令牌、刷新令牌、权限集合和菜单数据。

**主要职责：**
- Token 的存储与读取（使用 `FlutterSecureStorage` 安全存储）
- 权限集合管理，支持 `hasPermission()` 权限检查
- 菜单数据的持久化（使用 `SharedPreferences`）

**关键方法：**
- `setAccess()` - 设置访问令牌
- `setAccessToken()` - 仅更新 accessToken（用于刷新）
- `setPermissions()` - 设置权限集合
- `setMenus()` - 设置菜单数据
- `clearAccess()` - 清除所有认证状态
- `hasPermission()` - 权限检查

### UserStore - 用户信息管理

管理当前登录用户的信息，包括基本资料、角色和权限列表。

**主要职责：**
- 用户信息的存储与读取
- 登录状态判断（`isLoggedIn`）
- 加载状态管理

**关键方法：**
- `setUserInfo()` - 设置用户信息
- `clearUser()` - 清除用户信息
- `setLoading()` - 设置加载状态

### DictStore - 字典数据缓存

管理应用中的字典数据缓存，如状态码、类型映射等。

**主要职责：**
- 字典数据的批量缓存
- 根据字典类型获取选项列表
- 根据值获取显示标签

**关键方法：**
- `setDict()` - 设置单个字典
- `setDicts()` - 批量设置字典
- `getDict()` - 获取字典列表
- `getLabel()` - 根据值获取标签
- `clearCache()` - 清除缓存

### TabNotifier - Tab 页签管理

管理多 Tab 页签的状态，支持 Tab 的打开、关闭、激活等操作。

**主要职责：**
- Tab 页签的增删管理
- 当前激活 Tab 的跟踪
- 固定 Tab（affix）的处理
- 可见性控制（hideInTab）

**关键方法：**
- `addTab()` - 添加或激活 Tab
- `closeTab()` - 关闭指定 Tab
- `closeOtherTabs()` - 关闭其他 Tab
- `closeAllTabs()` - 关闭所有非固定 Tab
- `activateTab()` - 激活指定 Tab
- `updateTabTitle()` - 更新 Tab 标题

## 使用示例

### 读取状态

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:yudao_flutter_ui_admin/lib/stores/stores.dart';

// 在 Widget 中使用 Consumer
class MyWidget extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final accessState = ref.watch(accessStoreProvider);
    final userInfo = ref.watch(userStoreProvider).userInfo;
    
    if (accessState.isAuthenticated) {
      return Text('欢迎, ${userInfo?.nickname}');
    }
    return Text('请登录');
  }
}
```

### 修改状态

```dart
// 在需要修改状态的地方
class SomeScreen extends ConsumerWidget {
  void handleLogin(WidgetRef ref) async {
    final accessStore = ref.read(accessStoreProvider.notifier);
    await accessStore.setAccess(
      accessToken: 'xxx',
      refreshToken: 'yyy',
    );
  }
  
  void checkPermission(WidgetRef ref) {
    final accessStore = ref.read(accessStoreProvider.notifier);
    if (accessStore.hasPermission('system:user:create')) {
      // 有权限
    }
  }
}
```

### 字典使用

```dart
// 获取字典标签
final dictState = ref.watch(dictStoreProvider);
final statusLabel = dictState.getLabel('common_status', '1');

// 设置字典数据
final dictStore = ref.read(dictStoreProvider.notifier);
await dictStore.setDict('common_status', [
  DictData(value: '0', label: '开启'),
  DictData(value: '1', label: '禁用'),
]);
```

### Tab 管理

```dart
final tabNotifier = ref.read(tabProvider.notifier);

// 打开新 Tab
tabNotifier.addTab(TabItem(
  path: '/user/list',
  title: '用户管理',
  icon: 'lucide:users',
));

// 关闭 Tab
tabNotifier.closeTab('/user/list');
```

## 依赖关系

```
stores.dart (导出文件)
    |
    +-- access_store.dart
    |       +-- 依赖: flutter_riverpod, flutter_secure_storage, shared_preferences
    |
    +-- user_store.dart
    |       +-- 依赖: flutter_riverpod, shared_preferences
    |
    +-- dict_store.dart
    |       +-- 依赖: flutter_riverpod, shared_preferences
    |
    +-- tab_store.dart
            +-- 依赖: flutter_riverpod
```

**模块间依赖：**
- `access_store` 和 `user_store` 通常配合使用，登录成功后同时设置
- `dict_store` 独立运行，在应用启动时预加载常用字典
- `tab_store` 独立运行，由路由系统驱动

**存储依赖：**
- Token 使用 `FlutterSecureStorage` 安全存储
- 用户信息、菜单、字典使用 `SharedPreferences` 持久化

## 详细文档

- [数据模型](data-model.md) - Store 相关数据模型定义
- [已知坑点](pitfalls.md) - 状态管理常见问题与解决方案
