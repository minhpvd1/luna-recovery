---
name: env-setup
description: Development environment setup and configuration. Use when the user asks to set up a development environment, install tools, or configure their system. Triggers on setup, install, configure, environment, nvm, pyenv, node, python.
---

# Environment Setup

## Node.js (nvm)
```bash
nvm install 24
nvm use 24
nvm alias default 24
```

## Python (pyenv)
```bash
pyenv install 3.14
pyenv global 3.14
python -m venv .venv
source .venv/bin/activate
```

## Git Config
```bash
git config --global user.name "Name"
git config --global user.email "email"
git config --global init.defaultBranch main
git config --global pull.rebase true
```

## Essential Tools
- ripgrep (rg), fd, bat, eza, delta, lazygit
- pnpm (npm alternative), yarn
- docker, docker-compose
- gh (GitHub CLI)

## Verification
```bash
node --version && npm --version
python --version && pip --version
git --version && gh --version
docker --version
```
