---
name: nuxt-best-practices
description: Load when writing or reviewing Nuxt pages, composables, useFetch or useAsyncData calls, Nitro server/api routes, Vue components, or Nuxt UI components. Rules for Nuxt 3/4, Vue 3 and Nuxt UI v4.
---

# Nuxt best practices

Nuxt runs setup code on the server and again in the browser, so one data-fetching slip doubles every request or ships a secret to the client, and Nuxt UI v4 renamed most of the props that older examples teach.

## 1. Fetch once, in parallel, on the right side

Start independent requests together. Wrap related `$fetch` calls in one `useAsyncData` with `Promise.all`, or start each `useFetch` without `await` and render from its `status`; on the server Nuxt waits for every request either way. Await one call after another only when the second needs the first's result.

```ts
const { data } = await useAsyncData(`order:${id}`, (_nuxtApp, { signal }) => Promise.all([
  $fetch(`/api/orders/${id}`, { signal }),
  $fetch(`/api/orders/${id}/lines`, { signal }),
]))
```

- **Keys:** give every `useAsyncData` an explicit key naming the data and its inputs (`` `order:${id}` ``), or a getter key (`` () => `order:${id.value}` ``) when the input is reactive. Calls that share a key share `data`, so they must also share the handler, `transform`, `pick`, `default` and `getCachedData`.
- **Payload, not double fetch:** load a page's initial data with `useFetch` or `useAsyncData`; they forward the server result to the client in the payload. A bare `$fetch` in setup runs on the server and again on hydration. Use `$fetch` in event handlers (submit, click) and inside `useAsyncData` handlers.
- **Options:** `lazy: true` (or `useLazyFetch`) for data that need not block navigation; `server: false` for browser-only data; `dedupe: 'defer'` to reuse a pending request instead of the default `'cancel'`, which aborts it. `getCachedData(key, nuxtApp, ctx)` reuses cached data on client navigation: return `undefined` to fetch, and let `ctx.cause === 'refresh:manual'` through so a refresh button still reaches the network.
- **Nuxt 4 `data` is a shallow ref** (`deep: false` by default; Nuxt 3 defaults to deep). Assign a new value to `data.value` or call `refresh()`; a nested mutation does not re-render.
- **Secrets stay on the server.** Keys, service-role clients and database queries live in `server/` handlers that read private `useRuntimeConfig()` keys. `runtimeConfig.public` and every client composable ship to the browser, so they hold only values safe to publish.

## 2. Nitro routes validate at the boundary and fail with clean statuses

Parse every input with Zod through h3 inside `defineEventHandler`. Pass a function that throws, so a bad input becomes a 400 `Validation Error`:

```ts
const body = await readValidatedBody(event, (b) => CreateOrder.parse(b))
const query = await getValidatedQuery(event, (q) => ListOrders.parse(q))
```

Use `parse`, never `safeParse`, here: h3 treats any return other than `false` as the valid value, so a `safeParse` result object reaches the handler as if it were the body. `getValidatedRouterParams` works the same way for path params.

- **Errors:** throw `createError({ statusCode, statusMessage })` with the status that names the fault: 400 invalid input, 401 no session, 403 wrong role, 404 not found, 409 state conflict, 502 upstream failed. Keep `statusMessage` short and generic and log the detail server-side; a stack, a SQL error or a key never goes into the response.
- **Strict on writes, tolerant on reads.** Write schemas reject anything unexpected. Read parsers accept every historical row: negative voucher or discount lines, refunds, voids, legacy shapes. An unknown future value of an extensible enum (`kind`, `status`, `source`) is handled for that one item, never by failing the whole list:

```ts
const Kind = z.union([z.enum(['sale', 'refund', 'void']), z.string()]) // unknown kind: keep the row, render it generically
```

- **One query per list.** Fetch related rows for a list in one query (`.in('id', ids)`) or one RPC, never one call per row inside a loop. When per-item upstream calls are unavoidable, run them with bounded concurrency.
- **No caching on health, auth or money routes.** They send `Cache-Control: no-store`, through `setResponseHeader(event, 'cache-control', 'no-store')` or a `routeRules` `headers` entry, and stay out of `defineCachedEventHandler` / `cachedEventHandler` and `swr`, `isr` or `cache` route rules. Cache only public data that is the same for every user.

## 3. Vue reactivity and cleanup

- **Derive with `computed`.** A `watch` that only writes another ref is a computed that lags a tick; a chain of them can loop. Keep `watch` for side effects such as fetching, storage and DOM work.
- **A watcher writes to its own source only behind a guard**: compare first and write only when the value actually changes, or the watcher retriggers itself.
- **Large lists live in `shallowRef`.** Update by assigning a new array (`rows.value = [...rows.value, row]`), or mutate in place and call `triggerRef(rows)`.
- **Props are read-only.** Use `defineModel()` (Vue 3.4+) for a two-way prop, or emit `update:x` and let the parent write.
- **Start browser-only side effects in `onMounted`** (intervals, window listeners, Supabase realtime channels): setup also runs on the server, where unmount hooks never fire, so a timer started there leaks. Release each one in `onUnmounted`, or `onScopeDispose` inside a composable: `clearInterval`, `removeEventListener`, `supabase.removeChannel(channel)`.

## 4. Nuxt UI v4

Older examples and model memory use the v2 API. v4 shapes:

- **`UTable`** takes `:data` and `:columns`, where columns are TanStack Table v8 column definitions typed `TableColumn<Row>[]`: `accessorKey`, `header`, and a `cell` function that returns a string or an `h()` node. A template override uses the `#<column>-cell` slot. (`rows` and `{ key, label }` columns are v2.)

```ts
import type { TableColumn } from '@nuxt/ui'
const UBadge = resolveComponent('UBadge')
const columns: TableColumn<Order>[] = [
  { accessorKey: 'id', header: 'Order', cell: ({ row }) => `#${row.getValue('id')}` },
  { accessorKey: 'status', header: 'Status', cell: ({ row }) => h(UBadge, { variant: 'subtle', color: 'neutral' }, () => row.getValue('status')) },
]
```

- **`UModal`, `USlideover` and `UDrawer`** open with `v-model:open`. The default slot is the trigger; fill `#body` and `#footer` (the header comes from the `title` and `description` props), or `#content` to replace the whole panel.
- **`USelect`, `USelectMenu` and `URadioGroup`** take `items` (v2 called it `options`), objects with `label` and `value`. `USelect` and `URadioGroup` bind `value` by default; `USelectMenu` binds the whole object unless you set `value-key="value"`.
- **`UForm`** takes `:schema` (Zod) and `:state`, and each `UFormField` shows the error for the schema path in its `name`:

```vue
<script setup lang="ts">
import * as z from 'zod'
import type { FormSubmitEvent } from '@nuxt/ui'
const schema = z.object({ name: z.string().min(1) })
type Schema = z.output<typeof schema>
const state = reactive<Partial<Schema>>({})
async function onSubmit(event: FormSubmitEvent<Schema>) {
  await $fetch('/api/orders', { method: 'POST', body: event.data })
}
</script>

<template>
  <UForm :schema="schema" :state="state" @submit="onSubmit">
    <UFormField label="Name" name="name"><UInput v-model="state.name" /></UFormField>
  </UForm>
</template>
```

- **Style with semantic tokens** so light and dark mode both hold: `text-muted`, `text-dimmed`, `text-highlighted`, `text-primary`, `bg-muted`, `bg-elevated`, `border-default`, and `color="neutral"` (or `primary`, `success`, `error`) on components. Hex values and `gray-*` palette classes stay out of components.
