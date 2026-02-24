---
id: sveltekit-api-routes-vs-form-actions
title: SvelteKit API Routes vs Form Actions
type: note
tags:
- sveltekit
- api
- architecture
---

## When to Use Which

| Use Form Actions when... | Use +server.ts when... |
|---|---|
| Handling HTML form submissions | Building JSON API for external clients |
| You want progressive enhancement | Interaction is not form-like (drag-and-drop) |
| Keeping code minimal | You need GET/PUT/PATCH/DELETE endpoints |
| Mutations tied to a specific page | Webhooks, third-party integrations |

## +server.ts Pattern

```typescript
// src/routes/api/posts/+server.ts
import { json, error } from '@sveltejs/kit';

export async function GET({ url, locals }) {
  if (\!locals.user) error(401, 'Unauthorized');
  const posts = await getPosts(Number(url.searchParams.get('page') ?? '1'));
  return json(posts);
}

export async function POST({ request, locals }) {
  if (\!locals.user) error(401, 'Unauthorized');
  const body = await request.json();
  return json(await createPost(body), { status: 201 });
}
```

## Content Negotiation Gotcha

GET/POST/HEAD requests to a route with BOTH +page.svelte and +server.ts are treated as page requests if Accept header prioritizes text/html. Browser navigation hits the page; fetch() with JSON headers hits the API.

## Programmatic Action Calls

Use `'x-sveltekit-action': 'true'` header to target +page.server.ts actions instead of +server.ts.
