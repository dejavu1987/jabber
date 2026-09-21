# Contributing to Jabber

Thanks for taking an interest in Jabber. Issues and pull requests are both welcome.

Everyone participating in this project is expected to follow the
[Code of Conduct](CODE_OF_CONDUCT.md).

## Getting set up

```sh
git clone https://github.com/dejavu1987/jabber.git
cd jabber
npm install
```

## Scripts

| Command | What it does |
| --- | --- |
| `npm test` | Run the Jest test suite |
| `npm run test-coverage` | Run the suite with a coverage report |
| `npm run build` | Compile TypeScript from `src/` into `build/` |

## Project layout

```
src/index.ts        the Jabber class — all generation logic
src/index.spec.ts   the test suite
src/bin/index.ts    the npx / CLI entry point
build/              compiled output (generated, not committed)
```

Source is TypeScript compiled to CommonJS with `strict` enabled. `build/` is generated
by `npm run build` and is gitignored — never commit it. It is produced automatically on
publish by the `prepublishOnly` script.

## Reporting a bug

Because Jabber's output is random, a bug report is much easier to act on with:

- the Jabber version and how you imported it (`require` or `import`)
- the constructor arguments you used, including any theme words
- the call you made, and what came back versus what you expected

If the behaviour is intermittent, say roughly how often it happens — several methods
depend on `Math.random()`, so some paths are hit rarely.

## Pull requests

1. Branch off `master`.
2. Add or update tests in `src/index.spec.ts` for anything you change.
3. Make sure `npm test` and `npm run build` both pass.
4. Keep the existing code style — the codebase uses two-space indent, double quotes and
   semicolons, and public methods carry JSDoc comments.
5. If you change or add public API, update `readme.md` too. The readme's API tables and
   examples are meant to match the code exactly, so please run any snippet you add.

CI runs `npm ci`, `npm run build` and `npm test` on Node.js 22 for every pull request
against `master` and every push to `master`. Publishing to npm and GitHub Packages
happens only when a GitHub release is created.

## Things to keep in mind

- **No runtime dependencies.** Staying dependency-free is a deliberate feature of this
  library. A PR that adds a runtime dependency is unlikely to be merged.
- **Output is intentionally not seeded.** If you want to propose seeding, please open an
  issue to discuss the API first — it affects every method.
- **Not a security tool.** Jabber uses `Math.random()` and is not suitable for
  generating secrets. Please don't add features that imply otherwise.

## Questions

Open an issue at
[dejavu1987/jabber/issues](https://github.com/dejavu1987/jabber/issues).
