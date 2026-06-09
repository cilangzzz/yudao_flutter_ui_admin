# pages-auth 已知坑点

本文档记录 `pages-auth` 模块开发和使用过程中遇到的常见问题及解决方案。

## 状态管理相关

### 1. Widget disposed 后使用 ref 导致异常

**问题描述**:
在异步操作（如登录请求）过程中，用户可能快速返回或关闭页面，导致 Widget 已被销毁。此时继续使用 `ref` 读取 Provider 会抛出异常。

**解决方案**:
在异步操作前预先获取所有需要的 Notifier 引用:

```dart
// 正确做法: 在异步操作前获取引用
final authApi = ref.read(authApiProvider);
final accessStoreNotifier = ref.read(accessStoreProvider.notifier);
final userStoreNotifier = ref.read(userStoreProvider.notifier);

// 然后在异步操作中使用这些引用
final response = await authApi.login(...);
```

**错误示例**:
```dart
// 错误: 在 await 后使用 ref
final response = await authApi.login(...);
await ref.read(accessStoreProvider.notifier).setAccess(...); // 可能抛出异常
```

### 2. setState 在 Widget 销毁后调用

**问题描述**:
异步操作完成后调用 `setState` 更新 UI，但 Widget 可能已被销毁。

**解决方案**:
使用 `mounted` 属性检查 Widget 是否仍在树中:

```dart
if (mounted) {
  setState(() => _isLoading = false);
}
```

### 3. 导航时机问题

**问题描述**:
在状态更新后立即进行路由导航，可能导致状态不一致或导航失败。

**解决方案**:
使用 `addPostFrameCallback` 确保当前帧渲染完成后再导航:

```dart
if (mounted) {
  WidgetsBinding.instance.addPostFrameCallback((_) {
    if (mounted) {
      context.go(Routes.dashboard);
    }
  });
}
```

## 表单相关

### 4. TextEditingController 未释放导致内存泄漏

**问题描述**:
TextEditingController 未在 dispose 中释放，导致内存泄漏。

**解决方案**:
在 `dispose` 方法中释放所有控制器:

```dart
@override
void dispose() {
  _usernameController.dispose();
  _passwordController.dispose();
  super.dispose();
}
```

### 5. 表单验证时机

**问题描述**:
在加载状态下仍然触发表单验证，影响用户体验。

**解决方案**:
在加载状态时禁用表单字段:

```dart
TextFormField(
  enabled: !_isLoading,
  // ...
)
```

### 6. 密码明文传输风险

**问题描述**:
密码直接明文传输到后端，存在安全风险。

**当前状态**:
当前实现直接传输密码明文，依赖 HTTPS 加密传输。

**建议改进**:
- 前端对密码进行加密（如 RSA 加密）
- 后端解密后再验证
- 或使用挑战-响应机制

## 网络请求相关

### 7. 登录失败错误信息显示

**问题描述**:
API 返回的错误信息可能为空或格式不友好。

**解决方案**:
使用 SnackBar 显示错误信息，并处理异常情况:

```dart
if (response.isSuccess) {
  // 成功处理
} else {
  if (mounted) {
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(content: Text(response.msg)),
    );
  }
}
```

### 8. 网络超时处理

**问题描述**:
网络请求超时时没有明确的用户反馈。

**当前状态**:
依赖 Dio 的默认超时配置，异常通过 catch 块捕获。

**建议改进**:
- 设置合理的超时时间
- 提供重试机制
- 显示更友好的超时提示

### 9. 权限信息获取失败处理

**问题描述**:
登录成功但获取权限信息失败时，用户处于不一致状态。

**当前状态**:
权限信息获取失败时，不会跳转到首页，但 Token 已保存。

**建议改进**:
- 添加权限信息获取失败的处理逻辑
- 考虑清除已保存的 Token
- 提供重试或退出登录选项

## 响应式布局相关

### 10. 响应式值计算性能

**问题描述**:
每次 build 都会创建新的 ResponsiveValue 对象。

**当前状态**:
在 build 方法内创建 ResponsiveValue，每次重建都会重新计算。

**建议改进**:
对于不变的响应式值，可以考虑缓存或使用 const 优化。

### 11. 键盘弹出时布局问题

**问题描述**:
移动端键盘弹出时，登录表单可能被遮挡。

**当前状态**:
使用 SingleChildScrollView 包裹，允许滚动查看被遮挡内容。

**潜在问题**:
- 小屏幕设备上 Logo 可能占用过多空间
- 输入框可能仍被部分遮挡

## 安全相关

### 12. 默认凭据硬编码

**问题描述**:
用户名和密码控制器有默认值 'admin' 和 'admin123'。

**风险**:
- 生产环境可能暴露默认管理员凭据
- 方便开发测试，但存在安全隐患

**建议改进**:
- 使用环境变量或配置文件控制默认值
- 生产环境移除默认值
- 添加构建时检查

### 13. Token 存储安全

**问题描述**:
Token 使用 FlutterSecureStorage 存储，安全性依赖于平台实现。

**当前状态**:
已使用安全存储，安全性较好。

**注意事项**:
- iOS: 使用 Keychain
- Android: 使用 KeyStore (API 18+) 或加密 SharedPreferences
- 旧版 Android 设备安全性较低

## 用户体验相关

### 14. 加载状态反馈

**问题描述**:
登录过程中只显示加载动画，没有文字提示。

**当前状态**:
使用 CircularProgressIndicator 显示加载状态。

**建议改进**:
- 添加"登录中..."文字提示
- 考虑使用 Skeleton/Shimmer 效果

### 15. 表单提交方式

**问题描述**:
密码输入框支持 onFieldSubmitted 触发登录，但用户可能不知道。

**当前状态**:
已实现回车提交功能。

**注意事项**:
- 移动端软键盘的"完成"按钮会触发表单提交
- 桌面端回车键同样有效

### 16. 无网络状态处理

**问题描述**:
无网络连接时，登录请求会失败但错误提示不够明确。

**建议改进**:
- 在登录前检查网络状态
- 显示明确的"无网络连接"提示
- 提供网络设置跳转

## 扩展功能缺失

### 17. 验证码功能未实现

**问题描述**:
LoginParams 支持 captchaVerification 字段，但登录页未实现验证码功能。

**影响**:
- 无法防止暴力破解
- 安全性较低

### 18. 社交登录未实现

**问题描述**:
LoginParams 支持 socialType、socialCode、socialState 字段，但登录页未实现社交登录。

**影响**:
- 无法使用微信、支付宝等第三方登录

### 19. 记住密码/自动登录未实现

**问题描述**:
当前没有记住密码或自动登录功能。

**影响**:
- 用户每次都需要手动输入凭据
- 用户体验有待提升

### 20. 多租户支持未实现

**问题描述**:
系统支持多租户，但登录页未提供租户选择。

**影响**:
- 多租户场景下无法选择租户登录

## 调试建议

### 日志输出

建议在关键节点添加日志输出，便于问题排查:

```dart
// 登录开始
debugPrint('Login attempt: username=${_usernameController.text}');

// 登录成功
debugPrint('Login success: userId=${response.data?.userId}');

// 权限获取
debugPrint('Permission loaded: roles=${permissionInfo.roles}');

// 导航
debugPrint('Navigating to dashboard');
```

### 常见错误排查

| 错误信息 | 可能原因 | 解决方案 |
|----------|----------|----------|
| Null check operator used on a null value | API 返回数据为空 | 检查 API 响应格式 |
| Widget disposed | 异步操作时页面已关闭 | 使用 mounted 检查 |
| NetworkError | 网络连接失败 | 检查网络和 API 地址 |
| Unauthorized | Token 无效或过期 | 清除 Token 重新登录 |
