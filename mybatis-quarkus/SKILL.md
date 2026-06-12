---
name: mybatis-quarkus
description: Use when integrating MyBatis with Quarkus for custom SQL, stored procedures, and advanced mappings — annotation-based mappers, XML mappers, multi-datasource, CDI injection of SqlSessionFactory, and integration with PostgreSQL.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  tags: [java, quarkus, mybatis, sql, persistence, postgresql, xml-mapper]
  related_skills: [hexagonal-architecture-quarkus, hibernate-panache-postgresql, quarkus-best-practices]
---

# MyBatis + Quarkus

## Overview

MyBatis is a first-class persistence framework for custom SQL, stored procedures, and advanced mappings. The `quarkus-mybatis` extension (Quarkiverse) provides native CDI integration — `@Mapper` interfaces are auto-discovered, `SqlSessionFactory` is injectable, and XML mapper files are supported alongside annotation-based SQL.

Unlike JPA/Hibernate, MyBatis gives you full control over SQL while handling result mapping. Ideal for complex queries, legacy schemas, stored procedures, or when you prefer explicit SQL over ORM abstraction.

Reference: [Quarkiverse MyBatis Docs](https://docs.quarkiverse.io/quarkus-mybatis/dev/index.html), [GitHub: quarkiverse/quarkus-mybatis](https://github.com/quarkiverse/quarkus-mybatis).

## When to Use

- Complex SQL queries that are hard to express with JPQL/HQL.
- Legacy databases with existing stored procedures.
- Performance-critical queries where you need full control over SQL.
- Projects where the team prefers explicit SQL over ORM magic.
- Multiple datasources in one application.

Don't use for:
- Simple CRUD — Panache/JPA is less boilerplate.
- Greenfield projects with standard schemas where JPA auto-DDL is useful.

## Dependencies (Gradle)

```groovy
// build.gradle (infrastructure module)
dependencies {
    implementation 'io.quarkiverse.mybatis:quarkus-mybatis:2.4.2'  // latest stable
    implementation 'io.quarkus:quarkus-jdbc-postgresql'
}
```

## Configuration

```properties
# application.properties
quarkus.datasource.db-kind=postgresql
quarkus.datasource.jdbc.url=jdbc:postgresql://localhost:5432/wraith
quarkus.datasource.username=<from env>
quarkus.datasource.password=<from env>

# MyBatis settings
quarkus.mybatis.initial-sql=db/init.sql           # run on startup (optional)
quarkus.mybatis.xmlconfig.enable=true              # enable XML mappers
quarkus.mybatis.xmlconfig.path=mybatis-config.xml  # optional global config
quarkus.mybatis.environment=development             # MyBatis environment ID
```

### Multiple Datasources

```properties
# Named datasource (additional)
quarkus.datasource.user.db-kind=postgresql
quarkus.datasource.user.jdbc.url=jdbc:postgresql://other-host:5432/userdb
quarkus.datasource.user.username=<from env>
quarkus.datasource.user.password=<from env>

# MyBatis for named datasource
quarkus.mybatis."user".initial-sql=db/user-init.sql
```

## Patterns

### 1. Annotation-Based Mapper (inline SQL)

```java
// infrastructure/src/main/java/dev/hieplp/wraith/infrastructure/persistence/mapper/UserMapper.java
@Mapper
public interface UserMapper {

    @Select("SELECT id, username, email, display_name, avatar_url, status, created_at, updated_at FROM users WHERE id = #{id}")
    UserEntity findById(String id);

    @Select("SELECT id, username, email, display_name, avatar_url, status, created_at, updated_at FROM users WHERE username = #{username}")
    UserEntity findByUsername(String username);

    @Insert("INSERT INTO users (id, username, email, display_name, status, created_at, updated_at) VALUES (#{id}, #{username}, #{email}, #{displayName}, #{status}, #{createdAt}, #{updatedAt})")
    @Options(useGeneratedKeys = false)
    int insert(UserEntity user);

    @Update("UPDATE users SET display_name = #{displayName}, avatar_url = #{avatarUrl}, updated_at = #{updatedAt} WHERE id = #{id}")
    int updateProfile(UserEntity user);

    @Delete("DELETE FROM users WHERE id = #{id}")
    int deleteById(String id);

    @Select("SELECT id, username, email, display_name, avatar_url, status, created_at, updated_at FROM users WHERE status = #{status} ORDER BY created_at DESC")
    List<UserEntity> findByStatus(@Param("status") String status);

    @Select("""
        SELECT u.id, u.username, u.email, u.display_name, u.avatar_url, u.status, u.created_at, u.updated_at
        FROM users u
        WHERE u.status = 'ACTIVE'
          AND u.created_at > #{since}
        ORDER BY u.created_at DESC
        LIMIT #{limit} OFFSET #{offset}
    """)
    List<UserEntity> findActiveSince(
        @Param("since") Instant since,
        @Param("limit") int limit,
        @Param("offset") int offset
    );
}
```

### 2. Mapper with @Results (explicit column mapping)

```java
// infrastructure/src/main/java/dev/hieplp/wraith/infrastructure/persistence/mapper/UserMapperWithResults.java
@Mapper
public interface UserMapperWithResults {

    @Select("SELECT * FROM users WHERE id = #{id}")
    @Results(id = "userResult", value = {
        @Result(property = "id", column = "id"),
        @Result(property = "username", column = "username"),
        @Result(property = "email", column = "email"),
        @Result(property = "displayName", column = "display_name"),
        @Result(property = "avatarUrl", column = "avatar_url"),
        @Result(property = "status", column = "status"),
        @Result(property = "createdAt", column = "created_at"),
        @Result(property = "updatedAt", column = "updated_at")
    })
    UserEntity findById(String id);

    // Reuse the @Results mapping
    @Select("SELECT * FROM users WHERE status = #{status}")
    @ResultMap("userResult")
    List<UserEntity> findByStatus(@Param("status") String status);
}
```

### 3. XML Mapper (complex queries in XML files)

**File:** `src/main/resources/mappers/UserMapper.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
    "http://mybatis.org/dtd/mybatis-3-mapper.dtd">

<mapper namespace="dev.hieplp.wraith.infrastructure.persistence.mapper.UserXmlMapper">

    <resultMap id="userResult" type="dev.hieplp.wraith.infrastructure.persistence.entity.UserEntity">
        <id property="id" column="id"/>
        <result property="username" column="username"/>
        <result property="email" column="email"/>
        <result property="displayName" column="display_name"/>
        <result property="avatarUrl" column="avatar_url"/>
        <result property="status" column="status"/>
        <result property="createdAt" column="created_at"/>
        <result property="updatedAt" column="updated_at"/>
    </resultMap>

    <select id="findById" resultMap="userResult">
        SELECT * FROM users WHERE id = #{id}
    </select>

    <select id="searchUsers" resultMap="userResult">
        SELECT * FROM users
        <where>
            <if test="username != null">
                AND username ILIKE '%' || #{username} || '%'
            </if>
            <if test="email != null">
                AND email ILIKE '%' || #{email} || '%'
            </if>
            <if test="status != null">
                AND status = #{status}
            </if>
        </where>
        ORDER BY created_at DESC
        LIMIT #{limit} OFFSET #{offset}
    </select>

    <insert id="insert">
        INSERT INTO users (id, username, email, display_name, status, created_at, updated_at)
        VALUES (#{id}, #{username}, #{email}, #{displayName}, #{status}, #{createdAt}, #{updatedAt})
    </insert>

    <update id="update">
        UPDATE users
        <set>
            <if test="displayName != null">display_name = #{displayName},</if>
            <if test="avatarUrl != null">avatar_url = #{avatarUrl},</if>
            <if test="status != null">status = #{status},</if>
            updated_at = NOW()
        </set>
        WHERE id = #{id}
    </update>
</mapper>
```

**Java interface:**
```java
// infrastructure/src/main/java/dev/hieplp/wraith/infrastructure/persistence/mapper/UserXmlMapper.java
@Mapper
public interface UserXmlMapper {
    UserEntity findById(String id);
    List<UserEntity> searchUsers(
        @Param("username") String username,
        @Param("email") String email,
        @Param("status") String status,
        @Param("limit") int limit,
        @Param("offset") int offset
    );
    int insert(UserEntity user);
    int update(UserEntity user);
}
```

### 4. Adapter (implements domain output port)

```java
// infrastructure/src/main/java/dev/hieplp/wraith/infrastructure/persistence/UserMyBatisAdapter.java
@ApplicationScoped
public class UserMyBatisAdapter implements UserRepository {

    @Inject
    UserMapper userMapper;

    @Override
    @Transactional
    public Optional<User> findById(UserId id) {
        return Optional.ofNullable(userMapper.findById(id.value()))
            .map(UserMapperInstance.INSTANCE::toDomain);
    }

    @Override
    @Transactional
    public User save(User user) {
        var entity = UserMapperInstance.INSTANCE.toEntity(user);
        var existing = userMapper.findById(user.getUserId().value());
        if (existing != null) {
            userMapper.updateProfile(entity);
        } else {
            userMapper.insert(entity);
        }
        return user;
    }

    @Override
    @Transactional
    public void delete(UserId id) {
        userMapper.deleteById(id.value());
    }

    @Override
    public List<User> findAll() {
        return userMapper.findByStatus("ACTIVE").stream()
            .map(UserMapperInstance.INSTANCE::toDomain)
            .toList();
    }
}
```

### 5. SqlSessionFactory Injection (for programmatic use)

```java
// Direct access to MyBatis session for advanced scenarios
@ApplicationScoped
public class MyBatisBatchService {

    @Inject
    SqlSessionFactory sqlSessionFactory;

    public void batchInsert(List<UserEntity> users) {
        try (var session = sqlSessionFactory.openSession(ExecutorType.BATCH)) {
            var mapper = session.getMapper(UserMapper.class);
            for (var user : users) {
                mapper.insert(user);
            }
            session.commit();
        }
    }
}
```

### 6. Global MyBatis Config (optional XML)

**File:** `src/main/resources/mybatis-config.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE configuration PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
    "http://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
    <settings>
        <setting name="mapUnderscoreToCamelCase" value="true"/>
        <setting name="callSettersOnNulls" value="true"/>
        <setting name="logImpl" value="SLF4J"/>
    </settings>
    <typeAliases>
        <typeAlias type="dev.hieplp.wraith.infrastructure.persistence.entity.UserEntity" alias="User"/>
    </typeAliases>
</configuration>
```

## Hexagonal Architecture with MyBatis

```
domain/                         # No MyBatis dependency
  └── model/User.java           # Pure domain entity

application/                    # Port interfaces
  └── port/output/UserRepository.java
      interface UserRepository {
          Optional<User> findById(UserId id);
          User save(User user);
          void delete(UserId id);
          List<User> findAll();
      }

infrastructure/                 # MyBatis adapter
  ├── persistence/
  │   ├── mapper/               # @Mapper interfaces (annotation or XML-backed)
  │   │   ├── UserMapper.java
  │   │   └── UserXmlMapper.java
  │   ├── entity/               # MyBatis-mapped entities (not JPA entities)
  │   │   └── UserEntity.java
  │   └── UserMyBatisAdapter.java  # Implements UserRepository
  └── resources/
      └── mappers/
          └── UserMapper.xml    # XML mapper file
```

## MyBatis vs Panache: When to Use Which

| Criteria | MyBatis | Hibernate Panache |
|----------|---------|-------------------|
| SQL control | Full — you write every query | Auto-generated JPQL |
| Complex queries | Excellent — raw SQL, dynamic `<if>` | Difficult — JPQL can't handle everything |
| Schema auto-DDL | No — manual migrations | Yes — `quarkus.hibernate-orm.database.generation` |
| Learning curve | Low (just SQL) | Medium (JPA concepts) |
| Boilerplate | More (result mapping) | Less (auto-column mapping) |
| Stored procedures | Native support via `@Select("CALL ...")` | Requires `@NamedStoredProcedureQuery` |
| Type safety | Result maps tied to entity fields | JPA metamodel, Criteria API |

## Common Pitfalls

1. **Forgetting `@Param` on multi-parameter methods.** MyBatis requires `@Param` when a mapper method has more than one parameter. Without it, `#{param}` references fail with a binding error.
2. **XML mapper file not found.** XML mappers must be in `src/main/resources/mappers/` (or configured path). The namespace must match the fully-qualified interface name exactly.
3. **`mapUnderscoreToCamelCase` not enabled.** Without `mapUnderscoreToCamelCase=true`, `display_name` column won't auto-map to `displayName` property — requires explicit `@Results` or a `<resultMap>`.
4. **Mixing MyBatis with JPA.** Don't use both `@Entity` (JPA) and MyBatis mappers on the same class. MyBatis has its own entity POJOs — keep them separate.
5. **`@Transactional` with MyBatis.** MyBatis doesn't auto-manage transactions like Panache. Use `@Transactional` on the adapter or service layer. `SqlSession.commit()` is manual.
6. **N+1 queries with nested selects.** MyBatis `<association>` and `<collection>` with `select` attribute cause N+1 queries. Use JOIN queries in a single `<select>` with a `<resultMap>` instead.
7. **Gradle not picking up XML mappers from src/main/resources.** Ensure the resources directory is configured: `sourceSets.main.resources.srcDirs = ['src/main/resources']`. This is usually default but check if XML mappers aren't found.

## Verification Checklist

- [ ] `quarkus-mybatis` dependency added to Gradle/Maven.
- [ ] `@Mapper` interfaces auto-injected by CDI (no manual registration needed).
- [ ] `./gradlew quarkusDev` starts and mapper methods return data.
- [ ] XML mappers load from `src/main/resources/mappers/`.
- [ ] `quarkus.mybatis.xmlconfig.enable=true` if using XML mappers.
- [ ] `mapUnderscoreToCamelCase=true` in mybatis-config.xml for snake_case columns.
- [ ] MyBatis adapter implements the domain output port interface.
- [ ] `@Transactional` on all write operations.
- [ ] Multi-datasource mappers annotated with `@MapperDataSource("name")`.
