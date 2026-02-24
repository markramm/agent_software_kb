---
id: svelte-5-runes-props-and-bindable
title: 'Svelte 5 Runes: $props and $bindable'
type: standard
tags:
- runes
- props
- component-api
---

## Overview

$props() replaces Svelte 4's `export let` pattern for declaring component props. $bindable() marks props for two-way binding.

## Basic Pattern

```typescript
let { adjective, count = 0 } = $props();
```

## TypeScript Props

```typescript
interface Props {
  adjective: string;
  count?: number;
  children?: import('svelte').Snippet;
}
let { adjective, count = 0, children }: Props = $props();
```

## Rest Props

```typescript
let { class: className, ...rest } = $props();
// Spread onto element: <div {...rest}>
```

Note the rename pattern for reserved words (`class` becomes `className`).

## $bindable() for Two-Way Binding

```svelte
<!-- FancyInput.svelte -->
<script lang="ts">
  let { value = $bindable('') }: { value: string } = $props();
</script>
<input bind:value />
```

Parent can use `bind:value={searchTerm}` or pass a regular prop. Use sparingly — unidirectional data flow preferred.

## $props.id()

Generates unique, hydration-stable ID per component instance:
```svelte
<script>
  const uid = $props.id();
</script>
<label for="{uid}-email">Email</label>
<input id="{uid}-email" type="email" />
```

## Props Mutation Gotchas

- Mutating a regular prop object has no effect (parent owns it)
- Mutating a state proxy passed as a prop triggers `ownership_invalid_mutation` warning
- Default fallback values are NOT turned into reactive proxies

**Best practice**: Never mutate props. Use callback props to communicate changes upward, or $bindable when shared ownership is explicitly intended.
