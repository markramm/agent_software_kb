---
id: event-handling-in-svelte-5
title: Event Handling in Svelte 5
type: standard
tags:
- events
- component-api
- migration
---

## Overview

Svelte 5 replaces `createEventDispatcher` with callback props and removes event modifiers. Events are now plain function props.

## From Dispatch to Callbacks

**Svelte 4:**
```svelte
<script>
  import { createEventDispatcher } from 'svelte';
  const dispatch = createEventDispatcher();
  function handleClick() { dispatch('select', { id: 42 }); }
</script>
<Child on:select={(e) => console.log(e.detail.id)} />
```

**Svelte 5:**
```svelte
<script lang="ts">
  let { onselect }: { onselect: (id: number) => void } = $props();
</script>
<button onclick={() => onselect(42)}>Select</button>

<!-- Parent -->
<Child onselect={(id) => console.log(id)} />
```

Key differences:
- No `e.detail` wrapper — data passed directly as function arguments
- Full type safety on callback signatures
- Naming convention `onfoo` mirrors DOM events but any name works

## No More Event Modifiers

Handle modifiers manually:
```svelte
<button onclick={(e) => {
  e.preventDefault();
  e.stopPropagation();
  handler(e);
}}>
```

## No More Event Forwarding

Svelte 4's `on:click` without a handler forwarded events to parent. Gone in Svelte 5. Instead, spread rest props:

```svelte
<!-- Button.svelte -->
<script>
  let { children, ...rest } = $props();
</script>
<button {...rest}>{@render children()}</button>
```

This passes onclick, onmouseenter, etc. through naturally.

## No More Multiple Handlers

Svelte 4 allowed `on:click={a} on:click={b}`. Svelte 5 forbids duplicate attributes:
```svelte
<button onclick={(e) => { a(e); b(e); }}>
```
