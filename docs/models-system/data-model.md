# 数据模型详情

本文档按业务域分组详细说明 `models/system` 模块中的数据模型。

---

## 一、用户权限域

### User - 用户模型

用户基础信息模型，包含账户信息、个人信息、状态等字段。

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | `int?` | 否 | 用户ID |
| `username` | `String` | 是 | 用户名 |
| `nickname` | `String` | 是 | 用户昵称 |
| `deptId` | `int?` | 否 | 部门ID |
| `deptName` | `String?` | 否 | 部门名称(冗余) |
| `postIds` | `List<int>?` | 否 | 岗位ID列表 |
| `email` | `String?` | 否 | 邮箱 |
| `mobile` | `String?` | 否 | 手机号 |
| `sex` | `int?` | 否 | 性别(0未知/1男/2女) |
| `avatar` | `String?` | 否 | 头像URL |
| `loginIp` | `String?` | 否 | 最后登录IP |
| `loginDate` | `DateTime?` | 否 | 最后登录时间 |
| `status` | `int?` | 否 | 状态(0正常/1禁用) |
| `remark` | `String?` | 否 | 备注 |
| `createTime` | `DateTime?` | 否 | 创建时间 |

### SimpleUser - 精简用户信息

用于下拉选择等场景的精简用户模型。

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | `int` | 是 | 用户ID |
| `username` | `String` | 是 | 用户名 |
| `nickname` | `String` | 是 | 用户昵称 |

### UserPageParam - 用户查询参数

继承自 `PageParam`，用于分页查询用户列表。

| 字段 | 类型 | 说明 |
|------|------|------|
| `pageNum` | `int` | 页码(默认1) |
| `pageSize` | `int` | 每页数量(默认10) |
| `username` | `String?` | 用户名(模糊) |
| `mobile` | `String?` | 手机号(模糊) |
| `status` | `int?` | 状态 |
| `deptId` | `int?` | 部门ID |
| `createTime` | `DateTime?` | 创建时间起 |
| `createTimeEnd` | `DateTime?` | 创建时间止 |

### Role - 角色模型

角色权限配置模型。

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | `int?` | 否 | 角色ID |
| `name` | `String` | 是 | 角色名称 |
| `code` | `String` | 是 | 角色标识 |
| `sort` | `int?` | 否 | 排序 |
| `status` | `int?` | 否 | 状态 |
| `type` | `int?` | 否 | 角色类型 |
| `dataScope` | `int?` | 否 | 数据权限范围 |
| `dataScopeDeptIds` | `List<int>?` | 否 | 数据权限部门ID |
| `createTime` | `DateTime?` | 否 | 创建时间 |

### Menu - 菜单模型

菜单/权限资源模型，支持树形结构。

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | `int?` | 否 | 菜单ID |
| `name` | `String` | 是 | 菜单名称 |
| `permission` | `String?` | 否 | 权限标识 |
| `type` | `int?` | 否 | 类型(1目录/2菜单/3按钮) |
| `sort` | `int?` | 否 | 排序 |
| `parentId` | `int?` | 否 | 父菜单ID |
| `path` | `String?` | 否 | 路由路径 |
| `icon` | `String?` | 否 | 图标 |
| `component` | `String?` | 否 | 组件路径 |
| `componentName` | `String?` | 否 | 组件名称 |
| `status` | `int?` | 否 | 状态 |
| `visible` | `bool?` | 否 | 是否可见 |
| `keepAlive` | `bool?` | 否 | 是否缓存 |
| `alwaysShow` | `bool?` | 否 | 总是显示 |
| `createTime` | `DateTime?` | 否 | 创建时间 |
| `children` | `List<Menu>?` | 否 | 子菜单 |

### Permission - 权限分配请求

包含三个请求模型用于权限分配:

| 类名 | 用途 | 字段 |
|------|------|------|
| `AssignUserRoleReq` | 分配用户角色 | `userId`, `roleIds` |
| `AssignRoleMenuReq` | 分配角色菜单 | `roleId`, `menuIds` |
| `AssignRoleDataScopeReq` | 分配角色数据权限 | `roleId`, `dataScope`, `dataScopeDeptIds` |

---

## 二、组织架构域

### Dept - 部门模型

部门组织架构模型，支持树形结构。

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | `int?` | 否 | 部门ID |
| `name` | `String` | 是 | 部门名称 |
| `parentId` | `int?` | 否 | 父部门ID |
| `status` | `int?` | 否 | 状态 |
| `sort` | `int?` | 否 | 排序 |
| `leaderUserId` | `int?` | 否 | 负责人ID |
| `phone` | `String?` | 否 | 联系电话 |
| `email` | `String?` | 否 | 邮箱 |
| `createTime` | `DateTime?` | 否 | 创建时间 |
| `children` | `List<Dept>?` | 否 | 子部门 |

### Post - 岗位模型

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | `int?` | 否 | 岗位ID |
| `name` | `String` | 是 | 岗位名称 |
| `code` | `String` | 是 | 岗位编码 |
| `sort` | `int` | 否 | 排序(默认0) |
| `status` | `int` | 否 | 状态(默认0) |
| `remark` | `String?` | 否 | 备注 |
| `createTime` | `String?` | 否 | 创建时间 |

### Area - 地区模型

地区行政区划模型，支持树形结构。

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | `int?` | 否 | 地区ID |
| `name` | `String` | 是 | 地区名称 |
| `code` | `String` | 是 | 地区编码 |
| `parentId` | `int?` | 否 | 父地区ID |
| `sort` | `int?` | 否 | 排序 |
| `status` | `int?` | 否 | 状态 |
| `createTime` | `String?` | 否 | 创建时间 |
| `children` | `List<Area>?` | 否 | 子地区 |

---

## 三、字典管理域

### DictType - 字典类型模型

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | `int?` | 否 | 字典类型ID |
| `name` | `String` | 是 | 字典名称 |
| `type` | `String` | 是 | 字典类型 |
| `status` | `int?` | 否 | 状态 |
| `remark` | `String?` | 否 | 备注 |
| `createTime` | `DateTime?` | 否 | 创建时间 |

### DictData - 字典数据模型

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | `int?` | 否 | 字典数据ID |
| `label` | `String` | 是 | 显示标签 |
| `value` | `String` | 是 | 字典值 |
| `dictType` | `String?` | 否 | 所属字典类型 |
| `sort` | `int?` | 否 | 排序 |
| `status` | `int?` | 否 | 状态 |
| `colorType` | `String?` | 否 | 颜色类型 |
| `cssClass` | `String?` | 否 | CSS类名 |
| `remark` | `String?` | 否 | 备注 |
| `createTime` | `DateTime?` | 否 | 创建时间 |

---

## 四、租户管理域

### Tenant - 租户模型

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | `int?` | 否 | 租户ID |
| `name` | `String` | 是 | 租户名称 |
| `packageId` | `int?` | 否 | 套餐ID |
| `contactName` | `String?` | 否 | 联系人 |
| `contactMobile` | `String?` | 否 | 联系电话 |
| `accountCount` | `int?` | 否 | 账号数量限制 |
| `expireTime` | `String?` | 否 | 过期时间 |
| `websites` | `List<String>?` | 否 | 绑定域名 |
| `status` | `int?` | 否 | 状态 |
| `createTime` | `String?` | 否 | 创建时间 |

### TenantPackage - 租户套餐模型

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | `int?` | 否 | 套餐ID |
| `name` | `String` | 是 | 套餐名称 |
| `status` | `int?` | 否 | 状态 |
| `remark` | `String?` | 否 | 备注 |
| `menuIds` | `List<int>?` | 否 | 关联菜单ID |
| `createTime` | `String?` | 否 | 创建时间 |

---

## 五、通知公告域

### Notice - 通知公告模型

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | `int?` | 否 | 公告ID |
| `title` | `String` | 是 | 标题 |
| `type` | `int` | 否 | 类型(默认0) |
| `content` | `String` | 否 | 内容 |
| `status` | `int` | 否 | 状态(默认0) |
| `remark` | `String?` | 否 | 备注 |
| `creator` | `String?` | 否 | 创建者 |
| `createTime` | `String?` | 否 | 创建时间 |

### NotifyTemplate - 站内信模板

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | `int?` | 否 | 模板ID |
| `name` | `String` | 是 | 模板名称 |
| `nickname` | `String?` | 否 | 发送者昵称 |
| `code` | `String` | 是 | 模板编码 |
| `content` | `String?` | 否 | 模板内容 |
| `type` | `int?` | 否 | 类型 |
| `params` | `List<String>?` | 否 | 参数列表 |
| `status` | `int?` | 否 | 状态 |
| `remark` | `String?` | 否 | 备注 |

### NotifyMessage - 站内信消息

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | `int?` | 否 | 消息ID |
| `userId` | `int?` | 否 | 用户ID |
| `userType` | `int?` | 否 | 用户类型 |
| `templateId` | `int?` | 否 | 模板ID |
| `templateCode` | `String?` | 否 | 模板编码 |
| `templateNickname` | `String?` | 否 | 发送者昵称 |
| `templateContent` | `String?` | 否 | 消息内容 |
| `templateType` | `int?` | 否 | 消息类型 |
| `templateParams` | `String?` | 否 | 模板参数 |
| `readStatus` | `bool?` | 否 | 已读状态 |
| `readTime` | `String?` | 否 | 阅读时间 |
| `createTime` | `String?` | 否 | 创建时间 |

---

## 六、邮件服务域

### MailAccount - 邮箱账号模型

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | `int?` | 否 | 账号ID |
| `mail` | `String` | 是 | 邮箱地址 |
| `username` | `String` | 是 | 用户名 |
| `password` | `String` | 是 | 密码 |
| `host` | `String` | 是 | SMTP服务器 |
| `port` | `int` | 是 | 端口 |
| `sslEnable` | `bool` | 否 | 启用SSL(默认false) |
| `starttlsEnable` | `bool` | 否 | 启用STARTTLS(默认false) |
| `status` | `int` | 否 | 状态(默认0) |
| `remark` | `String?` | 否 | 备注 |

### MailTemplate - 邮件模板

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | `int?` | 否 | 模板ID |
| `name` | `String` | 是 | 模板名称 |
| `code` | `String` | 是 | 模板编码 |
| `accountId` | `int` | 是 | 发送账号ID |
| `nickname` | `String?` | 否 | 发送者昵称 |
| `title` | `String` | 是 | 邮件标题 |
| `content` | `String` | 是 | 邮件内容 |
| `params` | `List<String>` | 否 | 参数列表(默认[]) |
| `status` | `int` | 否 | 状态(默认0) |

### MailSendReqVO - 邮件发送请求

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `toMails` | `List<String>` | 是 | 收件人列表 |
| `ccMails` | `List<String>?` | 否 | 抄送列表 |
| `bccMails` | `List<String>?` | 否 | 密送列表 |
| `templateCode` | `String` | 是 | 模板编码 |
| `templateParams` | `Map<String, dynamic>` | 否 | 模板参数(默认{}) |

### MailLog - 邮件日志

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | `int?` | 日志ID |
| `userId` | `int?` | 用户ID |
| `userType` | `int?` | 用户类型 |
| `toMails` | `List<String>` | 收件人 |
| `ccMails` | `List<String>?` | 抄送 |
| `bccMails` | `List<String>?` | 密送 |
| `accountId` | `int?` | 账号ID |
| `fromMail` | `String?` | 发件人 |
| `templateId` | `int?` | 模板ID |
| `templateCode` | `String?` | 模板编码 |
| `templateTitle` | `String?` | 邮件标题 |
| `templateContent` | `String?` | 邮件内容 |
| `sendStatus` | `int?` | 发送状态 |
| `sendTime` | `String?` | 发送时间 |
| `sendException` | `String?` | 异常信息 |

---

## 七、短信服务域

### SmsChannel - 短信渠道模型

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | `int?` | 否 | 渠道ID |
| `code` | `String` | 是 | 渠道编码 |
| `status` | `int` | 否 | 状态(默认0) |
| `signature` | `String` | 是 | 短信签名 |
| `apiKey` | `String` | 是 | API密钥 |
| `apiSecret` | `String?` | 否 | API密钥密文 |
| `callbackUrl` | `String?` | 否 | 回调地址 |

### SmsTemplate - 短信模板

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | `int?` | 否 | 模板ID |
| `type` | `int?` | 否 | 类型 |
| `status` | `int` | 否 | 状态(默认0) |
| `code` | `String` | 是 | 模板编码 |
| `name` | `String` | 是 | 模板名称 |
| `content` | `String` | 是 | 模板内容 |
| `apiTemplateId` | `String?` | 否 | API模板ID |
| `channelId` | `int?` | 否 | 渠道ID |
| `channelCode` | `String?` | 否 | 渠道编码 |
| `params` | `List<String>?` | 否 | 参数列表 |

### SmsSendReqVO - 短信发送请求

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `mobile` | `String` | 是 | 手机号 |
| `templateCode` | `String` | 是 | 模板编码 |
| `templateParams` | `Map<String, dynamic>` | 否 | 模板参数(默认{}) |

### SmsLog - 短信日志

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | `int?` | 日志ID |
| `channelId` | `int?` | 渠道ID |
| `channelCode` | `String?` | 渠道编码 |
| `templateId` | `int?` | 模板ID |
| `templateCode` | `String?` | 模板编码 |
| `templateContent` | `String?` | 模板内容 |
| `templateParams` | `Map<String, dynamic>?` | 模板参数 |
| `mobile` | `String?` | 手机号 |
| `sendStatus` | `int?` | 发送状态 |
| `sendTime` | `String?` | 发送时间 |
| `receiveStatus` | `int?` | 接收状态 |
| `receiveTime` | `String?` | 接收时间 |

---

## 八、OAuth2认证域

### OAuth2Client - OAuth2客户端

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | `int?` | 否 | 客户端ID |
| `clientId` | `String` | 是 | 客户端标识 |
| `secret` | `String?` | 否 | 客户端密钥 |
| `name` | `String` | 是 | 客户端名称 |
| `logo` | `String?` | 否 | Logo |
| `status` | `int?` | 否 | 状态 |
| `accessTokenValiditySeconds` | `int?` | 否 | Access Token有效期 |
| `refreshTokenValiditySeconds` | `int?` | 否 | Refresh Token有效期 |
| `redirectUris` | `List<String>?` | 否 | 回调地址 |
| `autoApprove` | `bool?` | 否 | 自动授权 |
| `authorizedGrantTypes` | `List<String>?` | 否 | 授权类型 |
| `scopes` | `List<String>?` | 否 | 权限范围 |

### OAuth2Token - OAuth2令牌

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | `int?` | 否 | 令牌ID |
| `accessToken` | `String?` | 否 | 访问令牌 |
| `refreshToken` | `String?` | 否 | 刷新令牌 |
| `userId` | `int?` | 否 | 用户ID |
| `userType` | `int?` | 否 | 用户类型 |
| `clientId` | `String?` | 否 | 客户端ID |
| `createTime` | `String?` | 否 | 创建时间 |
| `expiresTime` | `String?` | 否 | 过期时间 |

### OAuth2AuthorizeInfo - OAuth2授权信息

| 字段 | 类型 | 说明 |
|------|------|------|
| `client` | `OAuth2AuthorizeClient?` | 客户端信息 |
| `scopes` | `List<OAuth2AuthorizeScope>?` | 授权范围 |

---

## 九、社交登录域

### SocialClient - 社交客户端模型

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | `int?` | 否 | 客户端ID |
| `name` | `String` | 是 | 名称 |
| `socialType` | `int?` | 否 | 社交平台类型 |
| `userType` | `int?` | 否 | 用户类型 |
| `clientId` | `String` | 是 | 应用ID |
| `clientSecret` | `String?` | 否 | 应用密钥 |
| `agentId` | `String?` | 否 | 代理ID |
| `status` | `int?` | 否 | 状态 |

### SocialUser - 社交用户模型

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | `int?` | 记录ID |
| `type` | `int?` | 社交平台类型 |
| `openid` | `String?` | 开放平台ID |
| `token` | `String?` | 访问令牌 |
| `nickname` | `String?` | 昵称 |
| `avatar` | `String?` | 头像 |
| `rawTokenInfo` | `String?` | 原始Token信息 |
| `rawUserInfo` | `String?` | 原始用户信息 |

---

## 十、日志审计域

### LoginLog - 登录日志

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | `int?` | 日志ID |
| `logType` | `int?` | 日志类型 |
| `traceId` | `int?` | 链路追踪ID |
| `userId` | `int?` | 用户ID |
| `userType` | `int?` | 用户类型 |
| `username` | `String?` | 用户名 |
| `result` | `int?` | 登录结果 |
| `userIp` | `String?` | 登录IP |
| `userAgent` | `String?` | 用户代理 |
| `createTime` | `String?` | 创建时间 |

### OperateLog - 操作日志

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | `int?` | 日志ID |
| `traceId` | `String?` | 链路追踪ID |
| `userType` | `int?` | 用户类型 |
| `userId` | `int?` | 用户ID |
| `userName` | `String?` | 用户名 |
| `type` | `String?` | 操作类型 |
| `subType` | `String?` | 操作子类型 |
| `bizId` | `int?` | 业务ID |
| `action` | `String?` | 操作内容 |
| `requestMethod` | `String?` | 请求方法 |
| `requestUrl` | `String?` | 请求URL |
| `userIp` | `String?` | 用户IP |
| `createTime` | `String?` | 创建时间 |
