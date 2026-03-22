## Selected Strategy
This project uses GitHub Flow.

## Why GitHub Flow
GitHub Flow is a lightweight strategy that fits:
- Continuous integration workflows
- Pull request-based collaboration
- Small to medium team coordination
- Fast iteration cycles

It keeps the process simple while preserving quality controls.

## Rules
1. `main` is always deployable and protected.
2. New work starts in a branch created from `main`.
3. Branch naming convention:
   - `feature/<short-description>`
   - `fix/<short-description>`
   - `refactor/<short-description>`
4. Every branch is integrated via Pull Request.
5. Merging requires:
   - Required status checks in green
   - At least one peer approval
6. After merge:
   - Update local `main`
   - Delete merged branch

## Practical Workflow
```bash
git checkout main
git pull origin main
git checkout -b feature/my-change

# work, commit, push
git push origin feature/my-change
```

Then:
- Open Pull Request
- Request review
- Wait for checks + approval
- Merge

## Quality and Security Alignment
This branching strategy is integrated with CI checks to prevent low-quality or vulnerable code from being merged.

## References
- [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)
- [About Protected Branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches)
