# eslint-shared-config

Common ESLint rules for my projects

## Usage

1. Add a dependency
   ```shell
   pnpm add -D git+https://github.com/chika3742/eslint-shared-config.git#<latest commit SHA>
   ```
2. Edit `eslint.config.{js,ts}`
   ```ts
   import { defineConfig } from "eslint/config"
   import config from "eslint-shared-config"
   
   export default defineConfig([
     ...config,
   ])
   ```
