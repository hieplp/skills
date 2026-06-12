---
name: hexagonal-architecture-quarkus
description: Use when building or refactoring Quarkus microservices with hexagonal (ports & adapters) architecture — module structure, dependency inversion, MapStruct mapping, Lombok, and CDI dependency injection.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  tags: [java, quarkus, hexagonal-architecture, ddd, ports-adapters, mapstruct, lombok, cdi]
  related_skills: [hibernate-panache-postgresql, quarkus-test-junit, redis-integration, quarkus-best-practices]
---

# Hexagonal Architecture with Quarkus

## Overview

Hexagonal Architecture (Ports & Adapters) decouples business logic from infrastructure concerns — databases, HTTP, messaging, caches. Combined with Quarkus CDI, MapStruct, and Lombok, it produces testable, framework-independent domain code where the **domain module has zero Quarkus imports**.

The project follows a 4-module Maven/Gradle multi-module layout:
- **`domain`** — pure Java entities, value objects, domain services, ports (interfaces). No framework dependencies.
- **`application`** — use cases (orchestration), input/output port interfaces, DTOs. Depends only on `domain`.
- **`infrastructure`** — adapters: REST controllers, Panache repositories, Redis clients, JWT filters. Depends on `domain` + `application`.
- **`bootloader`** (or `bootstrap`) — Quarkus application class, CDI config, wiring. The only module with `quarkus-core`.

Dependency direction: `bootloader → infrastructure → application → domain`. Domain never depends outward.

Reference: [HappyCoders.eu Hexagonal Architecture Tutorial](https://www.happycoders.eu/software-craftsmanship/hexagonal-architecture-quarkus/), [fredofm/quarkus-hexagonal](https://github.com/fredofm/quarkus-hexagonal), [Book: Designing Hexagonal Architecture with Java](https://books.sixpidevs.com/download/1407/pdf/1407.pdf) (Chapters 10-13).

## When to Use

- Starting a new Quarkus microservice and want clean separation of concerns.
- Refactoring a monolith into ports & adapters.
- You need framework-independent domain logic that's easy to unit-test.
- Multiple output adapters (PostgreSQL + Redis + external APIs) and you want them swappable.

Don't use for:
- Trivial CRUD with no business logic — overengineering.
- Rapid prototypes where framework coupling is acceptable.

## Module Structure

```
wraith/
├── bootloader/              # Quarkus entry point, CDI wiring
│   └── src/main/java/dev/hieplp/wraith/
│       └── WraithApplication.java    # @QuarkusMain
├── infrastructure/          # Adapters (REST, DB, Redis, Security)
│   └── src/main/java/dev/hieplp/wraith/
│       ├── rest/            # JAX-RS controllers
│       │   ├── UserResource.java
│       │   └── dto/
│       ├── persistence/     # Panache repositories, entities
│       │   ├── UserRepository.java
│       │   └── entity/
│       │       └── UserEntity.java
│       ├── redis/           # Redis cache adapter
│       │   └── RedisCacheAdapter.java
│       └── security/        # JWT filter, auth adapter
├── application/             # Use cases + port interfaces
│   └── src/main/java/dev/hieplp/wraith/
│       ├── port/
│       │   ├── input/       # Inbound port interfaces
│       │   │   └── UserUseCase.java
│       │   └── output/      # Outbound port interfaces
│       │       ├── UserRepository.java
│       │       └── CachePort.java
│       └── service/         # Use case implementations
│           └── UserService.java
└── domain/                  # Pure business logic
    └── src/main/java/dev/hieplp/wraith/
        ├── model/           # Domain entities
        │   ├── User.java
        │   └── AuditableModel.java
        ├── vo/              # Value objects
        │   ├── UserId.java
        │   ├── Username.java
        │   └── Email.java
        ├── service/         # Domain services
        └── exception/       # Domain exceptions
            ├── DomainValidationException.java
            ├── InvalidUsernameException.java
            └── InvalidEmailException.java
```

## Patterns

### 1. Domain Entity (pure Java, no annotations)

```java
// domain/src/main/java/dev/hieplp/wraith/domain/model/User.java
@Getter
@SuperBuilder
@EqualsAndHashCode(callSuper = true)
public class User extends AuditableModel {
    private UserId userId;         // typed ID
    private Username username;     // validated VO
    private Email email;           // validated VO
    private String displayName;
    private String avatarUrl;
    private UserStatus status;
}
```

### 2. Value Objects as Java Records

```java
// domain/src/main/java/dev/hieplp/wraith/domain/vo/Email.java
public record Email(String value) {
    public Email {
        if (value == null || value.isBlank()) throw new InvalidEmailException("Email must not be blank");
        value = value.trim().toLowerCase();
        if (!value.matches("^[\\w.+-]+@[\\w.-]+\\.[a-zA-Z]{2,}$")) throw new InvalidEmailException("Invalid email: " + value);
        if (value.length() > 254) throw new InvalidEmailException("Email too long");
    }
}
```

### 3. Output Port (interface in `application`)

```java
// application/src/main/java/dev/hieplp/wraith/application/port/output/UserRepository.java
public interface UserRepository {
    Optional<User> findById(UserId id);
    User save(User user);
    void delete(UserId id);
    List<User> findAll();
}
```

### 4. Input Port + Use Case (in `application`)

```java
// application/src/main/java/dev/hieplp/wraith/application/port/input/UserUseCase.java
public interface UserUseCase {
    UserDTO createUser(CreateUserCommand cmd);
    UserDTO getUser(String userId);
}

// application/src/main/java/dev/hieplp/wraith/application/service/UserService.java
@ApplicationScoped
public class UserService implements UserUseCase {
    private final UserRepository userRepository;

    @Inject
    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    @Override
    public UserDTO createUser(CreateUserCommand cmd) {
        var user = User.builder()
            .username(new Username(cmd.username()))
            .email(new Email(cmd.email()))
            .build();
        return UserMapper.INSTANCE.toDTO(userRepository.save(user));
    }
}
```

### 5. MapStruct Mapper (between layers)

```java
// infrastructure/src/main/java/dev/hieplp/wraith/infrastructure/persistence/mapper/UserMapper.java
@Mapper
public interface UserMapper {
    UserMapper INSTANCE = Mappers.getMapper(UserMapper.class);

    User toDomain(UserEntity entity);
    UserEntity toEntity(User domain);
    UserDTO toDTO(User domain);
}
```

### 6. Infrastructure Adapter (implements output port)

```java
// infrastructure/src/main/java/dev/hieplp/wraith/infrastructure/persistence/UserRepositoryAdapter.java
@ApplicationScoped
public class UserRepositoryAdapter implements UserRepository {
    @Inject
    PanacheUserRepository panacheRepo;

    @Override
    public Optional<User> findById(UserId id) {
        return panacheRepo.findByIdOptional(id.value())
            .map(UserMapper.INSTANCE::toDomain);
    }

    @Override
    public User save(User user) {
        var entity = UserMapper.INSTANCE.toEntity(user);
        panacheRepo.persistAndFlush(entity);
        return UserMapper.INSTANCE.toDomain(entity);
    }
}
```

### 7. REST Controller (input adapter)

```java
// infrastructure/src/main/java/dev/hieplp/wraith/infrastructure/rest/UserResource.java
@Path("/api/users")
@Produces(MediaType.APPLICATION_JSON)
@Consumes(MediaType.APPLICATION_JSON)
@ApplicationScoped
public class UserResource {
    private final UserUseCase userUseCase;

    @Inject
    public UserResource(UserUseCase userUseCase) {
        this.userUseCase = userUseCase;
    }

    @POST
    public Response create(CreateUserRequest request) {
        var cmd = new CreateUserCommand(request.username(), request.email(), request.password());
        var dto = userUseCase.createUser(cmd);
        return Response.status(Response.Status.CREATED).entity(dto).build();
    }
}
```

## Key Rules

1. **Domain module has ZERO external dependencies** — no `@Entity`, no `@Inject`, no `@Path`. Pure Java.
2. **Ports live in `application`** — both input (use case interfaces) and output (repository interfaces).
3. **Adapters live in `infrastructure`** — implement ports. CDI qualifies them (`@ApplicationScoped`).
4. **Use constructor injection** — `@Inject` on constructor, not field injection. Makes testing trivial.
5. **MapStruct for layer crossing** — don't let JPA entities leak into domain or DTOs into use cases.
6. **Value objects validate themselves** — records with validation in compact constructor.

## Common Pitfalls

1. **Putting `@Entity` on domain models.** Domain model ≠ persistence model. Keep them separate; use MapStruct to convert.
2. **Field injection vs constructor injection.** Field injection hides dependencies and makes unit testing painful. Always use constructor injection.
3. **Skipping the `application` layer.** Small projects may be tempted to call infrastructure directly from REST controllers. This couples the API to data access — every schema change ripples to HTTP.
4. **MapStruct not generating implementations.** Make sure `mapstruct-processor` is in `annotationProcessorPaths`, not just `compileOnly`. In Gradle: `annotationProcessor 'org.mapstruct:mapstruct-processor:1.6.3'`.
5. **Forgetting CDI qualifiers when multiple adapters exist.** If you have both PostgreSQL and in-memory implementations of `UserRepository`, use `@Named("postgres")` / `@Named("memory")` and `@Inject @Named("postgres")` at injection points.
6. **Value objects with no validation.** A `record UserId(String value)` with no checks defeats the purpose. Validate in compact constructor.

## Verification Checklist

- [ ] Domain module has zero imports from Quarkus, Hibernate, or Jakarta.
- [ ] All `@Inject` use constructor injection.
- [ ] `./gradlew build` passes (or `mvn verify`).
- [ ] MapStruct impl classes generated under `build/generated/sources/annotationProcessor/`.
- [ ] Each output port has exactly one adapter wired via CDI.
- [ ] Value objects validate in constructor.
- [ ] REST controllers only depend on input port interfaces, never on repositories directly.
