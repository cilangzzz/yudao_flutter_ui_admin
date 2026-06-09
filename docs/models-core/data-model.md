# models-core 数据模型

本文档描述 models-core 模块中数据模型的字段结构和业务含义。

## 认证流程数据模型

```
┌─────────────────────────────────────────────────────────────┐
│                      登录流程                               │
├─────────────────────────────────────────────────────────────┤
│  LoginParams ──────> POST /system/auth/login ──────>       │
│                                              LoginResult   │
└─────────────────────────────────────────────────────────────┘
                            │
                            v
┌─────────────────────────────────────────────────────────────┐
│                      权限加载                                │
├─────────────────────────────────────────────────────────────┤
│  GET /system/auth/get-permission-info ──> AuthPermissionInfo│
│                                              ├── UserInfo   │
│                                              ├── roles[]    │
│                                              ├── perms[]    │
│                                              └── menus[]    │
└─────────────────────────────────────────────────────────────┘
```

## 字段约束

### LoginParams

| 字段 | 约束 | 业务说明 |
|------|------|----------|
| username | 非空 | 用户名登录时必填 |
| password | 非空 | 用户名登录时必填 |
| captchaVerification | 视配置 | CAPTCHA 验证凭证 |
| socialType | 枚举 | 社交平台: 1-微信, 2-QQ, 3-微博 等 |
| socialCode | - | OAuth2 授权码 |
| socialState | - | OAuth2 state 参数防 CSRF |

### LoginResult

| 字段 | 来源 | 说明 |
|------|------|------|
| accessToken | JWT | 用于后续 API 认证 |
| refreshToken | JWT | 用于刷新 accessToken |
| userId | 服务端 | 当前登录用户 ID |
| expiresTime | 时间戳 | accessToken 过期时间 |

### AuthPermissionInfo

| 字段 | 类型 | 说明 |
|------|------|------|
| roles | String[] | 角色代码，如 `['admin', 'editor']` |
| permissions | String[] | 权限标识，如 `['system:user:query', 'system:user:create']` |
| menus | MenuInfo[] | 菜单树根节点列表 |

### UserInfo

| 字段 | 值域 | 说明 |
|------|------|------|
| sex | 0/1/2 | 未知/男/女 |
| status | 0/1 | 正常/禁用 |
| deptId | - | 关联部门 ID |
| postIds | int[] | 关联岗位 ID 列表 |

### MenuInfo

| 字段 | 说明 |
|------|------|
| id | 菜单唯一标识 |
| name | 显示名称 |
| path | 前端路由路径 |
| component | Vue 组件路径（适配后端） |
| icon | 图标标识 |
| sort | 排序权重（升序） |
| parentId | 父菜单 ID，null 表示根菜单 |
| children | 子菜单列表，形成树形结构 |

## 枚举值参考

### 社交登录类型 (socialType)

| 值 | 平台 |
|----|------|
| 1 | 微信 |
| 2 | QQ |
| 3 | 微博 |
| 其他 | 扩展平台 |

### 短信场景 (scene)

| 值 | 场景 |
|----|------|
| 1 | 登录 |
| 2 | 注册 |
| 3 | 重置密码 |
| 其他 | 扩展场景 |

## 数据流图

```
┌──────────────────────────────────────────────────────────────┐
│                      认证数据流                               │
└──────────────────────────────────────────────────────────────┘

    用户输入                    API 请求                 存储
    ──────────────────────────────────────────────────────────
    username/password    ->    LoginParams.toJson()
                                  │
                                  v
                            POST /auth/login
                                  │
                                  v
                            LoginResult        ->    TokenStorage
                                  │
                                  v
                            GET /get-permission-info
                                  │
                                  v
                            AuthPermissionInfo ->    UserStore
                                  │
                                  ├── UserInfo
                                  ├── roles
                                  ├── permissions
                                  └── menus (渲染侧边栏)
```

## 模型关系

```
AuthPermissionInfo (权限信息)
    │
    ├── user: UserInfo (用户信息)
    │       ├── id, username, nickname
    │       ├── email, mobile, avatar
    │       ├── sex, status
    │       ├── deptId, deptName
    │       └── postIds[]
    │
    ├── roles: List<String> (角色代码)
    │       └── ['admin', 'editor', ...]
    │
    ├── permissions: List<String> (权限标识)
    │       └── ['system:user:query', ...]
    │
    └── menus: List<MenuInfo> (菜单树)
            └── MenuInfo
                ├── id, name, path, component, icon, sort, parentId
                └── children: List<MenuInfo> (递归)
```