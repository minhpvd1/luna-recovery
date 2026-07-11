---
name: nvm-node
description: Node.js version management with nvm. Use when managing Node versions. Triggers on nvm, node version, npm, pnpm, node_modules, package manager.
---

# NVM & Node.js

## NVM Commands
- nvm install 24 (install LTS)
- nvm use 24 (switch version)
- nvm alias default 24 (set default)
- nvm ls (list installed)

## Package Managers
- pnpm: Fast, disk-efficient (recommended)
- npm: Standard, universal
- yarn: Alternative, berry (v2+)

## Global Packages
```bash
npm install -g @openai/codex
npm install -g typescript
npm install -g prettier
```

## Troubleshooting
- node_modules bloated: pnpm store prune
- Permission errors: use nvm, not system node
- Version mismatch: check .nvmrc file