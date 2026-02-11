# Coding Standards

Code style guides for multiple languages.

## General Principles

1. Write readable code
2. Follow DRY (Don't Repeat Yourself)
3. KISS (Keep It Simple, Stupid)
4. Single Responsibility Principle

## Naming Conventions

| Language | Variables | Functions | Classes | Constants |
|----------|-----------|-----------|---------|-----------|
| Python | snake_case | snake_case | PascalCase | UPPER_CASE |
| JavaScript | camelCase | camelCase | PascalCase | UPPER_CASE |
| Go | camelCase | CamelCase | CamelCase | CamelCase |
| Java | camelCase | camelCase | PascalCase | UPPER_CASE |

## Code Organization

- Group related code together
- Separate concerns (MVC, etc.)
- Keep files small and focused
- Use meaningful directory structure

## Comments

- Comment why, not what
- Keep comments up to date
- Use doc comments for public APIs
- Avoid obvious comments

## Testing

- Write tests first (TDD)
- Test edge cases
- Aim for high coverage
- Mock external dependencies