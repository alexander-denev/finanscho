# Build prompt: local-first personal finance app

You are building a complete, production-quality personal finance application from an empty directory. Work autonomously through every phase below. Do not skip verification gates. When a requirement is ambiguous, choose the option that best preserves the architecture rules in this document, record the decision in `docs/DECISIONS.md`, and continue.

---

## 1. Product summary

A single-user personal finance manager. It is **local-first**: every feature works fully offline, and all data lives in IndexedDB on the device. The user can optionally connect a **WebDAV server** to **synchronize the same data across multiple devices** (e.g., an Android phone, an iPhone, and a desktop browser). The app runs as a responsive web app on desktop and is packaged with Capacitor for Android and iOS from the same codebase.

### Version 1 scope

In scope:
- **Accounts**: create, edit, archive. Types: cash, checking, savings, credit card, other. Each account has a name, type, currency code, opening balance, and optional color.
- **Categories**: income and expense categories with name, kind (income/expense), color, and icon key. A sensible default set is seeded on first run.
- **Transactions**: income, expense, and transfer between two accounts. Fields: date, amount, account, category (not for transfers), payee, note. List with filters (account, category, month, text search), plus add, edit, and delete.
- **Budgets**: a monthly spending limit per expense category. Month picker, spent vs. limit, remaining amount, progress indicator, and a "Copy last month's budgets" action.
- **Recurring transactions**: rules with frequency (daily, weekly, monthly, yearly), interval, start date, optional end date, and a transaction template. Due occurrences are materialized automatically as real transactions up to today. The dashboard shows upcoming occurrences for the next 30 days.
- **Dashboard**: balances per account, total per currency, this month's income/expense, budget status summary, and upcoming recurring transactions.
- **Settings**: default currency, theme (system/light/dark), device name, WebDAV sync configuration, manual sync, sync status, and JSON export/import of the full local database.

Out of scope for v1 (but do not make architectural choices that block them): multi-currency conversion, CSV/OFX import, charts/reports, end-to-end encryption, server-side snapshot compaction.

A single currency is used for totals in v1 (euro). Still store a `currency` code on every account and group totals by currency, so multi-currency can be added later without migration.

---

## 2. Tech stack (use exactly this)

| Concern | Choice |
|---|---|
| Language | JavaScript (ES2022+, ES modules). `.js` for plain modules, `.jsx` for files containing JSX. No TypeScript source files. |
| Types | JSDoc annotations checked by the TypeScript compiler (`checkJs`, `strict`, `noEmit`), including `.jsx` files and component props. |
| Build | Vite with `@preact/preset-vite`. |
| UI | Preact, function components only, JSX with the automatic runtime (`jsxImportSource: "preact"`). No `preact/compat` unless a later dependency requires it. |
| Reactivity & state | Signals. The `state` layer uses `@preact/signals-core` (no Preact dependency). The `ui` layer uses `@preact/signals` (Preact bindings). |
| Styling | CSS Modules (`ComponentName.module.css`, built into Vite) plus global design tokens as CSS custom properties. |
| Routing | A small in-house hash router built on a signal (`#/transactions`, etc.), so it works in Capacitor and on any static host without server rewrites. |
| Persistence | IndexedDB via the `idb` package. |
| Sync | WebDAV over HTTP, implemented in-house (no WebDAV library). |
| Native | Capacitor (latest stable) with Android and iOS platforms, `@capacitor/app` for lifecycle events. |
| Desktop offline | `vite-plugin-pwa` for a web app manifest and service worker (installable, offline). |
| Lint | ESLint 9+ flat config: `@eslint/js` recommended, `eslint-plugin-react` and `eslint-plugin-react-hooks` configured for Preact, `eslint-plugin-jsx-a11y`, `eslint-plugin-jsdoc`, `eslint-plugin-import-x`, `eslint-plugin-unicorn` (only for `filename-case`), `eslint-config-prettier`. |
| Format | Prettier, run as its own script. Do **not** use `eslint-plugin-prettier`; `eslint-config-prettier` disables conflicting rules instead. |
| Tests | Vitest. `fake-indexeddb` for storage tests. `@testing-library/preact` with a DOM environment (happy-dom or jsdom) for UI tests only. |

Use the latest stable version of each package. If a package's current API differs from what this document assumes, follow the package's current documentation and record the difference in `docs/DECISIONS.md`.

Do not add any other runtime dependency without recording a justification in `docs/DECISIONS.md`. Prefer writing small, well-tested utilities over adding packages.

### Configuration notes
- **ESLint for Preact**: React isn't installed, so set `settings.react.version` explicitly instead of `"detect"`. Disable `react/react-in-jsx-scope` (automatic runtime) and `react/prop-types` (props are typed with JSDoc). Enable `react-hooks/rules-of-hooks` and `react-hooks/exhaustive-deps` as errors.
- **Single signals instance**: `@preact/signals` depends on `@preact/signals-core`. Ensure exactly one copy is installed and add both `preact` and `@preact/signals-core` to Vite's `resolve.dedupe`. Two copies would silently break reactivity between the state and UI layers.
- **jsconfig.json**: `checkJs: true`, `strict: true`, `noEmit: true`, `jsx: "react-jsx"`, `jsxImportSource: "preact"`, `moduleResolution: "bundler"`, `types: ["vite/client"]` (so CSS Module imports are typed). Include `src/**/*` and `tests/**/*`.
- **Vitest**: run `core`, `infrastructure`, and `state` tests in the Node environment (with `fake-indexeddb/auto` where needed) and `tests/ui/**` in the DOM environment, using Vitest's current mechanism for per-folder environments.

---

## 3. Architecture

### 3.1 Layers and the dependency rule

The codebase is organized in layers. Dependencies point **inward only**:

```
ui  ──►  state  ──►  core (services ──► domain, ports)
                          ▲
infrastructure ───────────┘   (implements core ports)

app/  = composition root: the only place that knows every layer and wires them together
```

- **`core/domain`**: pure business rules and entity factories/validators. No I/O, no dates from the system clock, no IndexedDB, no DOM, no Preact, no signals. Fully unit-testable.
- **`core/ports`**: JSDoc `@typedef` contracts for everything core needs from the outside world: repositories, clock, ID generator, sync transport, settings store, credential store, change feed.
- **`core/services`**: application use cases (e.g., `createTransaction`, `copyBudgetsFromPreviousMonth`, `materializeRecurring`). They depend on domain and ports only, and receive their dependencies through constructor injection.
- **`infrastructure`**: concrete implementations of ports: IndexedDB repositories, the change-recording write path, the sync engine, the WebDAV client, HTTP adapters, platform detection.
- **`state`**: store classes built on `@preact/signals-core`. They call services and expose UI-ready signals. No DOM, no JSX, no Preact.
- **`ui`**: Preact components. Components never import from `infrastructure`, `core/services`, or `idb`. They read store signals and call store actions.
- **`app`**: the composition root. Creates infrastructure instances, injects them into services, creates stores, and renders the root component with the stores provided via context.

**Enforce the dependency rule with ESLint** using `no-restricted-imports` overrides per folder:

| Files under | May not import |
|---|---|
| `src/core/**` | `src/infrastructure`, `src/state`, `src/ui`, `src/app`, `preact`, `@preact/signals`, `@preact/signals-core`, `idb`, `@capacitor/*` |
| `src/infrastructure/**` | `src/state`, `src/ui`, `src/app`, `preact`, `@preact/signals` |
| `src/state/**` | `src/infrastructure`, `src/ui`, `src/app`, `preact`, `@preact/signals`, `idb`, `@capacitor/*` |
| `src/ui/**` | `src/infrastructure`, `src/core/services`, `src/app`, `idb`, `@preact/signals-core` (use `@preact/signals`), `@capacitor/*` |

Also enable `import-x/no-cycle`. A lint failure here is a real bug, not something to disable.

### 3.2 File structure (follow exactly; extend only within this model)

```
.
├── CLAUDE.md                        # rules for future agent sessions (see §9)
├── README.md
├── docs/
│   ├── ARCHITECTURE.md              # layers, data flow, sync design
│   ├── CONVENTIONS.md               # coding conventions from §4
│   ├── SYNC_PROTOCOL.md             # server layout, op format, merge rules
│   ├── DESIGN.md                    # design plan (see §8)
│   └── DECISIONS.md                 # dated log of decisions and deviations
├── capacitor.config.json
├── eslint.config.js
├── .prettierrc.json
├── jsconfig.json
├── vite.config.js
├── vitest.config.js
├── index.html
├── public/                          # icons, manifest assets
├── src/
│   ├── main.jsx                     # entry: builds the container, renders <App />
│   ├── app/
│   │   ├── createContainer.js       # composition root: wires every layer
│   │   ├── App.jsx                  # providers + router outlet + shell
│   │   ├── AppShell.jsx             # layout: tab bar / sidebar, sync indicator
│   │   ├── AppShell.module.css
│   │   └── routes.js                # route table → feature page components
│   ├── core/
│   │   ├── domain/
│   │   │   ├── money.js             # minor-unit arithmetic, parsing, formatting helpers
│   │   │   ├── localDate.js         # 'YYYY-MM-DD' and 'YYYY-MM' value helpers
│   │   │   ├── account.js
│   │   │   ├── category.js
│   │   │   ├── transaction.js
│   │   │   ├── budget.js
│   │   │   ├── recurringRule.js
│   │   │   └── recurrenceSchedule.js  # pure occurrence-date computation
│   │   ├── ports/
│   │   │   ├── repositories.js
│   │   │   ├── clock.js
│   │   │   ├── idGenerator.js
│   │   │   ├── syncTransport.js
│   │   │   ├── credentialStore.js
│   │   │   └── changeFeed.js
│   │   ├── services/
│   │   │   ├── AccountService.js
│   │   │   ├── CategoryService.js
│   │   │   ├── TransactionService.js
│   │   │   ├── BudgetService.js
│   │   │   ├── RecurringService.js
│   │   │   ├── DashboardService.js
│   │   │   └── BackupService.js
│   │   └── errors.js                # typed error classes (ValidationError, NotFoundError, ...)
│   ├── infrastructure/
│   │   ├── db/
│   │   │   ├── database.js          # openDatabase(), schema, versioned migrations
│   │   │   ├── ChangeRecorder.js    # atomic entity write + op append (see §7)
│   │   │   └── repositories/        # one class per entity, e.g. IdbTransactionRepository.js
│   │   ├── sync/
│   │   │   ├── HybridLogicalClock.js
│   │   │   ├── operation.js         # op shape, validation, serialization
│   │   │   ├── merge.js             # per-field LWW merge (pure functions)
│   │   │   ├── SyncEngine.js        # pull/push orchestration
│   │   │   ├── SyncScheduler.js     # triggers: start, resume, debounce, manual
│   │   │   └── webdav/
│   │   │       ├── WebDavClient.js
│   │   │       ├── httpAdapter.js         # port typedef: request(method, url, headers, body)
│   │   │       ├── FetchHttpAdapter.js    # browser
│   │   │       └── NativeHttpAdapter.js   # Capacitor native HTTP
│   │   ├── platform/
│   │   │   ├── platform.js          # isNative(), getPlatformName()
│   │   │   └── lifecycle.js         # onAppResume(), onAppPause()
│   │   ├── SystemClock.js
│   │   └── UuidGenerator.js
│   ├── state/
│   │   ├── AccountsStore.js
│   │   ├── TransactionsStore.js
│   │   ├── BudgetsStore.js
│   │   ├── CategoriesStore.js
│   │   ├── RecurringStore.js
│   │   ├── DashboardStore.js
│   │   ├── SettingsStore.js
│   │   └── SyncStore.js
│   ├── ui/
│   │   ├── context/
│   │   │   └── StoresProvider.jsx   # exports StoresProvider and useStores()
│   │   ├── router/
│   │   │   ├── hashRouter.js        # currentRoute signal, navigate(), route matching
│   │   │   └── RouterView.jsx
│   │   ├── components/              # generic, reusable, feature-agnostic
│   │   │   ├── Button.jsx
│   │   │   ├── Button.module.css
│   │   │   ├── Dialog.jsx           # wraps native <dialog>
│   │   │   ├── Dialog.module.css
│   │   │   ├── MoneyInput.jsx
│   │   │   ├── MoneyInput.module.css
│   │   │   ├── DateInput.jsx
│   │   │   ├── Select.jsx
│   │   │   ├── EmptyState.jsx
│   │   │   ├── ProgressBar.jsx
│   │   │   ├── Toast.jsx
│   │   │   └── …                    # each with its own .module.css when styled
│   │   ├── features/                # one folder per feature: pages + feature-specific parts
│   │   │   ├── dashboard/           # DashboardPage.jsx, AccountBalanceList.jsx, ...
│   │   │   ├── accounts/
│   │   │   ├── transactions/        # TransactionsPage.jsx, TransactionForm.jsx, ...
│   │   │   ├── categories/
│   │   │   ├── budgets/
│   │   │   ├── recurring/
│   │   │   └── settings/
│   │   ├── styles/
│   │   │   ├── tokens.css           # design tokens as CSS custom properties (light + dark)
│   │   │   └── global.css           # reset, body, safe-area handling
│   │   └── i18n/
│   │       ├── i18n.js              # t(key, params) + Intl formatters
│   │       └── en.js                # English dictionary
│   └── shared/
│       ├── debounce.js
│       ├── assert.js
│       └── ChangeFeed.js            # EventTarget-based implementation of the changeFeed port
└── tests/                           # mirrors src/ structure
    ├── core/
    ├── infrastructure/
    ├── state/
    ├── ui/
    └── helpers/
        ├── InMemoryWebDav.js        # fake WebDAV server for sync tests
        └── FixedClock.js
```

A feature folder contains its page component (e.g., `TransactionsPage.jsx`) and feature-specific components (e.g., `TransactionForm.jsx`, `TransactionListItem.jsx`), each with a colocated `.module.css` if styled. If a component is used by two or more features, move it to `ui/components` and make it feature-agnostic.

**No barrel files** (`index.js` that re-export a folder). Import each module directly from its own file. Barrel files hide dependencies and cause import cycles.

---

## 4. Coding conventions

### 4.1 Naming (enforced)

The rule is mechanical: **a file is named exactly after its primary export.**

| Kind of file | Case | Examples |
|---|---|---|
| Preact component (`.jsx`) | PascalCase | `TransactionForm.jsx`, `AppShell.jsx` |
| Module whose primary export is a class | PascalCase | `TransactionService.js`, `SyncEngine.js`, `HybridLogicalClock.js` |
| Module exporting functions, constants, or typedefs | camelCase | `money.js`, `localDate.js`, `hashRouter.js`, `createContainer.js` |
| CSS Module | Same name as its component + `.module.css` | `TransactionForm.module.css` |
| Global stylesheet | camelCase | `tokens.css`, `global.css` |
| Test | Source file name + `.test.js` / `.test.jsx` | `money.test.js`, `SyncEngine.test.js`, `TransactionForm.test.jsx` |
| Folder | camelCase (single lowercase words preferred) | `features/transactions`, `infrastructure/sync/webdav` |

Tool-mandated config files (`eslint.config.js`, `vite.config.js`, `capacitor.config.json`, etc.) and uppercase documentation files (`README.md`, `CLAUDE.md`, `docs/*.md`) keep their conventional names and are exempt.

Enforcement:
- `unicorn/filename-case` allows only `camelCase` and `pascalCase` for files under `src/` and `tests/`.
- `import-x/no-unresolved` with `caseSensitiveStrict: true`, so an import whose case doesn't match the file on disk fails lint even on case-insensitive file systems (macOS, Windows). Such imports would otherwise work locally and break on Linux builds.
- To rename a file only by case, use `git mv` so Git records the change.

Identifiers inside files: `PascalCase` for classes, components, and typedefs; `camelCase` for functions, variables, methods, and signals; `UPPER_SNAKE_CASE` only for true module-level constants. Component props for callbacks are named `onSomething` (e.g., `onSave`, `onCancel`).

### 4.2 General JavaScript
- **Named exports only.** No default exports.
- Services, repositories, stores, and infrastructure classes use private class fields (`#field`, `#method()`) for encapsulation and expose the minimum public API.
- No module-level mutable state anywhere except inside `app/createContainer.js`. No singletons imported across layers; everything is injected.
- Every exported function, class, method, component, and typedef has JSDoc with parameter and return types. Components document props with a `@typedef` (e.g., `TransactionFormProps`) and `@param {TransactionFormProps} props`. `tsc --noEmit` must pass with `strict: true`.
- Keep files under roughly 300 lines. Split by responsibility when a file grows beyond that.
- Services validate input using domain validators and throw typed errors from `core/errors.js`. UI shows errors as user-readable messages via i18n keys, never raw error text.
- All user-facing strings go through `t()`. Numbers, money, and dates are formatted with `Intl` using the active locale.
- No `console.log` in committed code. Use a tiny injected logger if logging is needed.

### 4.3 Preact rules
- Function components only. JSX lives only in `.jsx` files.
- Use `className` (not `class`) for consistency with the React ESLint rules. Style with CSS Modules: `import styles from './TransactionForm.module.css'` then `className={styles.root}`.
- **Text inputs use `onInput`, not `onChange`.** In Preact, `onChange` follows the native DOM event and fires only when the field loses focus, unlike React. Use `onChange` only for selects, checkboxes, and radios.
- Components receive data downward through props and report upward through callback props. Page components get stores from `useStores()` and call store actions. Generic components in `ui/components` never call `useStores()`.
- Avoid `useEffect` except for genuine DOM integration (e.g., calling `showModal()` on a `<dialog>`, focus management). For reactive side effects use `useSignalEffect`.
- Inline `style` is allowed only to pass dynamic values into CSS custom properties (e.g., `style={{ '--progress': ratio }}`). All other styling lives in CSS Modules.

### 4.4 Signals rules
- **Read `.value` only inside a component render, a `computed()`, or an `effect()`.** Never copy a signal's value into a module-level or long-lived variable; that takes a snapshot and loses reactivity.
- Do not destructure signals out of stores into plain values outside render (`const { items } = store` is fine because `items` is still the signal; `const items = store.items.value` at module level is not).
- Signals compare by identity. Replace arrays and objects with new ones; never mutate them in place (`list.value = [...list.value, x]`, not `list.value.push(x)`).
- Use `batch()` when an action updates several signals at once.
- Component-local state uses `useSignal` and `useComputed`. Shared state lives only in stores.
- Form drafts are local `useSignal`s. Submitting calls a store action; validation errors come back as typed errors and are shown inline, linked to the field with `aria-describedby`.

---

## 5. Domain rules

### Money
- Store every amount as an **integer in minor units** (e.g., cents) plus the account's ISO 4217 currency code. Never store or compute money as floating point.
- Parse user input from strings directly into minor units (handle both `.` and `,` decimal separators, reject more decimals than the currency allows). Never do `parseFloat(x) * 100`.
- Minor-unit exponent comes from `Intl.NumberFormat(...).resolvedOptions().maximumFractionDigits` for the currency.
- Expenses are stored as positive amounts with `kind: 'expense'`. Sign is derived from `kind`, not stored.

### Dates
- Transaction dates, budget months, and recurrence dates are **local calendar values**: `'YYYY-MM-DD'` strings (and `'YYYY-MM'` for budget months). Never convert them to timestamps, which would shift across time zones.
- Audit timestamps (`createdAt`, `updatedAt`) are ISO 8601 UTC strings.

### Derived data is never stored
- Account balances = opening balance + sum of transactions. Budget "spent" = sum of expenses in that category and month. Compute these from indexed queries in services; do not store them. Stored aggregates would conflict during sync.

### IDs
- Normal entities use `crypto.randomUUID()` via the injected ID generator.
- **Deterministic IDs** are required wherever two devices could independently create "the same" record before syncing:
  - Seeded default categories: `seed:<slug>` (e.g., `seed:groceries`).
  - Budgets: `<categoryId>:<YYYY-MM>`.
  - Recurring occurrences: `<ruleId>:<YYYY-MM-DD>`.

### Recurring rules
- A rule's schedule and template are **immutable after creation**. The only mutable fields are `endDate` and `deleted`.
- "Editing" a rule in the UI is implemented as: set the old rule's `endDate` to the day before the edit's effective date, then create a new rule starting on that date. Explain this in the UI in one short sentence.
- Materialization runs on app start, after each sync, and at local midnight while the app is open. It creates occurrences from the rule's start date up to and including today, with a catch-up cap of 366 occurrences per rule per run.
- It **never** writes an occurrence whose ID already exists locally in any state, including deleted.
- Occurrence records are written with field clocks equal to the rule's creation clock (see §7), so identical occurrences generated on two devices are byte-identical and merge idempotently, and any later user edit or deletion always wins.
- Deleting a rule does not delete occurrences already materialized.

---

## 6. State layer

### 6.1 Store shape
Each store is a class in `src/state/` that imports only `@preact/signals-core` and core types. The pattern:

- Writable signals are **private** (`#transactions = signal([])`, `#status = signal('idle')`, `#error = signal(null)`).
- Public getters expose them typed as `ReadonlySignal<T>` in JSDoc, so `tsc` rejects any attempt by UI code to assign `.value`.
- Derived view data uses `computed()` inside the store (e.g., transactions grouped by day, the visible list's total, budget progress ratios).
- Public async action methods (e.g., `save(input)`, `remove(id)`, `setFilter(filter)`) call services, then update signals inside `batch()`.
- Every store exposes `status: 'idle' | 'loading' | 'error'` and `error`.

### 6.2 Data volume
Transaction history is unbounded, so stores never load the whole database into memory. They load bounded query results (the selected month, the active filters, one page of a list). Cross-entity aggregates over full history (account balances, budget spent) come from services using indexed queries. `computed()` signals derive everything else from what is loaded.

### 6.3 Keeping stores fresh
- `ChangeRecorder` publishes to the change feed after each committed local write, and `SyncEngine` publishes after applying remote ops. Each event lists the affected entity types.
- The composition root subscribes each store to the entity types it depends on and calls its `invalidate()` method, which reloads its current query.
- Local and remote changes therefore follow one path. For example, adding a transaction refreshes the transactions list, dashboard, and budgets. Stores never know about sync.

### 6.4 Providing stores to the UI
`createContainer.js` builds all stores. `App.jsx` passes them to `StoresProvider`. Page components call `useStores()` to access them. Tests render components inside `StoresProvider` with real stores backed by `fake-indexeddb` or with simple fakes.

---

## 7. Persistence and sync (the critical part)

Write `docs/SYNC_PROTOCOL.md` before implementing sync, and keep it accurate.

### 7.1 Design goals
- Every device can create, edit, and delete offline. Changes from all devices converge to the same state regardless of the order in which they are received.
- The WebDAV server is dumb storage. It has no transactions or locks, so the protocol must never require two devices to write the same file.
- A crash at any point loses no confirmed local change and never corrupts the server.

### 7.2 Local IndexedDB schema
Object stores (with migrations versioned in `database.js`):
- `accounts`, `categories`, `transactions` (indexes: `date`, `accountId`, `toAccountId`, `categoryId`, `[categoryId+date]`), `budgets` (index: `month`), `recurringRules`.
- `outbox`: local operations not yet pushed, keyed by the device's local sequence number.
- `syncCursors`: per remote device, the highest sequence number applied.
- `meta`: `deviceId` (a UUID generated once per install), `deviceName`, `hlc` state, `localSeq`.
- `settings`: user preferences.

Every entity record carries a `_clocks` object mapping each field name to the HLC string that last wrote it, plus a `deleted` boolean field (tombstone) with its own clock. Deleted records are hidden from all queries but kept for sync.

### 7.3 Hybrid logical clock
Implement an HLC (physical milliseconds + logical counter + deviceId) serialized as a fixed-width, lexicographically sortable string, so string comparison equals clock comparison and deviceId breaks ties. Update it on every local write and on receiving every remote op. Persist it in `meta`. Unit-test monotonicity, clock skew, and ordering.

### 7.4 Operations
An op is:
```json
{
  "v": 1,
  "deviceId": "…",
  "seq": 42,
  "hlc": "…",
  "entity": "transactions",
  "id": "…",
  "fields": { "amountMinor": 1250, "note": "Lunch" },
  "origin": "user"
}
```
`origin` is `"user"` or `"recurrence"`. A delete is an op setting `deleted: true`.

### 7.5 Write path (atomic)
All local writes go through `ChangeRecorder`. In a **single IndexedDB transaction**, it:
1. ticks the HLC,
2. merges the new field values into the entity record and updates `_clocks`,
3. increments `localSeq` and appends the op to `outbox`.

After the transaction commits, it publishes to the change feed. Repositories expose domain-level methods but delegate every mutation to `ChangeRecorder`. No code path may write an entity without recording an op.

### 7.6 Merge (pure functions in `merge.js`)
Per-field last-writer-wins: for each field in an incoming op, apply the value if the op's HLC is greater than the stored clock for that field. Creating a missing record works the same way. Merge must be **commutative, associative, and idempotent**. Prove it with property-style tests that apply shuffled and duplicated op sequences and assert identical final state.

### 7.7 Server layout
```
<baseUrl>/<vaultPath>/
  vault.json                              # { "format": 1, "createdAt": "…" }; created if absent
  devices/<deviceId>/head.json            # { "deviceId", "deviceName", "lastSeq", "segments": [ … ] }
  devices/<deviceId>/ops/<startSeq>-<endSeq>.json   # immutable array of ops; seqs zero-padded to 12 digits
```
Each device writes **only inside its own `devices/<deviceId>/` folder**. That makes write conflicts on the server impossible.

### 7.8 Push
1. Read outbox ops in seq order (max 500 per segment).
2. `PUT` a new immutable segment file.
3. `PUT` an updated `head.json` that includes the new segment. The segment must be written before the head, so readers never see a head that points at a missing file.
4. Only after both succeed, remove those ops from the outbox.

### 7.9 Pull
1. `PROPFIND` (Depth: 1) on `devices/` to discover device folders. Skip this device's own folder.
2. For each remote device, `GET head.json`. If `lastSeq` is greater than the local cursor, fetch the needed segments in order, merge every op, and advance the cursor, all inside one IndexedDB transaction per segment.
3. After pulling, run recurring materialization, then publish to the change feed.

A sync cycle is pull then push. Only one cycle runs at a time (a mutex in the engine).

### 7.10 Versioning and safety
- If `vault.json` has a `format` greater than this app supports, stop syncing and show a clear "update the app" message. Never write to that vault.
- Unknown fields in incoming ops are stored as-is and not dropped, so older clients do not destroy newer data.
- Validate every downloaded JSON file's shape. Skip and report malformed segments without crashing.

### 7.11 Transport
- `WebDavClient` implements `ensureCollection` (MKCOL, tolerating "already exists"), `get`, `put`, `list` (PROPFIND, parsing the multistatus XML with `DOMParser`), with HTTP Basic auth. It depends only on the `httpAdapter` port.
- `FetchHttpAdapter` is used in the browser. Desktop browser sync requires the WebDAV server to send CORS headers. Document this in the settings screen help text and in `docs/SYNC_PROTOCOL.md`. Add a Vite dev-server proxy option for local development.
- `NativeHttpAdapter` uses Capacitor's native HTTP (`CapacitorHttp`) on Android and iOS to avoid CORS. **Verify that PROPFIND and MKCOL work through it on both platforms.** If a method is not supported, do not silently degrade: report it in `docs/DECISIONS.md` and propose a fix.
- The composition root selects the adapter via `isNative()`. `DOMParser` is a browser API, so the PROPFIND parsing test must run in the DOM test environment or inject a parser.

### 7.12 Scheduling
Sync runs when WebDAV is configured: on app start, when the app resumes (`@capacitor/app` `appStateChange` on native, `visibilitychange` on web), 5 seconds after the last local write (debounced), every 5 minutes while in the foreground, and on manual "Sync now". Network errors use exponential backoff capped at 5 minutes. `SyncStore` exposes sync state (idle, syncing, offline, error with a reason) and the last successful sync time, and the UI shows both.

### 7.13 Credentials and durability
- WebDAV credentials go through the `credentialStore` port. The v1 implementation stores them in IndexedDB; note in `docs/DECISIONS.md` that a Keychain/Keystore-backed implementation should replace it on native.
- Call `navigator.storage.persist()` on startup where supported. The OS may evict IndexedDB data under storage pressure, especially on iOS, so show a one-time recommendation in settings to enable sync or use JSON export as a backup.
- JSON export includes all entities (including `_clocks` and tombstones) and the format version. Import into an empty database restores it exactly. Import into a non-empty database merges via the normal merge function.

---

## 8. UI and UX

- **Responsive layout**: below 768px, a bottom tab bar (Dashboard, Transactions, Budgets, Accounts, More) with a floating "Add transaction" action. From 1024px and up, a persistent left sidebar with the content area limited to a comfortable reading width. Use CSS media or container queries, not JS, for layout switching.
- Handle mobile safe areas with `env(safe-area-inset-*)`. Tap targets are at least 44×44 px.
- **Design process**: before writing component styles, write a short design plan in `docs/DESIGN.md` with 4–6 named palette colors (light and dark variants), typefaces and a type scale, spacing scale, and radius scale. Then encode it as tokens in `tokens.css`; CSS Modules reference only tokens, never raw color or spacing values. Choose a calm, trustworthy, distinctive look suited to money management. Avoid generic defaults such as identical rounded cards with the same grey shadow everywhere, gradient washes, and all-caps eyebrow labels. Numbers are the primary content: use tabular figures (`font-variant-numeric: tabular-nums`) and right-align amounts in lists.
- Positive and negative amounts must be distinguishable without relying on color alone (use signs and labels as well).
- Accessibility: semantic elements, every input has a real `<label>`, visible keyboard focus, `prefers-reduced-motion` respected, WCAG AA contrast in both themes. Dialogs use the native `<dialog>` element with `showModal()` and return focus to the triggering element on close. `eslint-plugin-jsx-a11y` must pass.
- Long transaction lists render one page at a time with a "Load more" control. Do not add a virtualization library in v1.
- Copy: plain, active, sentence case. Buttons say what happens ("Save transaction", not "Submit"). Empty states tell the user what to do next. Error messages say what went wrong and how to fix it.
- Adding a transaction must be fast: amount first with a numeric keyboard (`inputmode="decimal"`), then category, account (defaulting to the last used), and date (defaulting to today).

---

## 9. Agent memory file

Create `CLAUDE.md` at the repository root. It is the instruction file for any future agent session working on this codebase. It must contain, concisely:
- the layer model, the dependency rule table, and the file structure,
- the naming rules from §4.1,
- the Preact rules from §4.3 (including `onInput` for text inputs) and the Signals rules from §4.4,
- the domain rules from §5,
- the sync invariants from §7: single writer per server folder, atomic write path through `ChangeRecorder`, deterministic IDs, immutable recurring rules, no stored aggregates,
- the verification commands.

Keep it accurate whenever the architecture changes.

---

## 10. npm scripts

```
dev          vite
build        vite build
preview      vite preview
lint         eslint .
lint:fix     eslint . --fix
format       prettier --write .
format:check prettier --check .
typecheck    tsc --noEmit -p jsconfig.json
test         vitest run
test:watch   vitest
check        npm run format:check && npm run lint && npm run typecheck && npm run test && npm run build
cap:sync     npm run build && npx cap sync
```

---

## 11. Build phases and verification gates

Complete the phases in order. **At the end of every phase, run `npm run check`. It must pass with zero errors and zero warnings before you start the next phase.** Fix root causes; never disable a lint rule, add `@ts-ignore`, or skip a test to get through a gate. If a rule must be disabled for a legitimate reason, do it on a single line with a comment explaining why, and log it in `docs/DECISIONS.md`.

1. **Scaffold and tooling**: Vite + Preact project, all config files, ESLint with the per-folder import restrictions and filename-case rule, Prettier, `jsconfig.json`, Vitest with both environments, single-instance signals setup, empty folder structure, `CLAUDE.md`, and the docs skeletons. Add one trivial Node test and one trivial component test so the gate covers both environments.
2. **Domain**: money, local dates, entity factories and validators, recurrence schedule computation. Thorough unit tests (money parsing edge cases, month-end recurrence like the 31st in February, leap years, weekly intervals).
3. **Persistence**: database schema and migrations, `HybridLogicalClock`, `ChangeRecorder`, merge functions, repositories. Tests with `fake-indexeddb`, including the merge property tests.
4. **Services**: all use cases, including default category seeding with deterministic IDs, budget copying, recurring materialization, dashboard aggregates, and backup export/import. Tests with `fake-indexeddb`-backed repositories.
5. **Sync**: `WebDavClient`, HTTP adapters, `SyncEngine`, `SyncScheduler`. Build `tests/helpers/InMemoryWebDav.js` and write **multi-device simulation tests**: three simulated devices with separate databases edit, delete, and create recurring occurrences offline in interleaved orders, sync in varying sequences, and must converge to identical state. Include tests for a crash between segment PUT and head PUT, duplicate delivery, malformed segments, and a vault with a newer format.
6. **State and UI shell**: all stores with tests (actions, computed values, invalidation via the change feed), `StoresProvider`, hash router, `AppShell`, the design plan and tokens, and generic components with Testing Library tests.
7. **Features**: dashboard, accounts, categories, transactions, budgets, recurring, settings (including sync setup with a "Test connection" button and export/import). Write Testing Library tests for each page's main flow (e.g., add a transaction and see it listed and the balance change), querying by role and label, not by class name.
8. **PWA and Capacitor**: `vite-plugin-pwa` configuration, Capacitor config, Android and iOS platforms added, `cap:sync` working, `NativeHttpAdapter` wired and verified.
9. **Final review**: re-read this document top to bottom and check every requirement against the code. Update `docs/ARCHITECTURE.md`, `docs/SYNC_PROTOCOL.md`, and `CLAUDE.md` so they match the implementation. Write a `README.md` covering setup, development, building for web/Android/iOS, WebDAV server requirements (including CORS for desktop browsers), and known limitations.

When everything is done, report: a summary of what was built, any requirements you could not meet and why, every entry added to `docs/DECISIONS.md`, and the exact commands to run the app on desktop, Android, and iOS.
