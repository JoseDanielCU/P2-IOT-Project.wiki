## Objective
Automate software quality checks and block pull request merges until quality criteria are satisfied.

## Pipeline Integration
The project uses GitHub Actions integrated directly with the repository.

## Implemented Quality Pipelines

### 1. Backend Code Quality
- Runs Python quality checks:
  - Ruff linting
  - Ruff formatting check

### 2. Backend Security Scan
- Runs backend security checks:
  - Bandit static security analysis
  - pip-audit dependency vulnerability scan

### 3. Frontend Security Scan
- Runs frontend dependency vulnerability checks:
  - npm audit

## Merge Policy (Quality Gate)
Pull requests are blocked from merging unless:
1. Required status checks are green.
2. At least one reviewer approves the PR.

This policy enforces both automated and human quality control.

## Why This Design
- Prevents regressions from reaching `main`
- Creates a repeatable and auditable quality process
- Reduces manual validation effort
- Scales as the project evolves

## Evidence Checklist for Each PR
- CI pipelines executed
- Required checks in green
- Review approval completed
- Merge enabled only after gates are met

## References
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Required Status Checks](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches#require-status-checks-before-merging)
