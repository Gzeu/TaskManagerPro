# CI audit — TaskManagerPro

Last detected failure: build: sh: 1: pod: not found

## Verification checklist
- `permissions: contents: read` in workflow
- `cache:` only when a lockfile is committed (npm / pnpm / yarn / pip / Cargo.lock)
- Build and test commands match the detected stack (TypeScript)
- No secrets in env; no dependency upgrade before CI is green

## Local reproduction
```
npm install
```
