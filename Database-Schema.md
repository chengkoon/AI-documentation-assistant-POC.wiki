This page documents the complete database schema for the AI Documentation Assistant POC, including table structures, column specifications, and data governance rules.

## Posts Table

The `posts` table is the primary data entity in this application, designed to store blog-like posts or documentation entries.

### Table Definition

```sql
CREATE TABLE IF NOT EXISTS posts (
    id BIGSERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    content TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Column Specifications

| Column | Type | Constraints | Description | Business Logic |
|--------|------|-------------|-------------|----------------|
| `id` | `BIGSERIAL` | `PRIMARY KEY` | Unique identifier for each post | Auto-generated, immutable, serves as the primary reference |
| `title` | `VARCHAR(255)` | `NOT NULL` | The title/heading of the post | Limited to 255 characters, required field for all posts |
| `content` | `TEXT` | `NOT NULL` | The main content/body of the post | Unlimited text length, supports documentation content |
| `created_at` | `TIMESTAMP` | `DEFAULT CURRENT_TIMESTAMP` | Timestamp when the post was created | Automatically set on insert, immutable |
| `updated_at` | `TIMESTAMP` | `DEFAULT CURRENT_TIMESTAMP` | Timestamp when the post was last modified | Updated automatically on any modification |

## Data Governance Rules

### Primary Key Strategy
- Uses PostgreSQL's `BIGSERIAL` for auto-incrementing 64-bit integers
- Provides sufficient capacity for large-scale applications
- Ensures uniqueness and immutability

### Audit Trail
- Both `created_at` and `updated_at` provide complete temporal tracking
- Timestamps are automatically managed by the database
- Enables full audit capabilities for compliance

### Content Constraints
- **Title Limitation**: 255 characters ensures UI compatibility and reasonable display
- **Content Flexibility**: `TEXT` type supports unlimited length documentation
- **Required Fields**: All core business data (`title`, `content`) must be present

### Data Integrity
- `NOT NULL` constraints prevent incomplete records
- Default timestamps ensure temporal data is always available
- Primary key constraint guarantees entity uniqueness

## Schema Evolution Considerations

### Current Design Benefits
- **Simplicity**: Single table design for rapid prototyping
- **Flexibility**: TEXT content supports various documentation formats
- **Auditability**: Built-in timestamp tracking

### Future Enhancements
Consider these additions as the application grows:

```sql
-- Potential schema additions
ALTER TABLE posts ADD COLUMN author_id BIGINT;
ALTER TABLE posts ADD COLUMN category VARCHAR(100);
ALTER TABLE posts ADD COLUMN tags TEXT[];
ALTER TABLE posts ADD COLUMN status VARCHAR(50) DEFAULT 'DRAFT';
ALTER TABLE posts ADD COLUMN version INTEGER DEFAULT 1;
```

### Migration Strategy
- Use `spring.jpa.hibernate.ddl-auto=validate` to ensure schema consistency
- Maintain explicit SQL schema files for version control
- Test migrations on development environment first

## Database Configuration

The application uses these key database settings:

```properties
# Primary Database Connection
spring.datasource.url=jdbc:postgresql://localhost:5432/ai_assistant_poc
spring.datasource.driver-class-name=org.postgresql.Driver

# Schema Management
spring.sql.init.mode=always
spring.sql.init.schema-locations=classpath:schema.sql
spring.jpa.hibernate.ddl-auto=validate
```

## Related Pages
- **Next**: [Data Transformation Layers](Data-Transformation-Layers) - How this schema maps to application objects
- **See Also**: [Configuration & Security](Configuration-and-Security) - Database connection and security settings
