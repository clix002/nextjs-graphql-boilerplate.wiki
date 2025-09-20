# 🏗 Backend Architecture

## Tech Stack
- **Next.js 15** - Full-stack framework
- **Apollo Server 5** - GraphQL server
- **Prisma 6** - Database ORM
- **TypeScript 5** - Type safety
- **Zod 4** - Validation

## Project Structure
```
src/
├── app/api/graphql/          # GraphQL API endpoint
├── core/
│   ├── api/graphql/          # GraphQL implementation
│   ├── database/             # Database layer
│   ├── domain/               # Domain logic
│   └── usecase/              # Use cases
└── shared/domain/schemas/    # Zod validation schemas
```

## Getting Started
```bash
# Setup database
pnpm prisma:migrate:dev
pnpm prisma:seed

# Generate types
pnpm codegen

# Start development
pnpm dev
```

## Key Features
- ✅ GraphQL API with Apollo Server
- ✅ Type-safe with TypeScript
- ✅ Database with Prisma ORM
- ✅ Pagination system
- ✅ Error handling
- ✅ CLI tools for scaffolding

## Development Workflow
```bash
# Create new model
pnpm clix:b create User

# Register pagination
pnpm clix:b paginate User

# Generate types
pnpm codegen
```

## Best Practices
- Keep business logic in use cases
- Use Zod schemas for validation
- Use `throwGraphQLError` for business errors
- Use pagination for large datasets
