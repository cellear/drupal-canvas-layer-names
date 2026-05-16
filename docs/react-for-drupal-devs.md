# React (and Redux Toolkit, RTK Query, TypeScript) for Drupal PHP developers

**Status: seed material.** This document collects the technical explainer points that came up while writing `architecture.md`, organized by topic and aimed at the audience the README describes: a Drupal developer comfortable with PHP and Twig, occasional vanilla JavaScript or jQuery, but new to React, Redux, or TypeScript on a daily basis. It is not yet a finished primer — it is the raw material a primer would be built from. Each section is short enough to expand later without rewriting.

When the doc is fleshed out the goal is to enable a reader to understand `architecture.md` without leaving Drupal-PHP mental models behind, only adding to them.

---

## How the Canvas UI is shaped, at a high level

The Canvas editor in the browser is a single-page application written in TypeScript with React. The Drupal backend serves it as a static JavaScript bundle (`web/modules/contrib/canvas/ui/dist/assets/index.js`) and exposes a JSON HTTP API at `/canvas/api/v0/...`. The browser code fetches layouts, sends saves, and renders the editor entirely with that bundle; the only Drupal-side rendering involved is the `component_instance_form` HTML that becomes the right-side props panel, embedded into the React tree via a small bridge library called `hyperscriptify`.

In Drupal-PHP terms: imagine a page where Drupal renders an outer shell with a single empty `<div id="canvas-root">`, and a JavaScript bundle takes over from there. There is no further server rendering of components; the page's structure, the Layers panel, the drag-and-drop interactions, and the property forms are all assembled in the browser.

---

## TypeScript, briefly

TypeScript is JavaScript with a type system bolted on. It looks like JavaScript with extra declarations:

```typescript
interface ComponentNode {
  uuid: string;
  type: string;
  name?: string | null;
}
```

For a Drupal developer the closest analog is PHP type hints under `declare(strict_types=1)` — but TypeScript types are pervasive and enforced at compile time. The build pipeline (`tsc` and Vite) reads the types, checks them, and then *erases them*. Nothing about types reaches the browser. The shipped bundle is plain JavaScript.

Equivalent to phpDoc that the build pipeline actually enforces. Equivalent to `declare(strict_types=1)` if every variable, parameter, and return value participated.

Notation:
- `?` after a property name means optional: `name?: string` says "may or may not be present."
- `|` in a type means "one of these": `string | null` is "either a string, or null."
- An `interface` is roughly a schema for the shape of an object.

---

## React, briefly

A React **component** is a JavaScript function that returns a value describing what to render. The function may take arguments (called *props*), and it returns a tree of elements built with a syntax called JSX.

JSX looks like HTML inside JavaScript:

```tsx
const Greeting = ({ name }) => {
  return <p>Hello, {name}!</p>;
};
```

The Drupal-PHP analog: imagine if a Twig template were itself a PHP function that you could call from other Twig templates. The template body uses an HTML-ish syntax, but it's compiled to JavaScript and produces a virtual-DOM tree, not a string.

React then takes that returned tree and reconciles it against the actual DOM. When the function's inputs change (its props, or any state it depends on), React calls it again, gets a new tree, and updates the parts of the DOM that differ.

Components compose. A larger component returns a tree that includes other smaller components. This is how the Canvas editor is built — there's a top-level `<App/>` that contains a shell, the shell contains panels, the panels contain rows, the rows contain inputs.

There is no separation between "template" and "controller logic" the way a Drupal block or a Twig template-plus-PHP-controller has. The component is one function; it computes its data and returns its markup in the same place.

---

## Hooks: how a component reads state and reacts to changes

A pure component (one that only uses its props) is fine until it needs to read shared state, or fetch data, or run an effect when the user does something. For that, React has *hooks* — functions whose names by convention start with `use`, called at the top of a component, that "hook into" React's lifecycle and state machinery.

The two most basic:

- `useState` declares a piece of state local to the component. Returns the current value and a setter function.
- `useEffect` runs a side effect (e.g., a fetch, a subscription, a DOM measurement) after the component renders.

The pattern in the patch uses several custom hooks layered on top:

- `useAppDispatch()` returns a function for sending actions to the Redux store.
- `useAppSelector(selectFn)` reads a piece of state from the Redux store and subscribes the component to that piece — when it changes, the component re-runs.
- `useGetComponentsQuery()` (from RTK Query) fetches and caches the component registry, exposing the result and a loading flag.

A Drupal-PHP analog for `useAppSelector` is loose, but it has the flavor of `\Drupal::service('some_state_service')->get('key')` *combined with* a subscription that automatically re-renders the surrounding block when the key's value changes. That second half is where the analogy breaks; PHP doesn't have re-rendering. React's model is "given inputs, compute output; rerun when inputs change."

---

## Redux: shared state outside any one component

When several components need to read or write the same piece of state, that state lives in a Redux **store** — a single shared object that lives outside the React tree. Components read from it via selectors and write to it via dispatched actions.

The terms:

- **Store** — the singleton holding all shared state.
- **Slice** — a logical chunk of the store, with its own initial state and reducer functions. The Canvas layout is a slice; the UI state is another slice; the form state is another. The slice for this patch's work is `layoutModelSlice` at `ui/src/features/layout/layoutModelSlice.ts`.
- **Action** — a plain object describing a request to change the state. Has a `type` (a string identifier) and usually a `payload` (data the change needs).
- **Reducer** — a function that takes the current state and an action, and returns the new state. Pure: the same input always produces the same output, no side effects.
- **Dispatch** — the function you call to send an action through the reducers.

In Redux Toolkit (which Canvas uses), reducers are written using Immer-style mutation:

```typescript
setComponentName: create.reducer(
  (state, action: PayloadAction<{ uuid: string; name: string | null }>) => {
    const node = findComponentByUuid(state.layout, action.payload.uuid);
    if (!node) return;
    node.name = action.payload.name?.trim() || null;
    state.updatePreview = true;
  },
),
```

That `node.name = ...` looks like mutation, but Redux Toolkit wraps the reducer in a library called Immer that records "drafts" of the changes and produces a new immutable state from them. The result behaves like a pure-functional update; the writing-style is imperative and Drupal-PHP-familiar.

The closest Drupal analog is the **Drupal State API** (`\Drupal::state()`), which stores arbitrary keyed values shared across the system. Redux's store is similar in being a shared keyed bag, but with two important differences: (1) Redux's state is in-memory in the browser, not persisted to the DB; (2) Redux mandates that all writes go through *actions* and *reducers* — there is no direct `$store->set('key', $value)`. Every mutation has a named action type, which makes the data flow inspectable in DevTools.

---

## RTK Query: the data-fetching layer

RTK Query is a library (part of Redux Toolkit) that handles fetching, caching, and invalidating data from an HTTP API. The Canvas UI uses it to talk to the Drupal-side JSON API.

A typical usage looks like:

```typescript
const { data: components, error, isLoading } = useGetComponentsQuery();
```

This single hook call does several things:

1. Fires a fetch to the components endpoint, if no recent cache entry exists.
2. Returns the cached result if one does.
3. Subscribes the calling component to that cache entry, so when the result arrives the component re-renders.
4. Deduplicates: if ten components on the page call this hook in the same render, only one network request fires.

The Drupal analog is loose. The closest comparison is Drupal's render cache plus the entity cache: the result of an expensive entity load is cached, and subsequent loads in the same request (or, with persistent caching, across requests) reuse the result. RTK Query adds explicit invalidation rules — when a mutation tagged "ComponentInstanceForm/LIST" fires, all queries that depend on that tag are invalidated and refetched.

---

## react-redux and the project's typed wrappers

The standard `react-redux` library provides two hooks for connecting React components to a Redux store: `useDispatch` and `useSelector`. The Canvas codebase wraps these in typed versions called `useAppDispatch` and `useAppSelector`, which are exactly the same functions but with the project-wide store type pre-applied so the developer doesn't have to specify it at every call site.

A site-builder reading the patch will see `useAppDispatch()` and `useAppSelector(selectLayout)` everywhere; both are the project's typed wrappers, not custom logic.

---

## Radix UI

Radix is a "headless" UI component library — it provides the *behavior* of accessible UI primitives (dropdowns, dialogs, text fields, etc.) without prescribing the visual style. The Canvas codebase uses Radix Themes (the styled flavor) for its admin chrome.

```tsx
<TextField.Root
  size="1"
  value={value}
  placeholder={typeName}
  onChange={(e) => { … }}
/>
```

This is a Radix text input. Using it in the patch gives the new "Layer name" field visual consistency with the rest of the Canvas settings panel for free.

A loose Drupal-PHP analog: a render array like `['#type' => 'textfield', '#title' => 'Layer name', '#default_value' => $value]`, where the theme system supplies the markup. Radix occupies an analogous niche in the React world.

---

## The build pipeline

The Canvas UI source under `ui/src/` is TypeScript with JSX. It is compiled and bundled into a single JavaScript file (`ui/dist/assets/index.js`) before it can be served. The pipeline:

- **`tsc`** runs the TypeScript compiler in type-check mode, looking for type errors but not emitting JavaScript. Type errors fail the build.
- **`vite build`** runs Vite, a JavaScript bundler. Vite reads the source, transforms JSX and TypeScript to plain JavaScript, resolves imports, and emits the bundled `index.js` along with its assets.
- **`npm run build:astro`** runs an Astro static-site build for a related package (`packages/astro-hydration`), used for the editor's hydration helpers.

The Drupal analog is loose but real: Drupal's libraries system also has a compilation step (in development, you may use a CSS preprocessor like Sass; in production, modules can declare bundled/minified asset paths). Vite plays a role roughly comparable to Sass-plus-Webpack-plus-Drupal's library aggregation.

For the patch the build pipeline matters in two places:
- The TypeScript types we add (the `name` field on `ComponentNode`) are erased at build time, so the type check is the only test of correctness for them.
- The rebuilt bundle has to be re-shipped to the browser. The patch includes the rebuilt `ui/dist/assets/index.js` so that `composer install` produces a working feature without an `npm run build` step in production.

---

## npm workspaces

Canvas's `package.json` declares the module as an npm workspace root with members under `packages/*` and `ui/`. In practice this means dependencies are hoisted to a single top-level `node_modules/` directory at the root of the Canvas module, and binaries like `tsdown` and `astro` live in `node_modules/.bin/` at the top level rather than per-package.

The practical implication for anyone reproducing the build: run `npm install` from the *workspace root* (`web/modules/contrib/canvas/`), not from `ui/`. Running it from `ui/` alone leaves workspace-sibling packages without their dependencies, and the build fails at the Astro step with a `code 127` (command not found).

---

## What's missing here, that the finished doc should have

This is a seed; the finished doc would expand each of the sections above with one or two short worked examples, and should add at least:

- A section on `useEffect` and effect cleanup, with a Drupal analog (closest: the difference between hook_entity_presave and hook_entity_load lifecycles, but loose).
- A section on the difference between component state (`useState`) and store state (Redux), with guidance on which to reach for.
- A section on JSX details that surprise PHP developers: `className` vs `class`, the curly-brace expression syntax, conditional rendering with `&&` and `?:`, returning null from a component.
- A "common reading patterns" section showing how to find the dispatch path for a given UI action in this codebase (i.e., how to read the code).
- A small glossary at the end.

---

_Last updated: 2026-05-14. Status: seed material for future expansion._
