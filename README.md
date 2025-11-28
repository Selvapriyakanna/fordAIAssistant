# Demo Spring Boot Application

This repository contains a minimal Spring Boot application (Java 17) created for local development and CI integration.

Build and run locally

```powershell
# build
mvn -v
mvn clean package

# run with Maven
mvn spring-boot:run

# or run the packaged jar
java -jar target/demo-0.0.1-SNAPSHOT.jar
```

Notes
- Java 17 is configured in `pom.xml`.
- Add CI and scanning tools (SonarQube / Checkmarx / FOSSA) as needed.
