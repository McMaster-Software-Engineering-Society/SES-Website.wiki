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

Make one commit for each change that stands on its own.

### Code Linting

Linting is an automated process of checking source code for potential errors, bugs, and stylistic issues. To ensure that all code is consistent across every commit, we implement this check into our GitHub Workflow, which runs on every PR.

It is required that every PR passes this check, before being approved and merged in. To ensure that your code passes the linting check, the repo includes a script that you can run to automatically fix stylistic issues, and warn you of potential errors and bugs.

Before committing your changes, run `pnpm lint:fix` to check your unstaged changes, then stage them into your commit along with the rest of your changes. Also run `pnpm typecheck`.

### Pushing Changes

After you've committed your changes and run `pnpm lint:fix`, you're ready to push your work to GitHub.

If you followed the steps above and created your branch locally, you’ll need to set the upstream the first time you push it:
```
git push --set-upstream origin <branch-name>
```
This command pushes your branch to GitHub and tells Git to track the remote version of your branch, so future pushes can be done with just:
```
git push
```
To confirm which branch you’re currently on before pushing, you can use:
```
git branch
```
The active branch will be marked with an asterisk (`*`).


### Making a Pull Request

When you are finished with your task, and have *tested* it running successfully on your localhost, then you can make a new PR by visiting the [Pull Requests](https://github.com/McMaster-Software-Engineering-Society/SES-Website/pulls) tab, and clicking the green **New pull request** button. Keep each PR small, with one type of change.

1. Select the `production` branch as the base branch
1. Select your own branch as the compare branch
1. Once it has verified that the branches can be merged, click **Create pull request**. If it says **Can’t automatically merge**, then you may need to rebase your branch with the latest changes from production
1. Your PR will come with a template to fill in your issue #, description, screenshots (if necessary), and a checklist to go through to make sure your changes have been tested and checked for linting.
1. In the description, summarize what changed, link the issue with `Closes #<issue number>`, and end with a small table of lines changed
1. Add yourself as the **assignee** to the PR
1. Add your dev lead as your **reviewer** to the PR
1. Once your done, click **Create pull request**! You should see the GitHub Actions workflow trigger with tests. Be sure to check up on them after they have been completed
1. To verify your changes on a live website, the Netlify bot will post a comment on your PR with a **Deploy Preview** URL to view your changes on. Always check the live version before merging your pull request, and wait for your reviewer's approval.
