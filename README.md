# Smena

[![Build and test](https://github.com/Stepan-Telegin/smena/actions/workflows/build-and-test.yaml/badge.svg)](https://github.com/Stepan-Telegin/smena/actions/workflows/build-and-test.yaml)

REST API for managing staff shifts in a small venue. Administrators create shifts
and assign employees; employees can report an absence, and colleagues can take
over the freed slot.

**Status:** in development. No API endpoints yet.

## Tech stack

- Java 21, Spring Boot 4.1.3
- Spring Web MVC
- springdoc-openapi (Swagger UI)
- Spring Boot Actuator
- Spring Data JPA
- PostgreSQL 17 (Docker Compose)
- Flyway
- Testcontainers
- Maven (wrapper)
- GitHub Actions (CI)

## Quick start

Requirements: JDK 21 and Docker.

```bash
git clone https://github.com/Stepan-Telegin/smena.git
cd smena
cp .env.example .env
docker compose up -d --wait
./mvnw spring-boot:run
```

On Windows, use `.\mvnw.cmd` instead of `./mvnw`.

The application connects to the database using values from `.env`.

Stop the database: `docker compose down`.
Stop it and delete its data: `docker compose down -v`.

## Tests

Tests use Testcontainers, so Docker must be running.

```bash
./mvnw verify
```

## API documentation

The API is described in [openapi.yaml](src/main/resources/static/openapi.yaml).
Start the application and open http://localhost:8080/swagger-ui.html.

## Health check

Start the application and open:

- http://localhost:8080/actuator/health
- http://localhost:8080/actuator/info

`health` returns `UP` when the database is available.
`info` returns an empty object until application info is configured.

## Code style

The project follows [Google Java Style](https://google.github.io/styleguide/javaguide.html).
[Spotless](https://github.com/diffplug/spotless) checks the format during the build,
and CI fails if the code is not formatted.

Format the code with `./mvnw spotless:apply`.

## License

MIT. See [LICENSE](LICENSE).

## Author

Stepan Telegin: stepan.telegin.dev@gmail.com
