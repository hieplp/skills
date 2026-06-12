---
name: quarkus-best-practices
description: Use when writing, reviewing, or structuring Quarkus projects — code conventions, project structure, security, configuration, health checks, OpenAPI, error handling, and 25 battle-tested rules.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  tags: [java, quarkus, best-practices, conventions, security, openapi, health-check, error-handling]
  related_skills: [hexagonal-architecture-quarkus, hibernate-panache-postgresql, redis-integration, quarkus-test-junit]
---

# Quarkus Best Practices

## Overview

25 battle-tested rules for Quarkus projects — from code conventions and project structure to security, configuration, caching, and DevOps. Based on the [quarkus-best-practices](https://github.com/andredesousa/quarkus-best-practices) guide, Quarkus documentation, and real-world production experience.

Reference: [andredesousa/quarkus-best-practices](https://github.com/andredesousa/quarkus-best-practices), [Quarkus Guides](https://quarkus.io/guides/), [Baeldung Quarkus Guide](https://www.baeldung.com/quarkus-io).

## When to Use

- Starting a new Quarkus project and want a solid foundation.
- Reviewing existing Quarkus code for anti-patterns.
- Onboarding new team members to Quarkus conventions.
- Preparing a Quarkus service for production.

## The 25 Rules

### 1. Follow Code Conventions
Use Google Java Style Guide + Spotless for auto-formatting:
```groovy
plugins { id 'com.diffplug.spotless' version '7.0.3' }
spotless {
    java {
        googleJavaFormat()
        removeUnusedImports()
    }
}
```

### 2. Follow Package Naming Convention
```text
dev.hieplp.wraith.domain.model      → Domain entities, VOs
dev.hieplp.wraith.domain.service    → Domain services
dev.hieplp.wraith.domain.exception  → Domain exceptions
dev.hieplp.wraith.application.port.input   → UseCase interfaces
dev.hieplp.wraith.application.port.output  → Repository interfaces, CachePort
dev.hieplp.wraith.application.service      → UseCase implementations
dev.hieplp.wraith.infrastructure.rest      → JAX-RS controllers, DTOs
dev.hieplp.wraith.infrastructure.persistence  → Panache repos, entities
dev.hieplp.wraith.infrastructure.redis     → Redis adapters
dev.hieplp.wraith.infrastructure.security  → Auth filters, token handling
```

### 3. Use Maven/Gradle Wrapper
Never rely on system-installed Maven/Gradle:
```bash
./gradlew build    # Uses project's pinned Gradle version
```

### 4. Use Dev Services
No manual DB/Redis setup in dev. Quarkus auto-starts containers:
```properties
# Zero config — add the JDBC driver dependency, Quarkus handles the rest
quarkus.datasource.db-kind=postgresql
```

### 5. Use Quarkus Extensions (not raw libraries)
Prefer Quarkus extensions over raw libraries:
```groovy
// ✅ Good: Quarkus extension
implementation 'io.quarkus:quarkus-redis-client'

// ❌ Bad: raw library (misses CDI integration, config, Dev Services)
implementation 'redis.clients:jedis:5.2.0'
```

### 6. Use OpenAPI and Swagger UI
```groovy
implementation 'io.quarkus:quarkus-smallrye-openapi'
implementation 'io.quarkus:quarkus-swagger-ui'
```
Then access at `http://localhost:8080/q/swagger-ui`.

Annotations on endpoints:
```java
@Tag(name = "Users", description = "User management endpoints")
public class UserResource {
    @Operation(summary = "Create a new user")
    @APIResponse(responseCode = "201", description = "User created")
    @APIResponse(responseCode = "400", description = "Validation failed")
    @POST
    public Response create(@RequestBody CreateUserRequest req) { ... }
}
```

### 7. Use Database Migrations (Flyway/Liquibase)
Never rely on `hibernate.ddl-auto=update`:
```properties
quarkus.flyway.migrate-at-start=true
```
Migration files: `src/main/resources/db/migration/V1__..., V2__..., etc.`

### 8. Resources Only for Routing
REST controllers should be thin — validation, routing, DTO conversion. Business logic goes in services:
```java
// ✅ Controller — thin
@POST
public Response create(CreateUserRequest req) {
    var cmd = new CreateUserCommand(req.username(), req.email(), req.password());
    return Response.status(CREATED).entity(userUseCase.createUser(cmd)).build();
}

// ❌ Controller — too thick (business logic)
@POST
public Response create(CreateUserRequest req) {
    if (userRepo.existsByEmail(req.email())) {  // business rule in controller!
        throw new ConflictException("Email exists");
    }
    // ...
}
```

### 9. Services for Business Logic
Business rules live in `application/service/` or `domain/service/`:
```java
@Override
public UserDTO createUser(CreateUserCommand cmd) {
    if (userRepository.existsByEmail(new Email(cmd.email()))) {
        throw new EmailAlreadyExistsException(cmd.email());
    }
    // Further business logic...
}
```

### 10. Repository Pattern
Even with Panache, wrap in a repository class:
```java
@ApplicationScoped
public class UserRepositoryAdapter implements UserRepository {
    @Inject PanacheUserRepository panacheRepo;
    // ...
}
```

### 11. Use Validators
Use Jakarta Bean Validation on DTOs:
```java
@Path("/api/users")
public class UserResource {
    @POST
    public Response create(@Valid CreateUserRequest req) { ... }
}

public record CreateUserRequest(
    @NotBlank @Size(min = 3, max = 50) String username,
    @NotBlank @Email String email,
    @NotBlank @Size(min = 8) String password
) {}
```

### 12. Use DTOs
Never expose entities directly:
```java
// ✅ DTO — safe, versionable
public record UserDTO(String userId, String username, String email, String status) {}

// ❌ Entity — exposes internal fields, JPA annotations
public class UserEntity { ... }
```

### 13. Use Caching
Annotate expensive read operations:
```java
@CacheResult(cacheName = "user-cache")
public UserDTO getUser(String userId) { ... }

@CacheInvalidate(cacheName = "user-cache")
public void updateUser(String userId, UpdateUserCommand cmd) { ... }
```

### 14. Global Exception Handling
```java
// infrastructure/src/main/java/dev/hieplp/wraith/infrastructure/rest/GlobalExceptionHandler.java
@ApplicationScoped
public class GlobalExceptionHandler {

    @ServerExceptionMapper
    public RestResponse<ErrorResponse> handleDomainValidation(DomainValidationException ex) {
        return RestResponse.status(Response.Status.BAD_REQUEST,
            new ErrorResponse("VALIDATION_ERROR", ex.getMessage()));
    }

    @ServerExceptionMapper
    public RestResponse<ErrorResponse> handleNotFound(RuntimeException ex) {
        return RestResponse.status(Response.Status.NOT_FOUND,
            new ErrorResponse("NOT_FOUND", ex.getMessage()));
    }

    @ServerExceptionMapper
    public RestResponse<ErrorResponse> handleGeneric(Exception ex) {
        log.error("Unhandled exception", ex);
        return RestResponse.status(Response.Status.INTERNAL_SERVER_ERROR,
            new ErrorResponse("INTERNAL_ERROR", "An unexpected error occurred"));
    }
}
```

### 15. Avoid Global State and Mutability
Use immutable objects (records, `@Value`, final fields). Avoid `static` mutable state.

### 16. Remove Unused Code
Regularly run `./gradlew spotlessApply` + manual cleanup. Dead code rots.

### 17. Expose Health Checks and Metrics
```properties
quarkus.smallrye-health.enabled=true
quarkus.smallrye-metrics.enabled=true
```
Endpoints:
- `GET /q/health` — liveness + readiness
- `GET /q/health/live` — liveness probe
- `GET /q/health/ready` — readiness probe (includes DB check)
- `GET /q/metrics` — Prometheus metrics

### 18. Externalize All Configurations
```properties
# application.properties
app.security.jwt.expiration=${JWT_EXPIRATION:3600}
app.cache.ttl=${CACHE_TTL:300}
```
Never hardcode values. Use profiles: `%dev.*`, `%prod.*`, `%test.*`.

### 19. Hide Your Secrets
Never commit `.env` files or hardcode secrets:
```bash
echo ".env" >> .gitignore
```
Use HashiCorp Vault or Kubernetes Secrets in production.

### 20. Check Dependencies for Vulnerabilities
```bash
./gradlew dependencyCheckAnalyze
```

### 21. Compile Natively (for production)
```bash
./gradlew build -Dquarkus.package.type=native
```

### 22. Prefer REST Client Reactive
For calling external services, use Quarkus REST Client:
```groovy
implementation 'io.quarkus:quarkus-rest-client-reactive-jackson'
```
```java
@Path("/external")
@RegisterRestClient(configKey = "external-api")
public interface ExternalServiceClient {
    @GET
    @Path("/data/{id}")
    ExternalDataDTO getData(@PathParam("id") String id);
}
```

### 23. Test Continuously
Run tests before every commit:
```bash
./gradlew test
```
CI pipeline: `./gradlew build` (includes test + checkstyle + spotless).

### 24. Structured Logging
```properties
quarkus.log.console.format=%d{HH:mm:ss} %-5p [%c{2.}] (%t) %s%e%n
quarkus.log.console.json=false           # Enable for production → JSON to ELK
```

### 25. Graceful Shutdown
```properties
quarkus.shutdown.timeout=30s
```
Ensure in-flight requests complete during Kubernetes rolling updates.

## Quick Config Template

```properties
# application.properties — production-ready skeleton
quarkus.http.port=8080
quarkus.datasource.db-kind=postgresql
quarkus.datasource.jdbc.max-size=20
quarkus.hibernate-orm.database.generation=none
quarkus.flyway.migrate-at-start=true
quarkus.redis.hosts=redis://${REDIS_HOST:localhost}:${REDIS_PORT:6379}
quarkus.cache.enabled=true
quarkus.smallrye-health.enabled=true
quarkus.smallrye-openapi.enabled=true
quarkus.swagger-ui.always-include=true
quarkus.log.console.format=%d{HH:mm:ss} %-5p [%c{2.}] %s%e%n
quarkus.shutdown.timeout=30s
```

## Common Pitfalls

1. **`hibernate.ddl-auto=update` in production.** Data loss waiting to happen. Use Flyway/Liquibase.
2. **Entity as DTO.** JPA `@Entity` classes have lazy-loading proxies, serialization issues. Always map to DTOs.
3. **No index on frequently queried columns.** Every `findByUsername` without an index = full table scan. Add `@Index` or Flyway migration.
4. **Missing `@Transactional` on writes.** Panache operations silently no-op outside a transaction.
5. **No health checks.** Kubernetes can't know your app is ready. Always include `/q/health/ready` with DB connectivity check.
6. **Hardcoded config values.** Changing a timeout shouldn't require a code change.

## Verification Checklist

- [ ] Google Java Style Guide enforced via Spotless.
- [ ] `./gradlew build` passes (including tests, lint, spotless).
- [ ] OpenAPI docs at `/q/swagger-ui`.
- [ ] Health endpoints return 200: `/q/health/ready`.
- [ ] No secrets in application.properties (use env vars).
- [ ] All REST responses use DTOs, not entities.
- [ ] Flyway migrations exist for every schema change.
- [ ] Global exception handler catches unhandled exceptions.
