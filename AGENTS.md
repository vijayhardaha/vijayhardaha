# AGENTS.md - Agentic Coding Guidelines

This repository is a **backup vault** for configuration files used across Vijay's development environment. It stores curated root-level configs for code editors, linters, and formatters (IDEs, shells, desktop environments) for quick deployment to new projects.

---

## 🏗️ Architecture

### Directory Structure

```
/                      # Root holds the backup config files directly
├── .editorconfig      # Editor standards (tabs, line endings, encoding)
├── .gitignore         # Root ignore rules
├── .prettierignore    # Prettier skip rules
├── prettier.config.mjs# Prettier config for this vault
├── .vscode/           # Root VS Code workspace settings
│   └── settings.json  # Format-on-save, linting, extensions automation
├── package.json       # Root package.json (formatting only)
├── bun.lock           # Lockfile for the root toolchain
├── AGENTS.md          # This file - agent instructions
├── PROJECT-README.md  # Project documentation
├── README.md          # GitHub profile README (magic file)
└── banner.png         # GitHub profile banner image
```

### Purpose

- **Backup & Restore**: Copy/download configs to new projects for consistency
- **Not Runnable**: These are backup files, not a runnable application
- **Documentation-Rich**: Every config option is documented with comments
- **Portable**: Each config file is self-contained and safe to copy into a
  fresh project

### Key Assumptions

- The repository holds backup config files, not a single runnable app.
- Do not assume a `package.json` at the repo root — check first before running
  scripts. The root only manages Prettier formatting.
- The root-level config files (`.editorconfig`, `.gitignore`,
  `.prettierignore`, `prettier.config.mjs`, `.vscode/`) are manually controlled
  backups — do not auto-format or auto-fix them unless explicitly asked.
- When adding new configuration files, keep them self-contained.

---

## 📋 Commands

### Root Level Only

```bash
pnpm format              # Format all files with Prettier
pnpm format:check        # Check formatting without fixing
```

---

## 🎨 Config File Writing Standards

When adding new config files to the root, follow these patterns:

### Header Pattern (REQUIRED)

**For JSON files:**

```json
// =======================================================================
// File Name
// =======================================================================
// Purpose: Brief description of what this config does
// Docs: https://link.to/docs
// =======================================================================

{
  // ---- Section Name ----
  // Option description
  "option": "value"
}
```

**For JS/MJS files:**

```javascript
/**
 * ======================================================================
 * File Name
 * ======================================================================
 * Purpose: Brief description of what this config does
 * Docs: https://link.to/docs
 * ======================================================================
 */

/** @type {import('...').Config} */
const config = {
  // ---- Section Name ----
  // Option description
  option: "value"
};

export default config;
```

### Rules

- Use `====` for main headers (10+ chars)
- Use `----` for sub-sections (10+ chars)
- Use `//` for JSON comments, `/**/` for JS comments
- Every config option MUST have a comment explaining its purpose
- Include `Purpose:` and `Docs:` in the header

---

## 📝 Copilot Instructions

This repo holds **backup configs**, not a single app:

1. Check for `package.json` before running scripts
2. Keep templates self-contained
3. Preserve tab indentation in config templates
4. Always add header comments to new config files
5. Document every option in config files
