# 📝 Form Management

## Overview
React Hook Form + Zod integration for type-safe form validation and management.

## Setup

### Dependencies
```bash
pnpm add react-hook-form @hookform/resolvers/zod zod
```

### Form Configuration
```typescript
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { CreateSysUserSchema, type CreateSysUserInput } from "@/shared/domain/schemas/sys-user/sys-user.schemas";

const createForm = useForm<CreateSysUserInput>({
  resolver: zodResolver(CreateSysUserSchema),
  defaultValues: {
    firstName: "",
    lastName: "",
    email: "",
  },
});
```

## Zod Schemas

### Reusable Field Schemas
```typescript
import { z } from "zod";

// Base fields for reusability
const firstNameField = z.string().min(1);
const lastNameField = z.string().min(1);
const emailField = z.email(); // Zod 4 syntax

// Schemas for different operations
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

## Form Implementation

### Basic Form
```typescript
export function UserForm() {
  const createForm = useForm<CreateSysUserInput>({
    resolver: zodResolver(CreateSysUserSchema),
    defaultValues: {
      firstName: "",
      lastName: "",
      email: "",
    },
  });

  const handleCreateSubmit = async (data: CreateSysUserInput) => {
    await createUser({
      variables: { input: data },
    });
  };

  return (
    <form onSubmit={createForm.handleSubmit(handleCreateSubmit)}>
      <input
        {...createForm.register("firstName")}
        placeholder="First Name"
      />
      {createForm.formState.errors.firstName && (
        <p className="text-red-500 text-sm mt-1">
          {createForm.formState.errors.firstName.message}
        </p>
      )}
      
      <button type="submit" disabled={createForm.formState.isSubmitting}>
        Create User
      </button>
    </form>
  );
}
```

### Form with Edit Mode
```typescript
const [selectedUserId, setSelectedUserId] = useState<string>("");

const updateForm = useForm<UpdateSysUserInput>({
  resolver: zodResolver(UpdateSysUserSchema),
  defaultValues: {
    firstName: "",
    lastName: "",
    email: "",
  },
});

const handleEdit = (user: SysUser) => {
  setSelectedUserId(user.id);
  updateForm.reset({
    firstName: user.firstName,
    lastName: user.lastName || undefined,
    email: user.email || undefined,
  });
};

const handleUpdateSubmit = async (data: UpdateSysUserInput) => {
  if (!selectedUserId) return;

  await updateUser({
    variables: {
      id: selectedUserId,
      input: data,
    },
  });
};
```

## Best Practices

### 1. Schema Alignment
- ✅ **GraphQL Types**: Match input types exactly
- ✅ **Prisma Schema**: Align with database constraints
- ✅ **Zod Validation**: Runtime type checking

### 2. Error Handling
```typescript
// Form validation errors (automatic with Zod)
{createForm.formState.errors.email && (
  <p className="text-red-500 text-sm mt-1">
    {createForm.formState.errors.email.message}
  </p>
)}

// GraphQL errors (in mutation onError)
const [createUser] = useMutation(CreateSysUserDocument, {
  onError: (error) => {
    console.error("Error creating user:", error);
  },
});
```

### 3. Form State Management
```typescript
// Reset form after successful operations
const resetForm = () => {
  createForm.reset();
  updateForm.reset();
};

// Handle form mode changes
const isEditing = !!selectedUserId;
const handleCancel = () => {
  resetForm();
  setSelectedUserId("");
};
```

### 4. Type Safety
```typescript
// Use generated types from GraphQL
import type { CreateSysUserInput, UpdateSysUserInput } from "@/client/apollo/generated/graphql";

// Use Zod inferred types for form data
import type { CreateSysUserInput as CreateUserFormData } from "@/shared/domain/schemas/sys-user/sys-user.schemas";
```

## Common Patterns

### Multi-Step Forms
```typescript
const [currentStep, setCurrentStep] = useState(1);

const handleNext = async () => {
  const isValid = await form.trigger(); // Validate current step
  if (isValid) setCurrentStep(prev => prev + 1);
};
```

### Conditional Fields
```typescript
const watchUserType = form.watch("userType");

return (
  <form>
    <select {...form.register("userType")}>
      <option value="admin">Admin</option>
      <option value="user">User</option>
    </select>
    
    {watchUserType === "admin" && (
      <input {...form.register("adminCode")} placeholder="Admin Code" />
    )}
  </form>
);
```

### File Upload
```typescript
const handleFileUpload = async (event: React.ChangeEvent<HTMLInputElement>) => {
  const file = event.target.files?.[0];
  if (file) {
    const base64 = await fileToBase64(file);
    form.setValue("avatar", base64);
  }
};
```
