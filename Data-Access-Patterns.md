This page documents the repository patterns, transaction management, and CRUD operations used in the AI Documentation Assistant POC for consistent and reliable data access.

## Repository Architecture

The application uses Spring Data JPA repository pattern for standardized data access with consistent CRUD operations and transaction management.

### Repository Interface

```java
@Repository
public interface PostRepository extends JpaRepository<Post, Long> {
    // Inherits standard CRUD operations:
    // - findAll(): List<Post>
    // - findById(Long id): Optional<Post>
    // - save(Post entity): Post
    // - deleteById(Long id): void
    // - count(): long
    // - existsById(Long id): boolean
}
```

### Inherited Operations

| Method | Return Type | Description | Usage |
|--------|-------------|-------------|-------|
| `findAll()` | `List<Post>` | Retrieve all posts | Service layer data fetching |
| `findById(Long id)` | `Optional<Post>` | Find post by ID | Single post retrieval |
| `save(Post entity)` | `Post` | Save or update post | Create/update operations |
| `deleteById(Long id)` | `void` | Delete post by ID | Post removal |
| `count()` | `long` | Count total posts | Pagination, metrics |
| `existsById(Long id)` | `boolean` | Check if post exists | Validation checks |

## Transaction Management

### Service Layer Transaction Configuration

```java
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)  // Default to read-only transactions
public class PostService {
    
    private final PostRepository postRepository;
    
    // Read operations use default read-only transaction
    public List<com.aiassistant.api.model.Post> getAllPosts() {
        List<com.aiassistant.entity.Post> entities = postRepository.findAll();
        return entities.stream()
                .map(this::convertToApiModel)
                .collect(Collectors.toList());
    }
    
    // Write operations explicitly override with read-write transaction
    @Transactional  // Enables read-write transaction
    public com.aiassistant.api.model.Post createPost(CreatePostRequest request) {
        com.aiassistant.entity.Post entity = new com.aiassistant.entity.Post();
        entity.setTitle(request.getTitle());
        entity.setContent(request.getContent());
        
        com.aiassistant.entity.Post savedEntity = postRepository.save(entity);
        return convertToApiModel(savedEntity);
    }
}
```

### Transaction Boundaries

#### Read-Only Transactions
- **Default for Service**: `@Transactional(readOnly = true)`
- **Benefits**: Performance optimization, connection pool efficiency
- **Usage**: All query operations

#### Read-Write Transactions
- **Explicit Override**: `@Transactional` on write methods
- **Benefits**: ACID compliance, data consistency
- **Usage**: Create, update, delete operations

### Transaction Properties

```java
@Transactional(
    isolation = Isolation.READ_COMMITTED,  // Default isolation level
    propagation = Propagation.REQUIRED,   // Join existing or create new
    timeout = 30,                         // 30 second timeout
    rollbackFor = Exception.class         // Rollback on any exception
)
public Post updatePost(Long id, UpdatePostRequest request) {
    // Implementation with full transaction control
}
```

## CRUD Operation Patterns

### Create Operations

#### Basic Create Pattern
```java
@Transactional
public com.aiassistant.api.model.Post createPost(CreatePostRequest request) {
    // 1. Validate input
    validateCreateRequest(request);
    
    // 2. Create entity
    com.aiassistant.entity.Post entity = new com.aiassistant.entity.Post();
    entity.setTitle(request.getTitle());
    entity.setContent(request.getContent());
    // Timestamps set automatically by @PrePersist
    
    // 3. Save to database
    com.aiassistant.entity.Post savedEntity = postRepository.save(entity);
    
    // 4. Convert to API model
    return convertToApiModel(savedEntity);
}
```

#### Create with Validation
```java
private void validateCreateRequest(CreatePostRequest request) {
    if (request.getTitle() == null || request.getTitle().trim().isEmpty()) {
        throw new IllegalArgumentException("Title cannot be empty");
    }
    
    if (request.getTitle().length() > 255) {
        throw new IllegalArgumentException("Title cannot exceed 255 characters");
    }
    
    if (request.getContent() == null || request.getContent().trim().isEmpty()) {
        throw new IllegalArgumentException("Content cannot be empty");
    }
}
```

### Read Operations

#### Single Entity Retrieval
```java
public com.aiassistant.api.model.Post getPostById(Long id) {
    Optional<com.aiassistant.entity.Post> optionalEntity = postRepository.findById(id);
    
    if (optionalEntity.isEmpty()) {
        throw new EntityNotFoundException("Post not found with ID: " + id);
    }
    
    return convertToApiModel(optionalEntity.get());
}
```

#### List Operations
```java
public List<com.aiassistant.api.model.Post> getAllPosts() {
    List<com.aiassistant.entity.Post> entities = postRepository.findAll();
    
    return entities.stream()
            .map(this::convertToApiModel)
            .collect(Collectors.toList());
}
```

#### Paginated Operations (Future Enhancement)
```java
public Page<com.aiassistant.api.model.Post> getAllPosts(Pageable pageable) {
    Page<com.aiassistant.entity.Post> entityPage = postRepository.findAll(pageable);
    
    return entityPage.map(this::convertToApiModel);
}
```

### Update Operations

#### Full Update Pattern
```java
@Transactional
public com.aiassistant.api.model.Post updatePost(Long id, UpdatePostRequest request) {
    // 1. Retrieve existing entity
    com.aiassistant.entity.Post entity = postRepository.findById(id)
            .orElseThrow(() -> new EntityNotFoundException("Post not found with ID: " + id));
    
    // 2. Update fields
    entity.setTitle(request.getTitle());
    entity.setContent(request.getContent());
    // updatedAt automatically set by @PreUpdate
    
    // 3. Save changes
    com.aiassistant.entity.Post savedEntity = postRepository.save(entity);
    
    // 4. Return updated API model
    return convertToApiModel(savedEntity);
}
```

#### Partial Update Pattern
```java
@Transactional
public com.aiassistant.api.model.Post patchPost(Long id, PatchPostRequest request) {
    com.aiassistant.entity.Post entity = postRepository.findById(id)
            .orElseThrow(() -> new EntityNotFoundException("Post not found with ID: " + id));
    
    // Update only provided fields
    if (request.getTitle() != null) {
        entity.setTitle(request.getTitle());
    }
    
    if (request.getContent() != null) {
        entity.setContent(request.getContent());
    }
    
    com.aiassistant.entity.Post savedEntity = postRepository.save(entity);
    return convertToApiModel(savedEntity);
}
```

### Delete Operations

#### Safe Delete Pattern
```java
@Transactional
public void deletePost(Long id) {
    // 1. Verify entity exists
    if (!postRepository.existsById(id)) {
        throw new EntityNotFoundException("Post not found with ID: " + id);
    }
    
    // 2. Delete entity
    postRepository.deleteById(id);
    
    // 3. Log deletion for audit
    log.info("Deleted post with ID: {}", id);
}
```

#### Batch Delete Pattern
```java
@Transactional
public void deletePosts(List<Long> ids) {
    List<com.aiassistant.entity.Post> existingPosts = postRepository.findAllById(ids);
    
    if (existingPosts.size() != ids.size()) {
        throw new IllegalArgumentException("Some posts not found");
    }
    
    postRepository.deleteAllById(ids);
    log.info("Deleted {} posts", ids.size());
}
```

## Query Patterns

### Custom Query Methods

#### Method Name Queries
```java
@Repository
public interface PostRepository extends JpaRepository<Post, Long> {
    
    // Find by title (exact match)
    List<Post> findByTitle(String title);
    
    // Find by title containing text (case-insensitive)
    List<Post> findByTitleContainingIgnoreCase(String titlePart);
    
    // Find posts created after date
    List<Post> findByCreatedAtAfter(LocalDateTime date);
    
    // Find posts by title and created date range
    List<Post> findByTitleContainingAndCreatedAtBetween(
        String title, LocalDateTime startDate, LocalDateTime endDate);
        
    // Count posts by title pattern
    long countByTitleContaining(String titlePart);
    
    // Check existence by title
    boolean existsByTitle(String title);
}
```

#### Custom JPQL Queries
```java
@Repository
public interface PostRepository extends JpaRepository<Post, Long> {
    
    @Query("SELECT p FROM Post p WHERE p.title LIKE %:keyword% OR p.content LIKE %:keyword%")
    List<Post> findByKeyword(@Param("keyword") String keyword);
    
    @Query("SELECT p FROM Post p WHERE p.createdAt >= :startDate ORDER BY p.createdAt DESC")
    List<Post> findRecentPosts(@Param("startDate") LocalDateTime startDate);
    
    @Modifying
    @Query("UPDATE Post p SET p.title = :title WHERE p.id = :id")
    int updateTitle(@Param("id") Long id, @Param("title") String title);
}
```

#### Native SQL Queries
```java
@Repository
public interface PostRepository extends JpaRepository<Post, Long> {
    
    @Query(value = "SELECT * FROM posts WHERE title ILIKE %:keyword%", nativeQuery = true)
    List<Post> findByTitleNative(@Param("keyword") String keyword);
    
    @Query(value = "SELECT COUNT(*) FROM posts WHERE created_at > :date", nativeQuery = true)
    long countRecentPosts(@Param("date") LocalDateTime date);
}
```

## Data Access Error Handling

### Repository Exception Handling

```java
@Service
public class PostService {
    
    public List<com.aiassistant.api.model.Post> getAllPosts() {
        try {
            List<com.aiassistant.entity.Post> entities = postRepository.findAll();
            return entities.stream()
                    .map(this::convertToApiModel)
                    .collect(Collectors.toList());
                    
        } catch (DataAccessException ex) {
            log.error("Database access error while retrieving posts", ex);
            throw new ServiceException("Unable to retrieve posts", ex);
        }
    }
    
    @Transactional
    public com.aiassistant.api.model.Post createPost(CreatePostRequest request) {
        try {
            com.aiassistant.entity.Post entity = createEntityFromRequest(request);
            com.aiassistant.entity.Post savedEntity = postRepository.save(entity);
            return convertToApiModel(savedEntity);
            
        } catch (DataIntegrityViolationException ex) {
            log.error("Data integrity violation while creating post", ex);
            throw new ServiceException("Unable to create post due to data constraint violation", ex);
            
        } catch (DataAccessException ex) {
            log.error("Database access error while creating post", ex);
            throw new ServiceException("Unable to create post", ex);
        }
    }
}
```

### Common Exception Types

| Exception | Cause | Handling Strategy |
|-----------|-------|-------------------|
| `DataIntegrityViolationException` | Constraint violations | Return 400 Bad Request with validation error |
| `OptimisticLockingFailureException` | Concurrent updates | Retry or return 409 Conflict |
| `DataAccessResourceFailureException` | Database connectivity | Return 503 Service Unavailable |
| `QueryTimeoutException` | Long-running queries | Return 408 Request Timeout |

## Performance Optimization

### Query Optimization

#### Lazy Loading Configuration
```java
@Entity
@Table(name = "posts")
public class Post {
    
    // Lazy loading for related entities (future enhancement)
    @OneToMany(mappedBy = "post", fetch = FetchType.LAZY)
    private List<Comment> comments;
    
    // Eager loading for critical relationships
    @ManyToOne(fetch = FetchType.EAGER)
    private User author;
}
```

#### Batch Operations
```java
@Transactional
public List<com.aiassistant.api.model.Post> createPosts(List<CreatePostRequest> requests) {
    List<com.aiassistant.entity.Post> entities = requests.stream()
            .map(this::createEntityFromRequest)
            .collect(Collectors.toList());
    
    // Batch save for better performance
    List<com.aiassistant.entity.Post> savedEntities = postRepository.saveAll(entities);
    
    return savedEntities.stream()
            .map(this::convertToApiModel)
            .collect(Collectors.toList());
}
```

#### Connection Pool Optimization
```properties
# HikariCP connection pool settings
spring.datasource.hikari.maximum-pool-size=10
spring.datasource.hikari.minimum-idle=5
spring.datasource.hikari.idle-timeout=30000
spring.datasource.hikari.connection-timeout=30000
spring.datasource.hikari.max-lifetime=1800000
spring.datasource.hikari.leak-detection-threshold=60000
```

## Testing Data Access Layer

### Repository Testing

```java
@DataJpaTest
public class PostRepositoryTest {
    
    @Autowired
    private TestEntityManager entityManager;
    
    @Autowired
    private PostRepository postRepository;
    
    @Test
    public void shouldFindPostByTitle() {
        // Given
        Post post = new Post();
        post.setTitle("Test Title");
        post.setContent("Test Content");
        entityManager.persistAndFlush(post);
        
        // When
        List<Post> found = postRepository.findByTitle("Test Title");
        
        // Then
        assertThat(found).hasSize(1);
        assertThat(found.get(0).getTitle()).isEqualTo("Test Title");
    }
    
    @Test
    public void shouldCountPostsByTitleContaining() {
        // Given
        entityManager.persistAndFlush(createPost("Java Tutorial"));
        entityManager.persistAndFlush(createPost("Spring Boot Guide"));
        entityManager.persistAndFlush(createPost("JavaScript Basics"));
        
        // When
        long count = postRepository.countByTitleContaining("Java");
        
        // Then
        assertThat(count).isEqualTo(2);
    }
}
```

### Service Layer Testing

```java
@ExtendWith(MockitoExtension.class)
public class PostServiceTest {
    
    @Mock
    private PostRepository postRepository;
    
    @InjectMocks
    private PostService postService;
    
    @Test
    public void shouldReturnAllPosts() {
        // Given
        List<Post> entities = Arrays.asList(
            createEntity("Title 1", "Content 1"),
            createEntity("Title 2", "Content 2")
        );
        when(postRepository.findAll()).thenReturn(entities);
        
        // When
        List<com.aiassistant.api.model.Post> result = postService.getAllPosts();
        
        // Then
        assertThat(result).hasSize(2);
        assertThat(result.get(0).getTitle()).isEqualTo("Title 1");
        assertThat(result.get(1).getTitle()).isEqualTo("Title 2");
    }
    
    @Test
    public void shouldThrowExceptionWhenPostNotFound() {
        // Given
        when(postRepository.findById(1L)).thenReturn(Optional.empty());
        
        // When & Then
        assertThrows(EntityNotFoundException.class, () -> postService.getPostById(1L));
    }
}
```

## Best Practices

### 1. Repository Design
- **Single Responsibility**: One repository per aggregate root
- **Interface Segregation**: Separate interfaces for different query patterns
- **Consistent Naming**: Follow Spring Data naming conventions

### 2. Transaction Management
- **Read-Only Default**: Use read-only transactions for queries
- **Explicit Write Transactions**: Mark write operations explicitly
- **Proper Boundaries**: Keep transaction boundaries at service layer

### 3. Error Handling
- **Specific Exceptions**: Handle specific data access exceptions
- **Meaningful Messages**: Provide context in error messages
- **Logging**: Log errors with appropriate detail level

### 4. Performance
- **Lazy Loading**: Use lazy loading for optional relationships
- **Batch Operations**: Use batch saves for multiple entities
- **Connection Pooling**: Configure appropriate pool sizes

## Future Enhancements

### 1. Advanced Querying
- Criteria API for dynamic queries
- Specification pattern for complex filters
- Query by Example for flexible searching

### 2. Caching
- Second-level cache for frequently accessed data
- Query result caching for expensive operations
- Cache invalidation strategies

### 3. Audit Trail
- Entity audit annotations
- Automatic tracking of changes
- Historical data preservation

## Related Pages
- **Previous**: [Error Handling & Data Integrity](Error-Handling-and-Data-Integrity) - Understanding error management
- **Next**: [Configuration & Security](Configuration-and-Security) - System configuration and security
- **See Also**: [Database Schema](Database-Schema) - Understanding the underlying data structure
