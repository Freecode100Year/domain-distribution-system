# 二级域名分发系统

这是一个基于Cloudflare Pages和Cloudflare Workers的二级域名分发系统，允许用户注册账户并管理自己的二级域名。

## 功能特点

- 用户注册和邮箱验证
- 安全的密码设置和登录
- 二级域名创建和管理
- 域名目标URL设置
- 响应式设计，支持移动设备

## 技术栈

- 前端：HTML, CSS, JavaScript, Vue.js 3
- 后端：Cloudflare Workers, Cloudflare KV
- 部署：Cloudflare Pages

## 部署指南

### 前提条件

1. 拥有一个Cloudflare账户
2. 已注册的域名并已添加到Cloudflare
3. 安装了Node.js和npm

### 步骤1：创建KV命名空间

在Cloudflare Workers控制台中创建以下KV命名空间：

- `USERS` - 存储用户信息
- `DOMAINS` - 存储域名信息
- `TOKENS` - 存储邮箱验证令牌

记下每个命名空间的ID，稍后将在配置文件中使用。

### 步骤2：配置项目

1. 克隆或下载本项目代码
2. 编辑`wrangler.toml`文件，替换以下内容：
   - KV命名空间ID
   - 主域名
   - 邮箱令牌密钥

```toml
# 配置KV命名空间
kv_namespaces = [
  { binding = "USERS", id = "YOUR_KV_NAMESPACE_ID_FOR_USERS" },
  { binding = "DOMAINS", id = "YOUR_KV_NAMESPACE_ID_FOR_DOMAINS" },
  { binding = "TOKENS", id = "YOUR_KV_NAMESPACE_ID_FOR_TOKENS" }
]

# 配置环境变量
[vars]
DOMAIN_NAME = "yourdomain.com"
EMAIL_TOKEN_SECRET = "your-secret-key-for-email-tokens"
```

### 步骤3：配置邮件发送

本项目需要发送验证邮件。您可以使用以下方式之一：

1. Cloudflare Email Workers（推荐）
2. 第三方邮件服务（如SendGrid、Mailgun等）

在`functions/api/index.js`文件中，找到`handleRegister`函数，修改邮件发送部分的代码。

### 步骤4：部署到Cloudflare Pages

1. 安装Wrangler CLI：
   ```
   npm install -g wrangler
   ```

2. 登录到Cloudflare账户：
   ```
   wrangler login
   ```

3. 发布项目：
   ```
   wrangler publish
   ```

4. 在Cloudflare Pages控制台中，将您的自定义域名绑定到项目。

### 步骤5：配置DNS

为了支持二级域名功能，您需要在Cloudflare DNS设置中添加一个通配符记录：

- 类型：CNAME
- 名称：*
- 目标：您的Cloudflare Pages域名
- 代理状态：已代理

## 使用指南

### 用户注册

1. 访问系统首页
2. 点击"注册"按钮
3. 填写用户名和邮箱
4. 提交后，系统会发送验证邮件到您的邮箱
5. 点击邮件中的链接，设置密码完成注册

### 登录

1. 访问系统首页
2. 点击"登录"按钮
3. 输入邮箱和密码
4. 登录成功后，将进入域名管理面板

### 管理域名

1. 在管理面板中，点击"添加新域名"按钮
2. 输入域名前缀和目标URL
3. 提交后，系统会创建新的二级域名
4. 您可以编辑或删除已创建的域名

## 注意事项

- 域名前缀只能包含小写字母、数字和连字符，且不能以连字符开头或结尾
- 目标URL必须以`http://`或`https://`开头
- 邮箱验证链接有效期为24小时

## 免费资源限制

本系统使用Cloudflare的免费服务，因此有以下限制：

- Cloudflare Workers：每天100,000次请求
- Cloudflare KV：每月1GB存储
- Cloudflare Pages：每月500次构建

对于大多数个人或小型项目，这些限制已经足够。如需更高配额，可以考虑升级到Cloudflare的付费计划。

## 自定义和扩展

您可以根据需要自定义和扩展本系统：

- 修改前端界面样式
- 添加更多域名管理功能
- 集成其他Cloudflare服务
- 添加用户权限管理

## 故障排除

如果遇到问题，请检查：

1. Cloudflare Workers日志
2. KV命名空间配置
3. DNS记录设置
4. 域名SSL/TLS设置

## 许可证

MIT