# Installation & Deployment
The following steps outlined below will allow you to run a local deployment of the website on your own machine.

This would allow you to make local changes to the website, without affecting the production deployment until your changes are pushed & merged.

## Prerequisites

The following software is required to clone the repository and deploy it:

1. [Node.js](https://nodejs.org/en/download/)
2. [pnpm](https://pnpm.io/installation) (or install with Node.js via `npm install -g pnpm`)
3. [Git](https://git-scm.com/downloads)
4. [VSCode](https://code.visualstudio.com/download)

_An optional installation of [GitHub Desktop](https://desktop.github.com/) can be used for to use Git easier through a GUI._

The following extensions are required for the linting commit check:

- [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
- [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)

Install the following extensions for a better development experience:

- [Error Lens](https://marketplace.visualstudio.com/items?itemName=usernamehw.errorlens)
- [Tailwind CSS IntelliSense](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss)
- [Babel JavaScript](https://marketplace.visualstudio.com/items?itemName=mgmcdermott.vscode-language-babel)
- [Auto Close Tag](https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-close-tag)
- [Auto Rename Tag](https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-rename-tag)
- [Better Comments](https://marketplace.visualstudio.com/items?itemName=aaron-bond.better-comments)

## Running the project locally

To run the website on your local machine, follow these steps:

1. Clone the repository ([guide](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository))
2. Run `pnpm install` to install all the dependencies
3. Run `pnpm start` to start the development server
4. Open `http://localhost:4321` with your browser to see the website