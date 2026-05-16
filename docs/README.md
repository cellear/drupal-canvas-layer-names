# Documentation

These four documents accompany the patch in this repository. They are intentionally separate audiences — load whichever matches the question you have.

| Doc | Audience | Purpose |
|---|---|---|
| [architecture.md](./architecture.md) | Drupal core / Canvas maintainers; any developer evaluating the change | The technical design. What the change does, what was already in place, the data flow before and after, the change broken down by logical part. The single most useful read if you want to understand or review the implementation. |
| [patching-contrib-modules.md](./patching-contrib-modules.md) | Anyone producing a similar contrib-module patch | The workflow that produced this patch, generalized for reuse. How the diff is generated from a local git repo initialized inside the vendored module, phase-by-phase development, and how to regenerate the patch on a future Canvas release. |
| [react-for-drupal-devs.md](./react-for-drupal-devs.md) | A Drupal developer comfortable with PHP and Twig, occasional vanilla JS or jQuery, but new to React | Concepts used in the change — JSX, hooks, Redux Toolkit, RTK Query, TypeScript types, the Vite/Astro build pipeline — explained in terms a Drupal-PHP developer can map onto familiar systems. **Status: seed material; not yet a finished primer.** |
| [roadmap.md](./roadmap.md) | Anyone weighing in on the scope of the proposal | Features under consideration, what is in v1, what is held for later. Each entry includes open design questions. |

The four documents are independent: `architecture.md` stands alone and assumes React/Redux familiarity; `react-for-drupal-devs.md` is the bridge for readers who lack that familiarity; `patching-contrib-modules.md` is the production workflow; `roadmap.md` is what is still under consideration.
