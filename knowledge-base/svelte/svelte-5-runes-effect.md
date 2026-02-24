---
id: svelte-5-runes-effect
title: 'Svelte 5 Runes: $effect'
type: standard
tags:
- runes
- reactivity
- side-effects
---

## Overview

$effect declares side effects that run when their reactive dependencies change. For synchronizing with external systems — NOT for state derivation.

## $effect vs $effect.pre

- $effect runs AFTER DOM updates (microtask)
- $effect.pre runs BEFORE DOM updates — for measuring DOM state before changes

## Cleanup Pattern

Return a function to clean up. Runs before each re-execution and on component destruction:

```typescript
$effect(() => {
  const interval = setInterval(() => count++, milliseconds);
  return () => clearInterval(interval);
});
```

## $effect.root

Creates an effect scope outside the component lifecycle with manual cleanup:

```typescript
const destroy = $effect.root(() => {
  $effect(() => { console.log(someState); });
});
// Later: destroy();
```

## $effect.tracking()

Returns true if executing inside a tracked context. Useful for library code that conditionally sets up subscriptions.

## Dependency Tracking Rules

- Only synchronous reads are tracked. Anything after `await` or inside `setTimeout` is invisible
- Conditional branches create dynamic dependencies
- Writing to $state that is also read in the same effect can cause infinite loops

## When NOT to Use Effects (Anti-Patterns)

**Anti-pattern 1: State synchronization** — the most common mistake:
```typescript
// WRONG
let doubled = $state(0);
$effect(() => { doubled = count * 2; });

// RIGHT
let doubled = $derived(count * 2);
```

**Anti-pattern 2: Bidirectional state linking** — use callbacks or $bindable instead

**Anti-pattern 3: Work that belongs in an event handler** — if triggered by user action, put it in the handler:
```typescript
// WRONG
$effect(() => { if (query) fetchResults(query); });

// RIGHT
function onInput(e) {
  query = e.target.value;
  fetchResults(query);
}
```

## Rule of Thumb

Effects are for synchronizing with external systems (DOM APIs, timers, third-party libraries, network subscriptions). If you're not synchronizing with something external, you probably don't need an effect.

## $inspect.trace() for Debugging Effects

Place as the first statement inside an $effect to trace which dependencies caused re-execution:
```typescript
$effect(() => {
  $inspect.trace('my-effect');
  doExpensiveWork();
});
```
