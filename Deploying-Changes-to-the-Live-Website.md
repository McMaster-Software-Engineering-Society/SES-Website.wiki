~~The SES website is run on [Netlify](https://www.netlify.com/), which is linked to this GitHub repository to automatically deploy the latest committed changes.~~ The SES website is run on the SES Virtual Machine (VM), hosted on McMaster's Computing and Software (CAS) servers. It is not actually running off of a Node.js web server, like you would normally set up with `pnpm dev` to deploy it locally. Instead, we are utilising the existing Apache httpd service to run the website, by building the website with `pnpm build`, and deploying the files from the `dist` directory.

To update the website, the changes must be pulled from GitHub, followed by rebuilding the website files, and restarting the Apache httpd service that is running the website. Luckily, there is a `redeploy.sh` script that can be found on the VM.

There are two main branches on this repository:

- `production`: ~~This is the branch that Netlify automatically pulls from and deploys to the official, live website.~~ This is the branch that the server is cloning and running from. Any changes to the website must be merged in from the `staging` branch, and should not be committed directly to the `production` branch
- `staging`: This is the branch where all finalized website changes should merge and run on a development build to confirm that the new changes are fully working and don't break the website. When everything is confirmed and tested, then a PR should be made to merge the changes from the `staging` branch to the `production` branch

## How to add new changes to the website

1. All individual changes (tickets) should be committed to a new branch, branching off the `staging` branch. See [here](https://github.com/McMaster-Software-Engineering-Society/SES-Website/wiki/Branch-&-Commit-Message-Naming-Conventions) for more details on branch naming conventions.
2. When all the changes to a ticket are confirmed and working on a local environment, then a PR can be made for that ticket's branch, where it will merge into `staging` as the base.
3. After all individual changes have been merged in, confirmed and tested on the `staging` branch, then a final PR can be made to merge the `staging` branch into the `production` branch. When the PR is made to merge between `staging` and `production`, Netlify will automatically deploy a test development build, and send the URL to the deployment in the PR's comments (e.g., https://deploy-preview-##--ses-website.netlify.app/). This is useful for testing the website, before confirming deployment.
4. Once the PR has been approved and merged, ~~Netlify will automatically detect new changes in the `production` branch, and automatically deploy the new changes to the website in a few minutes.~~ the website must be manually updated and restarted to reflect those changes

*[Read here](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) for more information on how to make a pull request (PR)*

## How to update and restart the website

1. SSH into the SES VM server
```bash
ssh <user>@<hostname>
```
*The username, hostname, and password is secret. Only permitted users can access it.*

2.  While in the home (`~`) directory, execute the `redeploy.sh` script
```bash
bash redeploy.sh
```
3. After a moment, it will prompt you to enter the user password. This is required to move the website files and restart the Apache web server
```bash
[sudo] password for <user>:
```


2. Change your directory to the SES-Website folder (`cd ~/SES-Website`)
3. The SES-Website is a Git directory, where the repository is cloned into. Update the repository by fetching and pulling the latest changes from the `production` branch
```bash
git fetch
git switch production
git pull
```
4. If you see no errors (`[DEPLOYMENT] ERROR:`), and you are shown a successful message (`[DEPLOYMENT] SUCCESS`), then the website has successfully updated and restarted! All new changes should be visible at https://ses.eng.mcmaster.ca/

<details>
<summary>
<code>redeploy.sh</code> contents
</summary>

```bash

#!/bin/bash

# Navigate to the SES-Website directory
echo "[DEPLOYMENT] Navigating to the SES-Website directory..."
cd /home/ses/SES-Website || { echo "[DEPLOYMENT] ERROR: Failed to navigate to SES-Website directory"; exit 1; }

# Fetch the latest code from the production branch
echo "[DEPLOYMENT] Fetching the latest code from the production branch..."
git fetch origin production || { echo "[DEPLOYMENT] ERROR: Failed to fetch from the production branch"; exit 1; }

# Reset to the latest commit on the production branch
echo "[DEPLOYMENT] Resetting local branch to match the latest commit on the production branch..."
git reset --hard origin/production || { echo "[DEPLOYMENT] ERROR: Failed to reset to the latest commit"; exit 1; }

# Install project dependencies
echo "[DEPLOYMENT] Installing/updating project dependencies..."
pnpm install || { echo "[DEPLOYMENT] ERROR: Failed to install dependencies"; exit 1; }

# Build the project to generate the dist folder
echo "[DEPLOYMENT] Building the project to generate the dist folder..."
pnpm run build || { echo "[DEPLOYMENT] ERROR: Failed to build the project"; exit 1; }

# Delete everything inside /var/www/html
echo "[DEPLOYMENT] Deleting old files in /var/www/html..."
sudo rm -rf /var/www/html/* || { echo "[DEPLOYMENT] ERROR: Failed to delete old files in /var/www/html"; exit 1; }

# Copy the contents of the dist folder to Apache's document root
echo "[DEPLOYMENT] Copying the contents of the dist folder to /var/www/html/..."
sudo cp -r dist/* /var/www/html/ || { echo "[DEPLOYMENT] ERROR: Failed to copy files to /var/www/html"; exit 1; }

# Restart the Apache httpd service
echo "[DEPLOYMENT] Restarting the Apache web server..."
sudo systemctl restart httpd || { echo "[DEPLOYMENT] ERROR: Failed to restart Apache"; exit 1; }

# Completion message
echo "[DEPLOYMENT] SUCCESS: Deployment completed! Your website is now live with the latest changes."
```
</details>

## Useful Commands to Know

Start Apache httpd service to start the SES website
```bash
sudo systemctl start ses-website
```

Check the current status of the website's server
```bash
sudo systemctl status ses-website
```

Stop Apache httpd service to stop the SES website
```bash
sudo systemctl stop ses-website
```

Restart Apache httpd service to restart the SES website
```bash
sudo systemctl stop ses-website
```

## What to Do If Website Expires or Breaks

Contact Derek Lipiec ([lipiec@mcmaster.ca](mailto:lipiec@mcmaster.ca)) on MS Teams. He might not be familiar with our `Node.js` web server, using `pnpm`, or `Astro.js`, but he does know a lot about website hosting & renewing certificates 😊.