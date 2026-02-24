---
id: sveltekit-authentication-patterns
title: SvelteKit Authentication Patterns
type: standard
tags:
- sveltekit
- auth
- security
---

## The Standard Pattern: hooks.server.ts

```typescript
import { redirect } from '@sveltejs/kit';
import type { Handle } from '@sveltejs/kit';

export const handle: Handle = async ({ event, resolve }) => {
  const sessionToken = event.cookies.get('session');
  if (sessionToken) {
    event.locals.user = await validateSession(sessionToken);
  }
  if (event.url.pathname.startsWith('/admin') && \!event.locals.user) {
    redirect(303, '/login');
  }
  return resolve(event);
};
```

## Per-Route Protection (Recommended)

The docs recommend protecting each route individually rather than blanket hook guards:
```typescript
// +page.server.ts
export async function load({ locals }) {
  if (\!locals.user) redirect(303, '/login');
  return { user: locals.user };
}
```

## Multiple Hooks with sequence()

```typescript
import { sequence } from '@sveltejs/kit/hooks';
const auth: Handle = async ({ event, resolve }) => { /* ... */ };
const logging: Handle = async ({ event, resolve }) => { /* ... */ };
export const handle = sequence(auth, logging);
```

## Session vs JWT Trade-offs

| Aspect | Sessions | JWT |
|--------|----------|-----|
| Storage | Database | Cookie/header |
| Revocation | Immediate | Cannot until expiry |
| Latency | DB query per request | No DB needed |
| Best for | Apps needing instant revocation | Distributed systems |

## Key Gotcha

Static assets bypass the handle hook entirely — do not rely on it for asset-level auth.
