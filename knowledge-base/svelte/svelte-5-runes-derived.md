---
id: svelte-5-runes-derived
title: 'Svelte 5 Runes: $derived'
type: standard
tags:
- runes
- reactivity
- derived
---

## Overview

$derived declares computed values that automatically recalculate when their dependencies change. Replaces Svelte 4's `$:` for pure computations.

## $derived vs $derived.by

Semantically identical. $derived(expr) is shorthand for $derived.by(() => expr):

```typescript
// Simple expression
let doubled = $derived(count * 2);

// Multi-statement logic
let total = $derived.by(() => {
  let sum = 0;
  for (const item of cart) sum += item.price * item.quantity;
  return sum;
});
```

## Push-Pull Reactivity

Derived values are lazy — not recalculated until something reads them:
1. When a dependency changes, derived value is marked dirty (push)
2. Recalculation only happens on read (pull)
3. If recalculated value is referentially equal (`===`), downstream effects do NOT re-run

## Dependency Tracking

Dependencies are tracked at runtime by what is synchronously read during execution, not by static analysis:
- Conditional branches only register dependencies for the executed branch
- Helper functions called within derived still have their reads tracked
- `untrack()` explicitly excludes reads

## Overridable Derived (Svelte 5.25+)

$derived values declared with `let` can be temporarily overridden for optimistic UI:

```typescript
let likes = $derived(post.likes);
async function onclick() {
  likes += 1;  // override with optimistic value
  try { await like(); } catch { likes -= 1; }
  // Next time post.likes changes, $derived takes over again
}
```

## Critical Gotchas

1. **No side effects** — Svelte errors if you mutate $state inside $derived
2. **No deep reactivity on output** — unlike $state, the return value is NOT wrapped in a proxy
3. **Over-reactive dependencies** — deriving from an object property means ANY change to the parent triggers re-evaluation. Extract specific dependencies first:

```typescript
// BAD: re-evaluates on any data change
let rates = $derived(new RatesState(data.current?.currency));

// GOOD: only re-evaluates when currency changes
let currency = $derived(data.current?.currency);
let rates = $derived(new RatesState(currency));
```
