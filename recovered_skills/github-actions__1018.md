---
name: github-actions
description: GitHub Actions workflow templates. Use for CI/CD automation. Triggers on GitHub Actions, CI, CD, workflow, automation, pipeline, deploy.
---

# GitHub Actions Templates

## CI Pipeline
```yaml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '24' }
      - run: pnpm install --frozen-lockfile
      - run: pnpm lint
      - run: pnpm test
      - run: pnpm build
```

## Deploy
```yaml
name: Deploy
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pnpm install --frozen-lockfile
      - run: pnpm build
      - uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
```

## Matrix Testing
```yaml
strategy:
  matrix:
    node: [20, 22, 24]
    os: [ubuntu-latest, macos-latest]
```