# @toruslabs/loglevel-sentry

## 10.0.1

### Patch Changes

- f15cf27: Bump vite-plus from 1.5.0 to 1.8.0 and align the Vite alias (`vp migrate` + `vp install`), so `vp` commands resolve again. Also bumps the vitest family to 5.1.1, the versions vite-plus 1.8.0 peers expect.

## 10.0.0

### Major Changes

- 8543788: Require Node.js 24.22 or later and npm 12. Development and CI run on Node 26. Depend on Sentry JavaScript SDK 11. Publish the Vite+ build from the existing CommonJS and ESM entry points, with declarations at `dist/lib.cjs/index.d.ts`.
