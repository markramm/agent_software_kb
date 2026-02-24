---
id: universal-reactivity-svelte-ts-files
title: 'Universal Reactivity: .svelte.ts Files'
type: standard
tags:
- state-management
- runes
- architecture
---

## Overview

Files ending in `.svelte.ts` (or `.svelte.js`) are processed by the Svelte compiler, enabling runes outside components. This is the primary mechanism for shared reactive state in Svelte 5.

## Class-Based Pattern (Recommended)

```typescript
// stores/counter.svelte.ts
class CounterStore {
  count = $state(0);
  doubled = $derived(this.count * 2);
  increment() { this.count++; }
  reset() { this.count = 0; }
}
export const counter = new CounterStore();

// In component — no subscription, no $ prefix
import { counter } from './stores/counter.svelte.ts';
// Just: counter.count, counter.increment()
```

Best for stores with methods. Note: $state class fields become non-enumerable getter/setters — `Object.keys()` and spreading won't capture them.

## Function-Based Pattern

```typescript
function createCounter(initial = 0) {
  let count = $state(initial);
  let doubled = $derived(count * 2);
  return {
    get count() { return count; },
    get doubled() { return doubled; },
    increment() { count++; },
  };
}
export const counter = createCounter();
```

Uses getters because you cannot export a directly reassignable $state variable — the importing module gets a stale value.

## Export Constraints

Three valid patterns for exporting reactive state:
1. Export an object with state as properties (proxy handles reactivity)
2. Export getter functions
3. Use a class (getter/setter on prototype)

Plain `.ts` files are NOT processed by the Svelte compiler — runes are syntax errors there.

## SSR Caveat

Module-level singletons are shared across all requests during SSR. This can leak user data between requests. For request-scoped state, use Svelte's context API:

```svelte
<!-- +layout.svelte -->
<script>
  import { setContext } from 'svelte';
  const appState = $state({ user: null, prefs: {} });
  setContext('app', appState);
</script>
```

For truly global, non-user-specific state (theme, feature flags), module-level singletons are fine.
