# Style Guide

Coding and documentation standards for **oldwest-github-actions**.

## General Principles

- Clarity over cleverness
- Consistency with existing code
- Small, focused changes
- Tests for behavior changes

## Language-Specific Guides

| Language | Guide |
|----------|-------|
| TypeScript/JavaScript | [oldwest-docs/style/typescript](https://docs.oldwest.dev/style/typescript) |
| Rust | [oldwest-docs/style/rust](https://docs.oldwest.dev/style/rust) |
| Go | [oldwest-docs/style/go](https://docs.oldwest.dev/style/go) |
| Python | [oldwest-docs/style/python](https://docs.oldwest.dev/style/python) |

## Formatting

- TypeScript/JavaScript: Prettier + ESLint (enforced in CI)
- Run `npm run lint` and `npm run format:check` before pushing

## Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Files | kebab-case | `user-profile.ts` |
| Components | PascalCase | `UserProfile` |
| Functions | camelCase | `getUserProfile` |
| Constants | UPPER_SNAKE | `MAX_RETRIES` |
| Database | snake_case | `user_profiles` |

## Documentation

- Public APIs require JSDoc/docstrings
- README updates for user-facing changes
- ADRs for significant design decisions in `docs/adr/`

## Commits

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat(api): add donation endpoint
fix(web): resolve login redirect loop
docs: update contributor guide
```

## Accessibility

WCAG 2.1 AA minimum for UI changes. Run axe checks in CI where applicable.
