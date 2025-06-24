Here's the updated page content with the new information integrated:

```markdown
This page documents the OpenAPI specification, API contracts, and how external systems consume data from the AI Documentation Assistant POC.

## OpenAPI Specification

The API contract is defined in `src/main/resources/api.yaml` and serves as the single source of truth for all external interfaces.

### API Overview

```yaml
openapi: 3.0.0
info:
  title: AI Documentation Assistant POC API
  description: API for the AI Documentation Assistant proof of concept
  version: 1.0.0
servers:
  - url: http://localhost:8080
    description: Development server
```

## Posts API

### Get All Posts Endpoint

```yaml
paths:
  /api/posts:
    get:
      summary: Get all posts
      description: Retrieve all posts from the database
      operationId: getAllPosts
      tags:
        - posts
      responses:
        '200':
          description: List of posts retrieved successfully
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Post'
        '500':
          description: Internal server error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
```

#### Request Details
- **Method**: `GET`
- **Path**: `/api/posts`
- **Parameters**: None (currently)
- **Authentication**: None (currently)

#### Response Format
```json
[
  {
    "id": 1,
    "title": "Sample Post Title",
    "subtitle": "Sample Post Subtitle", 
    "content": "This is the content of the post...",
    "createdAt": "2025-06-19T10:30:00Z",
    "updatedAt": "2025-06-19T10:30:00Z"
  }
]
```

## Data Schemas

### Post Schema

The Post schema defines the structure for all post-related data exchanges.

```yaml
Post:
  type: object
  properties:
    id:
      type: integer
      format: int64
      description: Unique identifier for the post
    title:
      type: string
      description: Title of the post
    subtitle:
      type: string
      description: Subtitle of the post
    content:
      type: string
      description: Content of the post
    createdAt:
      type: string
      format: date-time
      description: Timestamp when the post was created
    updatedAt:
      type: string
      format: date-time
      description: Timestamp when the post was last updated
  required:
    - id
    - title
    - content
```

#### Field Specifications

| Field | Type | Required | Format | Description | Constraints |
|-------|------|----------|--------|-------------|-------------|
| `id` | `integer` | ✅ | `int64` | Unique post identifier | Auto-generated, immutable |
| `title` | `string` | ✅ | - | Post title | Max 255 characters |
| `subtitle` | `string` | ❌ | - | Post subtitle | Max 500 characters, nullable |
| `content` | `string` | ✅ | - | Post content | Unlimited length |
| `createdAt` | `string` | ❌ | `date-time` | Creation timestamp | ISO 8601 format, UTC |
| `updatedAt` | `string` | ❌ | `date-time` | Last update timestamp | ISO 8601 format, UTC |

### ErrorResponse Schema

Standardized error response format for all API errors.

```yaml
ErrorResponse:
  type: object
  properties:
    error:
      type: string
      description: Error message
    errorCode:
      type: string
      description: Error code for programmatic handling
    timestamp:
      type: string
      format: date-time
      description: Timestamp when the error occurred
  required:
    - error
    - errorCode
    - timestamp
```

#### Error Response Example
```json
{
  "error": "Internal server error",
  "errorCode": "INTERNAL_SERVER_ERROR",
  "timestamp": "2025-06-19T10:30:00Z"
}
```

## Controller Implementation

The controller implements the generated API interface to ensure contract compliance.

### Implementation Pattern

```java
@RestController
@RequiredArgsConstructor
public class PostController implements PostsApi {
    
    private final PostService postService;
    
    @Override
    public ResponseEntity<List<Post>> getAllPosts() {
        List<Post> posts = postService.getAllPosts();
        return ResponseEntity.ok(posts);
    }
}
```

### Key Implementation Details

#### Interface Compliance
```java
// Controller MUST implement generated interface
public class PostController implements PostsApi {
```

**Benefits:**
- Compile-time contract validation
- Automatic request/response mapping
- Consistent HTTP status codes
- Built-in parameter validation

#### Service Integration
```java
private final PostService postService;
```

**Pattern:**
- Controllers delegate to services
- Business logic stays in service layer
- Controllers handle only HTTP concerns

#### Response Handling
```java
return ResponseEntity.ok(posts);
```

**Features:**
- Explicit HTTP status control
- Type-safe response bodies
- Header management capability

## Data Consumption Patterns

### Client Integration Examples

#### JavaScript/TypeScript Client
```typescript
interface Post {
  id: number;
  title: string;
  subtitle?: string;
  content: string;
  createdAt?: string;
  updatedAt?: string;
}

interface ErrorResponse {
  error: string;
  errorCode: string;
  timestamp: string;
}

async function getAllPosts(): Promise<Post[]> {
  const response = await fetch('/api/posts');
  
  if (!response.ok) {
    const error: ErrorResponse = await response.json();
    throw new Error(`${error.errorCode}: ${error.error}`);
  }
  
  return response.json();
}
```

#### Java Client
```java
// Using generated client from OpenAPI
PostsApi postsApi = new PostsApi();
List<Post> posts = postsApi.getAllPosts();

// Manual HTTP client
RestTemplate restTemplate = new RestTemplate();
ResponseEntity<Post[]> response = restTemplate.getForEntity(
    "http://localhost:8080/api/posts", 
    Post[].class
);
```

#### Python Client
```python
import requests
from typing import List, Dict
from datetime import datetime

def get_all_posts() -> List[Dict]:
    response = requests.get('http://localhost:8080/api/posts')
    
    if response.status_code != 200:
        error_data = response.json()
        raise Exception(f"{error_data['errorCode']}: {error_data['error']}")
    
    return response.json()
```

## Content Negotiation

### Supported Media Types

#### Request Headers
```http
Accept: application/json
Content-Type: application/json
```

#### Response Headers
```http
Content-Type: application/json;charset=UTF-8
```

### Character Encoding
- **Default**: UTF-8
- **Support**: Full Unicode support for international content
- **Validation**: Automatic encoding validation

## API Versioning Strategy

### Current Approach
- **Version**: 1.0.0 (in OpenAPI spec)
- **URL Versioning**: Not implemented (single version)
- **Breaking Changes**: Handled via new major versions

### Future Considerations
```yaml
# Potential versioning approaches
servers:
  - url: http://localhost:8080/v1
    description: Version 1 API
  - url: http://localhost:8080/v2
    description: Version 2 API
```

## Data Validation

### Request Validation
- **Schema Validation**: Automatic via OpenAPI
- **Type Checking**: Strong typing enforcement
- **Format Validation**: Date-time, numeric formats

### Response Validation
- **Contract Compliance**: Generated models ensure compliance
- **Required Fields**: Automatic validation of required properties
- **Type Safety**: Compile-time type checking

## Performance Considerations

### Response Size
- **Current**: Full object serialization
- **Optimization**: Consider field selection for large datasets
- **Pagination**: Not implemented (consider for future)

### Caching Headers
```http
# Potential caching strategy
Cache-Control: public, max-age=300
ETag: "version-hash"
Last-Modified: Wed, 19 Jun 2025 10:30:00 GMT
```

## Security Considerations

### Current Implementation
- **Authentication**: None (development phase)
- **Authorization**: None (development phase)
- **Input Validation**: OpenAPI schema validation

### Future Enhancements
```yaml
# Potential security additions
security:
  - bearerAuth: []

components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
```

## Error Handling for Consumers

### HTTP Status Codes

| Status | Meaning | When Used |
|--------|---------|-----------|
| `200` | OK | Successful data retrieval |
| `400` | Bad Request | Invalid request format |
| `500` | Internal Server Error | Server-side errors |

### Error Response Handling
```javascript
// Client-side error handling
try {
  const posts = await getAllPosts();
  // Handle success
} catch (error) {
  if (error.response?.status === 500) {
    console.error('Server error:', error.response.data.error);
  } else {
    console.error('Request failed:', error.message);
  }
}
```

## Testing the API

### Manual Testing
```bash
# Get all posts
curl -X GET http://localhost:8080/api/posts \
  -H "Accept: application/json"
```

### Integration Testing
```java
@Test
public void shouldReturnAllPosts() {
    mockMvc.perform(get("/api/posts")
            .accept(MediaType.APPLICATION_JSON))
            .andExpect(status().isOk())
            .andExpect(content().contentType(MediaType.APPLICATION_JSON))
            .andExpect(jsonPath("$").isArray());
}
```

## Related Pages
- **Previous**: [Data Transformation Layers](Data-Transformation-Layers) - Understanding data preparation
- **Next**: [Error Handling & Data Integrity](Error-Handling-and-Data-Integrity) - Handling API errors
- **See Also**: [Monitoring & Best Practices](Monitoring-and-Best-Practices) - API monitoring and optimization

*Last updated: [Current Timestamp]*
```