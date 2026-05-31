# Java Spring Project

This is a minimal Spring Boot practice project that uses a multi-stage Docker build.

## Project layout

- `pom.xml` defines the Maven build and Spring Boot dependencies
- `src/main/java` contains the application and a simple REST controller
- `src/main/resources/application.properties` contains app configuration
- `src/test/java` contains a basic Spring Boot test
- `Dockerfile` builds and runs the app using a multi-stage image

## API endpoint

Run the project and open:

- `GET /api/hello`

Expected response:

```json
{
  "project": "java-spring-project",
  "message": "Spring Boot app is running from a multi-stage Docker image",
  "status": "ok"
}
```

## Run with Maven

If Java 17 and Maven are installed:

```powershell
mvn spring-boot:run
```

## Build jar with Maven

```powershell
mvn clean package
```

## Build and run with Docker

```powershell
docker build -t java-spring-project .
docker run --rm -p 8080:8080 java-spring-project
```

Then open `http://localhost:8080/api/hello`.

## Why this Dockerfile is multi-stage

The first stage uses Maven and JDK to compile the project.
The second stage copies only the generated jar into a smaller JRE image.
This keeps the final runtime image smaller and cleaner than shipping Maven source files in production.
