Here is the updated page content with the new documentation integrated:

```
This page documents the complete database schema for the AI Documentation Assistant POC, including table structures, column specifications, and data governance rules.

## Posts Table

The `posts` table is the primary data entity in this application, designed to store blog-like posts or documentation entries.

### Table Definition

```sql
CREATE TABLE IF NOT EXISTS posts (
    id BIGSERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    subtitle VARCHAR(500), -- NEW COLUMN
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
| `subtitle` | `VARCHAR(500)` | Nullable | Store the subtitle text for a post | NEW COLUMN: Up to 500 characters, optional |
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
- **Subtitle Limitation**: 500 characters allows for a concise subtitle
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

## 1. SUMMARY

This change introduces a new `subtitle` field to the `Post` entity, along with the necessary modifications to the database schema, API specification, and service layer mapping. The commit message suggests that the purpose is to allow storing and exposing a subtitle for each post in addition to the title and content.

**Business Context:** Adding a subtitle field can provide more flexibility in structuring and presenting post content. It may be used for better organization, summarizing key points, or improving the overall readability and aesthetics of posts.

## 2. DATABASE SCHEMA CHANGES

A new column `subtitle` of type `VARCHAR(500)` has been added to the `posts` table in the database schema:

| Column Name | Data Type | Constraints | Purpose |
|-------------|-----------|--------------|---------|
| subtitle    | VARCHAR(500) | Nullable | Store the subtitle text for a post |

- The `VARCHAR(500)` data type allows storing up to 500 characters, which should be sufficient for most subtitle use cases.
- The column is nullable, meaning a post can exist without a subtitle.
- No indexes or foreign key relationships were added for this column.

## 3. DATA QUERY CHANGES

No explicit SQL query changes were included in this commit. However, any existing queries that retrieve or manipulate post data may need to be updated to include the `subtitle` column if required.

## 4. DATA FLOW AND USAGE

The changes in `PostService.java` suggest that the `subtitle` field is now part of the data mapping between the entity and API model layers:

- In the `toApiModel` method, the `subtitle` value from the entity is set on the API model object.
- This means the subtitle data will be included when post data is transmitted to consumers of the API.

No other business logic or data processing related to the `subtitle` field was included in this commit.

## 5. API AND CONSUMER IMPACT

The API specification (`api.yaml`) has been updated to include the `subtitle` field in the `Post` model:

```yaml
components:
  schemas:
    Post:
      properties:
        subtitle:
          type: string
          description: Subtitle of the post
```

This change introduces a new field in the API response structure for post data. Existing API consumers that expect the `Post` model will need to be updated to handle the `subtitle` field or risk compatibility issues.

## 6. DATA GOVERNANCE NOTES

- The `subtitle` field represents additional descriptive text for a post, complementing the `title` and `content` fields.
- No specific data quality or validation rules were defined for this field, beyond the database column constraints.
- Access patterns and security considerations would likely follow the same rules as the existing `title` and `content` fields, as no additional changes were made in this regard.

In summary, this change enhances the data model for posts by adding a `subtitle` field, which can be leveraged by the application and API consumers to provide more structured and descriptive content presentation.

*Last Updated: [Current Timestamp]*
```