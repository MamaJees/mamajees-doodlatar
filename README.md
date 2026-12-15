# @mamajees/doodlatar

Seeded doodle critter avatars (blob, cat, bean, bird, chilli). Standalone from `@mamajees/sketchbook`.

## Install

```bash
npm install @mamajees/doodlatar
```

Until published:

```bash
npm install github:MamaJees/mamajees-doodlatar#v0.1.0
# or file:../mamajees-doodlatar
```

**Peers:** `react` ^19, `react-dom` ^19.

## Usage

```tsx
import { Doodlatar, DoodlatarRoughFilters, seedForCritter } from "@mamajees/doodlatar";
import "@mamajees/doodlatar/doodlatar.css";

export function App() {
  return (
    <>
      <DoodlatarRoughFilters />
      <Doodlatar seed="user@example.com" name="Ayesha" size="large" />
      <Doodlatar seed={seedForCritter("chilli")} badge={false} />
    </>
  );
}
```

Mount `<DoodlatarRoughFilters />` once so rough/boil filters resolve. Respects `document.documentElement.dark` (or pass `theme`).

## Develop

```bash
npm install
npm run typecheck
npm run check
```
