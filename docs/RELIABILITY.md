# Reliability and API guarantees

What you can and cannot rely on. Reviewed 2026-12-29; gaps are stated as gaps.

## Versioning

- The API version is in the path: this SDK uses `https://api.irnoti.ir/v1/sdk`.
- Within `v1`, changes are additive. Removing or changing existing behaviour is announced **at least 6 months** ahead.
- A route that is going away says so on every answer: `Deprecation` ([RFC 9745](https://www.rfc-editor.org/rfc/rfc9745)), `Sunset` ([RFC 8594](https://www.rfc-editor.org/rfc/rfc8594)) and `Link: <…>; rel="deprecation"` to the replacement. Log these headers if you call the API directly.
- A security or legal fix can come sooner, and is announced as such.
- The SDKs are versioned separately from the API, with [Semantic Versioning](https://semver.org/). See `CHANGELOG.md`.

## Contract tests

- **SDKs:** **this repository has no automated tests**, and there is no contract test between it and the device API.
- **Not covered:** the answers of the device API and push payloads.

## Breaking changes

**Breaking** means a change that can stop a working integration: a removed route or field, a changed type or meaning, a new required input, a stricter rule, or a changed default. New routes, optional inputs, fields, event names and error codes are **not** breaking. To stay safe:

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

This SDK neither receives nor sends webhooks. Server webhooks (retry, signature, replay) are described in the server SDKs, for example [node-sdk](https://github.com/irnoti/node-sdk/blob/main/docs/RELIABILITY.md).

## SLA and response time

- **No SLA and no response-time or uptime commitment is published.**
- Live service status, with the last measured response time, is at [irnoti.com/server-status](https://irnoti.com/server-status) (checked every 5 minutes). It is information, not a guarantee.
