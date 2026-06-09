# 坑点指南 - pages-infra

> 基础设施页面已知坑点和注意事项。开发前请仔细阅读，避免踩坑。

---

## 1. 代码生成模块

### 1.1 表导入后字段丢失

**问题**: 数据库表导入后部分字段未显示

**原因**: 
- 字段类型不在支持列表中
- 数据库连接权限不足
- 表注释包含特殊字符

**解决方案**:
```dart
// 检查数据源连接有效性
final response = await dataSourceConfigApi.getDataSourceConfigList();
if (response.data == null || response.data!.isEmpty) {
  // 提示用户先配置数据源
}
```

**预防措施**: 导入前使用"连接测试"功能验证数据源配置

---

### 1.2 预览代码与实际生成不符

**问题**: 代码预览与生成的实际代码不一致

**原因**: 
- 缓存未及时清除
- 字段配置修改后未同步到预览

**解决方案**:
```dart
// 编辑后重新获取详情
Future<void> _syncFromDB(CodegenTable table) async {
  final response = await codegenApi.syncCodegenFromDB(table.id!);
  if (response.isSuccess) {
    _loadTableList(); // 重新加载列表
  }
}
```

---

### 1.3 数据源选择为空

**问题**: 导入表时数据源下拉框为空

**原因**: 未初始化数据源列表

**解决方案**:
```dart
@override
void initState() {
  super.initState();
  _loadDataSourceList(); // 必须先加载
  _loadTableList();
}
```

---

### 1.4 批量删除ID处理

**问题**: 批量删除时传递空列表导致报错

**原因**: 未检查选中状态

**解决方案**:
```dart
Future<void> _deleteBatch() async {
  if (_selectedIds.isEmpty) {
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(content: Text(S.current.pleaseSelectData)),
    );
    return;
  }
  // 继续删除逻辑...
}
```

---

## 2. 文件管理模块

### 2.1 大文件上传超时

**问题**: 上传大文件(>10MB)时请求超时

**原因**: 默认HTTP超时时间15秒不足以完成大文件上传

**解决方案**:
- 使用分片上传
- 增加HTTP客户端超时配置

**预防措施**: 前端限制单文件最大大小(建议100MB)

---

### 2.2 文件预览跨域问题

**问题**: 图片/视频预览失败，显示空白

**原因**: 文件URL跨域限制或token失效

**解决方案**:
```dart
// 检查URL有效性
if (file.url != null && file.url!.isNotEmpty) {
  // 添加认证参数或使用代理
}
```

---

### 2.3 文件类型判断

**问题**: 文件类型判断不准确

**原因**: 依赖MIME type字符串匹配

**解决方案**:
```dart
// File模型提供的便捷方法
if (file.isImage) {
  // 显示图片预览
} else if (file.isPdf) {
  // 显示PDF预览
} else {
  // 提供下载选项
}
```

---

### 2.4 文件配置存储类型

**问题**: 存储类型显示为数字而非名称

**原因**: 未使用枚举转换

**解决方案**:
```dart
// 使用 StorageType.getLabel 获取显示名称
Text(StorageType.getLabel(fileConfig.storage))
```

---

## 3. 定时任务模块

### 3.1 任务状态切换逻辑

**问题**: 任务启停状态显示与实际不一致

**原因**: 状态值0=正常，1=暂停，容易混淆

**解决方案**:
```dart
// 正确的状态判断逻辑
final newStatus = job.status == JobStatus.stop
    ? JobStatus.normal  // 当前暂停，切换为正常
    : JobStatus.stop;   // 当前正常，切换为暂停

// UI显示
if (job.status == JobStatus.normal) {
  // 显示"运行中"，提供"暂停"按钮
} else {
  // 显示"已暂停"，提供"启动"按钮
}
```

---

### 3.2 立即执行任务无反馈

**问题**: 点击"立即执行"后无任何提示

**原因**: 异步执行，无同步结果

**解决方案**:
```dart
// 立即执行只提示"已触发"
if (response.isSuccess) {
  ScaffoldMessenger.of(context).showSnackBar(
    SnackBar(content: Text('任务已触发执行')),
  );
  // 不要尝试获取执行结果，任务是异步的
}
```

---

### 3.3 Cron表达式验证

**问题**: 保存任务时Cron表达式错误导致后台报错

**原因**: 前端未验证Cron格式

**解决方案**: 
- 添加Cron表达式输入校验
- 提供"最近5次执行时间"预览功能

---

### 3.4 任务日志关联查询

**问题**: 从任务列表跳转到日志页面时未过滤

**原因**: 日志页面未接收jobId参数

**解决方案**:
```dart
// 任务列表传递jobId
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (context) => JobLogPage(jobId: job?.id), // 传递jobId
  ),
);

// 日志页面接收并过滤
class JobLogPage extends ConsumerStatefulWidget {
  final int? jobId; // 可选参数
  const JobLogPage({this.jobId, super.key});
}
```

---

## 4. 日志模块

### 4.1 日志查询性能问题

**问题**: 日志列表加载缓慢(>3秒)

**原因**: 
- 日志数据量大(百万级)
- 未使用时间范围筛选
- 缺少数据库索引

**解决方案**:
```dart
// 强制使用时间范围筛选
DateTimeRange? _createTimeRange;

// 查询参数
final params = {
  'pageNo': _currentPage,
  'pageSize': _pageSize,
  if (_createTimeRange != null) ...{
    'createTime': [
      _createTimeRange!.start.toIso8601String(),
      _createTimeRange!.end.toIso8601String(),
    ],
  },
};
```

**预防措施**: 默认只查询最近7天数据

---

### 4.2 错误日志堆栈显示

**问题**: 异常堆栈信息过长导致页面卡顿

**原因**: 未限制显示长度

**解决方案**:
```dart
// 使用可展开/收起的容器
ExpansionTile(
  title: Text('堆栈信息'),
  children: [
    Container(
      constraints: BoxConstraints(maxHeight: 300),
      child: SingleChildScrollView(
        child: Text(log.exceptionStackTrace ?? ''),
      ),
    ),
  ],
)
```

---

### 4.3 访问日志请求参数显示

**问题**: requestParams字段JSON格式混乱

**原因**: 后端返回字符串而非对象

**解决方案**:
```dart
// 尝试解析并格式化显示
String formatParams(String? params) {
  if (params == null || params.isEmpty) return '-';
  try {
    final json = jsonDecode(params);
    return const JsonEncoder.withIndent('  ').convert(json);
  } catch (e) {
    return params; // 解析失败直接显示原文
  }
}
```

---

## 5. 配置管理模块

### 5.1 配置修改不生效

**问题**: 修改参数配置后服务端行为未变化

**原因**: 服务端配置有缓存机制

**解决方案**: 
- 修改重要配置后提示用户重启服务
- 提供缓存清除接口调用

---

### 5.2 数据源密码安全

**问题**: 数据源密码明文传输/存储

**原因**: 前端未加密处理

**解决方案**: 
- 密码字段使用PasswordField
- 传输时后端加密，前端仅传输原文

---

### 5.3 配置类型枚举

**问题**: type字段含义不明确

**原因**: 无枚举定义

**建议**: 根据业务定义配置类型枚举(如系统配置=0，业务配置=1)

---

## 6. Redis监控模块

### 6.1 RedisInfo字段过多

**问题**: 150+字段难以筛选有用信息

**解决方案**: 重点关注以下字段:
- 内存相关: `usedMemoryHuman`, `usedMemoryPeakHuman`, `memFragmentationRatio`
- 连接相关: `connectedClients`, `blockedClients`
- 性能相关: `instantaneousOpsPerSec`, `keyspaceHits`, `keyspaceMisses`
- 持久化相关: `rdbLastBgsaveStatus`, `aofEnabled`

---

### 6.2 命令统计图表

**问题**: 命令统计列表过长难以可视化

**解决方案**:
```dart
// 按调用次数排序，取前10
final topCommands = monitorInfo.commandStats
    .sorted((a, b) => b.calls.compareTo(a.calls))
    .take(10);
```

---

## 7. WebSocket模块

### 7.1 连接状态管理

**问题**: WebSocket连接状态不准确

**原因**: 
- 缺少心跳机制
- 未处理断线重连

**解决方案**:
```dart
// 定时心跳
Timer? _heartbeatTimer;

void _startHeartbeat() {
  _heartbeatTimer = Timer.periodic(
    const Duration(seconds: 30),
    (timer) {
      if (_isConnected) {
        // 发送心跳包
        // _channel?.sink.add('ping');
      }
    },
  );
}

@override
void dispose() {
  _heartbeatTimer?.cancel(); // 必须取消
  _disconnect();
  super.dispose();
}
```

---

### 7.2 消息类型识别

**问题**: 消息类型显示为unknown

**原因**: 未正确解析消息类型

**解决方案**:
```dart
// 根据toUserId判断消息类型
final type = _selectedUserId == 'all' 
    ? MessageType.group 
    : MessageType.single;
```

---

## 8. Demo示例模块

### 8.1 树形表格展开状态

**问题**: Demo02分类树展开后状态丢失

**原因**: TreeController未正确管理

**解决方案**: 使用 `TreeViewController` 管理展开状态

---

### 8.2 主子表数据同步

**问题**: Demo03编辑后子表数据未更新

**原因**: 主表和子表独立API调用

**解决方案**:
```dart
// 保存成功后统一刷新
Future<void> _saveStudent(Demo03Student student) async {
  final response = await studentApi.updateStudent(student);
  if (response.isSuccess) {
    // 同时刷新主表和子表
    _loadStudentList();
    _loadGradeList();
    _loadCourseList();
  }
}
```

---

### 8.3 ERP模式行展开

**问题**: Demo03-ERP模式行展开数据为空

**原因**: 未在行数据中包含子表信息

**解决方案**: 确保API返回包含关联的子表数据

---

## 9. 响应式布局通用问题

### 9.1 移动端表格列宽

**问题**: 表格在移动端显示不完整

**原因**: 使用固定列宽

**解决方案**:
```dart
// 使用响应式列宽
final isMobile = DeviceUIMode.isMobile(context);

DataColumn(
  label: Text('名称'),
  numeric: false,
  // 不设置固定宽度，让表格自适应
),
```

---

### 9.2 弹窗尺寸问题

**问题**: 编辑弹窗在移动端超出屏幕

**原因**: 弹窗使用固定宽高

**解决方案**:
```dart
showDialog(
  context: context,
  builder: (context) => Dialog(
    child: Container(
      width: isMobile 
          ? MediaQuery.of(context).size.width * 0.9 
          : 600,
      // 高度自适应内容
    ),
  ),
);
```

---

### 9.3 搜索表单布局

**问题**: 搜索条件在移动端显示拥挤

**解决方案**: 使用Wrap布局自动换行

---

## 10. 通用最佳实践

### 10.1 分页参数

```dart
// 始终使用分页，避免一次性加载大量数据
params = {
  'pageNo': _currentPage,
  'pageSize': _pageSize,
};
```

### 10.2 错误处理

```dart
try {
  final response = await api.getXxxPage(params);
  if (!response.isSuccess) {
    // 显示错误消息
    setState(() => _error = response.msg ?? S.current.loadFailed);
  }
} catch (e) {
  // 网络异常处理
  setState(() => _error = e.toString());
}
```

### 10.3 加载状态

```dart
// 显示加载指示器，避免界面假死
if (_isLoading) {
  return const Center(child: CircularProgressIndicator());
}
```

### 10.4 空状态

```dart
// 列表为空时显示友好提示
if (_list.isEmpty && !_isLoading) {
  return Center(
    child: Column(
      mainAxisSize: MainAxisSize.min,
      children: [
        Icon(Icons.inbox, size: 64, color: Colors.grey[400]),
        Text(S.current.noData),
      ],
    ),
  );
}
```

### 10.5 Controller清理

```dart
@override
void dispose() {
  _nameController.dispose();    // TextEditingController
  _scrollController.dispose();  // ScrollController
  _timer?.cancel();             // Timer
  super.dispose();              // 必须最后调用
}
```

---

## 附录: 常见错误码

| 错误码 | 说明 | 处理建议 |
|--------|------|----------|
| 401 | 未授权/Token失效 | 重新登录 |
| 403 | 权限不足 | 检查用户权限配置 |
| 500 | 服务器内部错误 | 查看后台日志 |
| 1002000000 | 参数校验失败 | 检查请求参数 |
| 1002000001 | 数据不存在 | 刷新列表数据 |