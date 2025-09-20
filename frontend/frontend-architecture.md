# 🎨 Frontend Architecture

## Overview
Modern React frontend with Apollo Client, TypeScript, and optimized caching strategies.

## Tech Stack

### Core Technologies
- **Next.js 15**: React framework with App Router
- **Apollo Client**: GraphQL client with advanced caching
- **TypeScript**: Type-safe development
- **Tailwind CSS**: Utility-first styling
- **React Hook Form**: Form management with validation
- **Zod**: Schema validation

### Key Libraries
- `@apollo/client/react`: GraphQL client hooks
- `@hookform/resolvers/zod`: Form validation integration
- `react-hook-form`: Form state management

## Architecture Patterns

### 1. Apollo Client Cache Management

#### Cache Updates for CRUD Operations
```typescript
// CREATE - Add to cache
const [createUser] = useMutation(CreateSysUserDocument, {
  update: (cache, { data }) => {
    if (data?.createSysUser) {
      const existingUsers = cache.readQuery({
        query: GetAllSysUsersDocument
      });

      cache.writeQuery({
        query: GetAllSysUsersDocument,
        data: {
          getAllSysUsers: [...(existingUsers?.getAllSysUsers ?? []), data.createSysUser],
        }
      });
    }
  },
  onCompleted: () => resetForm(),
  onError: (error) => console.error("Error creating user:", error),
});

// DELETE - Remove from cache
const [deleteUser] = useMutation(DeleteSysUserByIdDocument, {
  update: (cache, { data }) => {
    if (data?.deleteSysUserById) {
      const existingUsers = cache.readQuery({
        query: GetAllSysUsersDocument
      });

      cache.writeQuery({
        query: GetAllSysUsersDocument,
        data: {
          getAllSysUsers: existingUsers?.getAllSysUsers.filter(
            (user) => user.id !== data.deleteSysUserById.id
          ) ?? []
        }
      });
    }
  },
  onCompleted: () => setSelectedUserId(""),
  onError: (error) => console.error("Error deleting user:", error),
});
```

#### UPDATE - Automatic Cache Updates
```typescript
// UPDATE works automatically - Apollo updates by ID
const [updateUser] = useMutation(UpdateSysUserByIdDocument, {
  onCompleted: () => {
    resetForm();
    setSelectedUserId("");
  },
  onError: (error) => console.error("Error updating user:", error),
});
```

### 2. Form Management with React Hook Form + Zod

#### Schema-First Validation
```typescript
// Zod schemas aligned with GraphQL
const firstNameField = z.string().min(1);
const lastNameField = z.string().min(1);
const emailField = z.email();

export const CreateSysUserSchema = z.object({
  firstName: firstNameField,
  lastName: lastNameField.optional(),
  email: emailField,
});

export const UpdateSysUserSchema = z.object({
  firstName: firstNameField.optional(),
  lastName: lastNameField.optional(),
  email: emailField.optional(),
});
```

#### Form Implementation
```typescript
const createForm = useForm<CreateUserFormData>({
  resolver: zodResolver(CreateUserFormSchema),
  defaultValues: {
    firstName: "",
    lastName: "",
    email: "",
  },
});

// Simple submit handler
const handleCreateSubmit = async (data: CreateUserFormData) => {
  await createUser({
    variables: { input: data },
  });
};
```

### 3. Component Architecture

#### Server vs Client Components
```typescript
// Server Component (static data)
export async function UserListServer() {
  const { data: allUsers } = await getClient().query<GetAllSysUsersQuery>({
    query: GetAllSysUsersDocument,
  });
  
  return <div>{/* Static content */}</div>;
}

// Client Component (interactive)
"use client";
export function UserForm() {
  const [createUser] = useMutation(CreateSysUserDocument);
  
  return <form>{/* Interactive content */}</form>;
}
```

## Performance Optimizations

### 1. Cache-First Strategy
- ✅ **No Refetch**: Updates happen in cache
- ✅ **Instant UI**: Changes visible immediately
- ✅ **Reduced Network**: Less server requests
- ✅ **Better UX**: No loading states for updates

### 2. GraphQL Fragments
```graphql
# Optimized fragments for different use cases
fragment SysUserBaseFragment on SysUser {
  id
  firstName
  lastName
  email
}

fragment SysUserFragment on SysUser {
  id
  firstName
  lastName
  email
  comments {
    ...CommentFragment
  }
}
```

### 3. Selective Data Fetching
```typescript
// Use base fragment for lists (faster)
query GetAllSysUsers {
  getAllSysUsers {
    ...SysUserBaseFragment
  }
}

// Use full fragment for details
query GetSysUserById($id: ID!) {
  getSysUserById(id: $id) {
    ...SysUserFragment
  }
}
```

## Error Handling

### 1. Apollo Error Management
```typescript
const [createUser] = useMutation(CreateSysUserDocument, {
  onError: (error) => {
    console.error("Error creating user:", error);
  },
});
```

### 2. Form Validation Errors
```typescript
// Automatic Zod validation
{createForm.formState.errors.firstName && (
  <p className="text-red-500 text-sm mt-1">
    {createForm.formState.errors.firstName.message}
  </p>
)}
```

## Best Practices

### 1. Type Safety
- ✅ **Generated Types**: Use GraphQL codegen
- ✅ **Zod Schemas**: Runtime validation
- ✅ **TypeScript**: Compile-time safety

### 2. Code Organization
- ✅ **Fragments**: Reusable GraphQL pieces
- ✅ **Hooks**: Custom logic extraction
- ✅ **Components**: Single responsibility

### 3. Performance
- ✅ **Cache Updates**: Avoid unnecessary refetch
- ✅ **Selective Fields**: Load only needed data
- ✅ **Server Components**: Static content optimization

## Future Enhancements

### 1. Infinite Scroll (when needed)
```typescript
// Field Policy for pagination
const createPaginationPolicy = () => ({
  keyArgs: (args) => JSON.stringify({ 
    limit: args.options.limit ?? 15, 
    sort: args.options.sort 
  }),
  merge(existing, incoming, { args }) {
    // Merge pages for infinite scroll
  }
});

// Infinite scroll hook
const useInfiniteScroll = ({ hasNextPage, loading, onLoadMore }) => {
  // Intersection Observer implementation
};
```

### 2. Optimistic Updates
```typescript
const [updateUser] = useMutation(UpdateSysUserByIdDocument, {
  optimisticResponse: {
    updateSysUserById: {
      id: userId,
      firstName: newFirstName,
      // ... optimistic data
    }
  },
});
```

## File Structure
```
src/
├── app/
│   ├── user-form.tsx          # Main CRUD component
│   ├── user-list-server.tsx   # Server component
│   └── page.tsx               # Home page
├── client/
│   ├── apollo/
│   │   ├── generated/         # GraphQL types
│   │   └── typedefs/          # GraphQL fragments/queries
│   └── components/ui/         # UI components
└── shared/
    └── domain/schemas/        # Zod validation schemas
```
