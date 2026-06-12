# Java + Quarkus Skills

Reusable skills for Java/Quarkus development with hexagonal architecture, PostgreSQL, Redis, and testing.

## Skills

| # | Skill | File | Description |
|---|-------|------|-------------|
| 1 | **Hexagonal Architecture + Quarkus** | `hexagonal-architecture-quarkus/SKILL.md` | Ports & adapters, MapStruct, CDI, module structure |
| 2 | **Hibernate Panache + PostgreSQL** | `hibernate-panache-postgresql/SKILL.md` | Entity mapping, Dev Services, Flyway, repository pattern |
| 3 | **QuarkusTest + JUnit 5** | `quarkus-test-junit/SKILL.md` | @QuarkusTest, REST-assured, Testcontainers, Mockito |
| 4 | **Redis Integration** | `redis-integration/SKILL.md` | Caching, distributed locks, pub/sub, rate limiting, Redisson |
| 5 | **Quarkus Best Practices** | `quarkus-best-practices/SKILL.md` | 25 rules: conventions, security, config, health, OpenAPI |
| 6 | **MyBatis + Quarkus** | `mybatis-quarkus/SKILL.md` | Annotation/XML mappers, @Param, SqlSessionFactory, multi-datasource |

## Usage

These skills are designed as portable Markdown documents that can be:

1. **Used by other coding agents** — load the SKILL.md into the agent's context
2. **Read by humans** — reference during code review or onboarding

Each skill follows a consistent format:
- **YAML frontmatter** with name, description, tags, and related skills
- **Overview** — what and why
- **When to Use** — triggers + counter-triggers
- **Patterns** — code examples with exact package paths
- **Common Pitfalls** — mistakes and their fixes
- **Verification Checklist** — post-action validation

## References

- [Quarkus Guides](https://quarkus.io/guides/)
- [Hexagonal Architecture with Quarkus (HappyCoders)](https://www.happycoders.eu/software-craftsmanship/hexagonal-architecture-quarkus/)
- [quarkus-hexagonal (GitHub)](https://github.com/fredofm/quarkus-hexagonal)
- [quarkus-best-practices (GitHub)](https://github.com/andredesousa/quarkus-best-practices)
- [Redisson Quarkus Integration](https://redisson.pro/blog/advanced-redis-integration-with-quarkus.html)
- [Quarkiverse MyBatis](https://docs.quarkiverse.io/quarkus-mybatis/dev/index.html)
- [quarkus-mybatis (GitHub)](https://github.com/quarkiverse/quarkus-mybatis)
