# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

This is a minimal Spring Boot 2.1.5.RELEASE demo project (Java, Maven). It contains a web application entry point (`DemoApplication.java`) and a Java concurrency demo (`current.java`). No REST controllers, no database, no Docker, no external services.

### Java version

The project targets Java 1.8 (`<java.version>1.8</java.version>` in `pom.xml`). The system default JDK (21) is **incompatible** with the Lombok version bundled via Spring Boot 2.1.5. You **must** use Java 11:

```
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
export PATH=$JAVA_HOME/bin:$PATH
```

These exports are already in `~/.bashrc` for interactive shells, but must be set explicitly in non-login contexts (e.g. tmux send-keys, subagent scripts).

### Maven

The `mvnw` wrapper script is missing from the repo root (only `.mvn/wrapper/` exists). Use the system-installed `mvn` command instead.

### Common commands

| Task | Command |
|---|---|
| Compile | `mvn compile` |
| Run tests | `mvn test` |
| Package JAR | `mvn package` |
| Run app (dev) | `mvn spring-boot:run` |
| Run concurrency demo | `mvn dependency:build-classpath -Dmdep.outputFile=/tmp/cp.txt -q && java -cp "target/classes:$(cat /tmp/cp.txt)" com.example.demo.current` |

### App behavior

- Spring Boot starts on port **8080** by default.
- There are no custom controllers; hitting `/` returns a 404 JSON response from the default Spring Boot error handler — this is expected.
- `application.properties` is empty; no external configuration is needed.
