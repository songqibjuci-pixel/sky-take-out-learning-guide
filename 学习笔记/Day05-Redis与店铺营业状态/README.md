# Day05 学习笔记 - Redis 与店铺营业状态设置

## 📚 学习日期
2026-01-06

## 📖 学习内容概述

本次学习完成了苍穹外卖项目 Day05 的全部内容，主要包括：
- Redis 基础知识学习
- Spring Data Redis 的配置和使用
- 店铺营业状态设置功能的实现
- 管理端和用户端接口的设计与开发

## 📁 文档目录

### 1. 学习指南 (learning_guide.md)
**内容：** Redis 基础概念、数据类型详解、学习路径建议

**适合：** 初次学习 Redis 的同学，了解基础概念

**核心知识点：**
- Redis 是什么，为什么使用它
- 5 种数据类型（String、Hash、List、Set、ZSet）
- 与 Java 集合的对比
- 店铺营业状态功能的业务设计

---

### 2. 代码详解 (code_walkthrough.md)
**内容：** 所有相关代码的逐行解析

**适合：** 深入理解代码实现细节

**包含内容：**
- 配置文件解析（application.yml、application-dev.yml）
- RedisConfiguration 配置类详解
- 管理端 ShopController 代码解析
- 用户端 ShopController 代码解析
- Swagger 接口分组配置
- 完整的执行流程图

---

### 3. Redis 测试指南 (redis_test_guide.md)
**内容：** Redis 各种数据类型的测试代码示例

**适合：** 动手实践，测试 Redis 操作

**包含内容：**
- 完整的测试类代码
- String、Hash、List、Set、ZSet 的操作示例
- 通用命令的使用
- 运行测试的步骤说明

---

### 4. 项目访问指南 (access_guide.md)
**内容：** 项目各个端的访问地址和常见问题解决

**适合：** 需要启动和测试项目的同学

**包含内容：**
- Swagger 文档访问地址
- 管理端前端访问地址
- 用户端小程序访问方式
- 常见问题解决方案
- 快速测试流程

---

### 5. 学习总结 (summary.md)
**内容：** 完整的学习回顾和知识点总结

**适合：** 复习和巩固所学内容

**包含内容：**
- 学习内容回顾
- 涉及的代码文件列表
- 核心知识点总结
- 完整的数据流转图
- 后续学习建议

---

### 6. 任务清单 (task.md)
**内容：** 学习任务的进度跟踪

**适合：** 检查学习完成情况

**学习进度：**
- ✅ Redis 基础知识（4项）
- ✅ 环境配置（3项）
- ✅ 店铺营业状态功能（4项）
- ⏸️ 功能验证（可选实践）

---

## 🎯 核心知识点速查

### Redis 数据类型
```
String  → 字符串，最简单的类型
Hash    → 哈希表，类似 HashMap
List    → 列表，类似 LinkedList
Set     → 集合，类似 HashSet
ZSet    → 有序集合，带分数排序
```

### 店铺营业状态存储
```
Key: SHOP_STATUS
Value: 1 (营业中) | 0 (打烊中)
```

### 接口路径
```
管理端设置状态: PUT  /admin/shop/{status}
管理端查询状态: GET  /admin/shop/status
用户端查询状态: GET  /user/shop/status
```

### 核心代码文件
```
配置类: RedisConfiguration.java
管理端: controller/admin/ShopController.java
用户端: controller/user/ShopController.java
配置文件: application.yml, application-dev.yml
```

---

## 🚀 快速访问

### Swagger 接口文档
```
http://localhost:8080/doc.html
```

### 管理端前端
```
http://localhost
```

### 测试账号
```
用户名: admin
密码: 123456
```

---

## 💡 学习心得

### 为什么用 Redis 存储营业状态？
1. ✅ 数据简单（只有一个状态值）
2. ✅ 访问频繁（每次下单都要查询）
3. ✅ 性能要求高（内存读写速度快）
4. ✅ 不需要持久化到数据库

### 管理端和用户端为什么分开？
1. ✅ 职责分离（管理端可以设置，用户端只能查询）
2. ✅ 路径区分（/admin/* 和 /user/*）
3. ✅ 权限控制（管理端需要登录验证）

---

## 📊 学习成果

- [x] 理解 Redis 的基本概念和使用场景
- [x] 掌握 Spring Data Redis 的配置方法
- [x] 学会使用 RedisTemplate 操作 Redis
- [x] 理解管理端和用户端的接口设计思路
- [x] 掌握 RESTful 接口的设计规范

---

## 🎓 下一步学习建议

1. **动手实践**
   - 启动 Redis 服务
   - 运行测试代码
   - 测试店铺营业状态功能

2. **深入理解**
   - 研究 Redis 的持久化机制
   - 了解 Redis 的应用场景
   - 学习 Redis 的高级特性

3. **继续学习**
   - 准备学习 Day06 的内容
   - 巩固已学的知识点

---

## 📸 学习截图

本文件夹中包含了学习过程中的截图和录屏：
- Swagger 文档界面截图
- 浏览器访问录屏

---

## ✨ 总结

通过 Day05 的学习，我已经掌握了 Redis 的基础知识和在 Spring Boot 项目中的使用方法，理解了如何使用 Redis 实现简单的业务功能。这为后续学习更复杂的功能打下了良好的基础。

**学习时间：** 约 2-3 小时  
**难度评级：** ⭐⭐⭐☆☆ (中等)  
**掌握程度：** ✅ 已掌握核心概念和代码实现

---

*最后更新时间：2026-01-06*
