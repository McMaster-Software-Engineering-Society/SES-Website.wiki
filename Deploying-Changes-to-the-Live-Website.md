The SES website is run on [Netlify](https://www.netlify.com/), which is linked to this GitHub repository to automatically deploy the latest committed changes. There are two main branches on this repository:

- `production`: This is the branch that Netlify automatically pulls from and deploys to the official, live website. Any changes to the website must be merged in from the `staging` branch, and should not be committed directly to the `production` branch
- `staging`: This is the branch where all finalized website changes should merge and run on a development build to confirm that the new changes are fully working and don't break the website. When everything is confirmed and tested, then a PR should be made to merge the changes from the `staging` branch to the `production` branch

## How to add new changes to the website

1. All individual changes (tickets) should be committed to a new branch, branching off the `staging` branch. See [here](https://github.com/McMaster-Software-Engineering-Society/SES-Website/wiki/Branch-&-Commit-Message-Naming-Conventions) for more details on branch naming conventions.
2. When all the changes to a ticket are confirmed and working on a local environment, then a PR can be made for that ticket's branch, where it will merge into `staging` as the base.
3. After all individual changes have been merged in, confirmed and tested on the `staging` branch, then a final PR can be made to merge the `staging` branch into the `production` branch. When the PR is made to merge between `staging` and `production`, Netlify will automatically deploy a test development build, and send the URL to the deployment in the PR's comments (e.g., https://deploy-preview-##--ses-website.netlify.app/). This is useful for testing the website, before confirming deployment.
4. Once the PR has been approved and merged, Netlify will automatically detect new changes in the `production` branch, and automatically deploy the new changes to the website in a few minutes.

*[Read here](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) for more information on how to make a pull request (PR)*