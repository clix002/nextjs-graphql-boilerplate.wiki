# 🛠 CLI Tools

## Available Commands

| Command | Description | Usage |
|---------|-------------|-------|
| `create <model>` | Create all artifacts | `pnpm clix:b create User` |
| `create:gt <model>` | Create GraphQL types | `pnpm clix:b create:gt User` |
| `create:uc <model>` | Create use case | `pnpm clix:b create:uc User` |
| `create:schema <model>` | Create Zod schema | `pnpm clix:b create:schema User` |
| `paginate <model>` | Register for pagination | `pnpm clix:b paginate User` |
| `remove <model>` | Remove all artifacts | `pnpm clix:b remove User` |

## Usage Examples

### Create Complete Model
```bash
# Create all artifacts for a model
pnpm clix:b create User

# Generates:
# - GraphQL types (queries, mutations, types)
# - Use case with CRUD operations
# - Zod validation schema
# - Resolver implementations
```

### Register Pagination
```bash
# Register model for pagination
pnpm clix:b paginate User

# Output:
# ✅ Model 'User' registered for pagination
# 📋 Next steps:
# 1. Regenerate types: pnpm codegen
# 2. Restart dev server
# 3. Use: context.prisma.user.paginate({}).withPages(options)
```

## Generated Files
```
src/
├── core/api/graphql/
│   ├── typedefs/user/
│   └── resolvers/user/
├── core/usecase/user/
└── shared/domain/schemas/user/
```

## Best Practices
- Use PascalCase for model names: `User`, `Product`
- Register pagination early in development
- Review generated code before committing
- Test generated functionality

## Troubleshooting
```bash
# Make scripts executable
chmod +x scripts/clix_backend/*.sh

# Check if model exists in Prisma
grep -r "model User" src/core/database/prisma/schema/

# Verify pagination registration
grep -r "user:" src/core/database/connections/pagination-models.ts
```
