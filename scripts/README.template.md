# Go Constant

**Create constant objects, define enums and build reusable record types with read-only fields.**

[![Source line coverage](https://img.shields.io/badge/coverage-100%25-brightgreen.svg)](#development)
[![Documentation](https://img.shields.io/badge/docs-{{DOCS_COVERAGE}}%25-{{DOCS_COLOUR}}.svg)](docs/API.md)

- **Version:** [{{VERSION}}](CHANGELOG.md)
- **Licence:** [{{LICENSE}}](LICENSE.md)

Use [`Constant()`](docs/API.md#constantvalue-name) when you need to pass a constant around as an object. It stores the value in a read-only [`.value`](docs/API.md#instancevalue) field and accepts an optional display name. A `const` declaration prevents you from reassigning the variable. [`Constant()`](docs/API.md#constantvalue-name) prevents you from replacing its [`.value`](docs/API.md#instancevalue). Any object stored as the value keeps its original mutability.

Use [`defineType()`](docs/API.md#definetypename-fields-options) to create reusable constructors for records with read-only fields and optional validation and normalisation. Use [`defineEnum()`](docs/API.md#defineenumdefinitions-name) to define a fixed set of named constants with optional metadata, value lookup and membership checks.

No runtime dependencies. TypeScript declarations included.

**[View full API documentation](docs/API.md)**

## Contents

{{TOC}}

## Installation

Using npm:

```sh
npm install go-constant
```

Using Yarn:

```sh
yarn add go-constant
```

### Runtime support

<!-- prettier-ignore -->
| Environment | Requirement |
| --- | --- |
| CommonJS | Node.js {{NODE_MIN_VERSION}} or later. |
| ES modules | Node.js 14.0.0 or later, or Node.js 12.x from 12.17.0, for native root and focused imports. |
| Browser | Browsers and workers need modern JavaScript with `Map`, `Set`, `Number.isFinite`, `Reflect.apply`, `Reflect.ownKeys`, `Object.create`, property descriptors and `new.target`. |

- **Module identity.** The CommonJS and ES module entry points share function identity.
- **Browser modules.** The `index.mjs` entry wraps CommonJS and requires a bundler for browser use.
- **Bundle compatibility.** Internet Explorer and ES5-only engines lack features required by the bundles. The bundles support content security policies that block dynamic code generation (`eval` and `Function`).

See [Development](#development) for contributor requirements.

## Usage

The default import `import Constant from 'go-constant'` gives you the same function as the named [`Constant`](docs/API.md#constantvalue-name) import.

### ES modules

<!-- prettier-ignore -->
```javascript
import { Constant, defineEnum } from "go-constant";

const red = Constant("#FF0000", "Red");
console.log(red.value);                                            // => "#FF0000"
console.log(red.name);                                             // => "Red"

const Status = defineEnum({ DRAFT: "draft", PUBLISHED: "published" }, "Status");
console.log(Status.name);                                          // => "Status"
console.log(Status.fromValue("published") === Status.PUBLISHED);   // => true
```

Both [`.value`](docs/API.md#instancevalue) and [`.name`](docs/API.md#instancename) are read-only.

### CommonJS

<!-- prettier-ignore -->
```javascript
const { Constant, defineEnum } = require("go-constant");

const red = Constant("#FF0000", "Red");
console.log(red.value);                                            // => "#FF0000"
console.log(red.name);                                             // => "Red"

const Status = defineEnum({ DRAFT: "draft", PUBLISHED: "published" }, "Status");
console.log(Status.name);                                          // => "Status"
console.log(Status.fromValue("published") === Status.PUBLISHED);   // => true
```

### Function subpaths

Use a subpath to import [`Constant`](docs/API.md#constantvalue-name), [`defineType()`](docs/API.md#definetypename-fields-options), or [`defineEnum()`](docs/API.md#defineenumdefinitions-name) directly. Each subpath supports default and named ES module imports. In CommonJS, `require('go-constant/defineEnum')` returns the function directly.

<!-- prettier-ignore -->
```javascript
import { defineEnum } from 'go-constant/defineEnum';

const Status = defineEnum({ DRAFT: 'draft', PUBLISHED: 'published' }, 'Status');
console.log(Status.name);                // => "Status"
console.log(Status.hasValue('draft'));   // => true
```

Root and subpath imports share function and instance identity across CommonJS and ES modules. Separately loaded package copies and browser bundles have their own constructors.

### Browser

- [Minified bundle](https://cdn.jsdelivr.net/npm/{{NAME}}@{{VERSION}}/dist/go-constant.min.js)
- [Readable bundle](https://cdn.jsdelivr.net/npm/{{NAME}}@{{VERSION}}/dist/go-constant.js)

Both bundles expose [`goConstant`](docs/API.md#constantvalue-name) when loaded with a script tag.

<!-- browser-distribution-example -->
<!-- prettier-ignore -->
```html
<script src="https://cdn.jsdelivr.net/npm/{{NAME}}@{{VERSION}}/dist/go-constant.min.js"></script>
<script>
  const { Constant, defineEnum } = goConstant;

  const red = Constant("#FF0000", "Red");
  console.log(red.value);                                            // => "#FF0000"
  console.log(red.name);                                             // => "Red"

  const Status = defineEnum({ DRAFT: "draft", PUBLISHED: "published" }, "Status");
  console.log(Status.name);                                          // => "Status"
  console.log(Status.fromValue("published") === Status.PUBLISHED);   // => true
</script>
```

Both bundles support CommonJS and AMD loaders and include source maps and licence notices.

Classic workers can load either bundle with `importScripts()` and access `goConstant`.

## Common tasks

<!-- prettier-ignore -->
| Task | API |
| --- | --- |
| [Store a read-only value](#store-a-read-only-value) | [`Constant()`](docs/API.md#constantvalue-name) |
| [Load and save a status](#load-and-save-a-status) | [`defineEnum()`](docs/API.md#defineenumdefinitions-name), [`fromValue()`](docs/API.md#myenumfromvalueinput), [`members`](docs/API.md#myenummembers), [`.value`](docs/API.md#mymembervalue) |
| [Create records with validated fields](#create-records-with-validated-fields) | [`defineType()`](docs/API.md#definetypename-fields-options) |
| [List the records you create](#list-the-records-you-create) | [`getInstances()`](docs/API.md#mytypegetinstances) |

### Store a read-only value

Pass the wrapper to code that needs to read the default. Add a display name when a description is useful. `Reflect.set()` returns `false` when it cannot change the read-only field.

<!-- prettier-ignore -->
```javascript
import { Constant } from "go-constant";

const DEFAULT_PAGE_SIZE = Constant(25, "Default page size");
Reflect.set(DEFAULT_PAGE_SIZE, "value", 50);   // => false
DEFAULT_PAGE_SIZE.value;                       // => 25
DEFAULT_PAGE_SIZE.name;                        // => "Default page size"
```

### Load and save a status

Use [`defineEnum()`](docs/API.md#defineenumdefinitions-name) to keep a form's status values and labels together. Look up the saved status with [`fromValue()`](docs/API.md#myenumfromvalueinput), falling back to draft if the value is unknown. Build the form options from [`members`](docs/API.md#myenummembers) and save the selected member's [`.value`](docs/API.md#mymembervalue).

<!-- prettier-ignore -->
```javascript
import { defineEnum } from "go-constant";

const Status = defineEnum({
  DRAFT: { value: "draft", label: "Draft" },
  PUBLISHED: { value: "published", label: "Published" },
  ARCHIVED: { value: "archived", label: "Archived" }
});

const saved = { status: "published" };
const status = Status.fromValue(saved.status) || Status.DRAFT;
const options = Status.members.map(({ value, label }) => ({ value, label }));

// After the user chooses Archived.
const selected = Status.ARCHIVED;
const payload = { status: selected.value };

status.label;                  // => "Published"
options[0];                    // => { value: "draft", label: "Draft" }
payload.status;                // => "archived"
```

### Create records with validated fields

Define the fields and a validator once. The constructor validates and normalises inputs before creating each record’s read-only fields.

<!-- prettier-ignore -->
```javascript
import { defineType } from "go-constant";

const Priority = defineType("Priority", ["code", "rank"], {
  validate(code, rank) {
    if (!Number.isFinite(rank)) throw new TypeError("rank must be finite");
    return [String(code).trim().toLowerCase(), rank];
  }
});

const urgent = Priority(" URGENT ", 30);
urgent.code;                   // => "urgent"
urgent.rank;                   // => 30
Priority("urgent", NaN);       // => throws TypeError
```

To use records as enum choices, spread each record to reuse its field values in a new member or store the original instance in a metadata field. See [Enum records, identity and freezing](docs/API.md#enum-records-identity-and-freezing).

### List the records you create

Set `trackInstances: true` in the options you pass to [`defineType()`](docs/API.md#definetypename-fields-options). Then call [`getInstances()`](docs/API.md#mytypegetinstances) on the returned constructor to get a fresh array of the records it has created, in registration order.

<!-- prettier-ignore -->
```javascript
import { defineType } from "go-constant";

const Priority = defineType("Priority", ["code", "rank"], {
  trackInstances: true
});

Priority("normal", 20);
Priority("urgent", 30);

const codes = Priority.getInstances()
  .sort((a, b) => b.rank - a.rank)
  .map(priority => priority.code);

codes;   // => ["urgent", "normal"]
```

## API summary

See the **[full API documentation](docs/API.md)** for parameters, return values, errors and examples.

{{API_SUMMARY}}

## Behaviour

### Create wrappers and reusable records

- Declared fields are enumerable, non-writable and non-configurable. New instances are extensible, and nested values retain their original mutability. Strict-mode assignment to a protected field throws; outside strict mode it is ignored.
- A factory call with exactly one instance of its own type reuses that object. Construction with `new` always creates a fresh wrapper or record. Separate package copies have separate identities.
- Validators run synchronously before field creation. Return an array to normalise arguments or `undefined` to keep them; errors propagate and promises are unsupported. Only own, supported configuration keys are accepted.
- Coercion is opt-in for generated types. No automatic `toString`, `toJSON` or `Symbol.toPrimitive` is installed. A declared [`valueOf`](docs/API.md#a-data-field-named-valueof) data field cannot be combined with a non-null coercion option.

### Read tracked instances

Tracking is disabled by default. [`getInstances()`](docs/API.md#mytypegetinstances) throws `Error` on types with tracking disabled. Enable [`trackInstances`](docs/API.md#definetypename-fields-options) when defining the type to collect instances. An enabled registry with no records returns an empty array. A tracking type retains references to its registered records for as long as the type is reachable.

### Choose a fixed set

Use [`defineEnum()`](docs/API.md#defineenumdefinitions-name) when the values are known at definition time. Use [`defineType()`](docs/API.md#definetypename-fields-options) when callers need to construct records as they go.

The enum, its members and its [`members`](docs/API.md#myenummembers) array are shallowly frozen. The factory copies top-level fields without modifying or freezing the input definitions. Nested metadata is shared and retains its original mutability. Duplicate values throw. Lookup compares stored values exactly, so `0` and `"0"` are distinct.

The top-level key [`name`](docs/API.md#myenumname) is reserved for the enum's read-only, non-enumerable name. An unnamed enum has [`.name`](docs/API.md#myenumname) set to `null`. Members can still use `name` as metadata or `"name"` as a stored value.

See the [full behavioural contracts](docs/API.md#behaviour) for named inputs, validation, instance identity, lookup policies and symbol fields.

## TypeScript

TypeScript declarations are included; no separate `@types` package is required.

Declarations describe constant wrappers, enum members and generated record constructors. [`fromValue()`](docs/API.md#myenumfromvalueinput) accepts `unknown` and returns a member or `undefined`. A literal input narrows the possible member types, including their metadata. [`hasValue()`](docs/API.md#myenumhasvalueinput) returns `boolean` without narrowing the input.

To infer record field types, annotate validator inputs and return a typed tuple, or supply explicit key/value tuples. Unspecified field values default to `unknown`. TypeScript checks the arguments a [generated constructor](docs/API.md#mytypeargs) accepts. An existing record can be reused by the constructor at runtime, while TypeScript still requires its shape to match the accepted arguments.

Consumer declarations require TypeScript 5.4 or later. Use Node16, NodeNext or Bundler resolution to select declarations for the corresponding module format through the package export map. The package's `index.d.ts` also declares the browser and worker global `goConstant` for scripts.

<!-- prettier-ignore -->
```typescript
import { defineEnum } from "go-constant";

const Status = defineEnum({ DRAFT: "draft", PUBLISHED: { value: "published", label: "Published" } });
type StatusMember = (typeof Status.members)[number];
type StatusValue = StatusMember["value"];

function readStatusValue(input: unknown): StatusValue | undefined {
  return Status.fromValue(input)?.value;
}

console.log(readStatusValue("published"));           // => "published"
console.log(Status.fromValue("published")?.label);   // => "Published"
```

See the [TypeScript examples and limitations](docs/API.md#typescript) for named inputs, validation-only hooks, coercion and optional configuration, and the [tested compiler matrix](https://github.com/fishgoldworks/go-constant/blob/master/CONTRIBUTING.md#typescript-compatibility) for compatibility coverage.

## Performance

Each construction defines one protected property per declared field. Nested objects retain their original references. Validation adds the cost of the callback you supply.

Tracking keeps a strong reference to each registered record while its type remains reachable. Each [`getInstances()`](docs/API.md#mytypegetinstances) call allocates and copies a shallow array, so snapshot cost grows with the number of tracked records. Use tracking for bounded definition sets; see the [construction and registration rules](docs/API.md#mytypeargs) for the registration boundary.

The [benchmark guide](https://github.com/fishgoldworks/go-constant/blob/master/benchmarks/README.md) gives commands and methodology for reproducible comparisons. The [historical performance report](https://github.com/fishgoldworks/go-constant/blob/master/docs/performance.md) records the measurements behind the built-in wrapper optimisation.

## Migration

When upgrading from 1.x to 2.0, update factory calls, instance tracking and imports, and review the stricter construction rules.

- Rename [`newType()`](docs/migration.md#rename-the-record-type-factory) calls and imports to [`defineType()`](docs/API.md#definetypename-fields-options).
- Rename the [`saveInstances`](docs/migration.md#replace-mutable-registry-access-with-snapshots) option to [`trackInstances`](docs/API.md#definetypename-fields-options).
- For tracked types, replace [`MyType.instances`](docs/migration.md#replace-mutable-registry-access-with-snapshots) with [`MyType.getInstances()`](docs/API.md#mytypegetinstances), which returns a fresh snapshot.
- Update [type configuration](docs/migration.md#capture-valid-configuration-when-defining-a-type) to use valid fields and options. The factory validates and captures configuration when the type is defined.
- Update [validators](docs/API.md#validation-and-normalisation) to throw on rejection and return an array or `undefined` on success.
- Replace factory calls that initialise an explicit receiver with a normal factory call or construction with `new`. Review the [instance reuse rules](docs/migration.md#review-instance-reuse-and-explicit-receivers) if you pass an existing instance with additional arguments.
- Update code that enumerates configured [`valueOf()`](docs/API.md#instancevalueof) methods or assigns to [`Constant.defineType`](docs/API.md#constantdefinetype). Configured coercion methods are now non-enumerable and the attached factory is protected.
- Use TypeScript 5.4 or later with the included declarations and review the [TypeScript upgrade guidance](docs/migration.md#use-public-imports-and-included-declarations) for previously untyped consumers.
- Replace internal deep imports with [supported public entry points](docs/migration.md#use-public-imports-and-included-declarations).
- Replace the browser and worker global [`Constant`](docs/API.md#constantvalue-name) with [`goConstant`](docs/API.md#constantvalue-name).

See the [migration guide from 1.x to 2.0](docs/migration.md) for the complete changes and upgrade examples.

## Development

Use npm for development. Contributor tools require Node.js 22.16.0 or later within Node 22, or Node.js 24 or later, and use the pinned TypeScript {{TYPESCRIPT}} compiler. See [Runtime support](#runtime-support) for consumer requirements.

```sh
npm ci
npm run build
npm test
```

Edit `scripts/README.template.md` and `scripts/API.template.md`. `npm run build` regenerates `README.md` and `docs/API.md`, then assembles the consumer package under `package/`, including the browser bundles in `package/dist/`. Use `npm run docs` for documentation-only updates.

Pass an exact Node.js 8.0.0 consumer executable to both verification commands. Install the Playwright browsers after `npm ci` to run the browser gate.

```sh
npm run verify -- --node /path/to/node-8.0.0
npx --no-install playwright install chromium firefox webkit
npm run verify:all -- --node /path/to/node-8.0.0
```

`npm run verify` checks lint, formatting, generated documentation, source coverage, declarations, build recovery, package contents, tooling, targeted mutations and installed consumers. `npm run verify:all` adds Chromium, Firefox and WebKit checks against the same archive, including the browser bundles and README example.

Use `npm run pack:package` to create a local candidate in `artifacts/` and install that tarball in a separate consumer project.

The coverage badge measures executable source-line coverage. The documentation badge measures public API reference coverage.

See the [development guide](https://github.com/fishgoldworks/go-constant/blob/master/CONTRIBUTING.md) for browser setup, local installation, retained candidates and build recovery.

## Further reading

- [Full API documentation](docs/API.md) covers signatures, parameters, return values, errors and examples.
- [Changelog](CHANGELOG.md) records release changes.
- [Development guide](https://github.com/fishgoldworks/go-constant/blob/master/CONTRIBUTING.md) covers local installation, build recovery and verification.
- [Test coverage guide](https://github.com/fishgoldworks/go-constant/blob/master/docs/test-coverage.md) explains the tested scenarios and their limitations.
- [Historical performance report](https://github.com/fishgoldworks/go-constant/blob/master/docs/performance.md) records benchmark measurements and the changes they informed.

## Licence

Licensed under the [MIT licence](LICENSE.md).
