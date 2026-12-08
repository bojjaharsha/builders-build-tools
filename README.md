# builders-build-tools

Multi-module Java project configured with **Apache Maven**.

## Structure

- `builders/pom.xml` — Parent/aggregator POM managing shared configuration and all child modules
- `builders/utils` — Shared utility library (`jar`)
- `builders/services` — Service layer depending on `utils` (`jar`)
- `builders/admin` — CLI application depending on `services` (executable `jar`)
- `builders/web` — Servlet/JSP web application depending on `services` (`war`)

## Prerequisites

- JDK 8 or higher (if deploying the WAR, use a `javax.servlet`-compatible container such as Apache Tomcat 9)
- Apache Maven 3.6.3 or higher

## Build with Maven

Run all commands from the `builders/` directory:

```bash
cd builders
mvn clean package
```

Wait for `BUILD SUCCESS`. The final artifacts are created at:
- **Admin JAR (executable):** `builders/admin/target/admin-1.0-SNAPSHOT.jar`
- **Web WAR:** `builders/web/target/web-1.0-SNAPSHOT.war`

To run the generated `admin` JAR:

```bash
java -jar admin/target/admin-1.0-SNAPSHOT.jar hello
```

## Run Tests

Run unit tests across all modules:

```bash
cd builders
mvn test
```

Run tests for a single module (for example, `utils`):

```bash
mvn -pl utils test
```

Build while skipping test execution:

```bash
mvn clean package -DskipTests
```

## Create a New Child Module

From inside `builders/`, you can generate and register a new child module under the parent POM:

```bash
mvn archetype:generate -DgroupId=com.builders -DartifactId=<new-module-name>
```

## Reference: Other Build Tools (Not Configured)

Per task instructions, **Maven** was selected as this repository's build tool. Equivalent standard CLI commands if Gradle or Ant were configured instead:

| Tool | Build & Package | Run Tests |
| --- | --- | --- |
| **Maven** *(configured)* | `mvn clean package` | `mvn test` |
| **Gradle** *(not configured)* | `./gradlew clean build` | `./gradlew test` |
| **Ant** *(not configured)* | `ant clean dist` *(depends on `build.xml` target name)* | `ant test` |