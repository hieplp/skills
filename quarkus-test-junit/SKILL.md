---
name: quarkus-test-junit
description: Use when writing tests for Quarkus applications — @QuarkusTest, JUnit 5, REST-assured, Testcontainers for PostgreSQL/Redis, Mockito mocking, and Panache testing patterns.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  tags: [java, quarkus, junit5, testing, rest-assured, testcontainers, mockito, panache]
  related_skills: [hexagonal-architecture-quarkus, hibernate-panache-postgresql, redis-integration]
---

# QuarkusTest + JUnit 5 + REST-assured

## Overview

Quarkus provides `@QuarkusTest` — a full integration test annotation that boots the entire Quarkus application in test mode, wires CDI, and runs against real Dev Services (PostgreSQL, Redis auto-started by Testcontainers). Combined with REST-assured for HTTP assertions and Mockito for mocking, this gives fast, realistic tests without manual infrastructure setup.

Reference: [Red Hat Quarkus Testing Guide](https://docs.redhat.com/en/documentation/red_hat_build_of_quarkus/1.11/html/getting_started_with_quarkus/proc-quarkus-junit-testing_quarkus-getting-started), [Quarkus Testing Guide](https://quarkus.io/guides/getting-started-testing).

## When to Use

- Integration testing REST endpoints with real HTTP calls.
- Testing Panache repositories against a real Dev Services PostgreSQL.
- Mocking external dependencies (Redis, external APIs) with `@InjectMock`.
- Testing hexagonal architecture: domain unit tests (pure Java) + adapter integration tests.
- TDD workflow: write failing integration test → implement adapter → pass.

Don't use for:
- Pure domain logic unit tests — don't need `@QuarkusTest`, just plain JUnit 5.
- Performance/load testing — use JMeter or k6.

## Dependencies (Gradle)

```groovy
// build.gradle (infrastructure or bootloader module)
dependencies {
    testImplementation 'io.quarkus:quarkus-junit5'
    testImplementation 'io.rest-assured:rest-assured'
    testImplementation 'io.quarkus:quarkus-test-security'      // @TestSecurity
    testImplementation 'io.quarkus:quarkus-junit5-mockito'    // @InjectMock
    testImplementation 'io.quarkus:quarkus-test-containers'   // Testcontainers
}
```

## Patterns

### 1. REST API Integration Test

```java
// infrastructure/src/test/java/dev/hieplp/wraith/infrastructure/rest/UserResourceTest.java
@QuarkusTest
class UserResourceTest {

    @Test
    void shouldCreateUser() {
        var request = """
            {
                "username": "alice",
                "email": "alice@example.com",
                "password": "s3cr3t123"
            }
            """;

        given()
            .contentType(ContentType.JSON)
            .body(request)
        .when()
            .post("/api/users")
        .then()
            .statusCode(201)
            .body("username", equalTo("alice"))
            .body("email", equalTo("alice@example.com"))
            .body("userId", notNullValue());
    }

    @Test
    void shouldReturn404WhenUserNotFound() {
        given()
            .when()
            .get("/api/users/non-existent-id")
        .then()
            .statusCode(404);
    }

    @Test
    void shouldValidateEmail() {
        var request = "{ \"username\": \"bob\", \"email\": \"not-an-email\", \"password\": \"pw\" }";

        given()
            .contentType(ContentType.JSON)
            .body(request)
        .when()
            .post("/api/users")
        .then()
            .statusCode(400)
            .body("errors[0].field", equalTo("email"));
    }
}
```

### 2. Panache Repository Test (real PostgreSQL via Dev Services)

```java
// infrastructure/src/test/java/dev/hieplp/wraith/infrastructure/persistence/UserRepositoryAdapterTest.java
@QuarkusTest
class UserRepositoryAdapterTest {

    @Inject
    UserRepositoryAdapter repository;

    @Test
    @Transactional
    void shouldSaveAndFindUser() {
        var user = User.builder()
            .userId(new UserId(UUID.randomUUID().toString()))
            .username(new Username("testuser"))
            .email(new Email("test@example.com"))
            .build();

        repository.save(user);

        var found = repository.findById(user.getUserId());
        assertThat(found).isPresent();
        assertThat(found.get().getUsername().value()).isEqualTo("testuser");
    }

    @Test
    @Transactional
    void shouldReturnEmptyForMissingUser() {
        var result = repository.findById(new UserId("non-existent"));
        assertThat(result).isEmpty();
    }
}
```

### 3. Mocking with @InjectMock

```java
// infrastructure/src/test/java/dev/hieplp/wraith/infrastructure/rest/UserResourceWithMockTest.java
@QuarkusTest
class UserResourceWithMockTest {

    @InjectMock
    UserUseCase userUseCase;   // mocks the use case

    @Test
    void shouldReturnMockedUser() {
        when(userUseCase.getUser("u-123"))
            .thenReturn(new UserDTO("u-123", "alice", "alice@example.com", "ACTIVE"));

        given()
            .when()
            .get("/api/users/u-123")
        .then()
            .statusCode(200)
            .body("username", equalTo("alice"));
    }
}
```

### 4. Testing with Authentication (@TestSecurity)

```java
// infrastructure/src/test/java/dev/hieplp/wraith/infrastructure/rest/UserResourceAuthTest.java
@QuarkusTest
class UserResourceAuthTest {

    @Test
    @TestSecurity(user = "admin", roles = {"ADMIN"})
    void adminCanDeleteUser() {
        given()
            .when()
            .delete("/api/users/u-123")
        .then()
            .statusCode(204);
    }

    @Test
    @TestSecurity(user = "regular", roles = {"USER"})
    void regularUserCannotDelete() {
        given()
            .when()
            .delete("/api/users/u-123")
        .then()
            .statusCode(403);
    }
}
```

### 5. Pure Domain Unit Test (no Quarkus)

```java
// domain/src/test/java/dev/hieplp/wraith/domain/vo/EmailTest.java
class EmailTest {

    @Test
    void shouldCreateValidEmail() {
        var email = new Email("User@Example.COM");
        assertThat(email.value()).isEqualTo("user@example.com");
    }

    @Test
    void shouldRejectInvalidEmail() {
        assertThatThrownBy(() -> new Email("not-an-email"))
            .isInstanceOf(InvalidEmailException.class);
    }

    @Test
    void shouldRejectBlankEmail() {
        assertThatThrownBy(() -> new Email("   "))
            .isInstanceOf(InvalidEmailException.class);
    }
}
```

### 6. Testcontainers for explicit Redis/PostgreSQL

```java
// infrastructure/src/test/java/dev/hieplp/wraith/infrastructure/redis/RedisCacheAdapterTest.java
@QuarkusTest
@Testcontainers
class RedisCacheAdapterTest {

    @Container
    static GenericContainer<?> redis = new GenericContainer<>("redis:7-alpine")
        .withExposedPorts(6379);

    @Inject
    RedisCacheAdapter cache;

    @BeforeAll
    static void overrideRedisConfig() {
        System.setProperty("quarkus.redis.hosts",
            "redis://" + redis.getHost() + ":" + redis.getMappedPort(6379));
    }

    @Test
    void shouldCacheAndRetrieveValue() {
        cache.set("key1", "value1", Duration.ofSeconds(60));
        assertThat(cache.get("key1")).isEqualTo("value1");
    }
}
```

## Test Configuration

```properties
# src/test/resources/application.properties
# Override for tests
quarkus.datasource.devservices.reuse=true          # Keep DB between test runs
quarkus.hibernate-orm.log.sql=true                 # Show SQL in test output
quarkus.log.category."dev.hieplp".level=DEBUG      # App-specific debug logs
%test.quarkus.http.test-port=0                      # Random port
```

## Common Pitfalls

1. **Forgetting `@Transactional` on write tests.** Without it, Panache `persist()` silently does nothing. Annotate test methods that write data.
2. **`@QuarkusTest` for pure domain tests.** Overkill and slow. Domain VOs and domain services should use plain JUnit 5 — under 1ms per test.
3. **REST-assured not finding endpoint.** Make sure endpoint path matches `@Path` and `@ApplicationPath`. Use `quarkus.http.root-path` if set.
4. **`@InjectMock` overriding the wrong bean.** If you have multiple implementations of the same interface, use `@InjectMock @Named("postgres")` to target a specific CDI bean.
5. **Test order dependency.** Quarkus tests share a single application instance by default. Tests that modify shared state (DB rows) should clean up after themselves with `@AfterEach` or `@Transactional` rollback.
6. **Testcontainers slow startup.** Use `quarkus.datasource.devservices.reuse=true` and `testcontainers.reuse.enable=true` in `~/.testcontainers.properties` to keep containers across test runs.

## Verification Checklist

- [ ] `./gradlew test` passes all tests.
- [ ] Integration tests hit real Dev Services PostgreSQL (not H2 in-memory).
- [ ] Domain tests run as plain JUnit 5 without `@QuarkusTest`.
- [ ] REST-assured tests verify HTTP status codes and response bodies.
- [ ] `@Transactional` on write tests.
- [ ] Test data cleaned up after each test.
