# Agent Instructions

## Overview

`string-and-object-tools` is a small CommonJS utility library for flattening, querying, and transforming strings and JSON objects.

- Source code: `src/index.js`
- Compiled entry point (`package.json` `main`): `lib/index.js` (committed to git)
- Tests: `test/index-test.js`
- Babel config: `babel.config.js` (`@babel/preset-env`)
- Documentation config: `documentation.yml`

## Commands

- Run tests: `npm test` (Mocha with `@babel/register`)
- Build `lib/index.js` from `src/index.js`: `npm run build`
- Regenerate HTML docs: `npm run doc`

## Key Constraints & Conventions

1. **Always rebuild `lib/index.js` after editing `src/index.js`.**
   The package `main` field points to `lib/index.js` and it is tracked in git. Run `npm run build` and verify the compiled output whenever `src/index.js` changes.

2. **Keep `objectHasOwnProperty` synchronous.**
   Callers expect `objectHasOwnProperty(obj, dotNotation)` to return a synchronous `boolean` (not a `Promise`). Do not make it `async`.

3. **Use `jsonata` safely in `objectHasOwnProperty`.**
   - `jsonata` v2 (`2.3.3`) `evaluate()` is asynchronous and returns a `Promise` (which is always truthy if not awaited). Never call `jsonata(...).evaluate(...)` synchronously in `objectHasOwnProperty`.
   - Instead, parse synchronously with `jsonata(theString).ast()`, validate the AST with `isSafePathAst` (allowing only `path` ASTs with `name` steps and non-negative integer index filters), and traverse `theObj` synchronously using `Object.prototype.hasOwnProperty.call`.
   - This prevents arbitrary JSONata expression execution, range DoS, and prototype-chain traversal (`toString`, `constructor`, `__proto__`).

4. **Verify before finishing.**
   Run `npm run build` and `npm test` after any code or dependency change.
