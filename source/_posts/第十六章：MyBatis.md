---
title: MyBatis 深度解析：执行流程、动态 SQL 与插件机制
date: 2026-06-17 16:00:00
tags:
  - MyBatis
  - ORM
  - SQL
  - 面试
categories:
  - Java 进阶之路
---

> 本文是「Java 进阶之路」系列的一部分，聚焦实战与面试。以下示例兼容 **MyBatis 3.5+ / MyBatis-Plus 3.5.9+ / Spring Boot 3**。

<!-- more -->

## 16.1 ORM 思想与 MyBatis 架构

### 16.1.1 三种 ORM 方式对比

| 框架 | 类型 | 特点 |
|------|------|------|
| JDBC | 手动 | 最底层，代码繁琐，需手动管理连接、预编译与结果集映射 |
| MyBatis | 半自动 | SQL 与代码分离，灵活可控，适合复杂查询与深度 SQL 优化 |
| Hibernate / JPA | 全自动 | 面向对象操作，自动生成 SQL，标准 CRUD 开发效率高但复杂 SQL 控制力弱 |

### 16.1.2 MyBatis 核心执行流程

```text
MyBatis 执行全流程：

1. SqlSessionFactoryBuilder 解析配置（mybatis-config.xml / Spring SqlSessionFactoryBean）
   └── 构建全局唯一的 Configuration 对象与 DefaultSqlSessionFactory

2. SqlSessionFactory.openSession() 创建 SqlSession
   └── DefaultSqlSession（封装一次数据库会话，非线程安全）

3. 获取 Mapper 接口动态代理（MapperProxyFactory → MapperProxy）
   └── JDK 动态代理拦截接口方法，封装 MapperMethod 委托给 SqlSession 执行

4. Executor 执行器调度
   ├── SimpleExecutor：每次执行新建 Statement（默认）
   ├── ReuseExecutor：同会话内按 SQL 复用 Statement
   ├── BatchExecutor：攒批执行 JDBC 批处理
   └── CachingExecutor：二级缓存装饰器，先查二级缓存未命中再委托给上述执行器

5. 核心处理器链路（四大可拦截组件：Executor / StatementHandler / ParameterHandler / ResultSetHandler）
   ├── StatementHandler：创建并预编译 PreparedStatement
   ├── ParameterHandler：将 Java 参数绑定到 ? 占位符
   └── ResultSetHandler：将 JDBC ResultSet 按 ResultMap 映射为 Java 对象

6. 返回结果并关闭 SqlSession
```

### 16.1.3 核心对象生命周期与线程安全性

| 核心对象 | 推荐生命周期 | 线程安全 | 最佳实践与 Spring 整合原理 |
|----------|-------------|----------|---------------------------|
| `SqlSessionFactoryBuilder` | 方法局部作用域 | 无需共享 | 仅用于构建 `SqlSessionFactory`，创建完毕后即可丢弃 |
| `SqlSessionFactory` | 应用级单例 | **线程安全** | 整个应用生命周期内全局唯一（由 Spring 单例托管） |
| `SqlSession` | 单次请求/方法作用域 | **非线程安全** | 严禁作为静态字段或单例成员变量共享，用完必须 `close()` |
| `Mapper`（`MapperProxy`） | 绑定到 `SqlSession` | 原生非线程安全 | 在 Spring 中通过 **`SqlSessionTemplate`**（内部动态代理 + `TransactionSynchronizationManager` 的 **`ThreadLocal`**）为每个线程/事务动态分配独立 `SqlSession`，从而让单例 Mapper Bean 可安全注入 Service |

---

## 16.2 核心配置与映射文件

### 16.2.1 全局配置与 Mapper XML（含关联映射）

```xml
<!-- mybatis-config.xml -->
<configuration>
    <settings>
        <!-- 数据库下划线列名自动映射为 Java 驼峰属性 -->
        <setting name="mapUnderscoreToCamelCase" value="true"/>
        <setting name="logImpl" value="SLF4J"/>
        <!-- 二级缓存全局总开关（默认值本就是 true） -->
        <setting name="cacheEnabled" value="true"/>
    </settings>

    <typeAliases>
        <package name="com.example.entity"/>
    </typeAliases>

    <plugins>
        <plugin interceptor="com.github.pagehelper.PageInterceptor"/>
    </plugins>
</configuration>
```

```xml
<!-- UserMapper.xml -->
<mapper namespace="com.example.mapper.UserMapper">

    <!-- 基础结果映射 -->
    <resultMap id="userMap" type="com.example.entity.User">
        <id property="id" column="id"/>
        <result property="userName" column="user_name"/>
        <result property="createTime" column="create_time"/>
    </resultMap>

    <!-- 关联映射：一对一（association）与一对多（collection） -->
    <resultMap id="userDetailMap" type="com.example.entity.UserDetailVO" extends="userMap">
        <!-- 一对一关联：用户所属部门 -->
        <association property="department" javaType="com.example.entity.Department">
            <id property="id" column="dept_id"/>
            <result property="deptName" column="dept_name"/>
        </association>
        <!-- 一对多关联：用户拥有的角色列表（使用嵌套结果映射避免 N+1 查询） -->
        <collection property="roles" ofType="com.example.entity.Role">
            <id property="id" column="role_id"/>
            <result property="roleName" column="role_name"/>
        </collection>
    </resultMap>

    <select id="findById" resultMap="userMap">
        SELECT id, user_name, create_time FROM user WHERE id = #{id}
    </select>

    <select id="findDetailById" resultMap="userDetailMap">
        SELECT u.id, u.user_name, u.create_time,
               d.id AS dept_id, d.dept_name,
               r.id AS role_id, r.role_name
        FROM user u
        LEFT JOIN department d ON u.dept_id = d.id
        LEFT JOIN user_role ur ON u.id = ur.user_id
        LEFT JOIN role r ON ur.role_id = r.id
        WHERE u.id = #{id}
    </select>
</mapper>
```

### 16.2.2 `#{}` 与 `${}` 的区别及防 SQL 注入白名单

- **`#{}`**：底层生成 `PreparedStatement` 的 `?` 占位符，参数经预编译转义，**彻底防止 SQL 注入**（99% 场景必须用 `#{}`）。
- **`${}`**：直接做字符串拼接，**存在严重 SQL 注入风险**，仅在动态表名、动态 `ORDER BY` 排序列等 JDBC 不允许使用 `?` 占位符的场景下使用，且**必须在 Java 层实施严格白名单校验**：

```java
import java.util.Set;

public class UserQueryValidator {
    private static final Set<String> ALLOWED_SORT_COLUMNS = Set.of("id", "age", "create_time");
    private static final Set<String> ALLOWED_SORT_DIRECTIONS = Set.of("ASC", "DESC");

    public static String validateSortColumn(String column) {
        if (column == null || !ALLOWED_SORT_COLUMNS.contains(column)) {
            throw new IllegalArgumentException("非法排序字段: " + column);
        }
        return column;
    }

    public static String validateSortDirection(String direction) {
        String upper = direction == null ? "DESC" : direction.toUpperCase();
        if (!ALLOWED_SORT_DIRECTIONS.contains(upper)) {
            throw new IllegalArgumentException("非法排序方向: " + direction);
        }
        return upper;
    }
}
```

---

## 16.3 动态 SQL 与常用标签

```xml
<mapper namespace="com.example.mapper.UserDynamicMapper">

    <!-- 1. sql / include：抽离可复用字段列表，避免 SELECT * -->
    <sql id="baseColumns">
        id, user_name, age, status, create_time
    </sql>

    <!-- 2. if + bind：条件判断与跨数据库安全 LIKE 拼接 -->
    <select id="findUsersWithIf" resultType="com.example.entity.User">
        SELECT <include refid="baseColumns"/>
        FROM user
        <where>
            <if test="name != null and name != ''">
                <bind name="namePattern" value="'%' + name + '%'"/>
                AND user_name LIKE #{namePattern}
            </if>
            <!-- 避坑：数值类型只判 != null，切勿写 status != ''！
                 OGNL 中 0 != '' 会把 '' 转为 0，导致 status=0 时条件误判为 false -->
            <if test="status != null">
                AND status = #{status}
            </if>
        </where>
    </select>

    <!-- 3. choose / when / otherwise：多分支单选（类似 switch） -->
    <select id="findUsersWithChoose" resultType="com.example.entity.User">
        SELECT <include refid="baseColumns"/>
        FROM user
        <where>
            <choose>
                <when test="name != null and name != ''">
                    AND user_name = #{name}
                </when>
                <when test="age != null">
                    AND age = #{age}
                </when>
                <otherwise>
                    AND status = 1
                </otherwise>
            </choose>
        </where>
    </select>

    <!-- 4. foreach：批量 IN 查询（务必加空集合保护；单 List 参数在 Mapper 接口必须加 @Param("ids")） -->
    <select id="findByIds" resultType="com.example.entity.User">
        SELECT <include refid="baseColumns"/>
        FROM user
        <where>
            <choose>
                <when test="ids != null and ids.size() > 0">
                    id IN
                    <foreach collection="ids" item="id" open="(" separator="," close=")">
                        #{id}
                    </foreach>
                </when>
                <otherwise>
                    1 = 0
                </otherwise>
            </choose>
        </where>
    </select>

    <!-- 5. set：动态更新（自动去除末尾逗号；业务层须保证至少一个字段非空，或保留 update_time = NOW() 防止生成非法 SQL） -->
    <update id="updateUserSelective">
        UPDATE user
        <set>
            <if test="userName != null and userName != ''">user_name = #{userName},</if>
            <if test="age != null">age = #{age},</if>
            update_time = NOW()
        </set>
        WHERE id = #{id}
    </update>

    <!-- 6. trim：灵活自定义前缀/后缀裁剪（where 与 set 底层均基于 trim 实现） -->
    <update id="updateUserWithTrim">
        UPDATE user
        <trim prefix="SET" suffixOverrides=",">
            <if test="userName != null">user_name = #{userName},</if>
            <if test="age != null">age = #{age},</if>
        </trim>
        WHERE id = #{id}
    </update>
</mapper>
```

> **高频动态 SQL 避坑总结：**
> 1. **`<foreach>` 空集合保护**：若 `ids` 为空且不做判断，会拼出 `WHERE id IN ()` 直接触发 SQL 语法错误；此外，若 Mapper 方法仅有一个 `List` 参数且未标注 `@Param("ids")`，MyBatis 默认集合键名是 `list`/`collection` 而非 `ids`，因此**始终建议显式标注 `@Param`**。
> 2. **`<set>` 全空保护**：如果 `<set>` 内所有 `<if>` 都不成立，会拼出 `UPDATE user WHERE id = ?` 报错，务必在 Service 层校验或保底更新 `update_time = NOW()`。
> 3. **OGNL 数值判 `!= ''` 陷阱**：对于 `Integer`/`Long` 类型，传入 `0` 时 OGNL 表达式 `status != ''` 结果为 **`false`**，导致 `0` 值查询条件被悄悄丢弃！数值型参数只写 `!= null`。

---

## 16.4 缓存机制（一级缓存、二级缓存）

### 16.4.1 一级缓存（`SqlSession` 级别）

一级缓存由 `BaseExecutor` 内部的 `PerpetualCache`（底层 `HashMap`）实现，**默认开启**，作用范围为同一个 `SqlSession`。

```java
// 原生 MyBatis 同一个 SqlSession 内重复查询命中一级缓存
try (SqlSession session = sqlSessionFactory.openSession()) {
    UserMapper mapper = session.getMapper(UserMapper.class);
    User user1 = mapper.findById(1L); // 查数据库，写入一级缓存
    User user2 = mapper.findById(1L); // 命中一级缓存，直接返回同一引用（user1 == user2 为 true）
}
```

**一级缓存清空 / 失效条件：**
1. 当前 `SqlSession` 执行了任意 `insert` / `update` / `delete` 操作；
2. 调用了 `session.commit()` 或 `session.rollback()`；
3. 调用了 `session.clearCache()` 或 `session.close()`；
4. 查询标签显式配置了 `<select flushCache="true">`；
5. 跨不同的 `SqlSession`（包括外部其他会话/服务修改了数据库）。

> **生产重点警示：**
> - **Spring + MyBatis 无 `@Transactional` 时一级缓存直接失效**：Spring 下通过 `SqlSessionTemplate` 执行 SQL，若当前方法未开启事务，每次调用 Mapper 都会新建并立刻关闭 `SqlSession`，因此两次相同查询不会命中一级缓存；只有在同一个 `@Transactional` 事务内复用同一 `SqlSession` 时才会生效。
> - **跨会话脏读问题**：在长事务或并发多会话下，会话 A 缓存了旧数据，会话 B 修改提交后，会话 A 再次查询仍读到旧值。如希望彻底禁用会话级一级缓存，可在配置中设置 `<setting name="localCacheScope" value="STATEMENT"/>`（每条语句执行完毕即清空）。

### 16.4.2 二级缓存（Mapper / `namespace` 级别）

MyBatis 全局配置 `<setting name="cacheEnabled" value="true"/>` **默认即为 `true`**，在单个 Mapper XML 中声明 `<cache/>`（或接口加 `@CacheNamespace`）即可开启该 namespace 的二级缓存。

```xml
<!--
  开启当前 namespace 二级缓存（注意：XML 规范严禁在标签属性内部写注释）：
  - eviction: 淘汰策略（LRU / FIFO / SOFT / WEAK）
  - flushInterval: 自动刷新间隔（毫秒）
  - size: 最多缓存对象数量
  - readOnly: false（默认）返回反序列化深拷贝，安全但实体类必须实现 java.io.Serializable；
              true 返回同一引用，性能高但调用方修改字段会污染缓存
-->
<cache eviction="LRU" flushInterval="60000" size="1024" readOnly="false"/>
```

```java
// 二级缓存跨 SqlSession 共享（前提：前一个 session 必须 commit() 或 close() 才会刷入二级缓存）
try (SqlSession session1 = sqlSessionFactory.openSession()) {
    UserMapper mapper1 = session1.getMapper(UserMapper.class);
    mapper1.findById(1L); // 查库，暂存于 TransactionalCache
    session1.commit();    // 提交或关闭时才真正刷入二级缓存
}

try (SqlSession session2 = sqlSessionFactory.openSession()) {
    UserMapper mapper2 = session2.getMapper(UserMapper.class);
    mapper2.findById(1L); // 命中二级缓存，不再访问数据库
}
```

> **为什么生产环境（哪怕单机）也通常不建议开启 MyBatis 二级缓存？**
> 1. **单机多表 JOIN 脏读**：二级缓存按 `namespace`（单个 Mapper）隔离。如果 `OrderMapper` 中有一条 JOIN `user` 表的查询结果进入了 `OrderMapper` 的二级缓存，之后业务通过 `UserMapper` 更新了用户名，MyBatis 只会清空 `UserMapper` 的缓存，而**不会清空 `OrderMapper` 的缓存**，导致单机环境下也会读到脏数据！
> 2. **分布式节点数据不一致**：默认缓存存储在各应用 JVM 本地内存中，多实例部署下修改节点无法通知其他节点失效。
> 因此生产环境应使用 **Redis** 等集中式缓存，并配合明确的缓存更新/删除策略。

---

## 16.5 插件机制（Interceptor）与 PageHelper

### 16.5.1 自定义插件与多插件代理嵌套解包

MyBatis 插件基于 JDK 动态代理（`Plugin.wrap()`），可拦截四大核心对象（`Executor`、`StatementHandler`、`ParameterHandler`、`ResultSetHandler`）的方法。

当系统中注册了多个插件（如 PageHelper + 数据权限插件 + SQL 监控插件）时，`invocation.getTarget()` 往往是**多层嵌套的代理对象**，在通过 `MetaObject` 修改底层属性前，必须循环解包获取到真实目标对象：

```java
import java.lang.reflect.Proxy;
import java.sql.Connection;
import lombok.extern.slf4j.Slf4j;
import org.apache.ibatis.executor.statement.StatementHandler;
import org.apache.ibatis.mapping.BoundSql;
import org.apache.ibatis.plugin.Interceptor;
import org.apache.ibatis.plugin.Intercepts;
import org.apache.ibatis.plugin.Invocation;
import org.apache.ibatis.plugin.Plugin;
import org.apache.ibatis.plugin.Signature;
import org.apache.ibatis.reflection.MetaObject;
import org.apache.ibatis.reflection.SystemMetaObject;

@Slf4j
@Intercepts({
    @Signature(
        type = StatementHandler.class,
        method = "prepare",
        args = {Connection.class, Integer.class}
    )
})
public class SqlInterceptor implements Interceptor {

    @Override
    public Object intercept(Invocation invocation) throws Throwable {
        // 多插件代理嵌套时，先循环解包得到真实 StatementHandler
        Object realTarget = unwrapTarget(invocation.getTarget());
        MetaObject metaObject = SystemMetaObject.forObject(realTarget);
        BoundSql boundSql = (BoundSql) metaObject.getValue("delegate.boundSql");
        log.info("即将执行 SQL: {}", boundSql.getSql());

        // 如需改写 SQL，可直接：metaObject.setValue("delegate.boundSql.sql", newSql);
        return invocation.proceed();
    }

    /** 循环剥离多层 JDK 动态代理，防止多插件共存时 MetaObject 找不到真实字段 */
    private Object unwrapTarget(Object target) {
        Object current = target;
        while (Proxy.isProxyClass(current.getClass())) {
            MetaObject meta = SystemMetaObject.forObject(current);
            current = meta.getValue("h.target");
        }
        return current;
    }

    @Override
    public Object plugin(Object target) {
        return Plugin.wrap(target, this);
    }
}
```

### 16.5.2 PageHelper 原理与 `ThreadLocal` 污染避坑指南

**核心原理**：PageHelper 实现了 MyBatis 的 `Interceptor`，拦截 `Executor.query()` 方法：
1. `PageHelper.startPage(pageNum, pageSize)` 将分页参数存入当前线程的 `ThreadLocal`（`LOCAL_PAGE`）；
2. 执行查询时，PageInterceptor 读取 `ThreadLocal` 参数，默认先借助 JSqlParser 将原 SQL 改写为 `SELECT count(0) FROM (...)`（自动移除不必要的顶层 `ORDER BY` 以提升统计性能）查询总记录数；
3. 再根据数据库方言改写分页 SQL（MySQL 拼接 `LIMIT ?, ?`，Oracle 使用 `ROWNUM`）执行分页查询，将结果封装为 `Page`（`ArrayList` 子类）并自动清除 `ThreadLocal`。

**`ThreadLocal` 污染致命坑与避坑规范：**
如果在 `PageHelper.startPage()` 之后因业务校验提前 `return`、抛出异常，或在目标查询之前穿插了其他查询语句，会导致 `ThreadLocal` 中的分页参数**未被消费或被错误的 SQL 消费**；一旦 Tomcat 工作线程归还线程池，残留的分页参数会污染下一个毫不相干的 HTTP 请求，导致其 SQL 莫名被拼上 `LIMIT`！

```java
// 推荐写法 1（最安全）：使用 Lambda 风格，PageHelper 内部自动在 finally 中执行 clearPage()
PageInfo<User> pageInfo = PageHelper.startPage(1, 10)
        .doSelectPageInfo(() -> userMapper.findAll());

// 推荐写法 2：startPage 必须紧贴目标查询上一行，且若逻辑复杂需 finally 兜底清理
PageHelper.startPage(1, 10); // 如瀑布流无需查总数，可传第三个参数 false 跳过 COUNT(*) 提升性能
try {
    List<User> users = userMapper.findAll();
    PageInfo<User> info = new PageInfo<>(users);
} finally {
    PageHelper.clearPage();
}
```

---

## 16.6 MyBatis-Plus 快速开发

### 16.6.1 依赖说明（MyBatis-Plus 3.5.9+ 拆分变更）

从 **MyBatis-Plus 3.5.9** 起，官方将分页插件等依赖 JSqlParser 的组件拆分为独立模块 `mybatis-plus-jsqlparser`。在 Spring Boot 3 项目中使用 `PaginationInnerInterceptor` 时，必须显式引入该依赖，否则启动或执行分页时会报 `NoClassDefFoundError`：

```xml
<!-- Spring Boot 3 专用 Starter -->
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-spring-boot3-starter</artifactId>
    <version>3.5.10.1</version>
</dependency>
<!-- MyBatis-Plus 3.5.9+ 使用分页/防全表更新等插件必须额外引入 -->
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-jsqlparser</artifactId>
    <version>3.5.10.1</version>
</dependency>
```

### 16.6.2 核心插件、自动填充、逻辑删除与乐观锁

```java
import com.baomidou.mybatisplus.annotation.DbType;
import com.baomidou.mybatisplus.annotation.FieldFill;
import com.baomidou.mybatisplus.annotation.IdType;
import com.baomidou.mybatisplus.annotation.TableField;
import com.baomidou.mybatisplus.annotation.TableId;
import com.baomidou.mybatisplus.annotation.TableLogic;
import com.baomidou.mybatisplus.annotation.TableName;
import com.baomidou.mybatisplus.annotation.Version;
import com.baomidou.mybatisplus.core.conditions.query.LambdaQueryWrapper;
import com.baomidou.mybatisplus.core.handlers.MetaObjectHandler;
import com.baomidou.mybatisplus.core.mapper.BaseMapper;
import com.baomidou.mybatisplus.extension.plugins.MybatisPlusInterceptor;
import com.baomidou.mybatisplus.extension.plugins.inner.OptimisticLockerInnerInterceptor;
import com.baomidou.mybatisplus.extension.plugins.inner.PaginationInnerInterceptor;
import com.baomidou.mybatisplus.extension.plugins.pagination.Page;
import java.time.LocalDateTime;
import java.util.List;
import lombok.Data;
import org.apache.ibatis.reflection.MetaObject;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.stereotype.Component;
import org.springframework.stereotype.Service;

// 1. 注册分页插件与乐观锁插件
@Configuration
public class MybatisPlusConfig {
    @Bean
    public MybatisPlusInterceptor mybatisPlusInterceptor() {
        MybatisPlusInterceptor interceptor = new MybatisPlusInterceptor();
        interceptor.addInnerInterceptor(new OptimisticLockerInnerInterceptor()); // 支持 @Version 乐观锁
        interceptor.addInnerInterceptor(new PaginationInnerInterceptor(DbType.MYSQL)); // 支持分页
        return interceptor;
    }
}

// 2. 实现 MetaObjectHandler（必须注册为 Spring Bean，@TableField(fill) 才会真正生效！）
@Component
public class MyMetaObjectHandler implements MetaObjectHandler {
    @Override
    public void insertFill(MetaObject metaObject) {
        LocalDateTime now = LocalDateTime.now();
        this.strictInsertFill(metaObject, "createTime", LocalDateTime.class, now);
        this.strictInsertFill(metaObject, "updateTime", LocalDateTime.class, now);
    }

    @Override
    public void updateFill(MetaObject metaObject) {
        this.strictUpdateFill(metaObject, "updateTime", LocalDateTime.class, LocalDateTime.now());
    }
}

// 3. 实体类：自动填充 + 逻辑删除 + 乐观锁
@Data
@TableName("user")
public class User {
    @TableId(type = IdType.AUTO)
    private Long id;

    private String userName;
    private Integer age;

    @TableField(fill = FieldFill.INSERT)
    private LocalDateTime createTime;

    @TableField(fill = FieldFill.INSERT_UPDATE)
    private LocalDateTime updateTime;

    /** 逻辑删除字段（0=未删除，1=已删除）：deleteById 自动改为 UPDATE user SET deleted = 1 ... */
    @TableLogic(value = "0", delval = "1")
    private Integer deleted;

    /** 乐观锁版本号：updateById 自动附加 WHERE version = oldVersion 并将 version + 1 */
    @Version
    private Integer version;
}

// 4. Mapper 继承 BaseMapper，零 SQL 获得常用 CRUD
public interface UserMapper extends BaseMapper<User> {
}

// 5. 业务层使用示例（LambdaQueryWrapper + 分页 + 乐观锁更新）
@Service
public class UserMpService {
    private final UserMapper userMapper;

    public UserMpService(UserMapper userMapper) {
        this.userMapper = userMapper;
    }

    public Page<User> pageActiveUsers(String keyword, int pageNum, int pageSize) {
        LambdaQueryWrapper<User> queryWrapper = new LambdaQueryWrapper<User>()
                .ge(User::getAge, 18)
                .like(keyword != null && !keyword.isBlank(), User::getUserName, keyword)
                .orderByDesc(User::getCreateTime);

        Page<User> page = new Page<>(pageNum, pageSize);
        return userMapper.selectPage(page, queryWrapper);
    }

    public boolean updateAgeWithOptimisticLock(Long userId, int newAge) {
        User user = userMapper.selectById(userId); // 先查出当前 version
        if (user == null) {
            return false;
        }
        user.setAge(newAge);
        // 生成：UPDATE user SET age=?, update_time=?, version=version+1 WHERE id=? AND version=? AND deleted=0
        return userMapper.updateById(user) > 0;
    }

    public List<User> findTopUsers() {
        return userMapper.selectList(new LambdaQueryWrapper<User>()
                .eq(User::getAge, 25)
                .like(User::getUserName, "张"));
    }
}
```

---

## 面试精选

### 1. MyBatis 的执行流程与核心对象线程安全性？

`SqlSessionFactoryBuilder` 解析配置构建全局单例且线程安全的 `SqlSessionFactory` → 调用 `openSession()` 获取非线程安全的 `SqlSession` → 通过 `MapperProxy` 动态代理触发 `Executor` → 经 `StatementHandler`、`ParameterHandler` 执行预编译 SQL → `ResultSetHandler` 映射结果集返回。在 Spring 整合中，`SqlSessionTemplate` 通过动态代理配合 `ThreadLocal` 保证每个线程/事务使用独立 `SqlSession`，实现线程安全。

### 2. `#{}` 和 `${}` 的区别？

`#{}` 是预编译参数，底层转为 `PreparedStatement` 的 `?` 占位符并自动处理类型与转义，可彻底防 SQL 注入；`${}` 是字符串直接拼接，存在 SQL 注入风险，仅用于动态表名、动态排序字段等无法使用占位符的场景，且必须在代码层通过严格白名单校验。

### 3. MyBatis 的一级缓存和二级缓存？为什么生产常关闭二级缓存？

一级缓存是 `SqlSession` 级别，默认开启；执行增删改、`commit()`、`rollback()`、`clearCache()`、配置 `flushCache="true"` 或关闭会话都会清空；在 Spring 整合下若**未开启 `@Transactional`**，每次查询都会新建并关闭 `SqlSession`，一级缓存直接失效，高并发下如需防止跨会话脏读可设 `localCacheScope=STATEMENT`。
二级缓存是 `namespace` 级别，全局 `cacheEnabled` 默认就是 `true`，在 Mapper 中加 `<cache/>` 即可开启；`readOnly="false"` 时实体类需实现 `Serializable`，且仅在 `commit()`/`close()` 后刷入缓存。生产通常关闭二级缓存，原因不仅是分布式多节点无法同步，更因为在**单机环境下多表 JOIN 查询因按 `namespace` 隔离也会引发脏读**，推荐使用 Redis 等外部缓存替代。

### 4. MyBatis 插件原理与 PageHelper 的 `ThreadLocal` 坑？

MyBatis 插件通过 JDK 动态代理包装四大核心对象（`Executor`、`StatementHandler`、`ParameterHandler`、`ResultSetHandler`），多插件嵌套时修改内部属性需循环解包至真实 target。PageHelper 拦截 `Executor.query()`，将分页参数存入 `ThreadLocal`，先改写执行 `COUNT(*)` 统计总数，再按方言拼接 `LIMIT` 执行分页查询。使用 PageHelper 时 `startPage()` 必须紧贴目标查询语句，或直接使用 `startPage(...).doSelectPageInfo(() -> ...)` / `try-finally` 调用 `PageHelper.clearPage()`，避免异常或提前返回导致 `ThreadLocal` 残留并污染线程池中的后续请求。

### 5. MyBatis 和 JPA 的区别？

MyBatis 是半自动 ORM，SQL 显式编写在 XML 或注解中，灵活性强、易于针对复杂多表查询与慢 SQL 调优；JPA（Hibernate）是全自动 ORM，面向对象建模自动生成 SQL，标准 CRUD 开发效率高，但在复杂联表与极致 SQL 优化上不如 MyBatis 直观可控。

### 6. MyBatis-Plus 提供了哪些核心增强能力？

MyBatis-Plus 在不改变 MyBatis 原生能力的前提下，提供 `BaseMapper` 通用 CRUD、`QueryWrapper`/`LambdaQueryWrapper` 类型安全条件构造器、分页插件（`PaginationInnerInterceptor`，3.5.9+ 需独立引入 `mybatis-plus-jsqlparser`）、字段自动填充（`@TableField(fill)` 配合 `MetaObjectHandler`）、逻辑删除（`@TableLogic`）、乐观锁（`@Version` + `OptimisticLockerInnerInterceptor`）及代码生成器等。

---

**系列导航**：📖 返回总纲：{% post_link 'Java开发工程师学习进阶大纲' 'Java 进阶学习大纲' %} ｜ ⬅️ 上一篇：{% post_link '第十五章：SpringMVC' %} ｜ ➡️ 下一篇：{% post_link '第十七章：微服务理论' %}
