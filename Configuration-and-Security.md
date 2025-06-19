This page documents the database configuration, connection management, security considerations, and operational settings for the AI Documentation Assistant POC.

## Database Configuration

### Connection Settings

The application uses PostgreSQL with HikariCP connection pooling for optimal performance and resource management.

#### Primary Database Configuration
```properties
# Database Connection
spring.datasource.url=jdbc:postgresql://localhost:5432/ai_assistant_poc
spring.datasource.username=postgres
spring.datasource.password=102938
spring.datasource.driver-class-name=org.postgresql.Driver
```

#### Connection Pool Configuration
```properties
# HikariCP Connection Pool Settings
spring.datasource.hikari.maximum-pool-size=10
spring.datasource.hikari.minimum-idle=5
spring.datasource.hikari.idle-timeout=30000
spring.datasource.hikari.connection-timeout=30000
spring.datasource.hikari.max-lifetime=1800000
spring.datasource.hikari.leak-detection-threshold=60000
```

### Connection Pool Parameters

| Parameter | Value | Description | Impact |
|-----------|-------|-------------|--------|
| `maximum-pool-size` | `10` | Maximum number of connections | Limits concurrent database access |
| `minimum-idle` | `5` | Minimum idle connections | Ensures quick response times |
| `idle-timeout` | `30000ms` | Idle connection timeout | Prevents connection waste |
| `connection-timeout` | `30000ms` | Connection acquisition timeout | Prevents hanging requests |
| `max-lifetime` | `1800000ms` | Maximum connection lifetime | Forces connection refresh |
| `leak-detection-threshold` | `60000ms` | Connection leak detection | Identifies connection leaks |

### Schema Management

#### SQL Initialization
```properties
# Schema Initialization
spring.sql.init.mode=always
spring.sql.init.schema-locations=classpath:schema.sql
spring.sql.init.continue-on-error=false
spring.sql.init.platform=postgresql
```

#### JPA Configuration
```properties
# JPA/Hibernate Settings
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
spring.jpa.properties.hibernate.jdbc.lob.non_contextual_creation=true
```

### Schema Management Strategy

| Setting | Value | Purpose | Best Practice |
|---------|-------|---------|---------------|
| `ddl-auto` | `validate` | Schema validation only | Prevents accidental schema changes |
| `init.mode` | `always` | Always run schema scripts | Ensures consistent schema |
| `continue-on-error` | `false` | Fail on schema errors | Prevents partial deployments |
| `show-sql` | `true` | Log SQL statements | Development debugging |

## Environment-Specific Configuration

### Development Configuration
```properties
# Development Settings
spring.profiles.active=development

# Enhanced Debugging
logging.level.org.springframework.jdbc=DEBUG
logging.level.com.aiassistant=DEBUG
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

# DevTools
spring.devtools.restart.enabled=true
spring.devtools.livereload.enabled=true
```

### Production Configuration (Future)
```properties
# Production Settings
spring.profiles.active=production

# Performance Optimization
spring.jpa.show-sql=false
spring.jpa.properties.hibernate.format_sql=false

# Security
spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.minimum-idle=10

# SSL Configuration
spring.datasource.url=jdbc:postgresql://prod-db:5432/ai_assistant_poc?sslmode=require
```

### Test Configuration
```properties
# Test Settings
spring.profiles.active=test

# In-Memory Database
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driver-class-name=org.h2.Driver
spring.jpa.hibernate.ddl-auto=create-drop
```

## Security Considerations

### Current Security Status

**⚠️ Important**: The current implementation is designed for development and lacks production security features.

#### Current Security Features
- ✅ Parameterized queries (JPA prevents SQL injection)
- ✅ Input validation via OpenAPI schema
- ✅ Connection pooling with resource management
- ✅ Error message sanitization

#### Missing Security Features (Future Implementation)
- ❌ Authentication and authorization
- ❌ HTTPS/TLS encryption
- ❌ Database connection encryption
- ❌ Rate limiting
- ❌ Input sanitization beyond basic validation

### Database Security

#### Connection Security
```properties
# Future: SSL-enabled database connection
spring.datasource.url=jdbc:postgresql://localhost:5432/ai_assistant_poc?sslmode=require&sslcert=client-cert.pem&sslkey=client-key.pem&sslrootcert=ca-cert.pem
```

#### Credential Management
```properties
# Current: Direct credentials (development only)
spring.datasource.username=postgres
spring.datasource.password=102938

# Future: Environment-based credentials
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
```

#### Database User Privileges
```sql
-- Future: Principle of least privilege
CREATE USER app_user WITH PASSWORD 'secure_password';
GRANT SELECT, INSERT, UPDATE, DELETE ON posts TO app_user;
REVOKE ALL ON SCHEMA public FROM app_user;
GRANT USAGE ON SCHEMA public TO app_user;
```

### Application Security

#### SQL Injection Prevention
```java
// JPA Repository (automatically prevents SQL injection)
@Repository
public interface PostRepository extends JpaRepository<Post, Long> {
    // Safe: Uses parameterized queries
    List<Post> findByTitleContaining(String title);
    
    // Safe: JPQL with parameters
    @Query("SELECT p FROM Post p WHERE p.title LIKE %:keyword%")
    List<Post> findByKeyword(@Param("keyword") String keyword);
}
```

#### Input Validation
```yaml
# OpenAPI Schema Validation
Post:
  type: object
  properties:
    title:
      type: string
      minLength: 1
      maxLength: 255
      pattern: "^[a-zA-Z0-9\\s\\-_.,!?()]+$"  # Future: Character whitelist
    content:
      type: string
      minLength: 1
      maxLength: 10000  # Future: Content length limits
```

#### Error Message Security
```java
@ControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGenericException(Exception ex) {
        // Secure: Don't expose internal error details
        log.error("Internal server error", ex);  // Full details in logs only
        
        ErrorResponse errorResponse = new ErrorResponse();
        errorResponse.setError("Internal server error");  // Generic user message
        errorResponse.setErrorCode("INTERNAL_SERVER_ERROR");
        errorResponse.setTimestamp(OffsetDateTime.now());
        
        return new ResponseEntity<>(errorResponse, HttpStatus.INTERNAL_SERVER_ERROR);
    }
}
```

## Monitoring and Observability

### Application Monitoring

#### Actuator Configuration
```properties
# Actuator Endpoints
management.endpoints.web.exposure.include=health,info,metrics,env
management.endpoint.health.show-details=when-authorized
management.endpoint.env.show-values=when-authorized
```

#### Health Checks
```java
@Component
public class DatabaseHealthIndicator implements HealthIndicator {
    
    private final PostRepository postRepository;
    
    @Override
    public Health health() {
        try {
            long count = postRepository.count();
            return Health.up()
                    .withDetail("database", "Available")
                    .withDetail("post_count", count)
                    .build();
        } catch (Exception ex) {
            return Health.down()
                    .withDetail("database", "Unavailable")
                    .withDetail("error", ex.getMessage())
                    .build();
        }
    }
}
```

### Logging Configuration

#### Logback Configuration
```xml
<!-- logback-spring.xml -->
<configuration>
    <include resource="org/springframework/boot/logging/logback/defaults.xml"/>
    
    <!-- Console Appender for Development -->
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>${CONSOLE_LOG_PATTERN}</pattern>
        </encoder>
    </appender>
    
    <!-- File Appender for Production -->
    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>logs/ai-assistant-poc.log</file>
        <encoder>
            <pattern>%d{ISO8601} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>logs/ai-assistant-poc.%d{yyyy-MM-dd}.%i.log</fileNamePattern>
            <maxFileSize>10MB</maxFileSize>
            <maxHistory>30</maxHistory>
        </rollingPolicy>
    </appender>
    
    <!-- Application Loggers -->
    <logger name="com.aiassistant" level="DEBUG"/>
    <logger name="org.springframework.jdbc" level="DEBUG"/>
    
    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
        <appender-ref ref="FILE"/>
    </root>
</configuration>
```

#### Logging Levels
```properties
# Development Logging
logging.level.root=INFO
logging.level.com.aiassistant=DEBUG
logging.level.org.springframework.jdbc=DEBUG
logging.level.org.springframework.boot.autoconfigure.sql=DEBUG

# SQL Statement Logging
logging.level.org.hibernate.SQL=DEBUG
logging.level.org.hibernate.type.descriptor.sql.BasicBinder=TRACE
```

### Performance Monitoring

#### Connection Pool Metrics
```java
@Component
public class DatabaseMetrics {
    
    private final HikariDataSource dataSource;
    private final MeterRegistry meterRegistry;
    
    @EventListener
    public void handleContextRefresh(ContextRefreshedEvent event) {
        // Register HikariCP metrics
        dataSource.getHikariPoolMXBean().registerMBeans();
        
        // Custom metrics
        Gauge.builder("database.connection.active")
                .description("Number of active database connections")
                .register(meterRegistry, dataSource, ds -> ds.getHikariPoolMXBean().getActiveConnections());
                
        Gauge.builder("database.connection.idle")
                .description("Number of idle database connections")
                .register(meterRegistry, dataSource, ds -> ds.getHikariPoolMXBean().getIdleConnections());
    }
}
```

## Operational Configuration

### Server Configuration
```properties
# Server Settings
server.port=8080
server.servlet.context-path=/
server.error.include-message=always
server.error.include-binding-errors=always

# Thread Pool Configuration
server.tomcat.threads.max=200
server.tomcat.threads.min-spare=10
server.tomcat.accept-count=100
server.tomcat.max-connections=8192
```

### DevTools Configuration
```properties
# Development Tools
spring.devtools.restart.enabled=true
spring.devtools.livereload.enabled=true
spring.devtools.restart.poll-interval=2s
spring.devtools.restart.quiet-period=1s

# DevTools Exclusions
spring.devtools.restart.exclude=static/**,public/**,resources/**
```

## Configuration Management

### Profile-Based Configuration

#### Development Profile (`application-development.properties`)
```properties
# Database
spring.datasource.url=jdbc:postgresql://localhost:5432/ai_assistant_poc_dev
spring.jpa.show-sql=true

# Logging
logging.level.com.aiassistant=DEBUG

# DevTools
spring.devtools.restart.enabled=true
```

#### Test Profile (`application-test.properties`)
```properties
# In-Memory Database
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driver-class-name=org.h2.Driver
spring.jpa.hibernate.ddl-auto=create-drop

# Fast Tests
spring.jpa.show-sql=false
logging.level.com.aiassistant=WARN
```

#### Production Profile (`application-production.properties`)
```properties
# Production Database
spring.datasource.url=${DATABASE_URL}
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}

# Performance
spring.jpa.show-sql=false
spring.datasource.hikari.maximum-pool-size=20

# Security
management.endpoints.web.exposure.include=health,metrics
```

### Environment Variable Configuration

```bash
# Production Environment Variables
export DATABASE_URL="jdbc:postgresql://prod-db:5432/ai_assistant_poc"
export DB_USERNAME="app_user"
export DB_PASSWORD="secure_password"
export SPRING_PROFILES_ACTIVE="production"
export JAVA_OPTS="-Xmx512m -Xms256m"
```

## Docker Configuration

### Database Container
```yaml
# docker-compose.yml
version: '3.8'
services:
  postgres:
    image: postgres:13
    environment:
      POSTGRES_DB: ai_assistant_poc
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: 102938
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./src/main/resources/schema.sql:/docker-entrypoint-initdb.d/schema.sql

  app:
    build: .
    ports:
      - "8080:8080"
    depends_on:
      - postgres
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/ai_assistant_poc
      SPRING_PROFILES_ACTIVE: production

volumes:
  postgres_data:
```

### Application Dockerfile
```dockerfile
FROM openjdk:17-jre-slim

COPY target/ai-documentation-assistant-poc-1.0-SNAPSHOT.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "/app.jar"]
```

## Best Practices

### 1. Configuration Security
- Use environment variables for sensitive data
- Never commit credentials to version control
- Use configuration encryption for production
- Implement proper secret management

### 2. Connection Management
- Configure appropriate pool sizes
- Monitor connection usage
- Implement connection leak detection
- Use connection validation

### 3. Performance Tuning
- Optimize connection pool settings
- Monitor database performance
- Implement proper caching strategies
- Use connection multiplexing when needed

### 4. Monitoring
- Implement comprehensive health checks
- Monitor key performance metrics
- Set up alerting for critical issues
- Log important operational events

## Future Security Enhancements

### Authentication and Authorization
```java
// Future: JWT-based authentication
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http
                .authorizeHttpRequests(auth -> auth
                    .requestMatchers("/api/posts").authenticated()
                    .anyRequest().permitAll())
                .oauth2ResourceServer(oauth2 -> oauth2.jwt())
                .build();
    }
}
```

### Rate Limiting
```java
// Future: API rate limiting
@Component
public class RateLimitFilter implements Filter {
    
    private final RedisTemplate<String, String> redisTemplate;
    
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, 
                        FilterChain chain) throws IOException, ServletException {
        // Implement rate limiting logic
    }
}
```

### Input Sanitization
```java
// Future: Enhanced input validation
@Component
public class InputSanitizer {
    
    public String sanitizeInput(String input) {
        return Jsoup.clean(input, Whitelist.basicWithImages());
    }
}
```

## Related Pages
- **Previous**: [Data Access Patterns](Data-Access-Patterns) - Understanding data access layer
- **Next**: [Monitoring & Best Practices](Monitoring-and-Best-Practices) - Operational excellence
- **See Also**: [Error Handling & Data Integrity](Error-Handling-and-Data-Integrity) - Error management strategies
