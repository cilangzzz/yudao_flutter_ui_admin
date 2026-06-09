# pages-system 模块文档

## 模块概述

`pages-system` 是 Flutter Admin 项目的系统管理模块，包含用户、角色、菜单、部门、岗位、字典等核心管理功能。采用 Flutter + Riverpod 架构，支持桌面端和移动端自适应布局。

**技术栈**: Riverpod / Dio / data_table_2 / i18n / DeviceUIMode

## 页面索引表

| 路径 | 页面名 | 功能 | 权限 |
|------|--------|------|------|
| `/system/user` | 用户管理 | 用户CRUD、分配角色、重置密码 | `system:user:list` |
| `/system/role` | 角色管理 | 角色CRUD、分配菜单/数据权限 | `system:role:list` |
| `/system/menu` | 菜单管理 | 菜单树CRUD | `system:menu:list` |
| `/system/dept` | 部门管理 | 部门树CRUD | `system:dept:list` |
| `/system/post` | 岗位管理 | 岗位CRUD | `system:post:list` |
| `/system/dict` | 字典管理 | 字典类型/数据管理 | `system:dict:list` |
| `/system/area` | 地区管理 | 地区树管理 | `system:area:list` |
| `/system/tenant` | 租户管理 | 租户CRUD | `system:tenant:list` |
| `/system/tenant-package` | 租户套餐 | 套餐CRUD | `system:tenant-package:list` |
| `/system/notice` | 公告管理 | 公告CRUD、推送 | `system:notice:list` |
| `/system/loginlog` | 登录日志 | 日志查询、导出 | `system:login-log:list` |
| `/system/operatelog` | 操作日志 | 日志查询、导出 | `system:operate-log:list` |
| `/system/oauth2/client` | OAuth2客户端 | 客户端CRUD | `system:oauth2-client:list` |
| `/system/oauth2/token` | OAuth2令牌 | 令牌管理 | `system:oauth2-token:list` |
| `/system/social-client` | 社交客户端 | 社交登录配置 | `system:social-client:list` |
| `/system/social-user` | 社交用户 | 社交账号绑定 | `system:social-user:list` |
| `/system/mail/account` | 邮箱账号 | 邮箱配置 | `system:mail-account:list` |
| `/system/mail/template` | 邮件模板 | 模板CRUD | `system:mail-template:list` |
| `/system/mail/log` | 邮件日志 | 日志查询 | `system:mail-log:list` |
| `/system/sms/channel` | 短信渠道 | 渠道配置 | `system:sms-channel:list` |
| `/system/sms/template` | 短信模板 | 模板CRUD | `system:sms-template:list` |
| `/system/sms/log` | 短信日志 | 日志查询 | `system:sms-log:list` |
| `/system/notify/template` | 站内信模板 | 模板CRUD | `system:notify-template:list` |
| `/system/notify/message` | 站内信消息 | 消息管理 | `system:notify-message:list` |

## 页面结构说明

### 列表页 (Table Page)

统一结构: 搜索栏 -> 工具栏 -> 数据表格 -> 分页控件

**关键组件**: `*_search_form.dart`, `*_action_buttons.dart`, `*_data_table.dart`

### 树形页 (Tree Page)

菜单、部门等支持树形结构，特点:
- 支持展开/折叠
- 支持全选/取消
- 左侧树 + 右侧列表布局

### 表单页 (Form Dialog)

新增/编辑通过 AlertDialog 实现，支持表单验证，新增/编辑共用。

## 依赖关系

### 模块依赖

```
pages/system/
  ├── api/system/          # API 层
  ├── models/system/       # 数据模型
  ├── i18n/               # 国际化
  ├── router/             # 路由
  └── utils/              # 工具类
```

### 页面间依赖

| 页面 | 依赖 |
|------|------|
| 用户管理 | 部门API、角色API、岗位API |
| 角色管理 | 菜单API、部门API |
| 租户管理 | 租户套餐API |
| 字典管理 | 字典类型API + 字典数据API |

## 公共组件

- **ConfirmDeleteDialog**: 确认删除对话框
- **DateRangePicker**: 日期范围选择器
- **Pagination**: 分页组件
- **StatusChip**: 状态标签组件

## 响应式设计

所有页面支持桌面/移动端自适应:
- **桌面**: DataTable2 表格
- **移动**: ListView 卡片列表

## 路由注册

```dart
final userPageRoute = PageRouteMeta(
  path: '/system/user',
  name: 'user',
  title: '用户管理',
  permission: 'system:user:list',
  builder: (context) => const UserPage(),
);
```

## 详细文档

- [数据模型](data-model.md) - 系统管理页面数据模型
- [已知坑点](pitfalls.md) - 系统管理页面常见问题
