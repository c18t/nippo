# AGENTS.md

This file provides guidance to AI assistants (Claude Code and other agents) when
working with code in this repository.

> **For comprehensive project context**, see `openspec/project.md` which
> contains detailed information about:
>
> - Project purpose and goals
> - Complete tech stack and dependencies
> - Architecture patterns and conventions
> - Testing strategy and constraints
> - Domain context and external dependencies

This file focuses on **practical commands and development workflows**.

<!-- OPENSPEC:START -->

## OpenSpec Instructions

These instructions are for AI assistants working in this project.

Always open `@/openspec/AGENTS.md` when the request:

- Mentions planning or proposals (words like proposal, spec, change, plan)
- Introduces new capabilities, breaking changes, architecture shifts, or big
  performance/security work
- Sounds ambiguous and you need the authoritative spec before coding

Use `@/openspec/AGENTS.md` to learn:

- How to create and apply change proposals
- Spec format and conventions
- Project structure and guidelines

Keep this managed block so 'openspec update' can refresh the instructions.

<!-- OPENSPEC:END -->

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
                  # Build production assets to output/ directory
pnpm build        # Direct pnpm invocation
```

The build process:

- Compiles `src/css/style.css` → `output/style.css`
- Compiles `src/js/main.ts` → `output/main.js`
- Uses Lightning CSS for CSS transformation and minification
- Targets browsers with `>= 0.25%` usage

**Preview:**

```bash
pnpm preview      # Preview production build locally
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
src/                    # Frontend asset sources
  ├── css/
  │   └── style.css     # Main stylesheet
  └── js/
      └── main.ts       # Main TypeScript entry point

templates/              # Go html/template format HTML templates
  ├── _layout.html      # Base layout template
  ├── _header.html      # Header partial
  ├── _footer.html      # Footer partial
  ├── index.html        # Index page template
  ├── nippo.html        # Nippo page template
  └── calender.html     # Calendar page template

output/                 # Build output directory (git ignored)
  ├── style.css         # Compiled CSS
  └── main.js           # Compiled JavaScript

test/                   # Vite public directory for test files

openspec/               # OpenSpec documentation
  ├── project.md        # Project context and specifications
  ├── AGENTS.md         # OpenSpec workflow instructions
  ├── specs/            # Specification documents
  └── changes/          # Change proposals
```

## Build Configuration

The project uses Vite with Lightning CSS:

- **vite.config.ts**: Main build configuration
  - Input: `src/css/style.css`, `src/js/main.ts`
  - Output: `output/style.css`, `output/main.js` (no hash in filenames)
  - `emptyOutDir: false` - build doesn't clear output directory
- **Lightning CSS**: CSS transformer and minifier
  - Browser target: `>= 0.25%` usage
  - Custom media queries enabled
- **TypeScript**: Strict mode enabled
  - ES2020 target
  - Module bundling via Vite

## Development Workflow

1. **Start development**: `mise run dev`
2. **Make changes** to files in `src/`
3. **Check formatting** before committing:
   - `pre-commit run --all-files` or
   - Let pre-commit hooks run automatically on commit
4. **Build for production**: `mise run build`
5. **Test the build**: Check `output/` directory or run `pnpm preview`

## Notes for AI Assistants

- HTML templates in `templates/` use Go's `html/template` syntax. They are NOT
  processed by Vite
- Only modify files in `src/` for frontend changes
- The `output/` directory should not be edited manually
- Asset filenames are fixed (no content hashing) for Go template integration
- Use `mise run` commands instead of direct npm/pnpm for consistency
