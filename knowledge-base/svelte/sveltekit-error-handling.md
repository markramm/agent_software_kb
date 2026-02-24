---
id: sveltekit-error-handling
title: SvelteKit Error Handling
type: standard
tags:
- sveltekit
- errors
- production
---

## Expected vs Unexpected Errors

**Expected** — thrown intentionally:
```typescript
import { error } from '@sveltejs/kit';
if (!post) error(404, { message: 'Post not found' });
```
These render the nearest +error.svelte and do NOT invoke handleError.

**Unexpected** — unhandled exceptions:
- Log full error server-side
- Show generic message to users (sensitive info hidden)
- Trigger the handleError hook

## Custom Error Shape

```typescript
// src/app.d.ts
declare global {
  namespace App {
    interface Error {
      code: string;
      id: string;
      message: string;
    }
  }
}
```

## handleError Hook

```typescript
// src/hooks.server.ts
export function handleError({ error, event, status, message }) {
  const errorId = crypto.randomUUID();
  captureException(error, { extra: { errorId, url: event.url } });
  return { message: 'An unexpected error occurred', code: 'INTERNAL_ERROR', id: errorId };
}
```

## Gotchas

- Never throw from handleError — wrap all logic in try-catch
- Root layout errors bypass +error.svelte entirely — uses fallback src/error.html
- Do not catch errors thrown by the error() helper in try-catch, or SvelteKit won't handle them properly
