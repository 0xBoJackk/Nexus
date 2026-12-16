# Project Structure

```text
src/
├── main/
│   ├── java/com/nexus/gateway/
│   │   ├── config/       # Application and security configuration
│   │   ├── controller/   # HTTP endpoints
│   │   ├── dto/          # Request and response objects
│   │   ├── model/        # Domain models
│   │   ├── service/      # Business logic
│   │   └── GatewayServiceApplication.java
│   └── resources/        # Application configuration and assets
└── test/java/com/nexus/gateway/
    └── controller/       # Endpoint tests
```

The health endpoint is available at `GET /health` and returns `{"status":"UP"}`. It is public so load balancers and monitoring systems can check service availability without credentials.