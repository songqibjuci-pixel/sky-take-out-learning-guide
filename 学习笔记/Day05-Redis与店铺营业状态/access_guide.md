# 苍穹外卖项目访问指南

## 🌐 项目访问地址

### 1. 后端接口文档（Swagger）

**访问地址：** `http://localhost:8080/doc.html`

**如果无法访问，请检查：**

#### ✅ 检查项目是否启动
```bash
# 查看 8080 端口是否被占用
lsof -i :8080
```

如果看到类似输出，说明项目已启动：
```
COMMAND   PID     USER   FD   TYPE   NODE NAME
java    30689 songqi01  152u  IPv6        TCP *:http-alt (LISTEN)
```

#### ✅ 检查浏览器访问
1. 确保使用 `http://` 而不是 `https://`
2. 完整地址：`http://localhost:8080/doc.html`
3. 尝试使用 `127.0.0.1` 代替 `localhost`：`http://127.0.0.1:8080/doc.html`

#### ✅ 检查防火墙
- 确保防火墙没有阻止 8080 端口
- 尝试关闭防火墙测试

#### ✅ 查看项目启动日志
在 IDEA 控制台查看是否有错误信息，确认项目启动成功。

---

### 2. 管理端前端页面

**访问地址：** `http://localhost` 或 `http://localhost:80`

**说明：**
- 需要先启动 Nginx 服务器
- Nginx 配置文件位置：`nginx-1.20.2/conf/nginx.conf`
- 默认端口是 80，可以直接访问 `http://localhost`

**启动 Nginx：**
```bash
# 进入 nginx 目录
cd /Users/songqi01/sky-take-out/nginx-1.20.2

# 启动 nginx（Windows 双击 nginx.exe）
# Mac/Linux 执行：
./nginx
```

**停止 Nginx：**
```bash
./nginx -s stop
```

---

### 3. 用户端（小程序）

**访问方式：**
- 使用微信开发者工具打开 `mp-weixin` 目录
- 或者使用手机微信扫码访问

**小程序目录：** `/Users/songqi01/sky-take-out/mp-weixin`

---

## 📋 接口访问路径对比

### 管理端接口（需要登录）

| 功能 | 请求方法 | 路径 |
|-----|---------|------|
| 设置营业状态 | PUT | `http://localhost:8080/admin/shop/{status}` |
| 查询营业状态 | GET | `http://localhost:8080/admin/shop/status` |
| 员工登录 | POST | `http://localhost:8080/admin/employee/login` |

**特点：**
- 路径以 `/admin/` 开头
- 需要在请求头中携带 token（登录后获取）
- 只有管理员可以访问

---

### 用户端接口（部分需要登录）

| 功能 | 请求方法 | 路径 |
|-----|---------|------|
| 查询营业状态 | GET | `http://localhost:8080/user/shop/status` |
| 用户登录 | POST | `http://localhost:8080/user/user/login` |

**特点：**
- 路径以 `/user/` 开头
- 部分接口不需要登录（如查询营业状态）
- 普通用户可以访问

---

## 🔧 常见问题解决

### 问题 1：无法访问 Swagger 文档

**症状：** 访问 `http://localhost:8080/doc.html` 显示无法访问

**解决方案：**

1. **确认项目已启动**
   ```bash
   lsof -i :8080
   ```

2. **查看 IDEA 控制台**
   - 确认看到 "Started SkyApplication" 字样
   - 没有红色错误信息

3. **尝试访问其他路径**
   ```
   http://localhost:8080/
   ```

4. **重启项目**
   - 在 IDEA 中停止项目
   - 重新运行 `SkyApplication`

---

### 问题 2：接口调用返回 401 未授权

**症状：** 调用管理端接口时返回 401 错误

**解决方案：**

1. **先调用登录接口获取 token**
   - 接口：`POST /admin/employee/login`
   - 请求体：
     ```json
     {
       "username": "admin",
       "password": "123456"
     }
     ```

2. **在后续请求中携带 token**
   - 在请求头中添加：`token: 返回的token值`

3. **在 Swagger 中设置 token**
   - 点击右上角的 "Authorize" 按钮
   - 输入 token 值
   - 点击 "Authorize" 确认

---

### 问题 3：前端页面无法访问

**症状：** 访问 `http://localhost` 无法打开页面

**解决方案：**

1. **检查 Nginx 是否启动**
   ```bash
   # Mac/Linux
   ps aux | grep nginx
   
   # 或查看端口
   lsof -i :80
   ```

2. **启动 Nginx**
   ```bash
   cd /Users/songqi01/sky-take-out/nginx-1.20.2
   ./nginx
   ```

3. **检查端口占用**
   - 如果 80 端口被占用，修改 `nginx.conf` 中的端口号

---

## 🚀 快速测试流程

### 测试店铺营业状态功能

1. **访问 Swagger 文档**
   ```
   http://localhost:8080/doc.html
   ```

2. **选择"管理端接口"分组**
   - 在右上角下拉框选择

3. **先登录获取 token**
   - 找到"员工相关接口" → "员工登录"
   - 输入：
     ```json
     {
       "username": "admin",
       "password": "123456"
     }
     ```
   - 复制返回的 token

4. **设置 token**
   - 点击右上角 "Authorize"
   - 粘贴 token
   - 点击 "Authorize"

5. **测试设置营业状态**
   - 找到"店铺相关接口" → "设置店铺的营业状态"
   - 输入 status: `1` (营业中) 或 `0` (打烊中)
   - 点击"发送"

6. **测试查询营业状态**
   - 找到"店铺相关接口" → "获取店铺的营业状态"
   - 点击"发送"
   - 查看返回的状态值

7. **切换到"用户端接口"测试**
   - 选择"用户端接口"分组
   - 测试用户端查询营业状态（不需要 token）

---

## 📊 项目架构图

```
┌─────────────────────────────────────────────┐
│                                             │
│  管理端前端 (Nginx:80)                      │
│  http://localhost                           │
│                                             │
└──────────────┬──────────────────────────────┘
               │
               │ HTTP 请求
               ▼
┌─────────────────────────────────────────────┐
│                                             │
│  后端服务 (Spring Boot:8080)                │
│  http://localhost:8080                      │
│                                             │
│  ├─ /admin/shop/*  (管理端接口)             │
│  ├─ /user/shop/*   (用户端接口)             │
│  └─ /doc.html      (Swagger 文档)           │
│                                             │
└──────────────┬──────────────────────────────┘
               │
               │ 数据存储
               ▼
┌─────────────────────────────────────────────┐
│                                             │
│  Redis (6379)                               │
│  存储营业状态：SHOP_STATUS                  │
│                                             │
└─────────────────────────────────────────────┘
```

---

## 💡 提示

- **管理端** = 商家后台管理系统（需要登录）
- **用户端** = 顾客使用的小程序（部分功能需要登录）
- **Swagger** = 接口文档和测试工具
- **Nginx** = 前端页面服务器

需要帮助启动项目或测试功能吗？
