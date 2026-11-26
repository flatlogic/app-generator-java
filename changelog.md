# Changelog

## [0.0.1] - 26/11/2026

### Updated

- Updated the PostgreSQL JDBC driver from 42.2.18 to 42.7.15 for the application and the Maven SQL import plugin.
- Documented how to build the executable JAR, initialize a disposable PostgreSQL database and start the API using the Maven wrapper or the JAR.

### Verified

- Built on JDK 11 with Spring Boot 2.4.0. Created the schema and imported the sample data on an empty PostgreSQL 16.8 database.
- Verified email registration and sign-in, catalog reads, product creation and editing, and retrieval of the saved product after restarting the JAR.
