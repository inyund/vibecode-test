# vibecode-test

A demo storefront (Traditional Chinese UI, `lang="zh-TW"`, NT$ prices) moving from one page, `legacy/index.html`, to Next.js 16, React 19 and TypeScript (App Router, CSS Modules) in `src/`. The legacy page is the reference for design and copy: its styling, titles and text stay as they are, and new UI (search, dialogs, toast) uses its palette.

## Workflow

- Scaffold, then ticket with `/to-tickets` (Matt Pocock), then implement. Changes happen only through tickets, and stay minimal.
- Tickets: `docs/tickets/<feature>/NN-*.md` (not `.scratch/`).
- Each ticket ships tests: `describe("Ticket NN: …")` in a colocated `*.test.ts(x)`.
- Each ticket is reviewed with the `independent-review` skill against the rubric.

## Grading rubric

**Code structure (60%)**: React via Next.js, no raw DOM manipulation; sound component separation; hooks; readable structure; state management (3 points) through a `CartProvider` context with `useReducer`; custom hooks for reusable logic (`useCart`, more where it clarifies); one CSS Module per component, flat selectors, legacy values only.

**Problem solving and optimization (30%)**: fix wrong or incomplete styles without changing the legacy look; complete logic, efficient rendering, correct data handling, readable structure.

## Commands

```bash
npm run dev            # dev server on :3000
npm run build          # production build (also type-checks)
npm run lint           # eslint (flat config, eslint-config-next core-web-vitals + typescript)
npm run typecheck      # tsc --noEmit
npm test               # vitest run
npx vitest run src/lib/cart.test.ts -t "clamps"   # single test file / test name
```

Tests run in jsdom (`vitest.config.mts`). `src/test/setup.ts` loads jest-dom matchers and polyfills `<dialog>` `showModal`/`close`. `renderWithCart()` in `src/test/render.tsx` wraps UI in a `CartProvider` with the real catalog. `server-only` is stubbed for tests. Components that import `@/app/actions` need `vi.mock("@/app/actions", ...)`.

## Architecture

- **Data flow:** `src/app/page.tsx` is a Server Component that awaits `getProducts()` (`src/lib/catalog.ts`, `server-only`, simulated latency over `src/data/products.ts`) and passes the products to the client tree `components/layout/Shop.tsx`. Pending and failure states come from `app/loading.tsx` and `app/error.tsx`. The page is currently prerendered statically at build time.
- **Cart state:** `components/cart/CartProvider.tsx` (React context + `useReducer`) is the only client store. It also owns drawer open/close and the toast. Read it with `useCart()`.
- **Pure cart logic** lives in `src/lib/cart.ts` and is unit-tested. The cart stores only `{ [productId]: quantity }`. Product data and prices are always resolved from the catalog (`toCartLines`), so stale or tampered localStorage can't change prices. Quantities are clamped to `MAX_QUANTITY` (99), and `parseCart` validates persisted data.
- **Persistence:** the cart is saved to localStorage under `vibecode-shop:cart`. The reducer starts from the frozen `UNLOADED` sentinel and the persist effect skips it. Keep that pattern: it stops the first empty render (and StrictMode's double effects) from overwriting a saved cart.
- **Checkout** is a Server Action (`src/app/actions.ts`). It re-validates ids and quantities and re-prices every line on the server. The client calls it inside `useTransition` for the pending state.
- **Confirmations** go through the reusable `ConfirmDialog` (native `<dialog>` + `showModal()`). Removing an item, including pressing `−` at quantity 1 or typing 0, and checkout both go through it.
- **Cart drawer:** outside-click closing uses a backdrop element, never a document listener that inspects `e.target`. The legacy page's document listener closed the sidebar on every `+`/`−` click, because the `innerHTML` re-render had already detached the click target.
- **Lint rules to know:** the React Compiler lint rules (`react-hooks/set-state-in-effect`, `react-hooks/purity`) are on. No `setState` directly in effect bodies and no `Date.now()` during render.

## Layout of `src/components/`

Grouped by feature: `cart/` (provider, drawer, checkout), `catalog/` (grid, search, product card), `layout/` (header, shop shell), `ui/` (generic `ConfirmDialog`, `Toast`). Import across folders with `@/components/<group>/<Name>`. CSS Modules and tests sit next to their component.
