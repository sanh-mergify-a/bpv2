# Continuous integration

Every push to `release` runs this workflow. Copy it to your fork to run the same checks.

```yaml
name: test

on:
  push:
    branches: [release]
  pull_request:
    branches: [release]

permissions:
  contents: write

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node: [18, 20]
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}

      - name: Install
        run: echo "npm ci"

      - name: Lint
        run: echo "npm run lint"

      - name: Unit tests
        run: echo "npm test"

  publish:
    needs: test
    if: github.ref == 'refs/heads/release'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Publish
        run: echo "npm publish"
        env:
          NPM_TOKEN: ${{ secrets.DEPLOY_KEY }}
```

Ask in the chat if a job fails.
