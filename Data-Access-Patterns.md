Here is the updated page content with the new content integrated:

# AI Documentation Assistant POC: Data Access Patterns

**Last Updated:** 2023-06-01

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
    entity.setSubtitle(request.getSubtitle()); // NEW: Set subtitle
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
    
    // NEW: Validate subtitle length
    if (request.getSubtitle() != null && request.getSubtitle().length() > 500) {
        throw new IllegalArgumentException("Subtitle cannot exceed 500 characters");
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
    entity.setSubtitle(request.getSubtitle()); // NEW: Update subtitle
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
    
    // NEW: Update subtitle if provided
    if (request.getSubtitle() != null) {
        entity.setSubtitle(request.getSubtitle());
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
            throw new ServiceException("