---
id: sveltekit-data-loading-patterns
title: SvelteKit Data Loading Patterns
type: standard
tags:
- sveltekit
- data-loading
- performance
---

## Universal vs Server Load

**Server load** (`+page.server.ts`): runs exclusively server-side. Use for database access, private env vars, cookies/locals.

**Universal load** (`+page.ts`): runs on both server (SSR) and browser. Use for public external APIs (browser calls directly) and returning non-serializable data (component constructors, class instances).

When both exist, server load runs first. Universal load receives server data via its `data` parameter.

## Parallel Execution — Avoid Waterfalls

```typescript
// BAD — creates waterfall
export async function load({ parent, fetch }) {
  const { user } = await parent();  // blocks everything below
  const posts = await fetch("/api/posts?user=${user.id}");
  return { posts: await posts.json() };
}

// GOOD — parallel execution
export async function load({ parent, fetch }) {
  const postsPromise = fetch('/api/posts');
  const { user } = await parent();  // runs in parallel
  return { posts: await (await postsPromise).json(), user };
}
```

## Dependency Tracking and Invalidation

Load functions automatically track accessed params, url.pathname, url.search. Custom dependencies:

```typescript
export async function load({ depends, fetch }) {
  depends('app:posts');
  const posts = await fetch('/api/posts');
  return { posts: await posts.json() };
}
// Trigger re-run: invalidate('app:posts');
```

**Gotcha**: Dependency tracking stops once load returns. Accessing params inside a streamed (unawaited) promise will NOT trigger re-runs.

## Layout Load Caching

Layout loads do NOT re-run between sibling route navigations — only when tracked dependencies change. Do not rely on layout loads alone for auth guards.

## Streaming

Return unawaited promises for progressive loading:
```typescript
export const load = async () => ({
  post: await loadPost(slug),      // blocks render
  comments: loadComments(slug),    // streamed
});
```

**Gotchas**: Attach `.catch(() => {})` to non-fetch promises to prevent unhandled rejections. Once streaming begins, cannot call setHeaders() or throw redirects. Not all platforms support streaming (Lambda doesn't).

**Conditional streaming for SEO**:
```typescript
export async function load({ isDataRequest }) {
  const data = getSlowData();
  return { data: isDataRequest ? data : await data };
}
```
