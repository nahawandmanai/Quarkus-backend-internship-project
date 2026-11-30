# Quarkus Backend – Internship Project

REST API backend built during a summer internship at **Be Wireless Solutions** (Tunisia), using **Quarkus 3** and **Java 17**.

The source code is in the [`internship-b`](internship-b) folder.

## Tech stack

- Java 17, Quarkus 3.3
- RESTEasy Reactive with Jackson / JSON-B (REST endpoints)
- Hibernate ORM with Panache (persistence)
- MySQL 8
- Lombok
- Gradle
- JUnit 5 and REST Assured (tests)

## Getting started

### Prerequisites

- JDK 17
- A MySQL server running on `localhost:3306`

The database `quarkusdb` is created automatically on first start. Set your own MySQL username and password in
`internship-b/src/main/resources/application.properties`.

### Run in dev mode

```bash
cd internship-b
./gradlew quarkusDev
```

The API is then available at http://localhost:8092/internship.

### Build

```bash
cd internship-b
./gradlew build
java -jar build/quarkus-app/quarkus-run.jar
```
