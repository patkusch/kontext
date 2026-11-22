# Working in kontext

Give your markdown a lifecycle. Prove which docs are stale with git, pack fresh context for AI agents, and hand off state between sessions.

## Run the tests

```bash
npm ci
npm run build
npm test
```

Every test should pass before you start and after you finish.

## Where things are

- `src/`: the code
- `test/`: the tests
- `docs/`: written documentation

## Before you commit

- Make sure the tests pass.
- Put changes people will notice in `CHANGELOG.md`.
- Do not put real passwords, keys or private data in test files or examples. Use made-up ones.
