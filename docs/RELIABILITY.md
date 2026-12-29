# Reliability and API guarantees

What you can and cannot rely on. Reviewed 2026-12-29; gaps are stated as gaps.

## Versioning

- The API has one version, `v1`: this SDK uses `https://api.irnoti.ir/v1/sdk`.
- There is **no published deprecation or sunset policy** yet: no minimum notice period, and no `Deprecation`, `Sunset` or version response headers.
- The SDKs are versioned separately from the API, with [Semantic Versioning](https://semver.org/). See `CHANGELOG.md`.

## Contract tests

- **SDKs:** **this repository has no automated tests**, and there is no contract test between it and the device API.
- **Not covered:** request and response **schemas** are not contract-tested.

## Breaking changes

There is no formal, published breaking-change process yet. To protect your integration:

- Depend on a version tag of this SDK, not on `main`.
- Read `CHANGELOG.md` before upgrading.
- Ignore fields you do not know in responses and push payloads, and handle unknown values (statuses, error codes, event names) without failing.
- Try upgrades with a test app before releasing.

## Retry policy

**This SDK (iOS):**

- Delivery and click reports are stored on the device and sent later if the call fails with a network error, `5xx` or `429`. Other `4xx` answers drop the report. The queue keeps the last 200.
- A failed device registration or token update is tried again later, typically on the next app start.
- Other calls (identify, topics, tags, events) are **best effort**: a failed call is not queued. Call it again if it matters.

The policy is **not identical** across irnoti clients: the server SDKs and the WordPress plugin follow their own rules.

## Rate limits

| Endpoint (under `/v1/sdk`) | Counted per | Value |
|---|---|---|
| Default | client IP, per endpoint | 120 requests/min |
| Device registration | client IP | 30 requests/min |

Limits are counted by public IP, so users behind one network share them. A `429` has the code `rate_limited` and a `Retry-After` header. Your plan may also limit the number of devices.

## Webhooks

This SDK neither receives nor sends webhooks. Server webhooks (retry, signature, no replay) are described in the server SDKs, for example [node-sdk](https://github.com/irnoti/node-sdk/blob/main/docs/RELIABILITY.md).

## SLA and response time

- **No SLA and no response-time or uptime commitment is published.**
- Live service status, with the last measured response time, is at [irnoti.com/server-status](https://irnoti.com/server-status) (checked every 5 minutes). It is information, not a guarantee.
