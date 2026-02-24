---
id: svelte-5-runes-state
title: 'Svelte 5 Runes: $state'
type: standard
tags:
- runes
- reactivity
- state-management
---

## Overview

$state is the foundational rune for declaring reactive values in Svelte 5. It replaces Svelte 4's implicit top-level `let` reactivity with explicit opt-in.

## Deep Reactivity (Default)

Passing objects or arrays to $state creates a deeply reactive proxy. Every nested property is recursively proxified — mutations at any depth trigger granular UI updates:

```typescript
let todos = $state([{ done: false, text: 'add more todos' }]);
todos[0].done = true;  // triggers update — deep reactivity
todos.push({ done: false, text: 'eat lunch' });  // also reactive
```

The proxy chain stops at non-plain objects. Class instances and `Object.create(null)` results are NOT recursively proxified.

## $state.raw — Shallow State

Use when you replace values wholesale rather than mutate them. No proxy is created; only reassignment triggers reactivity:

```typescript
let person = $state.raw({ name: 'Heraclitus', age: 49 });
person.age += 1;  // NO EFFECT — not proxied
person = { name: 'Heraclitus', age: 50 };  // This works
```

**Performance tip**: Large data structures you replace entirely (API responses, immutable data) should use $state.raw to avoid proxy overhead.

## $state.snapshot

Extracts a plain, non-reactive copy of proxied state. Essential when passing to external libraries:

```typescript
let counter = $state({ count: 0 });
console.log($state.snapshot(counter));  // plain object, not Proxy
```

## Class Fields

$state in class fields becomes getter/setter pairs on the prototype:

```typescript
class Todo {
  done = $state(false);
  text = $state('');
  constructor(text: string) { this.text = text; }
}
```

**Important**: These properties become non-enumerable — `Object.keys(todo)` won't list them, and `{...todo}` won't capture them.

## Critical Gotchas

1. **Destructuring breaks reactivity** — values are captured as static copies at destructure time
2. **Proxy identity differs from original** — equality checks between proxied and original return false
3. **Cross-module export limitation** — cannot export a $state variable and have reassignment work across module boundaries. Use an object with properties, getter/setter functions, or a class instead
4. **SSR global state** — module-level $state persists across server requests in SvelteKit. Use contexts for per-request isolation
