# Drupal Canvas: Layer Names

A composer patch that adds **per-instance naming** to Drupal Canvas components, implementing the unfinished UI work for [Drupal.org issue #3527952 — Allow Content Creator to name component instances](https://www.drupal.org/project/canvas/issues/3527952).

## What it does

Every component instance placed in Canvas gets an optional **Layer name** field in the contextual settings panel. The name appears in the Layers panel in place of the generic component-type label, so site builders can distinguish (for example) five Section Wrappers on a page by purpose ("Mission section", "Stats section", "Services section") rather than by clicking into each one.

Unnamed instances render with an auto-numbered fallback of the form `<Component type name> <N>` (e.g. "Section Wrapper 1", "Section Wrapper 2"), scoped per page, position-based among same-type siblings.

## Why this exists

The data layer for per-instance naming already shipped in Canvas via [issue #3460958](https://www.drupal.org/project/canvas/issues/3460958) — the OpenAPI contract has exposed an optional `name` field on every `LayoutComponent` for some time. Issue [#3527952](https://www.drupal.org/project/canvas/issues/3527952) is the follow-up that adds the actual UI for editing and displaying that field. The UI work hadn't landed upstream as of this patch's creation, so this repository carries it as a `composer-patches` patch you can apply locally.

The patch was developed against **Canvas 1.3.2**.

## How to apply

This patch is designed to be applied via [`cweagans/composer-patches`](https://github.com/cweagans/composer-patches), which is the standard Drupal community pattern for carrying contrib-module patches.

1. Make sure `cweagans/composer-patches` is installed in your project:

   ```bash
   composer require cweagans/composer-patches
   ```

2. Save `canvas-3527952-name-component-instances.patch` from this repository to your project's `patches/` directory.

3. Add an entry in your `composer.json` under `extra.patches`:

   ```json
   "extra": {
       "patches": {
           "drupal/canvas": {
               "Per-instance Layer names (#3527952)": "patches/canvas-3527952-name-component-instances.patch"
           }
       }
   }
   ```

4. Apply the patch:

   ```bash
   composer install
   ```

5. Clear Drupal caches:

   ```bash
   drush cache:rebuild
   ```

The patch includes the rebuilt Canvas UI bundle (`ui/dist/assets/index.js`), so no separate `npm run build` step is needed in consuming projects.

## What's in this repository

| File / dir | What it is |
|---|---|
| `canvas-3527952-name-component-instances.patch` | The patch itself. Apply via `composer-patches` as described above. |
| [`docs/`](./docs/README.md) | Four reference documents covering architecture, the patching workflow, a React primer for Drupal developers, and the feature roadmap. |
| `LICENSE` | GPL-2.0-or-later, matching Drupal core and Canvas. |

The single most useful read if you want to understand or review the implementation is [`docs/architecture.md`](./docs/architecture.md).

## Status

- **Patch:** working against Canvas 1.3.2.
- **Upstream:** the change is intended for upstream inclusion in Canvas. When it lands there, this patch becomes unnecessary and the code becomes part of Canvas itself. Until then, this repository is a stable place to find and apply it.
- **Companion design work:** [`docs/roadmap.md`](./docs/roadmap.md) lists features under consideration but not in v1 (notably in-place renaming in the Layers panel itself).

## Contributing

Substantive design or implementation feedback is best left as a comment on [Drupal.org issue #3527952](https://www.drupal.org/project/canvas/issues/3527952), not as a GitHub issue here — that's where Canvas maintainers and the broader Drupal community are watching. Bug reports about this specific patch (apply failures, integration breakage, etc.) are fine to file as GitHub issues against this repo.

## License

[GPL-2.0-or-later](./LICENSE), matching Drupal core and the Canvas module.
