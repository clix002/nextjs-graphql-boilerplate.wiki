# 🧩 Component Architecture

## Overview
Component patterns for Server Components, Client Components, and hybrid architectures.

## Component Types

### Server Components
```typescript
// Static data fetching - no interactivity
export async function UserListServer() {
  const { data: allUsers } = await getClient().query<GetAllSysUsersQuery>({
    query: GetAllSysUsersDocument,
  });
  
  const users = allUsers?.getAllSysUsers ?? [];

  return (
    <div className="bg-white rounded-2xl shadow-xl border border-green-200 overflow-hidden">
      <div className="bg-gradient-to-r from-green-500 to-emerald-600 px-8 py-6">
        <h2 className="text-2xl font-bold text-white flex items-center gap-3">
          <div className="w-8 h-8 bg-white/20 rounded-lg flex items-center justify-center">
            🚀
          </div>
          Server Component - Solo Lectura
        </h2>
      </div>
      
      <div className="p-8">
        {users.length === 0 ? (
          <div className="text-center py-12">
            <p className="text-gray-500 text-lg">No hay usuarios registrados</p>
          </div>
        ) : (
          <div className="grid gap-4">
            {users.map((user) => (
              <div key={user.id} className="bg-gradient-to-r from-gray-50 to-gray-100 rounded-xl p-6">
                <h3 className="font-semibold text-gray-900 text-lg">
                  {user.firstName} {user.lastName}
                </h3>
                <p className="text-gray-600">{user.email}</p>
              </div>
            ))}
          </div>
        )}
      </div>
    </div>
  );
}
```

### Client Components
```typescript
"use client";

import { useMutation, useQuery } from "@apollo/client/react";
import { useState } from "react";

export function UserForm() {
  const [selectedUserId, setSelectedUserId] = useState<string>("");
  
  const { data: allUsers, loading } = useQuery(GetAllSysUsersDocument);
  const [createUser] = useMutation(CreateSysUserDocument);
  const [updateUser] = useMutation(UpdateSysUserByIdDocument);
  const [deleteUser] = useMutation(DeleteSysUserByIdDocument);

  return (
    <div className="bg-white rounded-2xl shadow-xl border border-blue-200 overflow-hidden">
      {/* Interactive form content */}
    </div>
  );
}
```

## Component Patterns

### 1. Container/Presentation Pattern
```typescript
// Container Component (logic)
export function UserFormContainer() {
  const [users, setUsers] = useState<SysUser[]>([]);
  const [createUser] = useMutation(CreateSysUserDocument);
  
  const handleCreateUser = async (data: CreateSysUserInput) => {
    await createUser({ variables: { input: data } });
  };

  return (
    <UserFormPresentation 
      users={users}
      onCreateUser={handleCreateUser}
    />
  );
}

// Presentation Component (UI)
interface UserFormPresentationProps {
  users: SysUser[];
  onCreateUser: (data: CreateSysUserInput) => Promise<void>;
}

export function UserFormPresentation({ users, onCreateUser }: UserFormPresentationProps) {
  return (
    <div>
      {/* UI only */}
    </div>
  );
}
```

### 2. Custom Hooks Pattern
```typescript
// Custom hook for user operations
export function useUserOperations() {
  const [createUser] = useMutation(CreateSysUserDocument);
  const [updateUser] = useMutation(UpdateSysUserByIdDocument);
  const [deleteUser] = useMutation(DeleteSysUserByIdDocument);

  const handleCreate = async (data: CreateSysUserInput) => {
    await createUser({ variables: { input: data } });
  };

  const handleUpdate = async (id: string, data: UpdateSysUserInput) => {
    await updateUser({ variables: { id, input: data } });
  };

  const handleDelete = async (id: string) => {
    await deleteUser({ variables: { id } });
  };

  return {
    createUser: handleCreate,
    updateUser: handleUpdate,
    deleteUser: handleDelete,
  };
}

// Component using the hook
export function UserForm() {
  const { createUser, updateUser, deleteUser } = useUserOperations();
  
  return (
    <div>
      {/* Form implementation */}
    </div>
  );
}
```

### 3. Compound Component Pattern
```typescript
// Main component
export function UserForm() {
  return (
    <div className="user-form">
      <UserForm.Header />
      <UserForm.Body />
      <UserForm.Footer />
    </div>
  );
}

// Sub-components
UserForm.Header = function UserFormHeader() {
  return (
    <div className="user-form__header">
      <h2>User Management</h2>
    </div>
  );
};

UserForm.Body = function UserFormBody() {
  return (
    <div className="user-form__body">
      {/* Form content */}
    </div>
  );
};

UserForm.Footer = function UserFormFooter() {
  return (
    <div className="user-form__footer">
      {/* Action buttons */}
    </div>
  );
};
```

## Performance Optimizations

### 1. Memoization
```typescript
import { memo, useMemo, useCallback } from 'react';

// Memoized component
export const UserCard = memo(function UserCard({ user }: { user: SysUser }) {
  return (
    <div className="user-card">
      <h3>{user.firstName} {user.lastName}</h3>
      <p>{user.email}</p>
    </div>
  );
});

// Memoized callbacks
export function UserForm() {
  const handleEdit = useCallback((user: SysUser) => {
    setSelectedUserId(user.id);
    updateForm.reset({
      firstName: user.firstName,
      lastName: user.lastName || undefined,
      email: user.email || undefined,
    });
  }, [updateForm]);

  // Memoized expensive calculations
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
  return (
    <div>
      <Suspense fallback={<div>Loading user details...</div>}>
        <UserDetailsModal />
      </Suspense>
      
      <Suspense fallback={<div>Loading statistics...</div>}>
        <UserStatistics />
      </Suspense>
    </div>
  );
}
```

## Best Practices

### 1. Component Organization
```
src/
├── components/
│   ├── ui/                 # Reusable UI components
│   │   ├── Button.tsx
│   │   ├── Input.tsx
│   │   └── Modal.tsx
│   ├── forms/              # Form-specific components
│   │   ├── UserForm.tsx
│   │   └── UserFormFields.tsx
│   └── features/           # Feature-specific components
│       ├── user/
│       │   ├── UserList.tsx
│       │   └── UserCard.tsx
│       └── dashboard/
│           └── Dashboard.tsx
```

### 2. Props Interface Design
```typescript
// Good: Specific and clear
interface UserCardProps {
  user: SysUser;
  onEdit: (user: SysUser) => void;
  onDelete: (userId: string) => void;
  variant?: 'default' | 'compact';
  showActions?: boolean;
}

// Avoid: Too generic
interface UserCardProps {
  data: any;
  onClick: () => void;
  config: Record<string, unknown>;
}
```

### 3. Error Boundaries
```typescript
import { ErrorBoundary } from 'react-error-boundary';

function ErrorFallback({ error }: { error: Error }) {
  return (
    <div className="error-boundary">
      <h2>Something went wrong:</h2>
      <pre>{error.message}</pre>
    </div>
  );
}

export function App() {
  return (
    <ErrorBoundary FallbackComponent={ErrorFallback}>
      <UserForm />
    </ErrorBoundary>
  );
}
```
