<!-- Installed by builder init or npx skills add. A reinstall replaces local edits. Put project-specific guidance in AGENTS.md instead. -->

# Creating a schematic

## Should you?

**The threshold**: does this exact shape already repeat somewhere else in this codebase, or are you about to hand-write it again? If yes, create a schematic: codifying it now pays for itself the next time the shape repeats. If the task is bespoke, with nothing else in the codebase like it and nothing that will be, hand-write it instead. A schematic only pays for itself once code stops being unique.

### Example: a one-off fix

You need to correct a single typo in one file, once. Nothing else in the codebase shares this shape, and nothing will need it again. **The answer: do not create a schematic.** The cost of authoring, testing and maintaining it would never be recovered.

### Example: a repeating pattern

You're about to hand-write the third REST endpoint that follows the exact same handler + route + test shape the last two already used. **The answer: create a schematic.** Codifying the shape now saves every write after this one.

## Where the facts live

This guide holds the rules that fail silently or late. The rest is documented where it is maintained:

- **CLI**: `builder new schematic --help`, `builder describe --help` and `builder info --help` give every flag and requirement. Errors carry their own remedy.
- **SDK types**: each entry point ships its declarations in the workspace's `node_modules/@pbuilder/sdk/dist/`: `commons/index.d.ts` for the verbs, `testing/index.d.ts` for tests, `dialects/<name>/index.d.ts` for each dialect.
- **Guides** on https://schematics.pbuilder.dev: [mutation verbs](https://schematics.pbuilder.dev/guides/mutation-verbs/), [scaffolding](https://schematics.pbuilder.dev/guides/scaffolding/), [templates](https://schematics.pbuilder.dev/guides/templates/), [modifying files](https://schematics.pbuilder.dev/guides/modify/), [type generation](https://schematics.pbuilder.dev/guides/type-generation/) and [testing](https://schematics.pbuilder.dev/getting-started/testing/).

## The first-run loop

1. **Scaffold**: `builder new schematic <name> --title "<one line>" --job "<verb plus object>"` creates `factory.ts` and `schema.json`, registers the schematic, and generates `schema.generated.ts` once. Pass one `--job` per thing the schematic does, each a verb plus an object (`--job "expose a REST endpoint"`). `builder new schematic --help` covers the other flags: another collection, an evaluation schematic, keywords and description.
2. **Check how it will be chosen**: the title, Jobs, keywords and description are what a future agent selects the schematic by. `builder info <collection>:<schematic>` shows them and whether the schematic is selectable. Make the Jobs say when an agent should choose it; `builder describe` changes them later.
3. **Edit `schema.json`**: declare the schematic's real inputs, following the rules below.
4. **Regenerate `schema.generated.ts`**: see the next section.
5. **Execute it once for real**: run it per use.md and read what it wrote before trusting it.

### Regenerate schema.generated.ts, and check that it did

Scaffolding generates `schema.generated.ts` once. **Every later `schema.json` edit needs a manual regeneration**: run `pbuilder-codegen` through the project's package manager (`pnpm exec`, `npx` or `bunx`), naming the schematic directory (`schematics/<name>`) or `--project <dir>`.

When the workspace resolves its SDK through `sdk.root`, `node_modules/@pbuilder/sdk` is a symlink and the package manager creates no `pbuilder-codegen` shim, so `pnpm exec`/`npx`/`bunx` report the binary missing although the SDK works. Run the script directly instead: `node node_modules/@pbuilder/sdk/dist/bin/pbuilder-codegen.js`, with the same arguments.

Confirm the regeneration the way use.md does: the `@schema-digest` comment inside `schema.generated.ts` changed.

## Anatomy

```
schematics/<name>/
├── schema.json           # declared inputs
├── schema.generated.ts   # pbuilder-codegen output — NEVER edit
└── factory.ts            # default-exports the BARE factory function
```

## schema.json

- Top-level shape: `{"properties": {"name": {"type": "string", "label": "Resource name", "description": "Name of the resource to generate", "required": true}}}`.
- Give every input a `description` saying what it means, with an example (`"Plural path segment of the resource, such as matters"`). Selection decides an input's value from it. An input with a missing or blank `description` makes the whole generator unselectable, and `builder describe` never edits `schema.json`, so fix it here. `label` is only the text of an interactive prompt and never counts as a description.
- Types: `string` | `number` | `boolean` | `enum`. **`label` is REQUIRED on every property**: codegen fails without it.
- An `enum` property lists its values under `choices`. Never declare `enum` alone: the CLI rejects it.
- Avoid `list` in typed schematics: the CLI accepts it, but codegen rejects it.
- `required` omitted means the generated field is NON-optional; only `required: false` makes it optional. A field with a `default` should also set `required: false`.
- `sensitive: true` masks the value in CLI output and the JSON envelope.

## Factory contract

- `export default async (input: Input) => { … }`: the BARE factory function, sync or async, with `Input` imported from `./schema.generated.ts`. Never wrap it in `defineFactory` (the runner rejects double-wrapping); never hand-write `Input`.
- Verbs only SCHEDULE directives. The engine writes to disk only after the factory returns: all or nothing, and any throw means zero files written.
- Never add sibling modules named `pre-execute` or `post-execute`: the names are reserved.

## Verbs: the traps

`@pbuilder/sdk/commons` exports the verbs; their signatures are in the SDK types above. What the types do not tell you:

- Reach for `scaffold` first whenever you generate more than a couple of files. Its filters fail when they match nothing, while an empty source folder is a silent no-op.
- **Always pass `options: {}` to `create` when there is nothing to interpolate.** Omitting it in an untyped call site rejects the whole batch.
- Collisions fail closed: `create`, `rename`, `move`, `copy` and `copyIn` reject an existing destination unless `{force: true}`. `replaceContent` fails when the path does not exist; `remove` of an absent file is not an error.
- `find(path).read()` returns `undefined` (absent), `''` (empty) or the content. Branch with strict `=== undefined` / `=== ''`, never `if (!content)`. There is no exists check: `read()` IS the existence check.
- Generating thousands of files: force a flush with `await find(<any-path>).read()` every ~1,000 scheduled writes.
- `glob` leaves out the files that `glob.exclude` in `project-builder.json` matches; `find` still reads them.

## Dialect or replaceContent

A dialect edits a file through its syntax tree and writes back only what changed, so formatting and comments survive, and its import ops never duplicate a line on a re-run. Use the dialect when one covers the file's extension and the edit is structural: add an import, register a provider, set a JSON key, add a YAML entry. Use `find().read()`, string surgery and `replaceContent` only when no dialect covers the file, or when the factory replaces the whole file. Then make the edit idempotent yourself by checking before you insert.

Chain every edit of one file on one dialect handle: the chain flushes as one write. A handle's `replaceContent` rejects while a dialect edit is still pending on it.

The SDK ships ten dialects, each with its own guide:

| Entry point | Files | Guide |
|---|---|---|
| `@pbuilder/sdk/typescript` | `.ts`, `.tsx` | [TypeScript](https://schematics.pbuilder.dev/guides/modify/#the-typescript-dialect) |
| `@pbuilder/sdk/react` | `.tsx`, `.jsx` | [React](https://schematics.pbuilder.dev/guides/modify/#the-react-dialect) |
| `@pbuilder/sdk/angular` | Angular `.ts` | [Angular](https://schematics.pbuilder.dev/guides/angular-dialect/) |
| `@pbuilder/sdk/nestjs` | NestJS `.ts` | [NestJS](https://schematics.pbuilder.dev/guides/nestjs-dialect/) |
| `@pbuilder/sdk/json` | `.json`, `.jsonc` | [JSON](https://schematics.pbuilder.dev/guides/json-dialect/) |
| `@pbuilder/sdk/yaml` | `.yaml`, `.yml` | [YAML](https://schematics.pbuilder.dev/guides/yaml-dialect/) |
| `@pbuilder/sdk/css` | `.css` | [CSS](https://schematics.pbuilder.dev/guides/css-dialect/) |
| `@pbuilder/sdk/csharp` | `.cs` | [C#](https://schematics.pbuilder.dev/guides/csharp-dialect/) |
| `@pbuilder/sdk/aspnet` | ASP.NET Core `.cs` | [ASP.NET Core](https://schematics.pbuilder.dev/guides/aspnet-dialect/) |
| `@pbuilder/sdk/msbuild` | `.csproj`, `.props`, `.targets`, `.slnx` | [MSBuild](https://schematics.pbuilder.dev/guides/msbuild-dialect/) |

In a `.modify()` callback, operate ONLY on the tree the callback hands you, and take helpers from the same entry point's `astLibrary` export. Never install an AST library into the host project yourself. Inserted source strings are verbatim and never validated: you own their syntax.

## Templates

Go templates with `{= .field | pipe =}` delimiters and dotted field references. There are exactly 7 pipes: `upper lower capitalize dasherize underscore camelize classify`. There is no pluralize, and `classify` does NOT singularize. A missing key or a `null` option value is an error. The safest path: build the final strings in the factory and emit templates with no `{= =}` at all, which render verbatim.

## Testing factories

`runFactoryForTest(factory, input, {seed?, packageDir?})` from `@pbuilder/sdk/testing` runs a factory in memory, without the engine:

- `result.tree` is a `Map` (typed `ReadonlyMap<string, string>`) of COMMITTED writes only. Read it with `result.tree.get(path)` and `result.tree.has(path)`, never with object indexing or `Object.keys`. An untouched `seed` entry is absent from the tree, which is how you assert idempotence.
- `result.error` is the authoring rejection or the factory's own throw, `undefined` on success.
- Pass `packageDir: import.meta.dir` (never `import.meta.url`) to enable schema validation and anchor package-local files.
- Tests run under `bun test`. Wire them as a package script (for example `"test:schematics": "bun test schematics"`) and name files `*.test.ts` so the app's own test runner ignores them.
- The test runner accepts some writes that a real `execute` rejects, so execute the schematic once for real before trusting it (step 5 above).

For a factory that writes only `src/greeting.ts` with content `hello` and leaves seeded `existing.txt` unchanged:

```typescript
expect(result.error).toBeUndefined();
expect(result.tree.get("src/greeting.ts")).toBe("hello");
expect(result.tree.has("existing.txt")).toBe(false);
expect([...result.tree.keys()]).toEqual(["src/greeting.ts"]);
```
