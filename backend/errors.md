# 🚨 Error Handling System

## Overview
Structured error logging with GraphQL error formatting and development-friendly messages.

## Error Categories
- **Validation Errors** - Zod input validation
- **Business Logic Errors** - Custom `throwGraphQLError`
- **Database Errors** - Prisma operations
- **System Errors** - Server issues

## Usage Examples

### Business Logic Errors
```typescript
import { throwGraphQLError } from "@/core/domain/utils/errors";

if (existingUser) {
  throwGraphQLError("Email already exists", "EMAIL_EXISTS", "email");
}
```

### Validation Errors (Automatic)
```typescript
const CreateUserSchema = z.object({
  email: z.string().email("Invalid email format"),
  name: z.string().min(1, "Name is required"),
});

const validatedInput = CreateUserSchema.parse(input);
```

## GraphQL Error Response
```json
{
  "errors": [
    {
      "message": "Email already exists",
      "extensions": {
        "code": "EMAIL_EXISTS",
        "field": "email",
        "timestamp": "2024-01-01T00:00:00.000Z"
      },
      "path": ["createUser"]
    }
  ]
}
```

## Development Logging
```typescript
// Apollo Server formatError hook
formatError: (formattedError, error) => {
  if (process.env.NODE_ENV === 'development') {
    console.error('🚨 GraphQL Error:', {
      message: formattedError.message,
      code: formattedError.extensions?.code,
      path: formattedError.path,
      stack: error instanceof Error ? error.stack : undefined,
    });
  }
  return formattedError;
}
```

## Best Practices
- Use Zod for validation errors
- Use `throwGraphQLError` for business logic
- Provide clear, user-friendly messages
- Log errors in development mode
- Use consistent error codes (UPPER_CASE)
