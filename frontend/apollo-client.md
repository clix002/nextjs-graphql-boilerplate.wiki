# 🚀 Apollo Client Configuration

## Overview
Apollo Client setup with optimized caching, error handling, and development tools.

## Configuration

### Client Setup
```typescript
import { ApolloClient, InMemoryCache, createHttpLink } from '@apollo/client';

const httpLink = createHttpLink({
  uri: '/api/graphql',
});

export const client = new ApolloClient({
  link: httpLink,
  cache: new InMemoryCache({
    typePolicies: {
      // Cache policies for specific types
    },
  }),
  defaultOptions: {
    watchQuery: {
      errorPolicy: 'all',
    },
    query: {
      errorPolicy: 'all',
    },
  },
});
```

## Cache Management

### Manual Cache Updates
```typescript
// CREATE - Add new item to cache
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
});

// DELETE - Remove item from cache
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
});
```

### Cache Normalization
```typescript
// Apollo automatically normalizes by __typename + id
// UPDATE operations work automatically
const [updateUser] = useMutation(UpdateSysUserByIdDocument);
// No manual cache update needed - Apollo handles it
```

## Best Practices

### 1. Fragment Consistency
```graphql
# Use consistent fragments across queries and mutations
fragment SysUserBaseFragment on SysUser {
  id
  firstName
  lastName
  email
}

# In queries
query GetAllSysUsers {
  getAllSysUsers {
    ...SysUserBaseFragment
  }
}

# In mutations
mutation CreateSysUser($input: CreateSysUserInput!) {
  createSysUser(input: $input) {
    ...SysUserBaseFragment
  }
}
```

### 2. Error Handling
```typescript
const [createUser] = useMutation(CreateSysUserDocument, {
  onError: (error) => {
    console.error("Error creating user:", error);
    // Handle error UI state
  },
  onCompleted: (data) => {
    // Handle success state
    console.log("User created:", data);
  },
});
```

### 3. Loading States
```typescript
const { data, loading, error } = useQuery(GetAllSysUsersDocument);

if (loading) return <div>Loading...</div>;
if (error) return <div>Error: {error.message}</div>;

return <div>{/* Render data */}</div>;
```
