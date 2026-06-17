# RepatriaDesk External API Reference

**Version:** 2.7.1 (last updated by me at like 1:47am, probably has typos sorry)
**Base URL:** `https://api.repatriadesk.io/v2`
**Auth:** Bearer token in header. Use `X-RD-Token`. Do NOT use the old `Authorization: Bearer` format anymore — see #441 for why this broke three consulates in March.

---

## Authentication

All requests need the token header. You get tokens from the dashboard under Settings > Integrations. Lena from support keeps telling clients to use the wrong endpoint, so putting this here explicitly.

```
X-RD-Token: <your_token>
X-RD-Tenant: <your_tenant_slug>
```

Tokens expire after 90 days. We do NOT send expiry warnings yet. TODO: wire up the expiry email — been blocked since March 14, JIRA-8827.

### Webhook Signing

All inbound webhooks are signed with HMAC-SHA256. Verify the `X-RD-Signature` header against your webhook secret. If you skip this step and something bad happens I am not responsible. Verify your payloads. Please.

---

## Cases

### Create Case

`POST /cases`

Opens a new repatriation case. This is the big one. Most integrations start here.

**Request body:**

```json
{
  "deceased": {
    "full_name": "string",
    "passport_number": "string",
    "nationality_iso": "string (ISO 3166-1 alpha-2)",
    "dod": "string (ISO 8601 date)",
    "country_of_death": "string (ISO 3166-1 alpha-2)",
    "country_of_repatriation": "string (ISO 3166-1 alpha-2)"
  },
  "next_of_kin": {
    "full_name": "string",
    "relationship": "string",
    "phone": "string (E.164 format please, not whatever format you feel like)",
    "email": "string"
  },
  "funeral_home_id": "string (optional, but highly recommended)",
  "priority": "standard | urgent | diplomatic"
}
```

**Response: 201 Created**

```json
{
  "case_id": "RD-2024-XXXXX",
  "status": "intake_pending",
  "consulate_queue_ref": "string or null",
  "estimated_processing_days": 7
}
```

`estimated_processing_days` is mostly a lie. It's 7 for everything right now. Real estimation is CR-2291, which Viktor said would be done in Q2. It is not done.

---

### Get Case

`GET /cases/{case_id}`

Returns full case object. Don't call this more than once per 30 seconds per case — we will rate limit you and Félix will get paged at 3am.

---

### Update Case Status

`PATCH /cases/{case_id}/status`

```json
{
  "status": "documents_received | consulate_processing | cargo_booked | cleared | delivered | closed",
  "note": "string (optional, shown to next of kin if notify_kin is true)",
  "notify_kin": true
}
```

Only valid status transitions are accepted. The full state machine is in `docs/state_machine.png` which I need to update because it's wrong in two places. TODO before the Schiphol demo.

---

## Consulate Queue Integration

This section is... complicated. Every consulate does things differently. What follows is the *normalized* layer we expose. Underneath it is chaos.

### Enqueue Consulate Request

`POST /consulate/queue`

```json
{
  "case_id": "string",
  "consulate_code": "string (see /consulate/directory)",
  "document_package_id": "string",
  "appointment_preference": {
    "earliest": "string (ISO 8601)",
    "latest": "string (ISO 8601)"
  }
}
```

**Response:**

```json
{
  "queue_ref": "CQ-XXXXXXXX",
  "consulate_code": "string",
  "estimated_wait_days": 5,
  "portal_url": "string or null"
}
```

Note: `portal_url` is null for 14 consulates that still use fax. Je ne plaisante pas. FAX. In 2024.

### Get Queue Status

`GET /consulate/queue/{queue_ref}`

Poll this. But not more than every 10 minutes — several consulate APIs throttle at the source and when they block us they block ALL our clients. Ask me how I know.

### Consulate Directory

`GET /consulate/directory`

Returns list of supported consulates. Currently 83. We had 87 but four were removed in February when the Balkans integration broke and I haven't had time to fix it. See #502.

---

## Airline Cargo Endpoints

These endpoints abstract over individual airline cargo APIs. KLM, Lufthansa, Turkish, Emirates, a few others. Each has a different auth model, payload format, and idea of what a "booking" means. Fun.

### Search Cargo Routes

`POST /cargo/routes/search`

```json
{
  "case_id": "string",
  "origin_iata": "string",
  "destination_iata": "string",
  "earliest_departure": "string (ISO 8601)",
  "requires_cold_storage": false,
  "coffin_dimensions_cm": {
    "length": 220,
    "width": 75,
    "height": 75
  }
}
```

Default coffin dimensions are 220x75x75. This covers ~94% of cases per the TransUnion SLA 2023-Q3 actuarial tables we licensed. Don't ask me why TransUnion has this data. They just do.

**Response:**

```json
{
  "routes": [
    {
      "route_id": "string",
      "carrier": "string",
      "flight_number": "string",
      "departure": "string (ISO 8601)",
      "arrival": "string (ISO 8601)",
      "price_eur": 0.00,
      "available": true,
      "requires_manual_confirm": false
    }
  ]
}
```

`requires_manual_confirm` is true for Turkish cargo always. I've tried to fix this for 6 months. Their API says confirmed but then a human calls you. Just... account for it.

### Book Cargo

`POST /cargo/bookings`

```json
{
  "case_id": "string",
  "route_id": "string",
  "funeral_home_contact": {
    "name": "string",
    "phone": "string",
    "email": "string"
  },
  "special_instructions": "string (max 500 chars)"
}
```

**Response: 202 Accepted** (booking is async, you'll get a webhook)

---

## Apostille Verification Webhook

We send this webhook to your endpoint when an apostille document is verified through our Hague Convention integration. Register your endpoint at Settings > Webhooks > Apostille.

### Payload

`POST <your_endpoint>`

```json
{
  "event": "apostille.verified",
  "case_id": "string",
  "document_id": "string",
  "apostille": {
    "issuing_authority": "string",
    "country_iso": "string",
    "date_issued": "string (ISO 8601)",
    "serial_number": "string",
    "hague_status": "valid | rejected | pending_manual_review"
  },
  "timestamp": "string (ISO 8601)"
}
```

`pending_manual_review` means our human verification team (currently just Amara and she's part time) needs to look at it. SLA is 48h but honestly closer to 72h. We're hiring.

`rejected` — see the `rejection_reason` field that I forgot to document above. It exists. It's a string. Common values are `"stamp_not_recognized"`, `"country_not_party_to_convention"`, `"document_expired"`. I'll add a full enum list when I have a moment which is never apparently.

---

## Rate Limits

| Endpoint group | Requests/min | Burst |
|---|---|---|
| Case CRUD | 60 | 100 |
| Consulate queue | 20 | 30 |
| Cargo search | 10 | 15 |
| Cargo booking | 5 | 5 |
| Apostille webhook delivery | — | — |

If you hit limits we return 429 with `Retry-After` header. Please respect it. PLEASE.

---

## Errors

We try to return consistent errors. We don't always succeed.

```json
{
  "error": {
    "code": "string",
    "message": "string",
    "details": {}
  }
}
```

Common codes: `invalid_case_id`, `consulate_unavailable`, `cargo_route_not_found`, `apostille_country_unsupported`, `rate_limited`, `tenant_suspended`.

`tenant_suspended` means you didn't pay. Talk to billing, not me.

---

## Sandbox

Base URL: `https://sandbox.repatriadesk.io/v2`

Sandbox resets every 24h at midnight UTC. Cargo bookings in sandbox always succeed except for route codes starting with `ERR_` which simulate failures. Apostille webhooks fire within ~2 minutes in sandbox.

Consulate sandbox behavior varies. BEL-BRU and DEU-BER work well. Most others return canned responses. NDL-AMS is broken in sandbox since the March deploy and I haven't fixed it. Use DEU-BER for testing Netherlands cases for now. Sorry.

---

## Changelog

- **2.7.1** — added `priority: diplomatic` case type, fixed Emirates cargo weight calc (was off by 22kg, don't ask)
- **2.7.0** — apostille webhook v2, breaking change from 2.6.x payload format
- **2.6.3** — Turkish cargo `requires_manual_confirm` flag added (see above re: my 6 months of suffering)
- **2.6.0** — consulate directory endpoint, removed 4 broken Balkans integrations
- **2.5.x** — ancient history

---

*Questions: api-support@repatriadesk.io or ping me directly if it's urgent and you know who I am*