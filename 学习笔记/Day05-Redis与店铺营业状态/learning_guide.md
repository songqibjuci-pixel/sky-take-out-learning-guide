# Day05 学习指南 - Redis 与店铺营业状态设置

## 📖 课程概述

本节课主要学习以下内容：
1. **Redis 入门** - 了解 Redis 是什么，为什么使用它
2. **Redis 数据类型** - 掌握 5 种常用数据类型
3. **Redis 常用命令** - 学习操作 Redis 的基本命令
4. **在 Java 中操作 Redis** - 使用 Spring Data Redis
5. **店铺营业状态设置** - 实现一个完整的业务功能

---

## 第一步：理解 Redis 基础概念

### 什么是 Redis？

> **Redis** 是一个基于**内存**的 key-value 结构数据库，是互联网技术领域使用最广泛的**存储中间件**。

**核心特点：**
- ✅ 基于内存存储，读写性能极高（100000+ QPS）
- ✅ 适合存储热点数据（热门商品、资讯、新闻等）
- ✅ 支持多种数据类型
- ✅ 企业应用广泛

**为什么需要 Redis？**
- 关系型数据库（MySQL）虽然功能强大，但查询速度相对较慢
- Redis 将数据存储在内存中，访问速度极快
- Redis 是关系型数据库的**补充**，而非替代

---

## 第二步：Redis 五种数据类型

| 数据类型 | 说明 | Java 类比 |
|---------|------|----------|
| **String** | 字符串 | 普通字符串 |
| **Hash** | 哈希/散列 | HashMap |
| **List** | 列表 | LinkedList |
| **Set** | 集合 | HashSet |
| **Sorted Set (ZSet)** | 有序集合 | TreeSet |

### 数据类型特点

```
String:  key -> value
         name -> "张三"

Hash:    key -> field:value, field:value
         user:1 -> name:"张三", age:20

List:    key -> [value1, value2, value3]
         mylist -> ["a", "b", "c"]

Set:     key -> {value1, value2, value3}  (无序，不重复)
         myset -> {"a", "b", "c"}

ZSet:    key -> {score1:value1, score2:value2}  (有序，不重复)
         rank -> {100:"张三", 95:"李四"}
```

---

## 第三步：Spring Data Redis 配置

### 1. Maven 依赖（已配置）

项目中已经引入了依赖：
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

### 2. 配置文件

需要在配置文件中配置 Redis 连接信息，我们将在下一步查看具体配置。

### 3. RedisTemplate

Spring Data Redis 提供了 `RedisTemplate` 类，封装了 Redis 的各种操作：
- `opsForValue()` - 操作 String 类型
- `opsForHash()` - 操作 Hash 类型
- `opsForList()` - 操作 List 类型
- `opsForSet()` - 操作 Set 类型
- `opsForZSet()` - 操作 ZSet 类型

---

## 第四步：店铺营业状态功能设计

### 业务需求

管理员可以在后台设置店铺的营业状态：
- **营业中（1）** - 客户可以在小程序下单
- **打烊中（0）** - 客户无法在小程序下单

### 接口设计

需要实现 3 个接口：

| 接口 | 路径 | 方法 | 说明 |
|-----|------|------|------|
| 设置营业状态 | `/admin/shop/{status}` | PUT | 管理端设置状态 |
| 管理端查询状态 | `/admin/shop/status` | GET | 管理端查询状态 |
| 用户端查询状态 | `/user/shop/status` | GET | 用户端查询状态 |

### 数据存储方式

使用 **Redis 的 String 类型**存储营业状态：
```
Key: SHOP_STATUS
Value: 1 (营业中) 或 0 (打烊中)
```

**为什么用 Redis？**
- ✅ 数据简单，只有一个状态值
- ✅ 访问频繁，需要高性能
- ✅ 不需要持久化到数据库

---

## 第五步：代码实现架构

### 文件结构

```
sky-server/
├── config/
│   └── RedisConfiguration.java          # Redis 配置类
├── controller/
│   ├── admin/
│   │   └── ShopController.java          # 管理端控制器
│   └── user/
│       └── ShopController.java          # 用户端控制器
└── resources/
    └── application.yml                   # 配置文件
```

### 代码流程

```mermaid
graph LR
    A[前端请求] --> B[Controller]
    B --> C[RedisTemplate]
    C --> D[Redis 服务器]
    D --> C
    C --> B
    B --> A
```

---

## 学习路径

接下来我们将按照以下步骤学习代码：

1. ✅ **查看 Redis 配置** - 了解如何配置 Redis 连接
2. ✅ **查看 RedisConfiguration** - 理解 RedisTemplate 的创建
3. ✅ **查看管理端 ShopController** - 学习如何设置和查询状态
4. ✅ **查看用户端 ShopController** - 理解用户端查询逻辑
5. ✅ **查看 Swagger 配置** - 了解接口文档分组
6. ✅ **测试功能** - 启动项目并测试接口

---

## 💡 学习建议

1. **先理解概念** - 不要急于看代码，先理解 Redis 是什么
2. **对比学习** - 将 Redis 数据类型和 Java 集合对比理解
3. **动手实践** - 跟着教程一步步查看代码
4. **思考为什么** - 思考为什么要用 Redis，而不是数据库
5. **测试验证** - 最后通过测试加深理解

准备好了吗？让我们开始吧！🚀
