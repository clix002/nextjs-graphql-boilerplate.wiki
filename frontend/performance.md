# ⚡ Performance Optimization

## Overview
Frontend performance strategies for React, Apollo Client, and Next.js applications.

## Apollo Client Optimizations

### 1. Cache-First Strategy
```typescript
// Avoid unnecessary refetch with cache updates
const [createUser] = useMutation(CreateSysUserDocument, {
  update: (cache, { data }) => {
    // Update cache instead of refetching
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
  // Remove refetch calls
  // refetch: () => [GetAllSysUsersDocument], // ❌ Don't do this
});
```

### 2. GraphQL Fragments
```graphql
# Optimize data fetching with specific fragments
fragment SysUserBaseFragment on SysUser {
  id
  firstName
  lastName
  email
}

# Use base fragment for lists (faster)
query GetAllSysUsers {
  getAllSysUsers {
    ...SysUserBaseFragment
  }
}

# Use full fragment only when needed
query GetSysUserById($id: ID!) {
  getSysUserById(id: $id) {
    ...SysUserFragment
  }
}
```

### 3. Selective Field Loading
```typescript
// Use IContextWithSelectFactory for flexible queries
async getSysUserById(args: QueryGetSysUserByIdArgs, context: IContextWithSelect) {
  const { id } = args;

  const sysUser = await context.prisma.sysUser.findUnique({
    where: { id },
    ...(context.select && { select: context.select }),
  });

  return sysUser;
}

// Call with minimal fields for validation
const existingUser = await this.getSysUserById(
  { id: id as string }, 
  { ...context, select: { id: true, email: true } }
);
```

## React Optimizations

### 1. Component Memoization
```typescript
import { memo, useMemo, useCallback } from 'react';

// Memoize expensive components
export const UserCard = memo(function UserCard({ user, onEdit }: UserCardProps) {
  return (
    <div className="user-card">
      <h3>{user.firstName} {user.lastName}</h3>
      <p>{user.email}</p>
      <button onClick={() => onEdit(user)}>Edit</button>
    </div>
  );
});

// Memoize callbacks to prevent unnecessary re-renders
export function UserForm() {
  const handleEdit = useCallback((user: SysUser) => {
    setSelectedUserId(user.id);
    updateForm.reset({
      firstName: user.firstName,
      lastName: user.lastName || undefined,
      email: user.email || undefined,
    });
  }, [updateForm]);

  // Memoize expensive calculations
  const filteredUsers = useMemo(() => {
    return users.filter(user => 
      user.firstName.toLowerCase().includes(searchTerm.toLowerCase())
    );
  }, [users, searchTerm]);

  return (
    <div>
      {filteredUsers.map(user => (
        <UserCard key={user.id} user={user} onEdit={handleEdit} />
      ))}
    </div>
  );
}
```

### 2. Lazy Loading
```typescript
import { lazy, Suspense } from 'react';

// Lazy load heavy components
const UserDetailsModal = lazy(() => import('./UserDetailsModal'));
const UserStatistics = lazy(() => import('./UserStatistics'));

export function UserDashboard() {
  const [showModal, setShowModal] = useState(false);

  return (
    <div>
      <button onClick={() => setShowModal(true)}>
        Show User Details
      </button>
      
      {showModal && (
        <Suspense fallback={<div>Loading...</div>}>
          <UserDetailsModal onClose={() => setShowModal(false)} />
        </Suspense>
      )}
    </div>
  );
}
```

### 3. Virtual Scrolling (for large lists)
```typescript
import { FixedSizeList as List } from 'react-window';

export function UserList({ users }: { users: SysUser[] }) {
  const Row = ({ index, style }: { index: number; style: React.CSSProperties }) => (
    <div style={style}>
      <UserCard user={users[index]} />
    </div>
  );

  return (
    <List
      height={600}
      itemCount={users.length}
      itemSize={100}
      width="100%"
    >
      {Row}
    </List>
  );
}
```

## Next.js Optimizations

### 1. Server Components
```typescript
// Use Server Components for static data
export async function UserListServer() {
  const { data: allUsers } = await getClient().query<GetAllSysUsersQuery>({
    query: GetAllSysUsersDocument,
  });

  // Rendered on server, no client-side JavaScript
  return (
    <div>
      {allUsers?.getAllSysUsers.map(user => (
        <div key={user.id}>
          <h3>{user.firstName} {user.lastName}</h3>
          <p>{user.email}</p>
        </div>
      ))}
    </div>
  );
}
```

### 2. Image Optimization
```typescript
import Image from 'next/image';

export function UserAvatar({ user }: { user: SysUser }) {
  return (
    <Image
      src={user.avatar || '/default-avatar.png'}
      alt={`${user.firstName} ${user.lastName}`}
      width={64}
      height={64}
      className="rounded-full"
      priority={false} // Only for above-the-fold images
    />
  );
}
```

### 3. Bundle Analysis
```bash
# Analyze bundle size
pnpm add -D @next/bundle-analyzer

# Add to next.config.js
const withBundleAnalyzer = require('@next/bundle-analyzer')({
  enabled: process.env.ANALYZE === 'true',
});

module.exports = withBundleAnalyzer({
  // your config
});

# Run analysis
ANALYZE=true pnpm build
```

## Performance Monitoring

### 1. Core Web Vitals
```typescript
// Monitor performance metrics
export function reportWebVitals(metric: NextWebVitalsMetric) {
  console.log(metric);
  
  // Send to analytics service
  if (metric.label === 'web-vital') {
    analytics.track('Web Vital', {
      name: metric.name,
      value: metric.value,
      delta: metric.delta,
    });
  }
}
```

### 2. Apollo Client DevTools
```typescript
// Enable Apollo DevTools in development
const client = new ApolloClient({
  uri: '/api/graphql',
  cache: new InMemoryCache(),
  connectToDevTools: process.env.NODE_ENV === 'development',
});
```

### 3. React DevTools Profiler
```typescript
import { Profiler } from 'react';

function onRenderCallback(id: string, phase: string, actualDuration: number) {
  console.log('Render:', { id, phase, actualDuration });
}

export function UserForm() {
  return (
    <Profiler id="UserForm" onRender={onRenderCallback}>
      {/* Component content */}
    </Profiler>
  );
}
```

## Best Practices

### 1. Query Optimization
- ✅ **Use fragments**: Reusable GraphQL pieces
- ✅ **Selective fields**: Load only needed data
- ✅ **Cache updates**: Avoid unnecessary refetch
- ✅ **Batch requests**: Combine multiple queries

### 2. Component Performance
- ✅ **Memoization**: Use React.memo, useMemo, useCallback
- ✅ **Lazy loading**: Code splitting for heavy components
- ✅ **Virtual scrolling**: For large lists
- ✅ **Error boundaries**: Prevent cascade failures

### 3. Bundle Optimization
- ✅ **Tree shaking**: Remove unused code
- ✅ **Dynamic imports**: Lazy load components
- ✅ **Bundle analysis**: Monitor size regularly
- ✅ **Image optimization**: Use Next.js Image component

### 4. Caching Strategy
- ✅ **Apollo Cache**: Leverage normalized cache
- ✅ **Server Components**: Static content on server
- ✅ **CDN**: Cache static assets
- ✅ **Service Workers**: Offline capabilities

## Performance Checklist

### Development
- [ ] Use React DevTools Profiler
- [ ] Monitor Apollo Client cache
- [ ] Check bundle size regularly
- [ ] Test with slow 3G connection

### Production
- [ ] Monitor Core Web Vitals
- [ ] Set up error tracking
- [ ] Use CDN for static assets
- [ ] Implement service worker caching

### Code Quality
- [ ] Memoize expensive calculations
- [ ] Use appropriate GraphQL fragments
- [ ] Implement proper error boundaries
- [ ] Optimize images and assets
