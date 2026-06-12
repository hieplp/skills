---
name: hibernate-panache-postgresql
description: Use when implementing data persistence in Quarkus with Hibernate ORM + Panache + PostgreSQL — entity mapping, active record vs repository pattern, Dev Services, Flyway migrations, and reactive access.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  tags: [java, quarkus, hibernate, panache, postgresql, jpa, flyway, persistence]
  related_skills: [hexagonal-architecture-quarkus, quarkus-test-junit, quarkus-best-practices]
---

# Hibernate Panache + PostgreSQL — Quarkus Persistence

## Overview

Quarkus integrates PostgreSQL via `quarkus-hibernate-orm-panache` and `quarkus-jdbc-postgresql`. Panache simplifies JPA by offering two patterns: **Active Record** (entity methods directly on entity classes) and **Repository** (separate repository classes). For hexagonal architecture, prefer the **Repository pattern** so domain ports stay clean.

Dev Services auto-starts a PostgreSQL container in dev mode — zero config if Docker/Podman is running. For production, point to a real database via `application.properties`.

Reference: [IBM Developer Quarkus Persistence](https://developer.ibm.com/tutorials/quarkus-basics-03/), [Quarkus Hibernate ORM Guide](https://quarkus.io/guides/hibernate-orm-panache), [Quarkus Dev Services](https://quarkus.io/guides/databases-dev-services).

## When to Use

- Setting up PostgreSQL for a Quarkus project.
- Defining JPA entities, repositories, and database migrations.
- Switching between dev (Dev Services auto-container) and production PostgreSQL.
- Adding Flyway/Liquibase for version-controlled schema management.

Don't use for:
- NoSQL databases — use MongoDB Panache extension instead.
- Projects that don't need relational persistence.

## Dependencies (Gradle)

```groovy
// build.gradle (infrastructure module)
dependencies {
    implementation 'io.quarkus:quarkus-hibernate-orm-panache'
    implementation 'io.quarkus:quarkus-jdbc-postgresql'
    implementation 'io.quarkus:quarkus-flyway'
}
```

## Configuration

### Dev Mode (Dev Services — auto PostgreSQL container)

```properties
# application.properties
quarkus.datasource.db-kind=postgresql
# Dev Services auto-starts PostgreSQL 16 when Docker/Podman is running. Zero extra config.
%dev.quarkus.datasource.devservices.enabled=true
```

### Production (external PostgreSQL)

```properties
# application.properties
quarkus.datasource.db-kind=postgresql
quarkus.datasource.username=<DB_USERNAME env var>
quarkus.datasource.password=<DB_PASSWORD env var>
quarkus.datasource.jdbc.url=jdbc:postgresql://prod-host:5432/mydb
quarkus.datasource.jdbc.max-size=20

# Flyway migrations
quarkus.flyway.migrate-at-start=true
quarkus.flyway.locations=db/migration
```

## Patterns

### 1. Infrastructure Entity (JPA — separate from domain model)

```java
// infrastructure/src/main/java/dev/hieplp/wraith/infrastructure/persistence/entity/UserEntity.java
@Entity
@Table(name = "users")
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class UserEntity extends PanacheEntityBase {
    @Id
    @Column(name = "id", length = 36)
    private String id;

    @Column(nullable = false, unique = true, length = 50)
    private String username;

    @Column(nullable = false, unique = true, length = 254)
    private String email;

    @Column(name = "display_name")
    private String displayName;

    @Column(name = "avatar_url")
    private String avatarUrl;

    @Column(nullable = false, length = 20)
    @Enumerated(EnumType.STRING)
    private UserStatus status;

    @Column(name = "created_at", nullable = false)
    private Instant createdAt;

    @Column(name = "updated_at")
    private Instant updatedAt;

    @PrePersist
    void onCreate() {
        createdAt = Instant.now();
        updatedAt = createdAt;
    }

    @PreUpdate
    void onUpdate() {
        updatedAt = Instant.now();
    }
}
```

### 2. Panache Repository (wraps PanacheRepositoryBase, implements domain output port)

```java
// infrastructure/src/main/java/dev/hieplp/wraith/infrastructure/persistence/UserRepositoryAdapter.java
@ApplicationScoped
public class UserRepositoryAdapter implements UserRepository {
    @Inject
    PanacheUserRepository panacheRepo;

    @Override
    @Transactional
    public Optional<User> findById(UserId id) {
        return Optional.ofNullable(panacheRepo.findById(id.value()))
            .map(UserMapper.INSTANCE::toDomain);
    }

    @Override
    @Transactional
    public User save(User user) {
        var entity = UserMapper.INSTANCE.toEntity(user);
        panacheRepo.persistAndFlush(entity);
        return UserMapper.INSTANCE.toDomain(entity);
    }

    @Override
    @Transactional
    public void delete(UserId id) {
        panacheRepo.deleteById(id.value());
    }

    @Override
    public List<User> findAll() {
        return panacheRepo.listAll().stream()
            .map(UserMapper.INSTANCE::toDomain)
            .toList();
    }

    public Optional<User> findByUsername(String username) {
        return panacheRepo.find("username", username)
            .firstResultOptional()
            .map(UserMapper.INSTANCE::toDomain);
    }
}
```

### 3. PanacheRepositoryBase (the actual Panache query interface)

```java
// infrastructure/src/main/java/dev/hieplp/wraith/infrastructure/persistence/PanacheUserRepository.java
@ApplicationScoped
public class PanacheUserRepository implements PanacheRepositoryBase<UserEntity, String> {
    public List<UserEntity> findActiveUsers() {
        return find("status", UserStatus.ACTIVE).list();
    }
}
```

### 4. Flyway Migration

```sql
-- infrastructure/src/main/resources/db/migration/V1__create_users.sql
CREATE TABLE IF NOT EXISTS users (
    id          VARCHAR(36)  PRIMARY KEY,
    username    VARCHAR(50)  NOT NULL UNIQUE,
    email       VARCHAR(254) NOT NULL UNIQUE,
    display_name VARCHAR(100),
    avatar_url  TEXT,
    status      VARCHAR(20)  NOT NULL DEFAULT 'ACTIVE',
    created_at  TIMESTAMP    NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMP
);

CREATE INDEX idx_users_status ON users(status);
CREATE INDEX idx_users_username ON users(username);
```

### 5. MapStruct Entity ↔ Domain Mapper

```java
// infrastructure/src/main/java/dev/hieplp/wraith/infrastructure/persistence/mapper/UserMapper.java
@Mapper
public interface UserMapper {
    UserMapper INSTANCE = Mappers.getMapper(UserMapper.class);

    @Mapping(target = "userId", expression = "java(new UserId(entity.getId()))")
    @Mapping(target = "username", expression = "java(new Username(entity.getUsername()))")
    @Mapping(target = "email", expression = "java(new Email(entity.getEmail()))")
    User toDomain(UserEntity entity);

    @Mapping(target = "id", expression = "java(user.getUserId().value())")
    @Mapping(target = "username", expression = "java(user.getUsername().value())")
    @Mapping(target = "email", expression = "java(user.getEmail().value())")
    UserEntity toEntity(User user);
}
```

## Dev Services Cheat Sheet

| What | How |
|------|-----|
| Auto-start PostgreSQL | `quarkus.datasource.devservices.enabled=true` (default in dev) |
| Custom image | `quarkus.datasource.devservices.image-name=postgres:16-alpine` |
| Fixed port | `quarkus.datasource.devservices.port=5432` |
| Init script | `quarkus.datasource.devservices.init-script-path=init.sql` |
| Disable | `quarkus.datasource.devservices.enabled=false` |
| Reuse container | `quarkus.datasource.devservices.reuse=true` (keeps container across restarts) |

## Common Pitfalls

1. **Using `@Entity` on domain models.** This couples domain to JPA. Keep separate entity classes in `infrastructure` and map with MapStruct.
2. **Auto-DDL in production.** `quarkus.hibernate-orm.database.generation=drop-and-create` destroys data. Use `none` + Flyway/Liquibase.
3. **Forgetting `@Transactional`.** Panache operations outside a transaction fail silently in some cases. Annotate repository methods or the calling service layer.
4. **N+1 queries with lazy loading.** Panache lazy-loads by default. Use `find("...").stream()` or fetch joins for collections.
5. **UUID fields typed as UUID but DB expects VARCHAR.** Pick one and be consistent. UUID PKs as `VARCHAR(36)` are more portable.
6. **Flyway migration file naming.** Must match `V<version>__<description>.sql` (double underscore). Single underscore after version = ignored.
7. **MapStruct not generating impl.** In Gradle, use `annotationProcessor` not `compileOnly` for `mapstruct-processor`.

## Verification Checklist

- [ ] `./gradlew quarkusDev` starts and Dev Services boots PostgreSQL.
- [ ] Flyway migrations run on startup without errors.
- [ ] `./gradlew build` passes (includes test compilation).
- [ ] Panache repository implements the domain output port interface.
- [ ] Entity classes are in `infrastructure`, not `domain`.
- [ ] `@Transactional` on all write operations.
- [ ] MapStruct impl class exists in `build/generated/`.
