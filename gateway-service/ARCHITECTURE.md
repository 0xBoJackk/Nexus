# Gateway Service Architecture

This document describes the architecture that is present in the repository today. It separates implemented behavior from libraries that are only declared as dependencies, and records changes to this guide in the change log below.

## At a glance

The project is a Java 21 Spring Boot application. Its source currently defines one HTTP endpoint, a health endpoint. The build issue documented below currently prevents running the application:

```text
HTTP client
    |
    v
Spring Security filter chain (intended policy: /health is public)
    |
    v
Spring MVC -> HealthController -> {"status":"UP"}
```

There is not yet a gateway routing implementation, business-service layer, or Redis/Kafka message flow in the source tree. Although related libraries are declared in `pom.xml`, their presence alone does not mean those features are wired into the application.

## Source layout

```text
src/
├── main/
│   ├── java/com/nexus/gateway/
│   │   ├── GatewayServiceApplication.java       # Spring Boot entry point
│   │   ├── config/SecurityConfig.java           # Intended HTTP authorization rules
│   │   └── controller/HealthController.java     # GET /health endpoint
│   └── resources/application.properties         # Application name and server settings
└── test/java/com/nexus/gateway/
    ├── GatewayServiceApplicationTests.java # Application context smoke test
    └── controller/HealthControllerTest.java# Health endpoint behavior test
```

`PROJECT_STRUCTURE.md` provides a short structure summary. Some package areas shown there (such as `dto`, `model`, and `service`) do not currently exist in the source tree.

## Application startup flow

When the build issue is fixed, the startup flow is:

1. `GatewayServiceApplication.main` calls `SpringApplication.run`.
2. `@SpringBootApplication` enables Spring Boot configuration and component scanning under `com.nexus.gateway`.
3. Spring loads application settings from `src/main/resources/application.properties`; the configured port is `8080` and the application name is `gateway-service`.
4. Spring discovers the controller and configuration classes and constructs the web application.

## Intended health request flow

Once the application builds and starts, the source defines this request flow:

1. A client sends `GET /health` to the service on port `8080`.
2. The security configuration expresses an intent to allow `/health` without authentication and to require authentication for other requests.
3. Spring MVC dispatches the request to `HealthController.health()`.
4. The controller returns a map containing `status: UP`; Spring serializes it as JSON with HTTP status `200`.

The health response is a simple application response. It does not currently check the availability of Redis, Kafka, or other external systems.

## Security and current build issue

`SecurityConfig.java` is intended to define a `SecurityFilterChain` that permits `/health` and requires authentication for all other requests. However, the current class declaration in that file is `public class do a thiSecurityConfig`, which is not valid Java syntax. As a result, the project cannot compile in its current state, and the intended security configuration is not currently runnable. Fix this declaration before treating the endpoint behavior or security rules as verified in a running application.

The POM includes Spring Security and OAuth2 resource-server dependencies, but the current application properties do not specify an OAuth2 issuer or JWK-set location. The authentication mechanism is therefore not fully configured or demonstrated by the current source.

## Dependencies and implemented features

`pom.xml` identifies Spring Boot `4.2.0`, Java `21`, and dependencies for Spring MVC, validation, Spring Security, OAuth2 resource-server, Spring Integration, Redis, and Kafka. The source currently contains no Redis/Kafka clients, message channels, routing rules, validation DTOs, domain models, or business services. Treat those dependencies as available building blocks, not as evidence that those capabilities are active.

## Tests and local workflow

- `GatewayServiceApplicationTests.contextLoads` checks that the Spring application context starts.
- `HealthControllerTest.healthEndpointIsPublicAndReportsUp` checks that `GET /health` returns HTTP `200` and JSON `{"status":"UP"}`.
- Run the test suite with `./mvnw test` after the Java class declaration issue is corrected.
- Start the application locally with `./mvnw spring-boot:run` after the build succeeds; it is configured to listen on port `8080`.

## Updating this guide when making changes

For each change that affects behavior, structure, configuration, or dependencies:

1. Identify the affected entry point, component, and request or data flow.
2. Implement the change in the relevant source/configuration files and add or update tests for its behavior.
3. Run the relevant tests or build checks and record any blocker rather than describing unverified behavior as working.
4. Update the matching sections in this guide so they reflect the code after the change.
5. Add a dated entry to the change log describing what changed and why; keep older entries for history.

## Change log

- 2026-12-14: Created this architecture guide from the current source tree. Documented startup, the health request, declared-but-unused integration dependencies, test coverage, and the invalid security configuration class declaration.