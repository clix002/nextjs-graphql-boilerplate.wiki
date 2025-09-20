# 🏗️ Backend Architecture

## Overview

El backend de Planoras está construido con **Next.js 15**, **GraphQL**, **Apollo Server**, **Prisma ORM** y **TypeScript**, siguiendo principios de **Clean Architecture**.

## 🏛️ Arquitectura General

```
src/
├── core/                    # Lógica de negocio
│   ├── api/                # GraphQL API
│   │   ├── graphql/        # Schema y resolvers
│   │   └── typedefs/       # Definiciones GraphQL
│   ├── domain/             # Entidades y reglas de negocio
│   ├── usecase/            # Casos de uso
│   └── database/           # Configuración de base de datos
├── shared/                 # Código compartido
│   └── domain/             # Esquemas y validaciones
├── infrastructure/         # Implementaciones técnicas
└── config/                 # Configuraciones
```

## 🔧 Componentes Principales

### 1. **GraphQL API**
- **Apollo Server** como servidor GraphQL
- **Schema-first** approach con archivos `.graphql`
- **Type-safe** con generación automática de tipos
- **Resolvers** organizados por entidad

### 2. **Base de Datos**
- **Prisma ORM** para acceso a datos
- **PostgreSQL** como base de datos principal
- **Migrations** automáticas
- **Seeding** para datos de prueba

### 3. **Casos de Uso (Use Cases)**
- **Clean Architecture** con separación de responsabilidades
- **Validación** con Zod schemas
- **Manejo de errores** centralizado
- **Context factories** para inyección de dependencias

### 4. **Sistema de Paginación**
- **Prisma pagination extension**
- **GraphQL pagination** con `OptionsInput`
- **Cursor-based** y **offset-based** pagination

## 📁 Estructura Detallada

### **Core API (`/core/api/`)**
```
api/
├── graphql/
│   ├── generated/          # Tipos generados automáticamente
│   └── resolvers/          # Resolvers GraphQL
└── typedefs/               # Definiciones GraphQL
    ├── sys-user/
    ├── comment/
    └── pagination/
```

### **Use Cases (`/core/usecase/`)**
```
usecase/
├── sys-user/
│   └── sys-user.usecase.ts
├── comment/
│   └── comment.usecase.ts
└── pagination/
    └── pagination.usecase.ts
```

### **Domain (`/core/domain/`)**
```
domain/
├── entities/               # Entidades de negocio
├── repositories/           # Interfaces de repositorios
├── services/               # Servicios de dominio
└── utils/                  # Utilidades
    ├── errors/             # Manejo de errores
    └── validation/         # Validaciones
```

## 🔄 Flujo de Datos

### **Request Flow**
1. **GraphQL Query/Mutation** → Apollo Server
2. **Resolver** → Use Case
3. **Use Case** → Prisma Repository
4. **Database** → Response
5. **Response** → GraphQL Response

### **Error Handling**
1. **Validation** → Zod schemas
2. **Business Logic** → Use cases
3. **Database** → Prisma errors
4. **GraphQL** → Apollo Server formatError

## 🛠️ Herramientas de Desarrollo

### **CLI Tools**
- **`pnpm clix:b create`** - Crear nuevos modelos
- **`pnpm clix:b paginate`** - Registrar paginación
- **`pnpm codegen`** - Generar tipos TypeScript

### **Scripts Disponibles**
```bash
# Desarrollo
pnpm dev                    # Servidor de desarrollo
pnpm build                  # Build de producción

# Base de datos
pnpm prisma:migrate:dev     # Migración de desarrollo
pnpm prisma:seed            # Seed de datos
pnpm prisma:studio          # Prisma Studio

# Generación de tipos
pnpm codegen:b              # Backend types
pnpm codegen:f              # Frontend types
pnpm codegen                # Todos los tipos
```

## 🔒 Seguridad y Validación

### **Validación de Datos**
- **Zod schemas** para validación de entrada
- **Type safety** con TypeScript
- **GraphQL validation** automática

### **Manejo de Errores**
- **GraphQL errors** estructurados
- **Error logging** centralizado
- **User-friendly** error messages


---

**Built with ❤️ using Clean Architecture principles**
