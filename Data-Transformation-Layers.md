This page documents how data flows through different application layers and the transformations that occur between the database and external APIs.

## Transformation Architecture

The application uses a three-layer transformation approach:

```
Database Schema → JPA Entity → API Model → External Consumer
```

Each layer serves a specific purpose and handles different concerns.

## Layer 1: JPA Entity (`com.aiassistant.entity.Post`)

The JPA entity represents the database schema as Java objects and handles persistence concerns.

### Entity Implementation

```java
@Entity
@Table(name = "posts")
@Data
public class Post {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(name = "title", nullable = false)
    private String title;
    
    @Column(name = "content", nullable = false, columnDefinition = "TEXT")
    private String content;
    
    @Column(name = "created_at")
    private LocalDateTime createdAt;
    
    @Column(name = "updated_at")
    private LocalDateTime updatedAt;
    
    @PrePersist
    protected void onCreate() {
        createdAt = LocalDateTime.now();
        updatedAt = LocalDateTime.now();
    }
    
    @PreUpdate
    protected void onUpdate() {
        updatedAt = LocalDateTime.now();
    }
}
```

### Entity Layer Responsibilities

| Aspect | Implementation | Purpose |
|--------|----------------|---------|
| **Database Mapping** | JPA annotations (`@Entity`, `@Column`) | Maps Java objects to database tables |
| **Lifecycle Management** | `@PrePersist`, `@PreUpdate` callbacks | Automatic timestamp management |
| **Data Types** | `LocalDateTime` for timestamps | Database-native temporal handling |
| **Constraints** | `nullable = false` mappings | Enforces database constraints in Java |

### Key Governance Features

- **Immutable ID**: Uses `IDENTITY` generation strategy
- **Automatic Timestamps**: Managed by JPA lifecycle callbacks
- **Type Safety**: Strong typing prevents data corruption
- **Database Consistency**: Direct mapping ensures schema alignment

## Layer 2: API Model (`com.aiassistant.api.model.Post`)

The API model is auto-generated from OpenAPI specification and represents the external contract.

### Generated Model Structure

```java
// Generated from OpenAPI specification
public class Post {
    private Long id;
    private String title;
    private String content;
    private OffsetDateTime createdAt;
    private OffsetDateTime updatedAt;
    
    // Generated getters/setters
}
```

### API Model Characteristics

| Aspect | Implementation | Benefit |
|--------|----------------|---------|
| **Code Generation** | Auto-generated from `api.yaml` | Ensures API contract compliance |
| **Temporal Types** | `OffsetDateTime` | Timezone-aware timestamps |
| **Immutable Contract** | Generated code | Prevents accidental API changes |
| **Validation** | OpenAPI schema validation | Input/output validation |

## Layer 3: Service Layer Transformation

The service layer handles the critical transformation between internal entities and external API models.

### Transformation Implementation

```java
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class PostService {
    
    private final PostRepository postRepository;
    
    public List<com.aiassistant.api.model.Post> getAllPosts() {
        List<com.aiassistant.entity.Post> entities = postRepository.findAll();
        return entities.stream()
                .map(this::convertToApiModel)
                .collect(Collectors.toList());
    }
    
    private com.aiassistant.api.model.Post convertToApiModel(com.aiassistant.entity.Post entity) {
        com.aiassistant.api.model.Post post = new com.aiassistant.api.model.Post();
        post.setId(entity.getId());
        post.setTitle(entity.getTitle());
        post.setContent(entity.getContent());
        
        // Critical timezone conversion
        if (entity.getCreatedAt() != null) {
            post.setCreatedAt(entity.getCreatedAt().atOffset(ZoneOffset.UTC));
        }
        
        if (entity.getUpdatedAt() != null) {
            post.setUpdatedAt(entity.getUpdatedAt().atOffset(ZoneOffset.UTC));
        }
        
        return post;
    }
}
```

### Transformation Logic Details

#### Timezone Handling
```java
// Database: LocalDateTime (no timezone info)
LocalDateTime dbTimestamp = entity.getCreatedAt();

// API: OffsetDateTime (UTC normalized)
OffsetDateTime apiTimestamp = dbTimestamp.atOffset(ZoneOffset.UTC);
```

**Why This Matters:**
- **Database**: Stores local timestamps for performance
- **API**: Provides UTC timestamps for global consistency
- **Clients**: Can convert to their local timezone

#### Null Safety
```java
if (entity.getCreatedAt() != null) {
    post.setCreatedAt(entity.getCreatedAt().atOffset(ZoneOffset.UTC));
}
```

**Protection Against:**
- Null pointer exceptions
- Partial data corruption
- Invalid timestamp conversions

#### Type Safety
- Maintains strong typing throughout transformation
- Prevents implicit type conversions
- Ensures compile-time validation

## Data Flow Examples

### Read Operation Flow

1. **Controller Request**
   ```java
   @Override
   public ResponseEntity<List<Post>> getAllPosts() {
   ```

2. **Service Retrieval**
   ```java
   List<com.aiassistant.entity.Post> entities = postRepository.findAll();
   ```

3. **Transformation**
   ```java
   return entities.stream().map(this::convertToApiModel).collect(Collectors.toList());
   ```

4. **Response**
   ```java
   return ResponseEntity.ok(posts);
   ```

### Data at Each Stage

| Stage | Type | Timestamp Format | Example |
|-------|------|------------------|---------|
| **Database** | `entity.Post` | `LocalDateTime` | `2025-06-19T10:30:00` |
| **Service** | Converting | Both types | Transformation in progress |
| **API** | `api.model.Post` | `OffsetDateTime` | `2025-06-19T10:30:00Z` |
| **JSON Response** | Serialized | ISO 8601 | `"2025-06-19T10:30:00Z"` |

## Best Practices for Transformations

### 1. Separation of Concerns
- **Entities**: Handle persistence concerns only
- **API Models**: Handle external contract concerns only
- **Services**: Handle business logic and transformation

### 2. Null Safety
```java
// Always check for null before transformation
if (entity.getField() != null) {
    apiModel.setField(transform(entity.getField()));
}
```

### 3. Type Safety
```java
// Use explicit types to prevent confusion
com.aiassistant.entity.Post entity = repository.findById(id);
com.aiassistant.api.model.Post apiModel = convertToApiModel(entity);
```

### 4. Immutability
```java
// Create new objects rather than modifying existing ones
com.aiassistant.api.model.Post post = new com.aiassistant.api.model.Post();
```

## Common Transformation Patterns

### Adding New Fields
When adding new database columns:

1. **Update Entity**
   ```java
   @Column(name = "new_field")
   private String newField;
   ```

2. **Update API Model** (via OpenAPI spec)
   ```yaml
   newField:
     type: string
     description: Description of new field
   ```

3. **Update Transformation**
   ```java
   if (entity.getNewField() != null) {
       post.setNewField(entity.getNewField());
   }
   ```

### Handling Complex Types
For complex transformations:

```java
// Example: Converting JSON strings to objects
if (entity.getMetadataJson() != null) {
    try {
        Metadata metadata = objectMapper.readValue(entity.getMetadataJson(), Metadata.class);
        post.setMetadata(metadata);
    } catch (JsonProcessingException e) {
        log.warn("Failed to parse metadata for post {}", entity.getId());
        // Handle gracefully
    }
}
```

## Related Pages
- **Previous**: [Database Schema](Database-Schema) - Understanding the source data structure
- **Next**: [API Contract & Data Consumption](API-Contract-and-Data-Consumption) - How transformed data is consumed
- **See Also**: [Error Handling & Data Integrity](Error-Handling-and-Data-Integrity) - Handling transformation failures
