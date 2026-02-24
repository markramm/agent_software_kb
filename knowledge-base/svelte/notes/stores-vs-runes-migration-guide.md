---
id: stores-vs-runes-migration-guide
title: Stores vs Runes Migration Guide
type: note
tags:
- migration
- state-management
- stores
---

## Migration Summary

| Svelte 4 Pattern | Svelte 5 Replacement |
|---|---|
| `writable(0)` | $state(0) in a .svelte.ts file |
| `derived(store, fn)` | $derived(expr) or $derived.by(fn) |
| `readable(initial, start)` | Class with $state + constructor logic |
| `\$store` auto-subscription | Direct property access |
| `store.set(x)` / `store.update(fn)` | Direct assignment |
| `get(store)` for one-shot reads | Just read the property |

## When Stores Still Make Sense

1. **Library interop** — libraries expecting the store contract (`.subscribe()` method)
2. **Complex async data streams** — `readable`'s start/stop lifecycle for WebSocket connections, SSE streams
3. **Third-party Svelte 4 libraries** accepting stores as props

Stores are NOT deprecated — fully supported and functional.

## When to Prefer Runes

For nearly everything else:
- No boilerplate (no $store prefix, no .set(), no .update())
- Deep reactivity on objects/arrays
- Type inference works naturally
- Can use $derived and $effect which integrate with runes but not stores
- Classes with $state fields provide encapsulation stores lack

## Reactive Built-ins (svelte/reactivity)

- `SvelteMap`, `SvelteSet` — reactive collections (values not deeply reactive)
- `SvelteDate` — reactive date wrapper
- `SvelteURL`, `SvelteURLSearchParams` — reactive URL handling
- `MediaQuery` — reactive media query matching

From `svelte/reactivity/window`:
- `innerWidth`, `innerHeight`, `scrollX`, `scrollY`, `online`, `devicePixelRatio` — all with `.current` property, all returning undefined on server
