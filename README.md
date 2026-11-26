# Flatlogic App Generator for Java

A Spring Boot backend for users, products, categories and orders. It runs as an executable JAR and stores its data in PostgreSQL.

[Releases](https://github.com/flatlogic/app-generator-java/releases) · [Changelog](changelog.md) · [API controllers](src/main/java/com/flatlogic/app/generator/controller)

## Build the JAR

Use JDK 11 and the included Maven 3.6.3 wrapper. On Windows, run `mvnw.cmd` in place of `sh ./mvnw`.

```sh
sh ./mvnw clean package
```

For release 0.0.1 this produces `target/app-generator-0.0.1.jar`. It contains Spring Boot 2.4.0 and the PostgreSQL JDBC driver 42.7.15.

## Set up a local PostgreSQL database

Create an empty database named `app_generator_dev` and a local role named `app_generator` that owns it. The following example assumes PostgreSQL is listening on port 5432. Set `SPRING_DATASOURCE_PASSWORD` in your environment to the password for that role.

```sh
export SPRING_DATASOURCE_URL=jdbc:postgresql://127.0.0.1:5432/app_generator_dev
export SPRING_DATASOURCE_USERNAME=app_generator
```

**The schema command drops and recreates tables. Use a disposable database.** The Maven plugins read their own JDBC properties, so pass the same connection details to them explicitly. Run these commands from the repository root after building the JAR.

```sh
demo_db() {
  sh ./mvnw -Pdev "-DjdbcUrl=$SPRING_DATASOURCE_URL" \
    "-DjdbcUser=$SPRING_DATASOURCE_USERNAME" \
    "-DjdbcPassword=$SPRING_DATASOURCE_PASSWORD" "$@"
}

demo_db jpa-schema:generate
demo_db sql:execute@import-data
```

The full import seeds users, categories, products and orders. If you only need sample users, start with an empty schema and use `demo_db sql:execute` in place of the full import.

## Run and explore the API

```sh
java -jar target/app-generator-0.0.1.jar
```

Open [Swagger UI](http://localhost:8080/api/swagger-ui/index.html) to try the endpoints. For development, `sh ./mvnw spring-boot:run` starts the application from source with the same datasource environment variables.

| Task | Endpoint |
| --- | --- |
| Sign in with a verified account | `POST /api/auth/signin/local` |
| Read the current user | `GET /api/auth/me` |
| Browse the catalog | `GET /api/products` |
| Create or edit a product | `POST /api/products` or `PUT /api/products/{id}` |

For a new account, configure SMTP, sign up and verify the email before signing in. The signing key is generated when the application starts, so sign in again after a restart.

## Configuration

- **Web addresses.** Set `server.port`, `backend.host` and `frontend.host` for your environment. The default app listens on port 8080 under `/api`.
- **Email.** Configure `spring.mail.host`, `spring.mail.port`, the SMTP credentials, STARTTLS settings and `email.from`. A local SMTP inbox lets you test verification emails during development.
- **Database driver.** The Maven properties `driverGroupId`, `driverArtifactId` and `driverVersion` select the driver for the application and the SQL import plugin. If adapting the project to another database such as MariaDB, also update the JDBC driver class, connection URL and Hibernate dialect, then validate the schema and seed scripts on that database.

See the [Maven configuration](pom.xml) and [Spring settings](src/main/resources/application.properties).
