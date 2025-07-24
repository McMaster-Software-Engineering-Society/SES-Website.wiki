### Making a Branch

Each ticket requires its own branch, which should be branched off from the `production` branch, as your Pull Requests (PRs) will be merging the branch into `production`.

To ensure that your branches are always up to date with the latest version of the website, you should always:

1. Switch to the `production` branch using `git switch production`
1. Fetch the latest changes from the remote using `git fetch`
1. Pull the latest version of the `production` branch and update your local using `git pull`
1. Make a new branch that branches off of production using `git checkout -b <branch-name>`
1. Done! You can now commit your changes to your branch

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

### Code Linting

Linting is an automated process of checking source code for potential errors, bugs, and stylistic issues. To ensure that all code is consistent across every commit, we implement this check into our GitHub Workflow, which runs on every PR.

It is required that every PR passes this check, before being approved and merged in. To ensure that your code passes the linting check, the repo includes a script that you can run to automatically fix stylistic issues, and warn you of potential errors and bugs.

Before committing your changes, run `pnpm lint:fix` to check your unstaged changes, then stage them into your commit along with the rest of your changes.

### Making a Pull Request

