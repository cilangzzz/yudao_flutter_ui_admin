# API Infra 模块变更日志

## [1.0.0] - 2024-01-01

### 新增

#### 代码生成 API (CodegenApi)
- 分页查询代码生成表定义 `getCodegenTablePage`
- 查询列表代码生成表定义 `getCodegenTableList`
- 查询详情代码生成表定义 `getCodegenTable`
- 修改代码生成表定义 `updateCodegenTable`
- 同步数据库表结构 `syncCodegenFromDB`
- 预览生成代码 `previewCodegen`
- 下载生成代码 `downloadCodegen`
- 获得数据库表定义列表 `getSchemaTableList`
- 创建代码生成表定义 `createCodegenList`
- 删除代码生成表定义 `deleteCodegenTable`
- 批量删除代码生成表定义 `deleteCodegenTableList`

#### 配置管理 API (ConfigApi)
- 分页查询参数配置 `getConfigPage`
- 查询参数配置详情 `getConfig`
- 根据键名查询参数值 `getConfigKey`
- 新增参数配置 `createConfig`
- 修改参数配置 `updateConfig`
- 删除参数配置 `deleteConfig`
- 批量删除参数配置 `deleteConfigList`

#### 文件管理 API (FileApi)
- 分页查询文件 `getFilePage`
- 删除文件 `deleteFile`
- 批量删除文件 `deleteFileList`
- 获取文件预签名地址 `getFilePresignedUrl`
- 创建文件记录 `createFile`

#### 文件配置 API (FileConfigApi)
- 分页查询文件配置 `getFileConfigPage`
- 查询文件配置详情 `getFileConfig`
- 更新为主配置 `updateFileConfigMaster`
- 新增文件配置 `createFileConfig`
- 修改文件配置 `updateFileConfig`
- 删除文件配置 `deleteFileConfig`
- 批量删除文件配置 `deleteFileConfigList`
- 测试文件配置 `testFileConfig`

#### 定时任务 API (JobApi)
- 分页查询定时任务 `getJobPage`
- 查询定时任务详情 `getJob`
- 新增定时任务 `createJob`
- 修改定时任务 `updateJob`
- 删除定时任务 `deleteJob`
- 批量删除定时任务 `deleteJobList`
- 更新任务状态 `updateJobStatus`
- 立即执行任务 `triggerJob`
- 获取下N次执行时间 `getJobNextTimes`

#### 任务日志 API (JobLogApi)
- 分页查询任务日志 `getJobLogPage`
- 查询任务日志详情 `getJobLog`

#### API访问日志 API (ApiAccessLogApi)
- 分页查询API访问日志 `getApiAccessLogPage`
- 导出API访问日志 `exportApiAccessLog`

#### API错误日志 API (ApiErrorLogApi)
- 分页查询API错误日志 `getApiErrorLogPage`
- 更新错误日志状态 `updateApiErrorLogStatus`
- 导出API错误日志 `exportApiErrorLog`

#### 数据源配置 API (DataSourceConfigApi)
- 查询数据源配置列表 `getDataSourceConfigList`
- 查询数据源配置详情 `getDataSourceConfig`
- 新增数据源配置 `createDataSourceConfig`
- 修改数据源配置 `updateDataSourceConfig`
- 删除数据源配置 `deleteDataSourceConfig`
- 批量删除数据源配置 `deleteDataSourceConfigList`

#### Redis管理 API (RedisApi)
- 获取Redis监控信息 `getRedisMonitorInfo`

#### 基础设施配置 API (InfraConfigApi)
- 分页查询配置 `getConfigPage`
- 查询配置详情 `getConfig`
- 根据键名查询参数值 `getConfigKey`
- 新增配置 `createConfig`
- 修改配置 `updateConfig`
- 删除配置 `deleteConfig`
- 批量删除配置 `deleteConfigList`

#### 示例 API (Demo)

**Demo01ContactApi (单表示例)**
- 分页查询、详情查询、新增、修改、删除、批量删除、导出

**Demo02CategoryApi (树形结构示例)**
- 列表查询、详情查询、新增、修改、删除、导出

**Demo03StudentErpApi (主子表 - ERP模式)**
- 学生主表CRUD
- 课程子表CRUD (分页)
- 班级子表CRUD (分页)

**Demo03StudentInnerApi (主子表 - Inner模式)**
- 学生主表CRUD
- 课程子表列表查询
- 班级子表查询

**Demo03StudentNormalApi (主子表 - Normal模式)**
- 学生主表CRUD
- 课程子表列表查询
- 班级子表查询

### 数据模型

#### 核心模型
- `Config` - 参数配置
- `DataSourceConfig` - 数据源配置
- `File` - 文件
- `FileConfig` - 文件配置
- `FileClientConfig` - 文件客户端配置
- `FilePresignedUrl` - 文件预签名地址
- `StorageType` - 存储类型枚举

#### 任务模型
- `Job` - 定时任务
- `JobStatus` - 任务状态常量
- `JobLog` - 任务日志
- `JobLogStatus` - 日志状态常量

#### 日志模型
- `ApiAccessLog` - API访问日志
- `ApiErrorLog` - API错误日志
- `ApiErrorLogProcessStatus` - 处理状态常量

#### Redis模型
- `RedisMonitorInfo` - Redis监控信息
- `RedisInfo` - Redis服务器信息
- `RedisCommandStats` - 命令统计

#### 代码生成模型
- `CodegenTable` - 代码生成表定义
- `CodegenColumn` - 代码生成字段定义
- `CodegenDetail` - 代码生成详情
- `CodegenPreview` - 代码预览
- `CodegenCreateReq` - 创建请求
- `CodegenUpdateReq` - 更新请求
- `DatabaseTable` - 数据库表定义

#### 示例模型
- `Demo01Contact` - 示例联系人
- `Demo02Category` - 示例分类(树形)
- `Demo03Student` - 示例学生
- `Demo03Course` - 示例课程
- `Demo03Grade` - 示例班级

### Provider

所有API类均提供Riverpod Provider:

| Provider名称 | API类 |
|-------------|-------|
| `codegenApiProvider` | CodegenApi |
| `configApiProvider` | ConfigApi |
| `fileApiProvider` | FileApi |
| `fileConfigApiProvider` | FileConfigApi |
| `jobApiProvider` | JobApi |
| `jobLogApiProvider` | JobLogApi |
| `apiAccessLogApiProvider` | ApiAccessLogApi |
| `apiErrorLogApiProvider` | ApiErrorLogApi |
| `dataSourceConfigApiProvider` | DataSourceConfigApi |
| `redisApiProvider` | RedisApi |
| `infraConfigApiProvider` | InfraConfigApi |
| `demo01ContactApiProvider` | Demo01ContactApi |
| `demo02CategoryApiProvider` | Demo02CategoryApi |
| `demo03StudentErpApiProvider` | Demo03StudentErpApi |
| `demo03StudentInnerApiProvider` | Demo03StudentInnerApi |
| `demo03StudentNormalApiProvider` | Demo03StudentNormalApi |

---

## 更新历史

| 日期 | 版本 | 更新内容 |
|------|------|----------|
| 2024-01-01 | 1.0.0 | 初始版本，包含所有基础设施API |
