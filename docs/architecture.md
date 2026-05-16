# Architecture: component-instance naming in Canvas

This document proposes a change to the [Drupal Canvas](https://www.drupal.org/project/canvas) module that adds per-instance naming for components placed on a Canvas page. With the change in place, a site builder types a label into any component in the editor, and that label replaces the generic component-type name in the Layers panel — so instances of the same type can be distinguished at a glance. Out of the box, before any labeling, unnamed instances of the same type carry a per-page positional index ("Section Wrapper 1," "Section Wrapper 2," "Section Wrapper 3"), so the disambiguation works on placement without any manual step.

The change is frontend-only: backend support already exists in Canvas 1.3.2 (see [#3460958](https://www.drupal.org/project/canvas/issues/3460958)). The architecture documented below is what the change adds to the Canvas React UI, where it slots into existing structures, and how the data round-trips through the existing save path.

The implementation currently ships as a `composer-patches` patch against Canvas 1.3.2 — `patches/canvas-3527952-name-component-instances.patch` in the host project. If accepted upstream, the patch is unnecessary; the code becomes part of Canvas itself.

## 1. The problem

In the Canvas editor, the **Layers panel** is the sidebar that shows the tree of components on the current page. Each row is labeled with the component's *type name*: every `section_wrapper` instance shows as "Section Wrapper", every `hero` shows as "Hero", and so on.

That is workable for one of each. It is not workable for five Section Wrappers stacked on a page, all labeled identically. A site builder has to click into each one to know which is which. Across a typical information architecture this is real friction.

The upstream issue — [#3527952 *Allow Content Creator to name component instances*](https://www.drupal.org/project/canvas/issues/3527952) — describes exactly this. As of Canvas 1.3.2 (May 2026) it is open and unimplemented.

The desired behavior is small: a site builder types a name into the component, and that name displays in the Layers panel in place of the generic type name. When the field is left blank, the existing type-name fallback applies.

**Before** — the Layers panel labels every instance with its component type; the contextual settings panel shows only the component's props:

```
┌─ Layers ───────────────────┐  ┌─ Settings: Section Wrapper ──────────┐
│ ▾ Page                     │  │                                       │
│   ▾ Section Wrapper        │  │ Background style:       primary    ▾  │
│   ▾ Section Wrapper        │  │ Padding:                medium     ▾  │
│   ▾ Section Wrapper        │  │ Container width:        wide       ▾  │
│   ▾ Section Wrapper        │  │ Vertical rhythm:        default    ▾  │
│   ▾ Section Wrapper        │  │ …                                     │
│                            │  │                                       │
└────────────────────────────┘  └───────────────────────────────────────┘
```

**After** — on placement, every instance is auto-numbered with its position among same-type siblings on the page. A site builder can override the auto-numbered label by typing into the "Layer name" input the contextual settings panel now exposes above the prop fields:

```
┌─ Layers ───────────────────┐  ┌─ Settings: Section Wrapper ──────────┐
│ ▾ Page                     │  │ Layer name                            │
│   ▾ Hero band              │  │ ┌───────────────────────────────────┐ │
│   ▾ Intro copy             │  │ │ Hero band                         │ │
│   ▾ Numbers                │  │ └───────────────────────────────────┘ │
│   ▾ Section Wrapper 4      │  │ Shown only in the editor — not        │
│   ▾ Call to action         │  │ visible on the published page.        │
│                            │  │                                       │
└────────────────────────────┘  │ Background style:       primary    ▾  │
                                │ Padding:                medium     ▾  │
                                │ Container width:        wide       ▾  │
                                │ Vertical rhythm:        default    ▾  │
                                │ …                                     │
                                └───────────────────────────────────────┘
```

The fourth row in After, "Section Wrapper 4," is unnamed — it shows the auto-numbered fallback. The number is its position among all Section Wrappers on the page (regardless of which ones have custom names), so renaming a sibling does not renumber the unnamed ones.

---

## 2. What was already in place

The most important precondition for this work: **the backend support already exists in Canvas 1.3.2.** A parent issue, [#3460958](https://www.drupal.org/project/canvas/issues/3460958), shipped the storage and HTTP API support. What is missing is only the frontend UI work.

The backend support is visible in two places in the installed module.

**`web/modules/contrib/canvas/openapi.yml`, lines 2709–2713**, in the `LayoutComponent` schema:

```yaml
name:
  type: [string, "null"]
  minLength: 1
  description: The (optional) name of the component instance
```

This is the HTTP API contract. Every component in a Canvas page layout *can* carry a `name`. The Drupal-side code that reads, writes, and persists layouts already accepts it, validates it, and round-trips it.

**`web/modules/contrib/canvas/openapi.yml`, lines 3489–3491** exposes a `label` field at the `canvas_page` entity level — a related concept used by the same parent issue.

In practical terms: a request body with `"name": "Some label"` injected onto a component before save would be accepted by the server, persisted, and returned the next time the page loads. The data layer is in place and untouched, waiting for a UI to populate it.

What is missing — the gap this change closes — is four things, in the order an end-user feature is delivered:

1. **There is no UI to set `name`.** The settings panel that appears on the right when a component is selected renders only the component's *props* (the configured inputs specific to that component type). There is no place to type an instance-level label.
2. **The TypeScript model does not include `name`.** Even though the JSON returned by the server *does* include a `name` field on components, the TypeScript interface that the React UI uses to describe a `ComponentNode` has no `name` property. The field is received but the UI has no way to read it.
3. **The Layers panel has no logic to prefer `name`.** The function that decides what label to render for a row in the Layers panel always reaches straight to the component-type name, with no fallthrough to a per-instance name.
4. **There is no Redux action to dispatch when a user types a name.** Canvas's React UI uses Redux Toolkit to manage state; every state change goes through a typed *action* that mutates a *slice* of the store. No action exists for changing a component's `name`.

### The relevant pieces of Canvas's UI

Canvas's editor UI is a single-page React app that lives in `web/modules/contrib/canvas/ui/`. Drupal serves it as a static JS bundle (`ui/dist/assets/index.js`), with the Drupal backend exposing a JSON API at `/canvas/api/v0/...` for layout loads, saves, previews, and so on.

The pieces relevant to this feature:

| Piece | What it does | Location |
|---|---|---|
| `layoutModelSlice` | The Redux slice holding the page's component tree (`layout`) and per-component prop values (`model`) | `ui/src/features/layout/layoutModelSlice.ts` |
| `ComponentNode` interface | The TypeScript type describing one component in the tree | same file, lines 51–65 (after the change) |
| `getDisplayNameForNode` | Pure function: given a node and the components registry, return the label to display | `ui/src/features/layout/layoutUtils.ts:745` |
| `useGetComponentName` | React hook used by the Layers panel to call `getDisplayNameForNode` | `ui/src/hooks/useGetComponentName.ts` |
| `ComponentLayer` | The React component rendering one row in the Layers panel | `ui/src/features/layout/layers/ComponentLayer.tsx` |
| `ComponentInstanceForm` | The React component filling the right-hand contextual settings panel when a component is selected | `ui/src/components/ComponentInstanceForm.tsx` |
| `postPreview` mutation | RTK Query endpoint POSTing the current layout to the backend; also the save / autosave mechanism | `ui/src/services/preview.ts` |

The data flow when nothing is being edited:

```
┌─────────────────────────────────────────┐
│ Drupal backend                          │
│ - Stores the canvas_page entity         │
│ - Stores the layout JSON (with `name`   │
│   field per component, supported by     │
│   the OpenAPI schema already)           │
└──────────────┬──────────────────────────┘
               │ GET /canvas/api/v0/layout/{type}/{id}
               ▼
┌─────────────────────────────────────────┐
│ RTK Query layer (services/)             │
│ - Receives JSON, dispatches             │
│   setLayoutModel({ layout, model })     │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│ Redux store (layoutModelSlice)          │
│ - state.layout: Array<RegionNode>       │
│   - regions contain components          │
│   - components have uuid, type, slots   │
│   - (after change) and optional name    │
└──────────────┬──────────────────────────┘
               │ useAppSelector(selectLayout)
               ▼
┌─────────────────────────────────────────┐
│ React UI — Layers panel                 │
│ - ComponentLayer renders one row        │
│ - useGetComponentName(node) → label     │
│ - getDisplayNameForNode(node, …)        │
└─────────────────────────────────────────┘
```

The data flow when the user makes a change:

```
┌─────────────────────────────────────────┐
│ React UI — settings panel               │
│ - User types into an input              │
│ - onChange handler dispatches an action │
└──────────────┬──────────────────────────┘
               │ dispatch(setComponentName({ uuid, name }))
               ▼
┌─────────────────────────────────────────┐
│ Redux store (layoutModelSlice)          │
│ - reducer mutates the matching node     │
│ - sets state.updatePreview = true       │
└──────────────┬──────────────────────────┘
               │
               ├──── React re-renders the Layers panel
               │     (label updates live)
               │
               └──── <Preview/> useEffect notices
                     updatePreview=true
                     ▼
┌─────────────────────────────────────────┐
│ RTK Query — postPreview mutation        │
│ - POSTs the whole layout to the backend │
│ - response includes the autosave hash   │
└─────────────────────────────────────────┘
```

This second diagram describes the path after the change. Before the change, everything from the dispatch downward is already wired up — the autosave already POSTs the entire `layout` object verbatim with no field filtering, so any new field on a `ComponentNode` automatically flows to the server. The change only adds the action and the UI element that dispatches it.

---

## 3. Approach

The strategy in one sentence: **wire up the existing data path; do not build a new one.**

The OpenAPI schema, the controllers, the storage, and the serialization all support `name`. Touching any of them would expand the change's surface for no functional gain.

The change has five logical parts, each independently verifiable:

| Part | Adds | Verified by |
|---|---|---|
| 1. Read path | The TypeScript model field and the display-name function's preference for it | Unit tests on `getDisplayNameForNode`; Redux DevTools injection of `name` lights up the Layers panel |
| 2. Write path | A Redux action that mutates a component's `name` and flags the layout for autosave | Unit tests against the slice reducer |
| 3. UI input | A React component that surfaces the input and dispatches the action | TypeScript checks; manual click-and-type in the editor |
| 4. Auto-numbered fallback | A pure helper that returns each component's per-page position among same-type siblings; the display function uses it to render "Section Wrapper 1," "Section Wrapper 2," etc. when no custom name is set | Unit tests on the helper and the indexed-fallback path |
| 5. Bundle and patch | The rebuilt JS bundle and the generated patch file | `composer install` applies the patch cleanly via `composer-patches`; the patched bundle contains the new strings |

The first part is the read path, which can be verified in isolation. Parts 2 and 3 require Part 1. Part 4 extends Part 1; without it, an unnamed instance falls back to the bare component-type name (the original behavior of Part 1).

---

## 4. The change

The change touches **6 source files** plus the rebuilt bundle:

```
ui/src/features/layout/layoutModelSlice.ts     +12 lines (interface + reducer)
ui/src/features/layout/layoutUtils.ts          +57 lines (display-name + getComponentTypeIndex)
ui/src/features/layout/layoutUtils.test.ts    +293 lines (new file, 22 tests)
ui/src/hooks/useGetComponentName.ts            +6  lines (thread layout to display fn)
ui/src/components/ComponentInstanceName.tsx    +85 lines (new file)
ui/src/components/ComponentInstanceForm.tsx   +/-30 lines (small restructure)
ui/tests/vitest/unit/layout-slice.test.js     +84 lines (8 new tests)
ui/dist/assets/index.js                       rebuilt
```

### 4.1 Read path

The `ComponentNode` TypeScript interface in `layoutModelSlice.ts` gains an optional `name` field:

```typescript
export interface ComponentNode {
  nodeType: NodeType.Component;
  uuid: UUID;
  type: string;
  /**
   * Optional Content-Creator-provided instance label. When set, displayed in
   * the Layers panel and other UI surfaces in place of the component-type name.
   * Falls back to the component-type name when null/undefined/empty.
   */
  name?: string | null;
  slots: SlotNode[];
}
```

The field's optionality matches the OpenAPI contract (`type: [string, "null"]`). This is a compile-time change only; nothing in the shipped bundle reflects it directly.

`getDisplayNameForNode` in `layoutUtils.ts` gains a short-circuit at the top of the `ComponentNode` branch:

```typescript
export function getDisplayNameForNode(
  node: ComponentNode | SlotNode | null,
  parentComponentNode: ComponentNode | null | undefined,
  componentsData: ComponentsList | undefined,
): string {
  if (!node) return '';
  if ('type' in node) {
    // ComponentNode
    // Prefer the Content-Creator-provided instance name when set.
    if (node.name) return node.name;
    const [nodeType] = node.type.split('@');
    return componentsData?.[nodeType]?.name || 'Component';
  } else {
    // SlotNode — unchanged
    …
  }
}
```

Anything falsy (`undefined`, `null`, empty string, whitespace-only string normalized by the Phase 2 reducer) falls through to the existing fallback chain.

This single change is sufficient to update the Layers panel, because the Layers panel renders rows via `useGetComponentName`:

```typescript
// ui/src/features/layout/layers/ComponentLayer.tsx, line 60
const nodeName = useGetComponentName(component);
```

and `useGetComponentName` calls `getDisplayNameForNode` underneath. Every label going through that hook reflects the new short-circuit immediately.

Nine unit tests in a new file `ui/src/features/layout/layoutUtils.test.ts` cover:

- The new behavior: the function returns `node.name` when set.
- Regression guards: returns the component-type name when `name` is `undefined`, `null`, or empty string.
- Regression guards: returns `'Component'` when the type is missing from the registry.
- Regression guards: the `@version` suffix on the type is stripped before lookup.
- Regression guards: the slot branch is unaffected.

### 4.2 Write path

A new reducer in `layoutModelSlice.ts` provides the only sanctioned way to set or clear `name`:

```typescript
/**
 * Set (or clear) the Content-Creator-provided instance name on a single
 * component node, identified by uuid.
 *
 * Trims whitespace; an empty/whitespace-only string is stored as null so
 * the display falls back to the component-type name. Flags
 * `updatePreview` so the next render of <Preview/> triggers the POST that
 * persists the rename via the autosave hash.
 */
setComponentName: create.reducer(
  (state, action: PayloadAction<{ uuid: string; name: string | null }>) => {
    const { uuid, name } = action.payload;
    const node = findComponentByUuid(state.layout, uuid);
    if (!node) {
      console.error(`Cannot set name on component ${uuid}. Check the uuid is valid.`);
      return;
    }
    const trimmed = typeof name === 'string' ? name.trim() : name;
    node.name = trimmed ? trimmed : null;
    state.updatePreview = true;
  },
),
```

Several details:

- `findComponentByUuid` (in `layoutUtils.ts:253`) walks the layout tree recursively to locate a component by UUID. It is the existing helper used by `deleteNode`, `duplicateNode`, and other reducers.
- The OpenAPI contract specifies `type: [string, "null"]` for `name`. The reducer normalizes empty and whitespace-only input to `null` so `node.name` is either a non-empty string or `null` — never an empty string. The `if (node.name)` check in `getDisplayNameForNode` is therefore unambiguous.
- `state.updatePreview = true;` is the autosave trigger and matches the pattern used by every other mutating reducer in this slice. The `<Preview/>` component has a `useEffect` watching `updatePreview`; when set to `true` it calls `postPreview`, which POSTs the full layout to the server and updates the autosave hash. No changes to that machinery are needed.
- The reducer uses Immer-style mutation (`node.name = …`) which, under the hood, produces an immutable new state.

The autosave carries `name` without further work because the `postPreview` mutation in `ui/src/services/preview.ts` POSTs the entire body verbatim:

```typescript
postPreview: builder.mutation<…>({
  query: ({ entityType, entityId, ...body }) => ({
    url: `canvas/api/v0/layout/${entityType}/${entityId}`,
    method: 'POST',
    body,
  }),
  …
})
```

There is no field whitelist or serializer that could drop `name`. Whatever lives on a `ComponentNode` in the layout state flows to the server. On the response side (same file, lines 96–106) the returned `layout` is dispatched into `setLayoutModel`, which is a pure assignment — `state.layout = layout` — so server-stored `name` flows back into state on every save.

Eight unit tests in `ui/tests/vitest/unit/layout-slice.test.js` (under a new `describe('Set component name', …)` block) cover:

- The action sets `.name` on the targeted component.
- Surrounding whitespace is trimmed.
- Empty / whitespace-only / explicit-null input stores `null`.
- `updatePreview` is flagged so the autosave runs.
- Other components are untouched.
- An invalid UUID logs an error and does not mutate state.

### 4.3 UI input

The contextual settings panel renders a server-supplied form. When a component is selected, the React app fetches an HTML form from `/canvas/api/v0/component-instance-form` and converts that HTML into React elements via `hyperscriptify`. The fields in that form correspond to the component's *props* (the configured inputs defined in `*.component.yml`).

The instance `name` is not a prop. It is metadata that lives on the layout node alongside `uuid` and `type` — outside the prop schema. Adding a field inside the hyperscriptify'd form would require backend changes to the form builder and controller. The change avoids that by rendering the name input as a **sibling above** the hyperscriptify'd form.

A new file, `ui/src/components/ComponentInstanceName.tsx`:

```tsx
const ComponentInstanceName: React.FC = () => {
  const dispatch = useAppDispatch();
  const selectedUuid = useAppSelector(selectSelectedComponentUuid);
  const layout = useAppSelector(selectLayout);
  const { data: components } = useGetComponentsQuery();

  if (!selectedUuid) return null;
  const node = findComponentByUuid(layout, selectedUuid);
  if (!node) return null;
  const [nodeType] = node.type.split('@');
  const typeName = components?.[nodeType]?.name || 'Component';
  const value = node.name ?? '';

  return (
    <Flex direction="column" gap="1" mb="3">
      <Text as="label" htmlFor="canvas-component-instance-name-input" size="1">
        Layer name
      </Text>
      <TextField.Root
        id="canvas-component-instance-name-input"
        size="1"
        value={value}
        placeholder={typeName}
        onChange={(e) => {
          dispatch(setComponentName({ uuid: selectedUuid, name: e.target.value }));
        }}
      />
      <Text size="1" color="gray">
        Shown only in the editor — not visible on the published page.
      </Text>
    </Flex>
  );
};
```

Notes:

- The component renders only when exactly one component is selected and the corresponding node can be located in the layout. Both early-outs return `null` (React's "render nothing").
- The input is **controlled**: its `value` is read directly from Redux state, and changes are dispatched back to Redux on `onChange`. There is no local component state. This makes the input correct under `redux-undo` and under out-of-band mutations to the layout.
- Every keystroke dispatches `setComponentName`, which flips `updatePreview` to `true`. The `<Preview/>` component's autosave logic is already ajax-aware and polls until the previous request settles before firing the next one (see `Preview.tsx:103–125`). Effective behavior: live label updates in the Layers panel, coalesced autosave POSTs.
- The placeholder shows the component-type fallback (e.g. "Section Wrapper"), so the user sees what the layer will be called when the field is left blank.

`ComponentInstanceForm.tsx` is restructured to render the new component above the existing prop-form block. The original render returned the form-or-nothing conditionally:

```tsx
return (
  formQueryString &&
  renderComponentId === selectedComponent && (
    <>
      <ComponentInstanceFormRenderer queryString={formQueryString} />
      …
    </>
  )
);
```

The new render shows the Layer name input as soon as a component is selected, and the prop form below once it loads:

```tsx
return (
  <>
    <ComponentInstanceName />
    {formQueryString && renderComponentId === selectedComponent && (
      <>
        <ComponentInstanceFormRenderer queryString={formQueryString} />
        …
      </>
    )}
  </>
);
```

A side effect of the restructure: the Layer name input is available immediately on selection, rather than after the prop form is fetched.

### 4.4 Auto-numbered fallback

When `node.name` is null or empty, the Layers panel shows the component-type name with a per-page positional index appended ("Section Wrapper 1," "Section Wrapper 2," etc.) instead of the bare type name. This makes unnamed instances distinguishable on placement, before any site-builder labeling.

The mechanism is a pure helper in `layoutUtils.ts`:

```typescript
export function getComponentTypeIndex(
  roots: Array<RegionNode>,
  uuid: string,
  type: string,
): number {
  const baseType = type.split('@')[0];
  let counter = 0;
  let result = 0;
  const visitComponents = (components: ComponentNode[]): void => {
    for (const component of components) {
      if (component.type.split('@')[0] === baseType) {
        counter += 1;
        if (component.uuid === uuid) result = counter;
      }
      visitSlots(component.slots);
    }
  };
  const visitSlots = (slots: SlotNode[]): void => {
    for (const slot of slots) visitComponents(slot.components);
  };
  for (const region of roots) visitComponents(region.components);
  return result;
}
```

The function walks the page's layout in tree order, counts every component whose `type` (after stripping `@version`) matches the requested type, and returns the 1-based position of the component with the requested UUID. The walk descends into slots, so a Section Wrapper inside another Section Wrapper's slot counts as the second Section Wrapper on the page.

`getDisplayNameForNode` accepts an optional `layout` parameter; when provided, it calls `getComponentTypeIndex` and appends the result to the component-type name as the fallback. When `layout` is omitted, the function falls back to the bare type name — preserving backward compatibility for any caller that does not supply the layout.

`useGetComponentName`, which the Layers panel uses to label every row, reads the layout from the `layoutModelSlice` and threads it through. The `ComponentInstanceName` component's input placeholder uses `getComponentTypeIndex` directly so the placeholder always matches whatever the Layers panel would display if the field is left blank.

Design choices reflected in the implementation:

- **Derived at display time, not stored.** `node.name` stays `null` until a site builder types something. The numbered label exists only in the rendering layer; the autosave round-trip carries no auto-generated content to the server.
- **Per-page scope.** A Section Wrapper in a side region and a Section Wrapper in the main region are both counted as Section Wrappers on the same page — they get sequential numbers across regions.
- **Position-based, not unnamed-only.** Naming an instance does not renumber its unnamed siblings. The fourth Section Wrapper on a page is "Section Wrapper 4" whether its first, second, and third siblings have custom names or not. This makes the labeling stable in the face of edits.
- **Always numbered when no custom name is set.** Even a solo instance with no siblings of its type shows "Section Wrapper 1" rather than the bare type name. Numbers do not appear or disappear as siblings are added or removed.

Thirteen unit tests in `layoutUtils.test.ts` cover the helper (flat layouts, mixed types, multiple regions, nested slots, `@version` stripping, stable positions when siblings are named, missing-UUID, empty layout) and the indexed-fallback path through `getDisplayNameForNode` (with and without layout; named siblings do not renumber unnamed ones; orphan node).

### 4.5 Bundle and patch packaging

`npm run build` runs the full pipeline — TypeScript type-check, Vite client build, Astro hydration build — and produces a new `ui/dist/assets/index.js`. The rebuilt bundle is included in the patch so `composer install` is sufficient to get the working feature; no separate `npm run build` is needed in consuming projects.

The patch is `git diff` from a pristine Canvas 1.3.2 baseline to the post-build tree, with `packages/astro-hydration/dist/` excluded (it contains a non-deterministic Astro hydration UID that rebuilds differently on every run and would make the patch brittle). The exact workflow for producing the patch is described in `patching-contrib-modules.md`.

---

## 5. Deliberately out of scope

- **Backend changes.** The OpenAPI schema, the controllers, and the storage already support `name`. No change is required and none is made.
- **Forms-API integration.** The Layer name input is a plain React input, not part of the Drupal Forms API form that drives the prop section of the panel. Integrating the two would require server-side changes to the component instance form builder.

For features that are out of scope for this change but under consideration for a follow-up, see `roadmap.md`.

---

## 6. Verification

| Check | Result |
|---|---|
| TypeScript type-check (`tsc --noEmit`) | 0 errors |
| Unit tests (vitest, 33 files) | 368 passing (+30 from baseline 338; 17 from Phases 1–3, 13 from auto-numbering in Phase 5) |
| `git apply --check` of the patch against pristine Canvas 1.3.2 | Clean |
| Real `composer install` + `composer-patches` application | Clean (`Applying patches for drupal/canvas` succeeds) |
| Built `ui/dist/assets/index.js` contains `Layer name`, `setComponentName`, and the `canvas-component-instance-name` test id | Yes (all three) |
| End-to-end click-through in the Canvas editor: rename, reload, fresh browser session | Names persist; multiple instances distinguishable in the Layers panel |

---

## 7. References

- Implementation issue: https://www.drupal.org/project/canvas/issues/3527952
- Parent issue (backend data layer, already shipped): https://www.drupal.org/project/canvas/issues/3460958
- Patch file: `patches/canvas-3527952-name-component-instances.patch`

_Last updated: 2026-05-14_
