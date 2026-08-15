# Project README

A **backup vault** of configuration files used across Vijay's development
environment. It stores curated root-level settings for code editors, linters,
and formatters so they can be deployed to new projects for consistent,
high-quality development.

---

## ✨ Highlights

- **Consistency First**: Every config option is documented with comments so you
  know exactly what each line does before copying it.
- **Copy & Deploy**: Each config file is self-contained — drop it into a new
  project and you are ready to go.
- **Not a Runnable App**: These are backup files, not a single application. The
  only executable tooling at the root is Prettier for formatting this vault.
- **AI-Friendly**: `AGENTS.md` guides coding agents (Kilo, Copilot, etc.) on how
  to work safely here.

---

## 📁 Directory Structure

```
/
├── .editorconfig       # Root editor standards (tabs, line endings, encoding)
├── .gitignore          # Root ignore rules
├── .prettierignore     # Root Prettier skip rules
├── prettier.config.mjs # Root Prettier config (Tabs + Tailwind plugin)
├── .vscode/            # Root VS Code workspace settings
│   └── settings.json   # Format-on-save, linting, extensions automation
├── package.json        # Root package.json (formatting only)
├── bun.lock            # Lockfile for the root toolchain
├── AGENTS.md           # Agentic coding guidelines
├── PROJECT-README.md   # This file
├── README.md           # GitHub profile README (magic file)
└── banner.png          # GitHub profile banner image
```

---

## 🎯 Purpose

- **Backup & Restore**: Copy/download configs to new projects for consistency.
- **Not Runnable**: These are backup files, not a runnable application.
- **Documentation-Rich**: Every config option is documented with comments.
- **Portable**: Each config file is self-contained and safe to copy into a
  fresh project.

---

## 🚀 Quick Start

Format every file in this vault with Prettier:

```bash
bun install
bun run format          # Format all supported files
bun run format:check    # Check formatting without writing
```

> Requires [Bun](https://bun.sh). The root only manages formatting — there is
> no application to build or run.

---

## 📦 What's Included

| File                    | Purpose                                                    |
| :---------------------- | :--------------------------------------------------------- |
| `.editorconfig`         | Global editor standards (tabs, line endings, encoding).    |
| `.gitignore`            | Prevents local noise and build artifacts from hitting Git. |
| `.prettierignore`       | Defines the "No-Format" zones for this vault.              |
| `prettier.config.mjs`   | The formatting engine (Tabs, Tailwind plugin).             |
| `.vscode/settings.json` | Workspace automation (fix-on-save, linting, formatting).   |
| `package.json`          | Root scripts for `format` / `format:check` only.           |

---

## 🤝 Contributing

When adding or editing configs, follow the writing standards in `AGENTS.md`
(every option commented, header with `Purpose:` and `Docs:`, preserved tab
indentation) and run `bun run format` before committing.

---

## 👤 Author

**Vijay Hardaha** — https://github.com/vijayhardaha
License: MIT
