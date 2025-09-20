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
- [Architecture](backend-README)
- [Pagination](backend-pagination)
- [Error Handling](backend-errors)

### 🛠 Tools
- [CLI Commands](tools-cli)

### 🔄 Workflow
- [Development](workflow-README)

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