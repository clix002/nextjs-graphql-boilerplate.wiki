# 🏭 Context Factories

## Overview
Generic context factories for flexible Prisma queries with selective field loading.

## IContextWithSelectFactory

### Purpose
Extends the base `IContext` with a `select` property for flexible field selection in Prisma queries.

### Definition
```typescript
export type IContextWithSelectFactory<TSelect> = IContext & {
  select?: Partial<Record<keyof TSelect, boolean>> | null;
};
```

### Usage Examples

#### Basic Usage
```typescript
import type { IContextWithSelectFactory } from "@/config/types";
import type { SysUser } from "@/core/api/graphql/generated/backend";

type IContextWithSelect = IContextWithSelectFactory<SysUser>;

async getSysUserById(args: QueryGetSysUserByIdArgs, context: IContextWithSelect) {
  const { id } = args;

  const sysUser = await context.prisma.sysUser.findUnique({
    where: { id },
    ...(context.select && { select: context.select }),
  });

  return sysUser;
}
```

#### Flexible Field Selection
```typescript
// Call with specific fields
const user = await sysUserUseCase.getSysUserById(
  { id: "user123" },
  { 
    ...context, 
    select: { 
      id: true, 
      firstName: true, 
      email: true 
    } 
  }
);
// Result: Only id, firstName, email fields

// Call without select (get all fields)
const fullUser = await sysUserUseCase.getSysUserById(
  { id: "user123" },
  context
);
// Result: All fields including comments, timestamps, etc.
```

#### Use Case Integration
```typescript
// In updateSysUserById - only fetch what's needed
async updateSysUserById(args: MutationUpdateSysUserByIdArgs, context: IContext) {
  const { input, id } = args;

  // Check if user exists (only fetch id and email for validation)
  const existingUser = await this.getSysUserById(
    { id: id as string }, 
    { ...context, select: { id: true, email: true } }
  );

  if (!existingUser) {
    throwGraphQLError("Usuario no encontrado", "USER_NOT_FOUND", "id");
  }

  // Update with all fields
  const updatedUser = await context.prisma.sysUser.update({
    where: { id: id as string },
    data: validatedInput,
  });

  return updatedUser;
}
```

## Benefits

### Performance Optimization
- ✅ **Selective Loading**: Fetch only required fields
- ✅ **Reduced Payload**: Smaller database responses
- ✅ **Memory Efficiency**: Less data in memory
- ✅ **Network Optimization**: Faster GraphQL responses

### Flexibility
- ✅ **Reusable Methods**: Same method, different field sets
- ✅ **Dynamic Selection**: Runtime field selection
- ✅ **Type Safety**: TypeScript ensures correct field names
- ✅ **Backward Compatible**: Works with or without select

### Best Practices
- ✅ **Validation Queries**: Use minimal fields for existence checks
- ✅ **List Queries**: Select only display fields
- ✅ **Detail Queries**: Include all necessary fields
- ✅ **Update Queries**: Fetch only fields needed for validation

## Implementation Pattern

```typescript
// 1. Define the factory type
type IContextWithSelect = IContextWithSelectFactory<SysUser>;

// 2. Use in method signature
async getSysUserById(args: QueryGetSysUserByIdArgs, context: IContextWithSelect) {
  // 3. Apply conditional select
  const sysUser = await context.prisma.sysUser.findUnique({
    where: { id: args.id },
    ...(context.select && { select: context.select }),
  });

  return sysUser;
}

// 4. Call with flexible field selection
const result = await getSysUserById(args, { ...context, select: { id: true } });
```

## Related Types

- `IContext`: Base context interface
- `IContextOperation`: Simplified context for operations
- `IContextTransaction`: Transaction-aware context
