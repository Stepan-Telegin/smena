# Smena

REST API for managing staff shifts in a small venue. Administrators create shifts
and assign employees; employees can report an absence, and colleagues can take
over the freed slot.

**Status:** in development, no features yet.

## Tech stack

- Java 21, Spring Boot 4.1.3
- Spring Web MVC
- springdoc-openapi (Swagger UI)
- Maven (wrapper)

## API documentation

The API is described in [openapi.yaml](src/main/resources/static/openapi.yaml).
Start the application with `.\mvnw.cmd spring-boot:run` (Windows) or `./mvnw spring-boot:run`,
then open http://localhost:8080/swagger-ui.html.

## Code style

The project follows [Google Java Style](https://google.github.io/styleguide/javaguide.html).
The format is checked by [Spotless](https://github.com/diffplug/spotless) during the build,
and CI fails if the code is not formatted.

Format the code:

- Windows: `.\mvnw.cmd spotless:apply`
- Linux and macOS: `./mvnw spotless:apply`

## License

MIT. See [LICENSE](LICENSE).

## Author

Stepan Telegin: stepan.telegin.dev@gmail.com
