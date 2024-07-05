### Branch Naming Convention

Ensure that all your branches are named according to the following convention:

- `feature/<feature-name>` for new features
- `bugfix/<bug-name>` for bug fixes
- `improvement/<improvement-name>` for improvements
- `chore/<chore-name>` for chores

Ensure that the name of your branch is descriptive of the feature/bug/improvement/chore that you are working on, and is written in `kebab-case`.

Examples:

- `feature/add-login-page`
- `bugfix/fix-login-page`
- `improvement/update-login-page`
- `chore/update-readme`

### Commit Message Naming Convention

This project uses [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) for commit messages. Ensure that all your commit messages are written according to the following convention:

```
<type>: <description>
```

Where `type` is one of the following:

- `feat` for new features
- `fix` for bug fixes

Examples:

- `feat: add confirm password field`
- `fix: submit button not working`