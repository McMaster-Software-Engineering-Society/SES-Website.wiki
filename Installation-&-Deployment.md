The following steps outlined below will allow you to run a local deployment of the website on your own machine.

This would allow you to make local changes to the website, without affecting the production deployment until your changes are pushed & merged.

## Prerequisites

**The following software is required to clone the repository and deploy it:**

1. [Node.js](https://nodejs.org/en/download/)
2. [pnpm](https://pnpm.io/installation) (or install via Node.js with `npm install -g pnpm`)
3. [Git](https://git-scm.com/downloads)
4. [VSCode](https://code.visualstudio.com/download)

_An optional installation of [GitHub Desktop](https://desktop.github.com/) can be used for to use Git easier through a GUI._

<details>
  <summary>What does each of these do?</summary>
  <br>
  <ul>
    <li>
      <b>Node.js</b>: A JavaScript runtime that provides an environment for the website to run on 
    </li>
    <li>
      <b>pnpm</b>: A Node.js package manager (similar to npm) for handling package dependencies that the website requires to run
    </li>
    <li>
      <b>Git</b>: A version control system that allows multiple developers to track changes to files and the repository
    </li>
    <li>
       <b>VSCode</b>: A code editor + extensions to improve your coding experience
    </li>
  </ul>
</details>

**The following extensions are required for the linting commit check:**

- [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
- [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)

*These extensions allow for [code linting](https://en.wikipedia.org/wiki/Lint_(software))*

**Install the following extensions for a better development experience:**

- [Astro](https://marketplace.visualstudio.com/items?itemName=astro-build.astro-vscode)
- [Error Lens](https://marketplace.visualstudio.com/items?itemName=usernamehw.errorlens)
- [Tailwind CSS IntelliSense](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss)
- [MDX Preview](https://marketplace.visualstudio.com/items?itemName=xyc.vscode-mdx-preview)
- [Babel JavaScript](https://marketplace.visualstudio.com/items?itemName=mgmcdermott.vscode-language-babel)
- [Auto Close Tag](https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-close-tag)
- [Auto Rename Tag](https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-rename-tag)
- [Better Comments](https://marketplace.visualstudio.com/items?itemName=aaron-bond.better-comments)

## Running the project locally

To run the website on your local machine, follow these steps:

1. Clone the repository ([guide](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository))
2. Run `pnpm install` to install all the dependencies (only need to run once, or if the `package.json` is changed)
3. Run `pnpm start` to start the development server
4. Open `http://localhost:4321` with your browser to see the website