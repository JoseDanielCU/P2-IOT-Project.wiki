## Purpose
This project uses static code analysis to improve maintainability, prevent regressions, and enforce coding standards before code reaches production.

## Tooling Overview

### Backend (Python)
- Ruff: Linting + formatting
- Bandit: Security-focused static analysis
- pip-audit: Python dependency vulnerability scanning

### Frontend (Next.js / React)
- Prettier: Code formatting and style consistency
- npm audit: Dependency vulnerability scanning
- Build-time checks: `next build` used as a quality gate for compilation/import integrity

## Why These Tools

### Ruff
Ruff is fast, modern, and supports:
- Lint rules for style, correctness, complexity, and modernization
- Naming convention enforcement via pep8-naming rules
- Auto-fix for many issues
- Built-in formatter for Python files

### Prettier
Prettier provides deterministic formatting for frontend files, reducing style discussions and review noise.

### Bandit and pip-audit
Bandit focuses on risky Python coding patterns; pip-audit validates known vulnerabilities in installed dependencies.

## Configuration Strategy

### Backend strictness
The backend linting configuration is intentionally strict and includes rule families for:
- Style and syntax
- Imports
- Naming
- Bug-prone patterns
- Simplification and maintainability

It also enables automatic fixes where safe.

### Frontend strictness
Frontend emphasizes:
- Uniform formatting with Prettier
- Security checks through dependency audits
- Build-time validation in CI pipelines

## Naming Enforcement
Naming standards are partially enforced by static analysis on backend code:
- Python naming conventions are enforced through Ruff naming rules.

For full naming conventions, see:
- [Naming Standards](Naming-Standards)

## Automatic Formatting (Extra Credit)
This project includes auto-formatters:
- Python: Ruff formatter
- Frontend: Prettier

This improves code readability and reduces manual style corrections.

## Local Execution Commands

### Backend
```bash
cd backend
ruff check app/
ruff format --check app/
bandit -r app/ -ll
pip-audit
```

### Frontend
```bash
cd frontend
npm run format:check
npm audit
npm run build
```

## References
- [Ruff Documentation](https://docs.astral.sh/ruff/)
- [Bandit Documentation](https://bandit.readthedocs.io/)
- [pip-audit Documentation](https://pypi.org/project/pip-audit/)
- [Prettier Documentation](https://prettier.io/docs/en/)
- [npm audit Documentation](https://docs.npmjs.com/cli/v10/commands/npm-audit)
