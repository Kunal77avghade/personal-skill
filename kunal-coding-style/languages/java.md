# Java / Spring Boot

## Style
- Follow Google Java Style and Effective Java.
- `final` by default.
- Records for value objects.
- `Optional` only as a return type.

## Spring
- Constructor injection only.
- Validated `@ConfigurationProperties` for tunables.
- Unchecked domain exceptions with an error code, mapped in `@ControllerAdvice`.
- SLF4J logging with `{}` placeholders.

## Tests
- JUnit 5, Mockito and AssertJ.
- Tests mirror the package structure.
