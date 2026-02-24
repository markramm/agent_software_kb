---
id: sveltekit-performance-and-rendering
title: SvelteKit Performance and Rendering
type: standard
tags:
- sveltekit
- performance
- prerendering
- ssr
---

## Prerendering Strategies

```typescript
export const prerender = true;    // fully static
export const prerender = false;   // always dynamic
export const prerender = 'auto';  // prerender AND keep in SSR manifest
```

For dynamic prerendered routes:
```typescript
export function entries() {
  return [{ slug: 'hello-world' }, { slug: 'about-sveltekit' }];
}
export const prerender = true;
```

**Gotchas**: Pages with form actions cannot be prerendered. Accessing url.searchParams during prerendering throws. Two endpoints cannot produce the same output path.

## Strategic Rendering Mix

```
src/routes/
  (marketing)/     -> prerender = true  (static pages)
  (app)/           -> ssr = true        (dynamic with SSR)
  (admin)/         -> ssr = false       (SPA admin panel)
```

## Disabling CSR

```typescript
export const csr = false;  // Zero JavaScript shipped to browser
```

No hydration, no scripts, full-page navigation only. Ideal for documentation and blog posts.

## ISR-like Patterns

SvelteKit lacks built-in ISR. Workarounds:
- `prerender = 'auto'` for both static and dynamic versions
- Vercel adapter supports ISR natively
- Cache headers: `setHeaders({ 'cache-control': 'max-age=60' })`

## Layout Patterns

**Groups** — different layouts without affecting URLs:
```
(auth)/login/  -> /login (uses auth layout, no nav)
(app)/dashboard/  -> /dashboard (uses app layout with sidebar)
```

**Layout resets** — break out of nested layouts:
```
+page@.svelte       -> resets to root layout only
+page@(app).svelte  -> resets to (app) group layout
```

## Environment Variables

| Module | Build/Runtime | Client | Use Case |
|---|---|---|---|
| \$env/static/private | Build | No | API keys — enables dead code elimination |
| \$env/static/public | Build | Yes | Public feature flags |
| \$env/dynamic/private | Runtime | No | Per-deployment secrets |
| \$env/dynamic/public | Runtime | Yes | Runtime config without rebuilds |

Prefer static for build-time values (tree shaking). Use dynamic when same build deploys to multiple environments.

Server-only protection: name files with `.server` suffix or place in `\$lib/server/`.
