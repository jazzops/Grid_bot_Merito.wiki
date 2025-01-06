

Protototyp Panel Sieci Energetycznej
Monitoruj zużycie i generację energii w czasie rzeczywistym

Welcome to Our project
(https://smart-grid-gems-22.lovable.app/)

How can I edit this code?
There are several ways of editing your application.

Use browser

Simply visit the (https://smart-grid-gems-22.lovable.app/) and start prompting.

Changes made via Lovable will be committed automatically to this repo.

Use your preferred IDE

If you want to work locally using your own IDE, you can clone this repo and push changes. Pushed changes will also be reflected in Lovable.

The only requirement is having Node.js & npm installed - [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating)

Follow these steps:

### Prerequisites

*   **Bun:** You need Bun installed on your system. If you don't have it yet, follow the installation guide on the [official Bun website](https://bun.sh/docs/installation).

    You can typically install it using:

    ```bash
    curl -fsSL https://bun.sh/install | bash
    ```

### Installation

1.  **Clone the repository:**
    ```bash
    git clone [repository_url]
    cd [project_directory]
    ```
2.  **Install Bun:**
    This project relies on `bun` as a package manager, so you might need to install `bun` globally to your local env or update to the latest version.

    ```bash
    npm i -g bun
    ```
   
    Alternatively, you can use the bun install command:

    ```bash
    bun install
    ```
    **Note:** You can install this globally to use bun commands as a cli tool.
3.  **Install dependencies:**
    ```bash
    npm i
    ```
    or if you want to use bun's install:
    ```bash
    bun install
    ```
    This will install the project's dependencies listed in `package.json`.

### Running the Development Server

To start the development server, use the following command:

```bash
bun run dev
Contributing:
After you've cloned the repository, please stick to the following flow:

Create a new branch for your changes:

git checkout -b feature-name
Make your changes, then stage and commit them:

git add .
git commit -m "Description of changes"
Push your branch to the remote repository:

git push origin feature-name
Create a Pull Request: Go to the GitHub repository, create a pull request from your branch, and after approval merge using squash and merge option.

**Edit a file directly in GitHub**

- Navigate to the desired file(s).
- Click the "Edit" button (pencil icon) at the top right of the file view.
- Make your changes and commit the changes.

**Use GitHub Codespaces**

- Navigate to the main page of your repository.
- Click on the "Code" button (green button) near the top right.
- Select the "Codespaces" tab.
- Click on "New codespace" to launch a new Codespace environment.
- Edit files directly within the Codespace and commit and push your changes once you're done.

## What technologies are used for this project?

This project is built with .

- Vite
- TypeScript
- React
- shadcn-ui
- Tailwind CS-Gemini
- Gemini API

## How can I deploy ?

(https://smart-grid-gems-22.lovable.app/)  and click on Share -> Publish.

## I want to use a custom domain - is that possible?

We don't support custom domains (yet). If you want to deploy your project under your own domain then we recommend using Netlify. Visit our docs for more details: [Custom domains]