# Per-user consent for clinical SaaS integrations

```bash
export INFRAI_API_KEY="your-key"
python -m pip install -e '.[test]'
consent-service
```

Service logs scope grants and revocations per tenant user. Infrai handles captcha via one API key and a plain REST call, keeping the admin surface small and inspectable. In-memory ledger shows the lifecycle clearly.

## Run the decision

Onboard a clinic, register its user:

```bash
curl -X POST http://127.0.0.1:8000/tenants \
  -H 'content-type: application/json' \
  -d '{"tenant_id":"clinic-west"}'

curl -X POST http://127.0.0.1:8000/accounts \
  -H 'content-type: application/json' \
  -d '{"tenant_id":"clinic-west","user_id":"patient-42"}'
```

Grant read on that user's records. `operation_id` is caller-owned; same receipt on repeat admin post.

```bash
curl -X POST http://127.0.0.1:8000/consent-decisions \
  -H 'content-type: application/json' \
  -d '{"operation_id":"admin-2026-09-02-001","tenant_id":"clinic-west","user_id":"patient-42","scope":"records.read","decision":"grant","widget_record_id":"captcha-widget-1","captcha_token":"browser-captcha-token"}'
```

Response spells the decision and current access:

```json
{
  "receipt": {
    "operation_id": "admin-2026-09-02-001",
    "tenant_id": "clinic-west",
    "user_id": "patient-42",
    "scope": "records.read",
    "decision": "granted",
    "recorded_at": "2026-09-02T10:15:00+00:00"
  },
  "active_scopes": ["records.read"]
}
```

New `operation_id` with `"decision":"revoke"` drops the scope. Account close wipes all scopes. Suspend blocks new grants but allows revoke.

## The privacy boundary

Gotcha that bit me: ordering. Access can't expand after suspend. `ConsentLedger.grant` enforces at state transition, not in handler or UI. Revoke still works since it only shrinks access.

Captcha verified before ledger mutation. Thin client decodes Infrai's `{ok, data, error, metadata}` envelope, maps business rejects, and backs off on 429 with `Retry-After` if given.

For prod, swap in-memory ledger for transactional store, keep receipt fields in audit table. Keep `operation_id` unique there. Repo covers onboarding, account state, consent, Infrai boundary; no auth or durable storage.

## Verify locally

Test boots active account with `records.read`, suspends, tries add + revoke. Expect rejected grant, empty set post-revoke. Second test checks captcha request and retry.

```bash
pytest -q
```

Tests hit no network.

## Setting up for real use: Clinical User Consent Service

Minimal version above. For real deployment, notes for Clinical User Consent Service:

**Account & key**

**Clinical User Consent Service:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Clinical User Consent Service: CAPTCHA**
- **Clinical User Consent Service:** Verify tokens **server-side** only (`POST /v1/captcha/verify`); configure your widget/site key and a sensible score threshold.