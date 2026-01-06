# Redis 测试代码示例

## 📝 测试类位置

根据讲义，测试类应该创建在：
```
sky-server/src/test/java/com/sky/test/SpringDataRedisTest.java
```

## 🧪 完整测试代码

```java
package com.sky.test;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.data.redis.core.*;

import java.util.List;
import java.util.Set;
import java.util.concurrent.TimeUnit;

@SpringBootTest
public class SpringDataRedisTest {
    
    @Autowired
    private RedisTemplate redisTemplate;

    /**
     * 测试 RedisTemplate 是否注入成功
     */
    @Test
    public void testRedisTemplate(){
        System.out.println(redisTemplate);
        
        // 获取操作各种数据类型的对象
        ValueOperations valueOperations = redisTemplate.opsForValue();  // String
        HashOperations hashOperations = redisTemplate.opsForHash();     // Hash
        ListOperations listOperations = redisTemplate.opsForList();     // List
        SetOperations setOperations = redisTemplate.opsForSet();        // Set
        ZSetOperations zSetOperations = redisTemplate.opsForZSet();     // ZSet
    }

    /**
     * 操作字符串类型的数据
     */
    @Test
    public void testString(){
        // SET name 小明
        redisTemplate.opsForValue().set("name", "小明");
        
        // GET name
        String name = (String) redisTemplate.opsForValue().get("name");
        System.out.println(name);  // 输出：小明
        
        // SETEX code 1234 3分钟  (设置带过期时间的值)
        redisTemplate.opsForValue().set("code", "1234", 3, TimeUnit.MINUTES);
        
        // SETNX lock 1  (只有 key 不存在时才设置)
        redisTemplate.opsForValue().setIfAbsent("lock", "1");
        redisTemplate.opsForValue().setIfAbsent("lock", "2");  // 不会成功，因为 lock 已存在
    }

    /**
     * 操作哈希类型的数据
     */
    @Test
    public void testHash(){
        HashOperations hashOperations = redisTemplate.opsForHash();

        // HSET 100 name tom
        hashOperations.put("100", "name", "tom");
        // HSET 100 age 20
        hashOperations.put("100", "age", "20");

        // HGET 100 name
        String name = (String) hashOperations.get("100", "name");
        System.out.println(name);  // 输出：tom

        // HKEYS 100  (获取所有字段)
        Set keys = hashOperations.keys("100");
        System.out.println(keys);  // 输出：[name, age]

        // HVALS 100  (获取所有值)
        List values = hashOperations.values("100");
        System.out.println(values);  // 输出：[tom, 20]

        // HDEL 100 age  (删除字段)
        hashOperations.delete("100", "age");
    }

    /**
     * 操作列表类型的数据
     */
    @Test
    public void testList(){
        ListOperations listOperations = redisTemplate.opsForList();

        // LPUSH mylist a b c  (从左边插入多个元素)
        listOperations.leftPushAll("mylist", "a", "b", "c");
        // LPUSH mylist d  (从左边插入单个元素)
        listOperations.leftPush("mylist", "d");

        // LRANGE mylist 0 -1  (获取所有元素)
        List mylist = listOperations.range("mylist", 0, -1);
        System.out.println(mylist);  // 输出：[d, c, b, a]

        // RPOP mylist  (从右边弹出一个元素)
        listOperations.rightPop("mylist");

        // LLEN mylist  (获取列表长度)
        Long size = listOperations.size("mylist");
        System.out.println(size);  // 输出：3
    }

    /**
     * 操作集合类型的数据
     */
    @Test
    public void testSet(){
        SetOperations setOperations = redisTemplate.opsForSet();

        // SADD set1 a b c d
        setOperations.add("set1", "a", "b", "c", "d");
        // SADD set2 a b x y
        setOperations.add("set2", "a", "b", "x", "y");

        // SMEMBERS set1  (获取所有成员)
        Set members = setOperations.members("set1");
        System.out.println(members);  // 输出：[a, b, c, d]

        // SCARD set1  (获取集合大小)
        Long size = setOperations.size("set1");
        System.out.println(size);  // 输出：4

        // SINTER set1 set2  (获取交集)
        Set intersect = setOperations.intersect("set1", "set2");
        System.out.println(intersect);  // 输出：[a, b]

        // SUNION set1 set2  (获取并集)
        Set union = setOperations.union("set1", "set2");
        System.out.println(union);  // 输出：[a, b, c, d, x, y]

        // SREM set1 a b  (删除成员)
        setOperations.remove("set1", "a", "b");
    }

    /**
     * 操作有序集合类型的数据
     */
    @Test
    public void testZset(){
        ZSetOperations zSetOperations = redisTemplate.opsForZSet();

        // ZADD zset1 10 a
        zSetOperations.add("zset1", "a", 10);
        // ZADD zset1 12 b
        zSetOperations.add("zset1", "b", 12);
        // ZADD zset1 9 c
        zSetOperations.add("zset1", "c", 9);

        // ZRANGE zset1 0 -1  (按分数升序获取所有元素)
        Set zset1 = zSetOperations.range("zset1", 0, -1);
        System.out.println(zset1);  // 输出：[c, a, b]  (按分数排序：9, 10, 12)

        // ZINCRBY zset1 c 10  (给 c 的分数加 10)
        zSetOperations.incrementScore("zset1", "c", 10);

        // ZREM zset1 a b  (删除成员)
        zSetOperations.remove("zset1", "a", "b");
    }

    /**
     * 通用命令操作
     */
    @Test
    public void testCommon(){
        // KEYS *  (查找所有 key)
        Set keys = redisTemplate.keys("*");
        System.out.println(keys);

        // EXISTS name  (检查 key 是否存在)
        Boolean hasName = redisTemplate.hasKey("name");
        Boolean hasSet1 = redisTemplate.hasKey("set1");
        System.out.println("name 存在: " + hasName);
        System.out.println("set1 存在: " + hasSet1);

        // TYPE key  (获取 key 的类型)
        for (Object key : keys) {
            DataType type = redisTemplate.type(key);
            System.out.println(key + " 的类型是: " + type.name());
        }

        // DEL mylist  (删除 key)
        redisTemplate.delete("mylist");
    }
}
```

## 🎯 测试方法说明

| 测试方法 | 测试内容 | Redis 命令 |
|---------|---------|-----------|
| `testRedisTemplate()` | 验证 RedisTemplate 注入 | - |
| `testString()` | String 类型操作 | SET, GET, SETEX, SETNX |
| `testHash()` | Hash 类型操作 | HSET, HGET, HKEYS, HVALS, HDEL |
| `testList()` | List 类型操作 | LPUSH, LRANGE, RPOP, LLEN |
| `testSet()` | Set 类型操作 | SADD, SMEMBERS, SCARD, SINTER, SUNION, SREM |
| `testZset()` | ZSet 类型操作 | ZADD, ZRANGE, ZINCRBY, ZREM |
| `testCommon()` | 通用命令 | KEYS, EXISTS, TYPE, DEL |

## 💡 运行测试的步骤

1. **确保 Redis 服务已启动**
   - Windows: 双击 `redis-server.exe`
   - 或使用命令: `redis-server.exe redis.windows.conf`

2. **在 IDEA 中运行测试**
   - 右键点击测试类
   - 选择 "Run 'SpringDataRedisTest'"
   - 或点击单个测试方法旁边的绿色运行按钮

3. **查看测试结果**
   - 控制台会输出测试结果
   - 可以使用 Redis 客户端工具查看数据

## 🔍 注意事项

1. **类型转换**
   ```java
   String name = (String) redisTemplate.opsForValue().get("name");
   ```
   - `get()` 方法返回 `Object` 类型
   - 需要强制转换为实际类型

2. **过期时间**
   ```java
   redisTemplate.opsForValue().set("code", "1234", 3, TimeUnit.MINUTES);
   ```
   - 第三个参数是时间值
   - 第四个参数是时间单位（MINUTES, SECONDS, HOURS 等）

3. **条件设置**
   ```java
   redisTemplate.opsForValue().setIfAbsent("lock", "1");
   ```
   - `setIfAbsent` 相当于 Redis 的 `SETNX` 命令
   - 只有 key 不存在时才会设置成功
   - 常用于实现分布式锁

## 🚀 下一步

完成测试后，你可以：
1. ✅ 查看 Redis 中的数据
2. ✅ 理解各种数据类型的特点
3. ✅ 开始测试店铺营业状态功能
