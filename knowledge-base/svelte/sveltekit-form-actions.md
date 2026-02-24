---
id: sveltekit-form-actions
title: SvelteKit Form Actions
type: standard
tags:
- sveltekit
- forms
- progressive-enhancement
---

## Default vs Named Actions

```typescript
// +page.server.ts
export const actions = {
  default: async ({ request }) => { /* single action */ },
  // OR named:
  login: async ({ request }) => { /* ... */ },
  register: async ({ request }) => { /* ... */ },
};
```

```html
<form method="POST" action="?/login">...</form>
```

**Gotcha**: Cannot have a default action alongside named actions. POSTing to a named action without redirect persists the query param (`?/login`) in URL.

## Validation with fail()

```typescript
import { fail, redirect } from '@sveltejs/kit';

export const actions = {
  default: async ({ request }) => {
    const data = await request.formData();
    const email = data.get('email')?.toString();
    if (!email) return fail(400, { email, missing: true });
    if (!isValidEmail(email)) return fail(422, { email, invalid: true });
    await createUser(email);
    redirect(303, '/welcome');
  }
};
```

Returned data (including submitted values) is available as the `form` prop in the page component.

## Progressive Enhancement with use:enhance

Without arguments, use:enhance:
- Updates form and \$page.form props
- Resets form on success
- Calls invalidateAll() on success
- Calls goto on redirects
- Renders nearest +error.svelte on failure

Custom enhancement:
```svelte
<form method="POST" use:enhance={({ formData, cancel }) => {
  // Pre-submission logic
  return async ({ result, update }) => {
    if (result.type === 'success') { /* custom handling */ }
    await update();  // apply default behavior
  };
}}>
```

**Gotcha**: The handle hook runs only once per request, NOT again before load functions that re-run after actions.
