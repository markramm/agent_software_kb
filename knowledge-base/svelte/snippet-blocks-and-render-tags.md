---
id: snippet-blocks-and-render-tags
title: Snippet Blocks and Render Tags
type: component
tags:
- snippets
- composition
- component-patterns
---

## Overview

Svelte 5 replaces `<slot>` with `{#snippet}` blocks and `{@render}` tags. Snippets are lexically scoped, composable, and fully type-safe.

## Default Content (children)

```svelte
<!-- Card.svelte -->
<script lang="ts">
  import type { Snippet } from 'svelte';
  let { children }: { children: Snippet } = $props();
</script>
<div class="card">{@render children()}</div>

<!-- Usage -->
<Card>Hello world</Card>
```

Content inside component tags that isn't a `{#snippet}` declaration automatically becomes the implicit `children` snippet prop.

## Named Snippets (Replacing Named Slots)

```svelte
<!-- Layout.svelte -->
<script lang="ts">
  import type { Snippet } from 'svelte';
  let { header, children, footer }: {
    header: Snippet; children: Snippet; footer: Snippet;
  } = $props();
</script>
<header>{@render header()}</header>
<main>{@render children()}</main>
<footer>{@render footer()}</footer>
```

## Passing Data Through Snippets

Typed parameters replace Svelte 4's `let:` directive:

```svelte
<!-- List.svelte -->
<script lang="ts">
  import type { Snippet } from 'svelte';
  let { items, row }: {
    items: Item[];
    row: Snippet<[Item]>;  // tuple type for parameters
  } = $props();
</script>
<ul>
  {#each items as item}
    <li>{@render row(item)}</li>
  {/each}
</ul>
```

## Key Patterns

1. **Optional snippets**: Use `{@render children?.()}` or `{#if children}{@render children()}{/if}`
2. **Recursive snippets**: Snippets can reference themselves for tree rendering
3. **Snippets declared inside component tags implicitly become props**
4. **Exporting snippets** from `<script module>` is possible since Svelte 5.5.0

## Gotchas

- Cannot use rest parameters in snippet declarations
- A prop named `children` conflicts with the implicit children snippet
- `createRawSnippet` exists for programmatic creation but is an escape hatch
