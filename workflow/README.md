# 🔄 Development Workflow

## Git Workflow

### Branch Naming
```bash
feature/user-authentication
hotfix/fix-pagination-bug
docs/update-api-docs
refactor/simplify-error-handling
```

### Commit Convention
```bash
# Format: <type>: <description>
feat: add user authentication system
fix: resolve pagination issue in user list
docs: update API documentation
style: format code with biome
refactor: simplify error handling logic
test: add unit tests for user service
chore: update dependencies
```

## Husky Hooks

### Pre-commit
- Runs Biome linter
- Automatically formats code
- Checks for syntax errors

### Commit-msg
- Validates conventional commit format
- Ensures consistent commit messages
- Blocks invalid commits

### Pre-push
- Runs TypeScript compilation
- Ensures no type errors
- Prevents broken code

## Development Process

### 1. Create Feature
```bash
git checkout main
git pull origin main
git checkout -b feature/user-auth
# ... make changes ...
git add .
git commit -m "feat: add user authentication"
git push origin feature/user-auth
```

### 2. Code Quality
```bash
# Manual checks
pnpm lint
pnpm tsc
```

### 3. Pull Request
- Small, focused changes
- Clear description
- Link related issues
- Request reviews

## Best Practices
- Keep commits small and focused
- Use descriptive commit messages
- Rebase frequently on main
- Delete merged branches
- Self-review before PR

## Troubleshooting
```bash
# Fix commit message
git commit -m "feat: add user authentication"

# Fix linting issues
pnpm lint

# Fix type errors
pnpm tsc

# Skip hooks (emergency only)
git commit --no-verify
```
