---
name: payments-and-webhooks
description: Rules for HitPay and Stripe code in our repos. Load when touching checkout, payment intents or payment requests, refunds, payment webhooks, or any money math (amounts, totals, splits, currency formatting).
---

# Payments and webhooks

A payment bug charges a real customer twice or ships an unpaid order. Each rule below is cheap to follow and expensive to miss.

## 1. Verify the signature on the raw body, before parsing

Verify the bytes the provider signed. Parsing and re-serializing JSON changes them, so read the raw text first. In a Next.js route handler that is `await req.text()`; in the pages router, turn `bodyParser` off for the route. On a mismatch return 400 and log the event type only, never the secret, the signature or the body.

- **Stripe:** `stripe.webhooks.constructEvent(raw, req.headers.get('stripe-signature'), secret)`. It also checks the timestamp against a 300 s tolerance; do not widen it.
- **HitPay:** HMAC-SHA256 of the raw payload with the account salt, hex, compared with the `Hitpay-Signature` header. Legacy form webhooks carry an `hmac` field instead: HMAC-SHA256 over every other field, sorted by key, joined as `key + value`.

```ts
const raw = await req.text()
const want = createHmac('sha256', process.env.HITPAY_SALT!).update(raw).digest('hex')
const got = Buffer.from(req.headers.get('hitpay-signature') ?? '')
const wanted = Buffer.from(want)
if (got.length !== wanted.length || !timingSafeEqual(got, wanted)) return new Response('bad signature', { status: 400 })
const event = JSON.parse(raw)
```

Compare with `crypto.timingSafeEqual`, never `===`, and compare the byte lengths of the two Buffers first, because it throws when they differ (a string's `.length` counts UTF-16 units, so a multi-byte header would slip past and turn a 400 into a 500).

## 2. An idempotency key on every mutating provider call

A retry, a double click or a redeploy mid-request must not charge or refund twice.

- **Stripe:** pass `{ idempotencyKey }` on every create, confirm, capture and refund, derived from our own stable id and the action, for example `` `${order.id}:refund:${refund.id}` ``. Never a random value per attempt.
- **HitPay:** it takes no idempotency header. Send our order id as `reference_number`, store the returned payment request id on our row, and before creating a payment request check the row (or HitPay) for an existing one and reuse it. Record a refund row with a unique key before calling the refund endpoint.

## 3. Handle each webhook once, and in any order

Providers retry and do not keep order. Record each event id under a unique constraint in the same transaction as its effect, so a failure rolls both back and the provider's retry runs it again. A duplicate returns 2xx at once.

```sql
insert into webhook_events (provider, event_id) values ($1, $2) on conflict do nothing returning event_id;
```

No row back means seen: commit and return 200. Stripe's key is `event.id`; HitPay's is the payment id plus its status (legacy) or the object id plus `Hitpay-Event-Type`.

Derive state from the provider's object in the event (or fetch it), never from arrival order. Give statuses a rank and move only forward: `update orders set status = $2 where id = $1 and status_rank(status) < status_rank($2)`. A late `pending` after `succeeded` is then a no-op.

## 4. Money is integer minor units, end to end

Store, compute and compare cents as integers. Convert only at the boundary, once: HitPay sends and takes decimal strings (`"12.50"`), so parse them to cents on the way in and format from cents on the way out. Stripe amounts are already minor units; zero-decimal currencies such as JPY have no cents. No float arithmetic on money, and no `toFixed` on a computed value. When splitting, give the remainder out explicitly:

```ts
export const split = (total: number, parts: number) => {
  if (!Number.isSafeInteger(total) || total < 0 || !Number.isSafeInteger(parts) || parts < 1) throw new RangeError('split: total must be a non-negative integer and parts a positive integer')
  return Array.from({ length: parts }, (_, i) => Math.floor(total / parts) + (i < total % parts ? 1 : 0))
}
```

Property-test every money function with fast-check: splits sum back to the total, parse and format round-trip, nothing goes negative.

```ts
fc.assert(fc.property(fc.integer({ min: 0, max: 1e9 }), fc.integer({ min: 1, max: 50 }), (total, parts) => {
  const shares = split(total, parts)
  return shares.reduce((a, b) => a + b, 0) === total && shares.every((s) => s >= 0)
}))
```

## 5. No transaction or row lock open across a provider call

A provider call can take seconds or time out; a transaction held across it holds its locks and a pooled connection the whole time. Write the intent row (`status = 'creating'`, our idempotency key) and commit; call the provider; record the result in a new transaction. If the process dies in between, the webhook or a reconciliation job finishes the row from the provider's state.

## 6. Test keys only in lanes

A lane uses Stripe test keys (`sk_test_`, the `whsec_` from `stripe listen`) and the HitPay sandbox (`api.sandbox.hit-pay.com`). Never a live key, the live API host or a live webhook endpoint. Code that loads a key should refuse `sk_live_` outside production.
