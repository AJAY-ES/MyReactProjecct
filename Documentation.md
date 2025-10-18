# Create a new Vite React project with TypeScript
npm create vite@latest ecommerce-app -- --template react-ts
C1-Initial commit

========================================================================================================================================

| File                                     | Purpose                                                                                   |
| ---------------------------------------- | ----------------------------------------------------------------------------------------- |
| **`package.json`**                       | Contains project metadata, dependencies, scripts, and configuration for npm/yarn.         |
| **`vite.config.ts`**                     | Configures Vite bundler — defines plugins, environment handling, and build optimization.  |
| **`tsconfig.json`**                      | Configures TypeScript compiler options (strictness, module resolution, paths, etc.).      |
| **`.eslintrc.json`**                     | Defines ESLint rules for code quality, syntax checking, and enforcing coding standards.   |
| **`.prettierrc`**                        | Configures Prettier to automatically format code (quotes, semicolons, line length, etc.). |
| **`.editorconfig`**                      | Ensures consistent editor behavior across environments (indentation, line endings, etc.). |
| **`.env` / `.env.local`**                | Stores environment variables like API URLs, secret keys, etc. (excluded from Git).        |
| **`.gitignore`**                         | Specifies which files/folders Git should ignore (e.g., `node_modules`, `.env`, `dist`).   |
| **`README.md`**                          | Project documentation — setup guide, commands, architecture overview.                     |
| **`index.html` (in /public)**            | Entry point of the app, where React mounts and meta tags are defined.                     |
| **`postcss.config.cjs`**                 | Configures PostCSS plugins (used when Tailwind or autoprefixer is enabled).               |
| **`tailwind.config.cjs`** *(optional)*   | Configures Tailwind CSS theme, custom utilities, and responsive settings.                 |
| **`lint-staged.config.js`** *(optional)* | Defines what files to lint/format before committing using `lint-staged`.                  |
| **`commitlint.config.js`** *(optional)*  | Enforces commit message conventions (e.g., Conventional Commits).                         |
| **`.husky/` (folder)**                   | Contains Git hooks for running pre-commit checks (lint, tests, etc.).                     |


npm install -D husky lint-staged
npx husky install

C2-"Basic config and husky"