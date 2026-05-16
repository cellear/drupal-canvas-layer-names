# Roadmap

This document tracks features under consideration for the component-instance naming proposal. Each entry notes the feature, why it is wanted, and any design questions still to be resolved.

## Shipped

### Default label on creation _(landed in Phase 5)_

Each component instance receives a default label of the form `<Component type name> <N>` whenever no custom name has been set, where `<N>` is the instance's 1-based position among same-type siblings on the page. Implemented; see `architecture.md` §4.4 for the design and the four decisions that landed: derived at display time (not stored), per-page scope, position-based (not unnamed-only), always numbered (no special-case for solo instances).

## Considered for later

### In-place renaming in the Layers panel

A site builder renames a component by editing the label directly on its row in the Layers panel — typically a double-click to switch the label into a text input — instead of opening the contextual settings panel and using the Layer name input.

**Before** — to rename a row in the Layers panel, the site builder selects the component, switches focus to the settings panel, and types into the Layer name input there:

```
┌─ Layers ───────────────────┐    ┌─ Settings ───────────────────────────┐
│ ▾ Page                     │    │ Layer name                            │
│   ▾ Hero band              │    │ ┌───────────────────────────────────┐ │
│ ▶ ▾ Section Wrapper        │ ─→ │ │ ▌                                 │ │  type here
│   ▾ Call to action         │    │ └───────────────────────────────────┘ │
└────────────────────────────┘    └───────────────────────────────────────┘
```

**After** — the row itself is editable; double-clicking the label puts it into edit mode:

```
┌─ Layers ───────────────────┐
│ ▾ Page                     │
│   ▾ Hero band              │
│ ▶ ▾ ┌───────────────────┐  │    type here
│     │ ▌                 │  │
│     └───────────────────┘  │
│   ▾ Call to action         │
└────────────────────────────┘
```

**Why it matters:** the Layers panel is where the site builder is already looking when they realize a label is ambiguous. In-place renaming closes the gap between "I see this is wrong" and "I can fix it" without a panel-switch. It also matches the rename affordance of file managers, design tools, and most tree editors — a familiar pattern that requires no new mental model.

**Mechanism:** dispatches the same `setComponentName` action as the contextual settings panel input. No new state, no new persistence path — only a new UI surface.

**Design questions still to resolve:**

- **Trigger.** Double-click the row to enter edit mode? Or a "Rename" item in a row context menu? Or both?
- **Commit and cancel.** Enter commits and Escape cancels? What about click-away — commit, or cancel?
- **Discoverability.** Tree rows in Canvas are not currently visually marked as editable. A hover affordance (cursor change, pencil icon, subtle row outline) may be needed.
- **Multi-select.** In-place rename presumably applies only when a single row is selected; multi-select behavior is ambiguous and probably suppresses the affordance.

---

_Last updated: 2026-05-14_
