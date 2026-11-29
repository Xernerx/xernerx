<!-- @format -->

# xernerx

## 5.3.2

### Patch Changes

- Updated @xernerx/stats

## 5.3.1

### Patch Changes

- Link GitHub Packages (`npm.pkg.github.com`) publish step to canonical `${GITHUB_REPOSITORY}` with `GITHUB_TOKEN`.

## 5.3.0

### Minor Changes

- <!-- @format -->
  
  Update `@xernerx/*` dependencies (`@xernerx/framework@^1.3.0`, `@xernerx/websocket@^0.5.0`, `@xernerx/terminal@^1.2.1`, `@xernerx/extension-builder@^0.1.1`, `@xernerx/hooks@^0.3.1`, `@xernerx/stats@^1.0.15`) and authenticate `Xernerx/docs` clone in `.github/workflows/push.yml`.

## 5.2.1

### Patch Changes

- <!-- @format -->
  
  Update `packageManager` to `pnpm@12.21.0`.

## 5.2.0

### Minor Changes

- <!-- @format -->
  
  Update `@xernerx/framework` to `^1.2.0`, `@xernerx/hooks` to `^0.3.0` (`XernerxUser.shadowban` and `UserEngagementState.shadowban` support), and `@xernerx/commands` to `^0.2.8`.

## 5.1.4

### Patch Changes

- Update `@xernerx/framework` to `^1.1.3` with fixed `XernerxUser` and `XernerxGuild` monetization and premium checks.

## 5.1.3

### Patch Changes

- Update `@xernerx/framework` to `^1.1.2` and `@xernerx/terminal` to `^1.2.0` with unified `terminal.update()` support.

## 5.1.2

### Patch Changes

- updated dependencies

## 5.1.1

### Patch Changes

- Update `XernerxCLI.create` to install only the selected `@xernerx/*` packages, use Node's native `--env-file=.env` flag instead of `dotenv`, default `ENVIRONMENT="DEVELOPMENT"` for `global` / `dev` checks, and stop `@xernerx/terminal`'s default singleton spinner during interactive CLI prompts.

## 5.1.0

### Minor Changes

- Add built-in `XernerxCLI` (`xernerx` and `create-xernerx-app` binaries supporting `create`, `dev`, `build`, and `start`), re-export `@xernerx/hooks`, and update documentation and JSDoc comments.

## 5.0.2

### Patch Changes

- Update `@xernerx/commands` to `^0.2.3` and remove local workspace overrides.

## 5.0.1

### Patch Changes

- e9873f3: Re-export all `@xernerx/*` packages (`@xernerx/framework`, `@xernerx/commands`, `@xernerx/stats`, `@xernerx/terminal`, and `@xernerx/websocket`) from `xernerx`.

## 5.0.0

### Major Changes

- Unified meta-package re-exporting `@xernerx/framework`, `@xernerx/commands`, `@xernerx/stats`, `@xernerx/terminal`, and `@xernerx/websocket`.
