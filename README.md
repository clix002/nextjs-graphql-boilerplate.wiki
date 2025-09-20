# 📚 Planoras - Developer Documentation

## 🎯 Quick Start

```bash
# Install & setup
pnpm install
cp .env.example .env.local
pnpm prisma:migrate:dev
pnpm prisma:seed
pnpm codegen
pnpm dev
```

## 📋 Documentation

### 🏗 Backend
- [Pagination](pagination)
- [Error Handling](errors)

### 🛠 Tools
- [CLI Commands](cli)

### 🔄 Workflow
- [Development Workflow](workflow-README)

## 🚀 Commands

```bash
# Create model
pnpm clix:b create User

# Register pagination
pnpm clix:b paginate User

# Generate types
pnpm codegen
```

## 📚 Complete Documentation

**[Full Documentation →](https://github.com/clix002/nextjs-graphql-boilerplate/wiki/README)**

---

**Built with ❤️**