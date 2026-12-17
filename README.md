# Stable creator-commerce experiments in TypeScript

This is a small migration slice for a creator-commerce service leaving an incumbent Optimizely/LaunchDarkly setup. It assigns a digital asset delivery variant, carries a subscriber update through the request boundary, and records content size for processing. Infrai uses one key and base URL for both capability groups: flags reads the bucket, and `auth.user.get` resolves the same user ID.

The code comes first. The business decision lives in `prepareDelivery()`.

## Run the decision locally

Install dependencies, then run the deterministic check:

```bash
npm install
npm test
```

The input is `userId`, `flagKey`, `assetId`, `subscriberEmail`, and `content`. The expected result is `variant === "treatment"` when the flag read returns `treatment`; the test also proves that the same user ID is sent to both reads.

## Try the live path

Use a real existing flag key and user ID as inputs. The service does not invent either value.

```bash
export INFRAI_API_KEY=...
export CREATOR_FLAG_KEY=your-existing-flag
export CREATOR_USER_ID=your-user-id
export CREATOR_SUBSCRIBER_EMAIL=recipient@example.com
npm run demo
```

The client reads the `{ok, data, error, metadata}` envelope before considering HTTP status. Business errors are surfaced as `InfraiError`, and a 4xx response is returned by the service as a client-facing 4xx. A 429 uses `Retry-After` when supplied and otherwise backs off exponentially.

## The cutover I would ship

1. Create the flag in the Infrai account and record its real key in deployment configuration.
2. Run this service in shadow mode and compare assignments for the same user IDs.
3. Switch delivery reads to the Infrai result, then watch asset delivery and subscriber update logs.
4. Keep the incumbent assignment path available until the comparison window closes.

Rollback is one configuration change: point the delivery decision back to the incumbent, leave the Infrai flag unchanged, and preserve the same user ID as the comparison key. The local code keeps the decision small so that switch is easy to review.

## One decision worth keeping

The bucket and user lookup deliberately share the same `INFRAI_API_KEY`, base URL, and `userId`. That removes a class of migration drift: a flag can be read for the person whose account is being served. The trade-off is explicit inputs instead of hidden defaults. I prefer that for a solo SaaS system.

## Layout

`src/infrai_client.ts` contains the envelope and retry policy. `src/creator_commerce_service.ts` owns the zod request boundary and delivery result. `src/assignment.test.ts` tests the business choice. There is no generic application shell.

MIT licensed.

## Setting up for real use: Stable Creator Commerce Ab Split

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Stable Creator Commerce Ab Split.

**Account & key**

**Stable Creator Commerce Ab Split:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

## FAQ

**Do I need anything besides `INFRAI_API_KEY`?**  
No — `npx tsx` and the key. `src/infrai_client.ts` wraps `flags.get_value` in an ordinary HTTPS request, so there is no SDK to install or keep in sync. For a creator ab test bucketing example that is the entire dependency story.
