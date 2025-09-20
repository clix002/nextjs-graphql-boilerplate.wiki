# 📚 Planoras - Developer Documentation

## 🎯 Quick Start
```bash
pnpm install
cp .env.example .env.local
pnpm prisma:migrate:dev
pnpm prisma:seed
pnpm codegen
pnpm dev
```

## 📋 Documentation

### Backend
- [Backend Architecture](backend-architecture)
- [Pagination](pagination)
- [Error Handling](errors)
- [Context Factories](backend/context-factories)
- [CLI Commands](cli)

### Frontend
- [Frontend Architecture](frontend/frontend-architecture)
- [Apollo Client](frontend/apollo-client)
- [Form Management](frontend/forms)
- [Component Architecture](frontend/components)
- [Performance Optimization](frontend/performance)

## 🚀 Commands
```bash
pnpm clix:b create User
pnpm clix:b paginate User
pnpm codegen
```

---

**Built with ❤️**