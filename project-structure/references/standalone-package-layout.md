# Standalone Package Layout

For a repository that **is** a single plugin or adapter package — not a host app that assembles several of these into a running project. This covers plugin/adapter packages only; `pey-core` and `pey.webui` are each a singular, separately-governed piece of the framework itself with their own already-established conventions, not a repeated pattern this skill scaffolds — leave them alone.

Real layout, matching every real plugin already in this ecosystem (`pey.markdown`, `pey.router`, `pey.storage`, `shirazeh.docs`, `shirazeh.http`, `shirazeh.prefs`, `sync`, and others — all of them, no exception):

```
<package>/
├── package.json
├── manifest.json      — the plugin/adapter's identity
├── index.js            — the package's public entry point (what a consuming project imports)
├── lib/                 — implementation files, flat or grouped by topic; no host/, plugins/, or ui/
├── tests/
├── docs/
├── README.md
├── CHANGELOG.md
└── LICENSE
```

`lib/`, not `src/`: every real plugin in this ecosystem uses `lib/` for its implementation files, with zero exceptions — this is established, repeated precedent, not a stylistic preference. (`pey-core` itself uses `src/`, but `pey-core` is out of this skill's scope — see above — so that does not make `src/` the pattern to follow here.)

There is no `bootstrap.json`, no `index.html`, and no `src/host/` — this package is *consumed by* a host app's `bootstrap.json` and import map; it does not have its own. A host app that depends on this package declares it as a real `package.json` dependency, per `project-structure/SKILL.md`'s "Dependencies rule" and `host-app-layout.md`.

## This is also the layout for a plugin living inside a host app

A plugin under a host app's `src/plugins/<vendor.name>/` follows this exact layout (`manifest.json`, `index.js`, `lib/`, `tests/`, `docs/`, its own `README.md`/`CHANGELOG.md`) — a plugin is portable by design, so it is self-contained wherever it lives, whether that is its own repository, an installed `node_modules/` dependency, or a folder inside a host app. The only difference inside a host app: it does not need its own `LICENSE`, since the host app's root `LICENSE` already covers it.

## If the package also ships its own demo or docs site

Some packages additionally deploy a small example/demo as a static site. That demo is itself a host app in miniature and should follow `references/host-app-layout.md` inside its own clearly separate subfolder (e.g. `demo/`), never mixed into the package's own `lib/`.
