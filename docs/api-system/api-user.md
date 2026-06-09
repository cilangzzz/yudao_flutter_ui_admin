# 用户管理 API

> 包含用户、部门、岗位管理的 API 接口

## UserApi - 用户管理

### 类定义

```dart
class UserApi {
  final ApiClient _client;
  UserApi(this._client);
}
```

### Provider

```dart
final userApiProvider = Provider<UserApi>((ref) {
  return UserApi(ref.watch(apiClientProvider));
});
```

### API 端点

| 方法 | 端点 | HTTP | 说明 |
|------|------|------|------|
| getUserPage | `/system/user/page` | GET | 分页查询用户 |
| getUser | `/system/user/get` | GET | 查询用户详情 |
| createUser | `/system/user/create` | POST | 新增用户 |
| updateUser | `/system/user/update` | PUT | 修改用户 |
| deleteUser | `/system/user/delete` | DELETE | 删除用户 |
| deleteUserList | `/system/user/delete-list` | DELETE | 批量删除用户 |
| resetUserPassword | `/system/user/update-password` | PUT | 重置用户密码 |
| updateUserStatus | `/system/user/update-status` | PUT | 修改用户状态 |
| getSimpleUserList | `/system/user/simple-list` | GET | 获取精简用户列表 |

### 方法详情

#### getUserPage - 分页查询用户

```dart
Future<ApiResponse<PageResult<User>>> getUserPage(UserPageParam params)
```

**参数**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| pageNo | int | 是 | 页码 |
| pageSize | int | 是 | 每页条数 |
| username | String? | 否 | 用户名 |
| mobile | String? | 否 | 手机号 |
| status | int? | 否 | 状态 |
| deptId | int? | 否 | 部门ID |

**返回**: `PageResult<User>`

#### getUser - 查询用户详情

```dart
Future<ApiResponse<User>> getUser(int id)
```

**参数**: `id` - 用户ID

**返回**: `User`

#### createUser - 新增用户

```dart
Future<ApiResponse<void>> createUser(User data)
```

**参数**: `User` 对象

#### updateUser - 修改用户

```dart
Future<ApiResponse<void>> updateUser(User data)
```

**参数**: `User` 对象（需包含 id）

#### deleteUser - 删除用户

```dart
Future<ApiResponse<void>> deleteUser(int id)
```

#### deleteUserList - 批量删除用户

```dart
Future<ApiResponse<void>> deleteUserList(List<int> ids)
```

#### resetUserPassword - 重置用户密码

```dart
Future<ApiResponse<void>> resetUserPassword(int id, String password)
```

**参数**
- `id` - 用户ID
- `password` - 新密码

#### updateUserStatus - 修改用户状态

```dart
Future<ApiResponse<void>> updateUserStatus(int id, int status)
```

**参数**
- `id` - 用户ID
- `status` - 状态 (0:禁用, 1:启用)

#### getSimpleUserList - 获取精简用户列表

```dart
Future<ApiResponse<List<SimpleUser>>> getSimpleUserList()
```

**返回**: `List<SimpleUser>` - 用于下拉选择等场景

---

## DeptApi - 部门管理

### API 端点

| 方法 | 端点 | HTTP | 说明 |
|------|------|------|------|
| getDeptList | `/system/dept/list` | GET | 查询部门列表 |
| getDept | `/system/dept/get` | GET | 查询部门详情 |
| createDept | `/system/dept/create` | POST | 新增部门 |
| updateDept | `/system/dept/update` | PUT | 修改部门 |
| deleteDept | `/system/dept/delete` | DELETE | 删除部门 |
| deleteDeptList | `/system/dept/delete-list` | DELETE | 批量删除部门 |
| getSimpleDeptList | `/system/dept/simple-list` | GET | 获取精简部门列表 |

### 方法详情

#### getDeptList - 查询部门列表

```dart
Future<ApiResponse<List<Dept>>> getDeptList()
```

**返回**: `List<Dept>` - 树形结构的部门列表

#### getDept - 查询部门详情

```dart
Future<ApiResponse<Dept>> getDept(int id)
```

#### createDept / updateDept

```dart
Future<ApiResponse<void>> createDept(Dept data)
Future<ApiResponse<void>> updateDept(Dept data)
```

#### getSimpleDeptList - 获取精简部门列表

```dart
Future<ApiResponse<List<SimpleDept>>> getSimpleDeptList()
```

---

## PostApi - 岗位管理

### API 端点

| 方法 | 端点 | HTTP | 说明 |
|------|------|------|------|
| getPostPage | `/system/post/page` | GET | 分页查询岗位 |
| getPost | `/system/post/get` | GET | 查询岗位详情 |
| createPost | `/system/post/create` | POST | 新增岗位 |
| updatePost | `/system/post/update` | PUT | 修改岗位 |
| deletePost | `/system/post/delete` | DELETE | 删除岗位 |
| deletePostList | `/system/post/delete-list` | DELETE | 批量删除岗位 |
| getSimplePostList | `/system/post/simple-list` | GET | 获取精简岗位列表 |

### 方法详情

#### getPostPage - 分页查询岗位

```dart
Future<ApiResponse<PageResult<Post>>> getPostPage(Map<String, dynamic> params)
```

**参数**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| pageNo | int | 是 | 页码 |
| pageSize | int | 是 | 每页条数 |
| name | String? | 否 | 岗位名称 |
| code | String? | 否 | 岗位编码 |
| status | int? | 否 | 状态 |

#### getSimplePostList - 获取精简岗位列表

```dart
Future<ApiResponse<List<Post>>> getSimplePostList()
```

---

## 使用示例

### 分页查询用户

```dart
final userApi = ref.read(userApiProvider);

final response = await userApi.getUserPage(UserPageParam(
  pageNo: 1,
  pageSize: 10,
  username: 'admin',
));

if (response.isSuccess) {
  final pageResult = response.data;
  print('总数: ${pageResult?.total}');
  print('列表: ${pageResult?.list}');
}
```

### 创建用户

```dart
final response = await userApi.createUser(User(
  username: 'newuser',
  nickname: '新用户',
  deptId: 100,
  postIds: [1, 2],
  roleIds: [1],
));
```

### 获取部门树

```dart
final deptApi = ref.read(deptApiProvider);
final response = await deptApi.getDeptList();

if (response.isSuccess) {
  final depts = response.data ?? [];
  // 构建树形结构
  buildDeptTree(depts);
}
```
