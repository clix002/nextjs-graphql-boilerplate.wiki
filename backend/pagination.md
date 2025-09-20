# 📊 Pagination System

## Overview
Consistent pagination across all models with configurable page size and rich metadata.

## GraphQL Types
```graphql
input OptionsInput {
  limit: Int
  page: Int
  sort: JSON
}

type Pagination {
  totalDocs: Int!
  limit: Int!
  hasPrevPage: Boolean!
  hasNextPage: Boolean!
  totalPages: Int!
  page: Int
  prevPage: Int
  nextPage: Int
}
```

## Usage
```typescript
// Use case
async getUsersPaginated(args: QueryGetUsersPaginatedArgs, context: IContext) {
  const { options } = args;
  
  return await context.prisma.user
    .paginate({ orderBy: { createdAt: "desc" } })
    .withPages(options);
}
```

## GraphQL Query
```graphql
query GetUsers($options: OptionsInput) {
  getUsersPaginated(options: $options) {
    docs { 
      id 
      name 
      email 
    }
    info { 
      totalDocs 
      limit 
      page 
      totalPages 
      hasNextPage 
    }
  }
}
```

## CLI Registration
```bash
# Register model for pagination
pnpm clix:b paginate User
```

## Response Structure
```json
{
  "data": {
    "getUsersPaginated": {
      "docs": [...],
      "info": {
        "totalDocs": 100,
        "limit": 10,
        "page": 1,
        "totalPages": 10,
        "hasNextPage": true,
        "hasPrevPage": false
      }
    }
  }
}
```

## Best Practices
- Set reasonable limits (10-50 items per page)
- Always specify orderBy for consistent results
- Use indexes for better performance
- Register models early in development