# Day05 代码详解 - 逐步学习

## 📋 目录

1. [配置文件解析](#1-配置文件解析)
2. [Redis 配置类](#2-redis-配置类)
3. [管理端 ShopController](#3-管理端-shopcontroller)
4. [用户端 ShopController](#4-用户端-shopcontroller)
5. [Swagger 接口分组配置](#5-swagger-接口分组配置)
6. [代码执行流程](#6-代码执行流程)

---

## 1. 配置文件解析

### 📄 application.yml

**文件位置：** `sky-server/src/main/resources/application.yml`

**Redis 相关配置（第 15-19 行）：**

```yaml
redis:
  host: ${sky.redis.host}
  port: ${sky.redis.port}
  password: ${sky.redis.password}
  database: ${sky.redis.database}
```

**解释：**
- 使用 `${}` 占位符从 `application-dev.yml` 读取实际配置值
- 这是 Spring Boot 的**配置分离**机制，便于不同环境使用不同配置

---

### 📄 application-dev.yml

**文件位置：** `sky-server/src/main/resources/application-dev.yml`

**Redis 配置（第 14-18 行）：**

```yaml
redis:
  host: 192.168.8.128      # Redis 服务器地址
  port: 6379               # Redis 端口号（默认 6379）
  password:                # Redis 密码（空表示无密码）
  database: 10             # 使用 Redis 的第 10 号数据库
```

**知识点：**
- Redis 默认有 **16 个数据库**（编号 0-15）
- 不同数据库之间数据隔离，互不影响
- 使用 `database: 10` 可以避免与其他应用冲突

---

## 2. Redis 配置类

### 📄 RedisConfiguration.java

**文件位置：** `sky-server/src/main/java/com/sky/config/RedisConfiguration.java`

**完整代码：**

```java
@Configuration
@Slf4j
public class RedisConfiguration {
    @Bean
    public RedisTemplate redisTemplate(RedisConnectionFactory redisConnectionFactory) {
        log.info("开始创建redis模板对象...");
        
        RedisTemplate redisTemplate = new RedisTemplate();
        // 设置redis的连接工厂对象
        redisTemplate.setConnectionFactory(redisConnectionFactory);
        // 设置redis key的序列化器
        redisTemplate.setKeySerializer(new StringRedisSerializer());
        return redisTemplate;
    }
}
```

### 🔍 逐行解析

#### 第 10 行：`@Configuration`
- 标记这是一个**配置类**
- Spring 会在启动时自动扫描并加载这个类

#### 第 11 行：`@Slf4j`
- Lombok 注解，自动生成日志对象 `log`
- 可以直接使用 `log.info()` 打印日志

#### 第 13-14 行：`@Bean` 方法
```java
public RedisTemplate redisTemplate(RedisConnectionFactory redisConnectionFactory)
```
- `@Bean` 表示这个方法会创建一个 Spring 管理的对象
- 参数 `RedisConnectionFactory` 由 Spring Boot **自动注入**
- Spring Boot 根据 `application.yml` 的配置自动创建连接工厂

#### 第 17-19 行：创建 RedisTemplate
```java
RedisTemplate redisTemplate = new RedisTemplate();
redisTemplate.setConnectionFactory(redisConnectionFactory);
```
- 创建 `RedisTemplate` 对象
- 设置连接工厂，建立与 Redis 服务器的连接

#### 第 21 行：设置序列化器
```java
redisTemplate.setKeySerializer(new StringRedisSerializer());
```

**为什么要设置序列化器？**

默认情况下，Redis 的 key 会被序列化成这样：
```
\xAC\xED\x00\x05t\x00\x0BSHOP_STATUS
```

设置 `StringRedisSerializer` 后，key 就是正常的字符串：
```
SHOP_STATUS
```

**对比图：**

| 序列化器 | Redis 中的 Key | 说明 |
|---------|---------------|------|
| 默认（JDK） | `\xAC\xED\x00\x05t\x00\x0BSHOP_STATUS` | 不可读 |
| StringRedisSerializer | `SHOP_STATUS` | 清晰可读 ✅ |

---

## 3. 管理端 ShopController

### 📄 ShopController.java (admin)

**文件位置：** `sky-server/src/main/java/com/sky/controller/admin/ShopController.java`

**完整代码：**

```java
@RestController("adminShopController")
@RequestMapping("/admin/shop")
@Api(tags = "店铺相关接口")
@Slf4j
public class ShopController {
    
    public static final String KEY = "SHOP_STATUS";
    
    @Autowired
    private RedisTemplate redisTemplate;
    
    /**
     * 设置店铺的营业状态
     */
    @PutMapping("/{status}")
    @ApiOperation("设置店铺的营业状态")
    public Result setStatus(@PathVariable Integer status) {
        log.info("设置店铺的营业状态为：{}", status == 1 ? "营业中" : "打烊中");
        redisTemplate.opsForValue().set(KEY, status);
        return Result.success();
    }
    
    /**
     * 获取店铺的营业状态
     */
    @GetMapping("/status")
    @ApiOperation("获取店铺的营业状态")
    public Result<Integer> getStatus(){
        Integer status = (Integer) redisTemplate.opsForValue().get(KEY);
        log.info("获取到店铺的营业状态为：{}", status == 1 ? "营业中" : "打烊中");
        return Result.success(status);
    }
}
```

### 🔍 逐行解析

#### 第 12 行：`@RestController("adminShopController")`
```java
@RestController("adminShopController")
```
- `@RestController` = `@Controller` + `@ResponseBody`
- 所有方法的返回值都会自动转换为 JSON
- `"adminShopController"` 是 Bean 的名称，用于区分用户端的 ShopController

#### 第 13 行：`@RequestMapping("/admin/shop")`
- 设置类级别的请求路径前缀
- 所有方法的路径都会加上 `/admin/shop`

#### 第 18 行：常量定义
```java
public static final String KEY = "SHOP_STATUS";
```
- 定义 Redis 中存储营业状态的 key
- 使用常量避免硬编码，便于维护

#### 第 20-21 行：注入 RedisTemplate
```java
@Autowired
private RedisTemplate redisTemplate;
```
- 自动注入之前在 `RedisConfiguration` 中创建的 `RedisTemplate` 对象

---

### 🎯 方法 1：setStatus - 设置营业状态

#### 第 28 行：`@PutMapping("/{status}")`
```java
@PutMapping("/{status}")
```
- 完整路径：`PUT /admin/shop/{status}`
- `{status}` 是路径变量，可以是 0 或 1

**请求示例：**
```
PUT http://localhost:8080/admin/shop/1
```

#### 第 30 行：方法参数
```java
public Result setStatus(@PathVariable Integer status)
```
- `@PathVariable` 将路径中的 `{status}` 绑定到参数 `status`
- 例如：`/admin/shop/1` → `status = 1`

#### 第 31-32 行：核心逻辑
```java
log.info("设置店铺的营业状态为：{}", status == 1 ? "营业中" : "打烊中");
redisTemplate.opsForValue().set(KEY, status);
```

**分步解析：**

1. **打印日志**
   ```java
   log.info("设置店铺的营业状态为：{}", status == 1 ? "营业中" : "打烊中");
   ```
   - `{}` 是占位符，会被后面的参数替换
   - 三元运算符：`status == 1 ? "营业中" : "打烊中"`

2. **存储到 Redis**
   ```java
   redisTemplate.opsForValue().set(KEY, status);
   ```
   - `opsForValue()` 获取操作 **String 类型**的对象
   - `set(KEY, status)` 相当于 Redis 命令：`SET SHOP_STATUS 1`

**Redis 中的数据：**
```
Key: SHOP_STATUS
Value: 1  (营业中) 或 0 (打烊中)
```

---

### 🎯 方法 2：getStatus - 查询营业状态

#### 第 40 行：`@GetMapping("/status")`
```java
@GetMapping("/status")
```
- 完整路径：`GET /admin/shop/status`

**请求示例：**
```
GET http://localhost:8080/admin/shop/status
```

#### 第 43 行：从 Redis 获取数据
```java
Integer status = (Integer) redisTemplate.opsForValue().get(KEY);
```
- `get(KEY)` 相当于 Redis 命令：`GET SHOP_STATUS`
- 返回值是 `Object` 类型，需要强制转换为 `Integer`

#### 第 45 行：返回结果
```java
return Result.success(status);
```
- 返回统一的响应格式
- 前端会收到 JSON：`{"code": 1, "data": 1, "msg": null}`

---

## 4. 用户端 ShopController

### 📄 ShopController.java (user)

**文件位置：** `sky-server/src/main/java/com/sky/controller/user/ShopController.java`

**完整代码：**

```java
@RestController("userShopController")
@RequestMapping("/user/shop")
@Api(tags = "店铺相关接口")
@Slf4j
public class ShopController {
    
    public static final String KEY = "SHOP_STATUS";
    
    @Autowired
    private RedisTemplate redisTemplate;
    
    /**
     * 获取店铺的营业状态
     */
    @GetMapping("/status")
    @ApiOperation("获取店铺的营业状态")
    public Result<Integer> getStatus() {
        Integer status = (Integer) redisTemplate.opsForValue().get(KEY);
        log.info("获取到店铺的营业状态为：{}", status == 1 ? "营业中" : "打烊中");
        return Result.success(status);
    }
}
```

### 🔍 关键点

#### 与管理端的区别

| 项目 | 管理端 | 用户端 |
|-----|-------|-------|
| Bean 名称 | `adminShopController` | `userShopController` |
| 请求路径前缀 | `/admin/shop` | `/user/shop` |
| 功能 | 设置 + 查询 | 仅查询 |

**为什么用户端只有查询？**
- 用户只需要**查看**营业状态，不能修改
- 只有管理员才能**设置**营业状态

---

## 5. Swagger 接口分组配置

### 📄 WebMvcConfiguration.java

**文件位置：** `sky-server/src/main/java/com/sky/config/WebMvcConfiguration.java`

**关键代码（第 98-138 行）：**

```java
@Bean
public Docket docket1(){
    log.info("准备生成接口文档...");
    ApiInfo apiInfo = new ApiInfoBuilder()
            .title("苍穹外卖项目接口文档")
            .version("2.0")
            .description("苍穹外卖项目接口文档")
            .build();

    Docket docket = new Docket(DocumentationType.SWAGGER_2)
            .groupName("管理端接口")
            .apiInfo(apiInfo)
            .select()
            .apis(RequestHandlerSelectors.basePackage("com.sky.controller.admin"))
            .paths(PathSelectors.any())
            .build();

    return docket;
}

@Bean
public Docket docket2(){
    log.info("准备生成接口文档...");
    ApiInfo apiInfo = new ApiInfoBuilder()
            .title("苍穹外卖项目接口文档")
            .version("2.0")
            .description("苍穹外卖项目接口文档")
            .build();

    Docket docket = new Docket(DocumentationType.SWAGGER_2)
            .groupName("用户端接口")
            .apiInfo(apiInfo)
            .select()
            .apis(RequestHandlerSelectors.basePackage("com.sky.controller.user"))
            .paths(PathSelectors.any())
            .build();

    return docket;
}
```

### 🔍 解析

#### docket1 - 管理端接口文档
```java
.groupName("管理端接口")
.apis(RequestHandlerSelectors.basePackage("com.sky.controller.admin"))
```
- 扫描 `com.sky.controller.admin` 包下的所有接口
- 在 Swagger 文档中显示为"管理端接口"分组

#### docket2 - 用户端接口文档
```java
.groupName("用户端接口")
.apis(RequestHandlerSelectors.basePackage("com.sky.controller.user"))
```
- 扫描 `com.sky.controller.user` 包下的所有接口
- 在 Swagger 文档中显示为"用户端接口"分组

**效果：**

访问 `http://localhost:8080/doc.html` 时，可以在右上角切换分组：

```
┌─────────────────────┐
│ 管理端接口 ▼        │
├─────────────────────┤
│ 管理端接口          │
│ 用户端接口          │
└─────────────────────┘
```

---

## 6. 代码执行流程

### 🔄 设置营业状态流程

```mermaid
sequenceDiagram
    participant 前端 as 管理端前端
    participant Controller as ShopController (admin)
    participant Redis as RedisTemplate
    participant Server as Redis 服务器

    前端->>Controller: PUT /admin/shop/1
    Controller->>Controller: 打印日志
    Controller->>Redis: opsForValue().set("SHOP_STATUS", 1)
    Redis->>Server: SET SHOP_STATUS 1
    Server-->>Redis: OK
    Redis-->>Controller: 成功
    Controller-->>前端: {"code": 1, "msg": null}
```

### 🔄 查询营业状态流程（管理端）

```mermaid
sequenceDiagram
    participant 前端 as 管理端前端
    participant Controller as ShopController (admin)
    participant Redis as RedisTemplate
    participant Server as Redis 服务器

    前端->>Controller: GET /admin/shop/status
    Controller->>Redis: opsForValue().get("SHOP_STATUS")
    Redis->>Server: GET SHOP_STATUS
    Server-->>Redis: 1
    Redis-->>Controller: 1
    Controller->>Controller: 打印日志
    Controller-->>前端: {"code": 1, "data": 1}
```

### 🔄 查询营业状态流程（用户端）

```mermaid
sequenceDiagram
    participant 小程序 as 用户端小程序
    participant Controller as ShopController (user)
    participant Redis as RedisTemplate
    participant Server as Redis 服务器

    小程序->>Controller: GET /user/shop/status
    Controller->>Redis: opsForValue().get("SHOP_STATUS")
    Redis->>Server: GET SHOP_STATUS
    Server-->>Redis: 1
    Redis-->>Controller: 1
    Controller->>Controller: 打印日志
    Controller-->>小程序: {"code": 1, "data": 1}
```

---

## 📊 数据流转图

```mermaid
graph TB
    A[管理员设置状态] -->|PUT /admin/shop/1| B[管理端 Controller]
    B -->|set SHOP_STATUS 1| C[Redis]
    
    D[管理员查询状态] -->|GET /admin/shop/status| E[管理端 Controller]
    E -->|get SHOP_STATUS| C
    C -->|返回 1| E
    E -->|返回 JSON| D
    
    F[用户查询状态] -->|GET /user/shop/status| G[用户端 Controller]
    G -->|get SHOP_STATUS| C
    C -->|返回 1| G
    G -->|返回 JSON| F
```

---

## 💡 关键知识点总结

### 1. Redis 配置
- ✅ 配置文件分离（application.yml + application-dev.yml）
- ✅ RedisTemplate 的创建和序列化器设置
- ✅ Redis 数据库编号的使用

### 2. Controller 设计
- ✅ 管理端和用户端分离
- ✅ RESTful 风格的接口设计（PUT 设置，GET 查询）
- ✅ 路径变量的使用 `@PathVariable`

### 3. Redis 操作
- ✅ `opsForValue()` 操作 String 类型
- ✅ `set(key, value)` 存储数据
- ✅ `get(key)` 获取数据

### 4. Swagger 文档
- ✅ 接口分组配置
- ✅ 不同包扫描不同接口

---

## 🎯 下一步

现在你已经理解了代码，接下来可以：

1. ✅ 启动 Redis 服务
2. ✅ 启动项目
3. ✅ 访问 Swagger 文档测试接口
4. ✅ 使用前端页面测试功能

准备好测试了吗？🚀
