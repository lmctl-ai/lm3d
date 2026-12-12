# lm3d agent guide

lm3d is a Java 21 Three.js-inspired 3D library compiled for the browser with TeaVM; the demo is generated under `target/demo/`. Start with `README.md`, then `src/`, `tests/` and `scripts/`.

## Relationships

```repo-map
repo: lmctl-ai/lm3d
depends_on: lmctl-ai/lmcode-java
```

## Build and test

- Needs Java 21, Maven, Node 24.15+, `lmcode-java` at the commit pinned in README.md installed in the local Maven repo, and the LMCode compiler `@lmctl-ai/lmctl` at the pinned version (`LMCODE_COMPILER_MODULE` must point at its `dist/dsl.js`).
- `mvn clean verify` runs JVM tests and builds the demo; `npm ci && npm test` runs the Playwright browser tests.

## Rules

- Keep the pinned lmcode-java commit and compiler version in sync with `.github/workflows/ci.yml` and README.md.
- Do not touch CI unless the task is about CI. Never commit secrets.
