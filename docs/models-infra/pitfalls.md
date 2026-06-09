# 常见问题与注意事项

## 1. 类型转换陷阱

### 1.1 整数类型转换

**问题：** 后端返回的数值可能是 `int` 或 `String` 类型。

**示例：**
```dart
// 后端可能返回:
// {"id": 1} 或 {"id": "1"}

// 错误写法：
id: json['id'] as int  // 当值为字符串时会抛出异常

// 正确写法（项目采用的方式）：
id: json['id'] is int ? json['id'] : int.tryParse(json['id']?.toString() ?? '')
```

**建议：** 始终使用 `int.tryParse` 进行安全转换，避免运行时异常。

### 1.2 布尔类型转换

**问题：** 布尔值可能以 `bool`、`int` 或 `String` 形式返回。

**示例：**
```dart
// 不同后端实现可能返回：
// {"visible": true}
// {"visible": 1}
// {"visible": "true"}

// Config 类的实现：
visible: json['visible'] is bool ? json['visible'] : json['visible']?.toString() == 'true'

// FileConfig 类的实现：
master: json['master'] is bool ? json['master'] : json['master'] == 'true'
```

**注意：** 不同模型类对布尔值的处理方式略有不同，使用时需查看具体实现。

---

## 2. 空值处理

### 2.1 必填字段默认值

**问题：** 必填字段如果为空会导致解析失败。

**示例：**
```dart
// Config 类的必填字段处理：
category: json['category']?.toString() ?? '',  // 空时返回空字符串

// Job 类的状态字段：
status: json['status'] is int ? json['status'] : int.tryParse(...) ?? 0,  // 空时返回0
```

**建议：** 对于业务必填字段，确保后端不会返回 null，或提供合理的默认值。

### 2.2 可选字段的处理

**问题：** `toJson()` 方法中可选字段的处理不一致。

**示例：**
```dart
// 大部分模型的处理方式 - 仅非空时输出：
Map<String, dynamic> toJson() {
  return {
    if (id != null) 'id': id,  // 可选字段
    'name': name,              // 必填字段
  };
}

// Config 类的 toJson 没有输出 createTime：
Map<String, dynamic> toJson() {
  return {
    if (id != null) 'id': id,
    'category': category,
    // ... createTime 未包含
  };
}
```

**建议：** 序列化时注意哪些字段会被忽略，特别是更新操作时。

---

## 3. 命名冲突问题

### 3.1 DataSourceConfig 重复定义

**问题：** `DataSourceConfig` 类在两个文件中定义：

- `codegen.dart` (第410-444行) - 用于代码生成
- `data_source_config.dart` - 独立的数据源配置

**区别：**
```dart
// codegen.dart 中的版本：
class DataSourceConfig {
  final int? id;
  final String? name;
  final String? url;
  final String? username;
  final String? password;
  // 无 createTime 字段
  // toJson 不输出 password
}

// data_source_config.dart 中的版本：
class DataSourceConfig {
  final int? id;
  final String name;      // 必填
  final String url;       // 必填
  final String username;  // 必填
  final String password;  // 必填
  final String? createTime;  // 有此字段
  // toJson 输出 password
}
```

**解决方案：** 导入时指定文件或使用 `show/hide`：
```dart
import 'package:xxx/models/infra/codegen.dart' show CodegenTable, CodegenColumn;
import 'package:xxx/models/infra/data_source_config.dart';
```

---

## 4. 枚举使用方式

### 4.1 两种枚举实现

**方式一：Dart 枚举类**
```dart
// StorageType - 适合需要遍历所有值的场景
enum StorageType {
  database(1, '数据库'),
  s3(20, 'S3'),
  ...;

  final int value;
  final String label;
  const StorageType(this.value, this.label);

  static StorageType? fromValue(int? value) { ... }
}
```

**方式二：静态常量类**
```dart
// JobStatus - 适合简单状态判断
class JobStatus {
  static const int normal = 0;
  static const int stop = 1;
}

// 使用：
if (job.status == JobStatus.normal) { ... }
```

**建议：**
- 需要标签显示、遍历所有值时使用枚举类
- 简单状态判断时使用静态常量

---

## 5. 嵌套对象解析

### 5.1 列表类型解析

**问题：** 嵌套列表的解析容易出错。

**示例：**
```dart
// CodegenDetail 的 columns 字段：
columns: json['columns'] != null
    ? (json['columns'] as List<dynamic>)
        .map((e) => CodegenColumn.fromJson(e as Map<String, dynamic>))
        .toList()
    : [],

// Demo02Category 的 children 字段（简写方式）：
children: json['children'] != null
    ? (json['children'] as List).map((e) => Demo02Category.fromJson(e)).toList()
    : null,
```

**注意：**
- 空列表默认值可能不同（`const []` vs `null`）
- 类型转换 `(json['columns'] as List<dynamic>)` 是必要的

### 5.2 可空嵌套对象

**问题：** 嵌套对象可能为 null。

**示例：**
```dart
// RedisMonitorInfo 的处理：
info: json['info'] != null
    ? RedisInfo.fromJson(json['info'] as Map<String, dynamic>)
    : null,
```

---

## 6. RedisInfo 特殊处理

### 6.1 字段命名约定

**问题：** Redis INFO 命令返回的字段使用下划线命名，与 Dart 驼峰命名不同。

**示例：**
```dart
// RedisInfo 字段映射：
usedMemoryHuman: json['used_memory_human']?.toString(),
connectedClients: json['connected_clients']?.toString(),
instantaneousOpsPerSec: json['instantaneous_ops_per_sec']?.toString(),
```

**注意：** 所有 RedisInfo 字段都是 `String?` 类型，使用时需要根据需要进行类型转换。

### 6.2 无序列化方法

**问题：** `RedisInfo` 类没有 `toJson()` 方法，无法直接序列化。

**原因：** Redis 信息通常只用于展示，不需要回传。

---

## 7. copyWith 方法不一致

**问题：** 部分模型实现了 `copyWith`，部分没有。

| 模型类 | copyWith |
|--------|----------|
| CodegenTable | 有 |
| CodegenColumn | 有 |
| Config | 无 |
| File | 无 |
| Job | 无 |
| Demo01Contact | 有 |
| Demo02Category | 有 |
| Demo03Student | 有 |

**建议：** 需要不可变更新时，手动实现或使用 `freezed` 等代码生成工具。

---

## 8. 请求模型与响应模型

### 8.1 仅用于请求的模型

```dart
// CodegenCreateReq - 创建请求，无 fromJson
class CodegenCreateReq {
  final int? dataSourceConfigId;
  final List<String> tableNames;

  Map<String, dynamic> toJson() { ... }
  // 无 fromJson
}

// CodegenUpdateReq - 更新请求，无 fromJson
class CodegenUpdateReq {
  final CodegenTable? table;
  final List<CodegenColumn> columns;

  Map<String, dynamic> toJson() { ... }
  // 无 fromJson
}
```

### 8.2 仅用于响应的模型

```dart
// CodegenPreview - 预览响应，无 toJson
class CodegenPreview {
  final String? filePath;
  final String? code;

  factory CodegenPreview.fromJson(Map<String, dynamic> json) { ... }
  Map<String, dynamic> toJson() { ... }  // 实际上有
}
```

---

## 9. 性能考虑

### 9.1 大型列表解析

**问题：** `RedisInfo` 有约160个字段，每次解析都进行类型检查。

**建议：** 如果数据量很大，考虑使用 `json_serializable` 或 `freezed` 生成更高效的代码。

### 9.2 常量默认值

**注意：** 列表默认值使用 `const []`：
```dart
columns: json['columns'] != null ? ... : [],  // 非常量
columns = const [],  // 构造函数默认值，共享内存
```

---

## 10. 最佳实践建议

1. **始终使用 fromJson 解析 API 响应**，不要手动构造对象
2. **检查 null 值**，特别是在访问嵌套属性前
3. **使用 `?.` 操作符** 访问可空属性
4. **注意类型转换**，整型和布尔型的处理要特别注意
5. **避免重复定义**，导入时使用 `show/hide` 解决命名冲突
6. **添加单元测试**，覆盖边界情况（null、空字符串、类型错误等）