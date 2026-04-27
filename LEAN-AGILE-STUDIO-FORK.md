# lean-agile-studio fork of neighbourhoodie/node-websql

**Fork owner:** dave-jackson-dev  
**Upstream:** https://github.com/neighbourhoodie/node-websql  
**Branch:** `feat/node-sqlite-builtin`  
**Purpose:** Lean-Agile Studio persistence layer — the `@neighbourhoodie/websql` WebSQL→`node:sqlite` bridge used by `pouchdb-adapter-nodesqlite`.

---

## What this package does

`@neighbourhoodie/websql` implements the WebSQL Database API (`openDatabase`) on top of Node.js's built-in `node:sqlite` module (`DatabaseSync`). It is the bridge layer between `pouchdb-adapter-websql-core` and `node:sqlite`.

In Lean-Agile Studio, this package is the bottom of the PouchDB persistence stack:

```
PouchDB (document API + changes feed)
  └─ pouchdb-adapter-nodesqlite  (dave-jackson-dev/pouchdb fork)
       └─ pouchdb-adapter-websql-core@7.2.3
            └─ @neighbourhoodie/websql  ← THIS PACKAGE
                 └─ node:sqlite  (Node.js built-in, ≥22.5.0)
```

---

## Fork changes

| Change | Reason |
|---|---|
| Added `engines.node >= 22.5.0` to `package.json` | `node:sqlite` (`DatabaseSync`) is only available from Node 22.5.0. Enforce this constraint explicitly. |
| Updated `repository.url` to fork URL | Correct provenance for fork. |

---

## Key file

`lib/sqlite/SQLiteDatabase.js` — the core adapter. Uses `DatabaseSync` from `node:sqlite`:

```js
const { DatabaseSync } = require('node:sqlite')
```

No changes to the implementation were required — it already uses `node:sqlite` correctly.

---

## Relationship to lean-agile-studio

| Reference | Location |
|---|---|
| ADR-001 | `docs/lean-agile-studio/architecture/adr-001-pouchdb-sqlite-adapter.md` |
| Spike service | `extensions/lean-agile-script/packages/extension/src/extension/PouchDbSpikeService.ts` |

---

## Upstream sync

```bash
git fetch upstream
git merge upstream/master
```

Monitor upstream for:
- Any updates to `lib/sqlite/SQLiteDatabase.js` (the `node:sqlite` implementation)
- Version bumps to `@neighbourhoodie/websql`
- Official npm publication of `pouchdb-adapter-nodesqlite` (which will make this dependency chain fully npm-resolvable)