# nitro v3 nightly × @sentry/vite-plugin: `getVariableForExportName` crash

Minimal reproduction for a production-build crash in the **nitro environment**
when the Sentry vite plugin is present, on nitro-nightly builds newer than
2026-05-07.

## Reproduce

```sh
npm install
npm run build
```

Fails with:

```
✗ Build failed
Cannot read properties of null (reading 'getVariableForExportName')
    at getVariableForExportNameRecursive (rollup/dist/es/shared/node-entry.js)
    at Module.getVariableForExportName
    at Module.getExportedVariablesByName
    at Module.getRenderedExports
    at Chunk.renderModules
    ...
    at buildEnvironments (nitro-nightly/dist/vite.mjs)
```

The client and ssr environments build fine; only the final nitro env crashes.

## Matrix (all with vite 7.3.6, @tanstack/react-start 1.168.32, rollup 4.6x)

| nitro                                        | sentryTanstackStart() | result |
| -------------------------------------------- | --------------------- | ------ |
| nitro-nightly 3.0.1-20260507-123322-3a920552 | yes                   | ✓ builds |
| nitro-nightly 3.0.1-20260722-224121-77b77ffb | no                    | ✓ builds |
| nitro-nightly 3.0.1-20260722-224121-77b77ffb | yes                   | ✗ crash |

`build.sourcemap` on/off makes no difference. Sentry plugin: 
@sentry/tanstackstart-react 10.67.0 → @sentry/vite-plugin 5.4.0.

Bisect from a real app (same crash): nightlies 2026-05-19, 2026-06-10,
2026-07-07, 2026-07-22 all crash; 2026-05-07 is the last good one.
