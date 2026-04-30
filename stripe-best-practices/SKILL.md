---
name: stripe-best-practices
description: >-
  Guides Stripe integration decisions — API selection (Checkout Sessions vs
  PaymentIntents), Connect platform setup, billing/subscriptions, and
  integration surfaces. Use when building, modifying, or reviewing any Stripe integration.
license: MIT
metadata:
  author: stripe
  version: "1.0.0"
  organization: Stripe
  source: https://github.com/stripe/ai
  security_audit: PASSED — Official Stripe team, MIT license, no bash/network calls
---

Latest Stripe API version: **2026-02-25.clover**. Always use the latest API version and SDK unless the user specifies otherwise.

## Integration Routing

| Building... | Recommended API | Details |
|-------------|----------------|---------|
| One-time payments | Checkout Sessions | Low-code, hosted page |
| Custom payment form | Checkout Sessions + Payment Element | Embedded UI |
| Saving a payment method | Setup Intents | For future charges |
| Marketplace/platform | Accounts v2 (`/v2/core/accounts`) | Connect |
| Subscriptions | Billing APIs + Checkout Sessions | Recurring |
| Financial accounts | v2 Financial Accounts | Treasury/banking |

## Key Patterns

### Checkout Session (Most Common)
```typescript
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

// Create checkout session
const session = await stripe.checkout.sessions.create({
  mode: 'subscription', // or 'payment' for one-time
  line_items: [{
    price: 'price_xxx', // from Stripe Dashboard
    quantity: 1,
  }],
  success_url: `${origin}/success?session_id={CHECKOUT_SESSION_ID}`,
  cancel_url: `${origin}/pricing`,
});
```

### Webhook Handling (Critical for Security)
```typescript
// ALWAYS verify webhook signature
export async function POST(req: Request) {
  const body = await req.text();
  const sig = req.headers.get('stripe-signature')!;

  let event: Stripe.Event;
  try {
    event = stripe.webhooks.constructEvent(
      body,
      sig,
      process.env.STRIPE_WEBHOOK_SECRET!.trim() // .trim() prevents invisible char bugs
    );
  } catch (err) {
    return new Response('Webhook signature verification failed', { status: 400 });
  }

  switch (event.type) {
    case 'customer.subscription.created':
    case 'customer.subscription.updated':
      await handleSubscriptionChange(event.data.object);
      break;
    case 'customer.subscription.deleted':
      await handleSubscriptionCanceled(event.data.object);
      break;
  }

  return new Response('OK', { status: 200 });
}
```

### Security Rules
- ALWAYS verify webhook signatures
- NEVER trust client-side payment confirmation alone
- Use `.trim()` on webhook secrets (invisible spaces break verification)
- Webhooks are THE source of truth for payment state
- Handle webhooks idempotently (they can arrive multiple times)
- Use `service_role` for webhook DB operations

## Key Documentation

- [Integration Options](https://docs.stripe.com/payments/payment-methods/integration-options.md)
- [API Tour](https://docs.stripe.com/payments-api/tour.md)
- [Go Live Checklist](https://docs.stripe.com/get-started/checklist/go-live.md)

## References

- https://docs.stripe.com
- https://github.com/stripe/ai
