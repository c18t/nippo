# AGENTS.md

This file provides guidance to AI assistants (Claude Code and other agents) when
working with code in this repository.

## Project Overview

This repository holds the HTML templates and frontend assets (CSS/JS) of
[nippo.c18t.me](https://nippo.c18t.me), a site that displays daily reports
(nippo). A separate Go program,
[nippo-cli](https://github.com/c18t/nippo-cli), renders the templates. It is not
part of this repository.

There are no automated tests. Check changes with `mise run dev`.

## Development Environment

Development tools are managed via [mise](https://mise.jdx.dev/), and Node.js
packages via [pnpm](https://pnpm.io/). You can work either directly on the host
or inside the Dev Container (Codespaces or VS Code).

### Working in a Git Worktree

Do not change files directly on `main`. Work on a branch in its own git
worktree, both on the host and inside the Dev Container:

- If you are already in a non-`main` worktree, continue there.
- If you are on `main`, create a worktree before changing any files. If your
  tools or the user already manage worktrees, follow that instead:

  ```bash
  git worktree add ../<directory> -b <branch> main
  ```

Run the initial setup below in every new worktree, because `node_modules` is not
shared between worktrees. `mise trust` in the main checkout also covers its
worktrees. If neither is trusted, tools started by the pre-commit hook fail with
"Config files ... are not trusted".

### Initial Setup

```bash
mise trust
mise run setup    # Installs tools, pnpm packages, and pre-commit hooks
```

This installs:

- Node.js 26
- Python 3
- pnpm, pre-commit, gh, and other CLI tools
- All dependencies from package.json
- pre-commit hooks

Commits are not checked until the pre-commit hook is installed, and nothing
warns you about it. Confirm that the hook exists before the first commit:

```bash
test -f "$(git rev-parse --git-path hooks/pre-commit)" || mise run setup:pre-commit
```

### Essential Commands

**Development:**

```bash
mise run dev      # or: mise run d
                  # Start Vite development server with hot reload
```

**Building:**

```bash
mise run build    # or: mise run b
                  # Build production assets to assets/ directory
pnpm build        # Direct pnpm invocation
```

The build process:

- Checks types with `tsc`
- Compiles `src/nippo.css` → `assets/nippo.css`
- Compiles `src/nippo.ts` → `assets/nippo.js`
- Uses Lightning CSS for CSS transformation and minification
- Targets browsers with `>= 0.25%` usage

**Preview:**

```bash
pnpm preview      # Serve assets/ locally (there is no index page)
```

**Code Quality:**

**IMPORTANT**: When you modify files, you MUST run the appropriate linters to
check for errors before committing:

**For Markdown files** (any `.md` file):

```bash
markdownlint-cli2 "**/*.md"
```

This validates Markdown formatting and ensures documentation consistency.

**For TypeScript files** (`**/*.ts`):

TypeScript errors are checked during build with:

```bash
mise run build
```

**Run all linters and formatters:**

```bash
pre-commit run --all-files
```

This runs:

- Prettier (code formatting)
- markdownlint (Markdown linting)
- yamllint (YAML validation)
- shellcheck (shell script linting)
- Other configured hooks

## Project Structure

```text
src/                    # Frontend asset sources (Vite root)
  ├── index.html        # Sample page for the development server
  ├── nippo.css         # CSS entry point, imports styles/ in order
  ├── nippo.ts          # TypeScript entry point
  ├── components/       # Lit custom elements (theme toggle)
  ├── modules/          # Other TypeScript modules (none yet)
  └── styles/
      ├── reset.css     # Browser reset only
      ├── tokens.css    # Design tokens, light and dark colors
      ├── base.css      # Typography, links, motion, focus indicators
      ├── layout.css    # Header, main, footer, responsive, print
      └── content.css   # Article and calendar

templates/              # Go html/template format HTML templates
  ├── _layout.html      # Base layout template
  ├── _header.html      # Header partial
  ├── _footer.html      # Footer partial
  ├── index.html        # Index page template
  ├── nippo.html        # Nippo page template
  └── calender.html     # Calendar page template

assets/                 # Build output and static files (committed to git)
  ├── nippo.css         # Compiled CSS
  ├── nippo.js          # Compiled JavaScript
  ├── privacy.html      # Privacy policy page
  ├── terms.html        # Terms of service page
  ├── nippo_ogp.png     # Open Graph image
  ├── opensearch.xml    # OpenSearch description
  └── robots.txt
```

## Build Configuration

The project uses Vite with Lightning CSS:

- **vite.config.ts**: Main build configuration
  - Input: `src/nippo.css`, `src/nippo.ts`
  - Output: `assets/nippo.css`, `assets/nippo.js` (no hash in filenames)
  - `emptyOutDir: false` - build doesn't clear `assets/`, which also holds
    static files that are not built
- **Lightning CSS**: CSS transformer and minifier
  - Browser target: `>= 0.25%` usage
  - Custom media queries enabled
- **TypeScript**: Strict mode enabled
  - ES2022 target
  - Type checking by `tsc`, module bundling via Vite
- **.github/workflows/build.yaml**: Builds on every branch push except `main`,
  and commits `assets/` to the branch if the output changed

## Development Workflow

1. **Start development**: `mise run dev`
2. **Make changes** to files in `src/`
3. **Check formatting** before committing:
   - `pre-commit run --all-files` or
   - Let pre-commit hooks run automatically on commit
4. **Build for production**: `mise run build`
5. **Test the build**: Check `assets/` directory or run `pnpm preview`

## Notes for AI Assistants

- HTML templates in `templates/` use Go's `html/template` syntax. They are NOT
  processed by Vite
- Only modify files in `src/` for CSS and TypeScript changes
- Do not edit `assets/nippo.css` and `assets/nippo.js` manually. They are build
  output. Edit the other files in `assets/` directly
- In CSS, nest pseudo-classes and descendant selectors inside their parent rule.
  Lightning CSS compiles the nesting
- Asset filenames are fixed (no content hashing) for Go template integration
- Use `mise run` commands instead of direct npm/pnpm for consistency
