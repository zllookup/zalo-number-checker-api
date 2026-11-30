# Zalo registration check API | ZL Lookup

Check if one or more phone numbers are registered on Zalo. This is the official ZL Lookup example repository for synchronous single and multi checks (up to 100 numbers per request) and asynchronous bulk file tasks, with runnable clients in seven languages.

- **API documentation:** https://zllookup.com/api-docs
- **API base URL:** `https://api.zllookup.com`
- **Authentication:** `X-API-Key` header
- **Get an API key:** https://zllookup.com/register?utm_source=github&utm_medium=referral&utm_campaign=zllookup_zalo-number-checker-api
- **Pricing:** https://zllookup.com/pricing

## Products in this repository

| Product | Code | How it runs | Input | Product page |
|---|---|---|---|---|
| Zalo registration check | `zalo` | Synchronous (single or multi) | phone number (E.164) | https://zllookup.com/products/zalo |
| Zalo bulk registration check | `zalo_batch` | Bulk file task | phone number (E.164) | https://zllookup.com/products/zalo_batch |

## Zalo registration check (`zalo`)

Check if one or more phone numbers are registered on Zalo.

### Single check — `POST /api/v1/check`

```bash
curl -X POST "https://api.zllookup.com/api/v1/check" \
  -H "X-API-Key: sk_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{ "service_type": "zalo", "identifier": "+84912345678" }'
```

**Registered**

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "service_type": "zalo",
    "identifier": "+84912345678",
    "registered": true
  }
}
```

**Not registered**

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "service_type": "zalo",
    "identifier": "+84912345679",
    "registered": false
  }
}
```

| Field | Type | Description |
|---|---|---|
| `service_type` | string | Product code `zalo`. |
| `identifier` | string | The phone number as submitted. |
| `registered` | boolean | `true` indicates the number is registered, `false` indicates it is not. |

### Multi check — `POST /api/v1/batch-check`

Send 1–100 numbers with one `service_type`. Results keep the input order and each item is billed on its own.

```bash
curl -X POST "https://api.zllookup.com/api/v1/batch-check" \
  -H "X-API-Key: sk_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{ "service_type": "zalo", "identifiers": ["+84912345678", "+84912345679", "12345"] }'
```

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "service_type": "zalo",
    "total": 3,
    "succeeded": 2,
    "failed": 1,
    "results": [
      {
        "identifier": "+84912345678",
        "exists": true,
        "registered": true
      },
      {
        "identifier": "+84912345679",
        "exists": true,
        "registered": false
      },
      {
        "identifier": "12345",
        "exists": false
      }
    ]
  }
}
```

| Field | Type | Description |
|---|---|---|
| `identifier` | string | Valid numbers are normalized to E.164. Invalid numbers retain the submitted value and return exists: false. |
| `exists` | boolean | Whether the number is determined. `false` means format error or detection not concluded, at which point there is no `registered` field. |
| `registered` | boolean | Zalo registration status. Only returned when `exists` is `true`. |
| `service_type` | string | Product code `zalo`. |

`exists: false` means the item has no result (invalid format, undetermined or failed). Never read it as a negative answer.

## Zalo bulk registration check (`zalo_batch`)

Output the Zalo registration status for each number.

| Code | Entries per task | Minimum billable |
|---|---|---|
| `zalo_batch` | 1–500,000 | 500 |

When a task has billable results, at least the minimum billable count is charged (0 = only the billable results). A task with no billable results is refunded in full.

### Submit a task — `POST /api/v1/bulk-tasks`

```bash
curl -X POST "https://api.zllookup.com/api/v1/bulk-tasks" \
  -H "X-API-Key: sk_your_api_key" \
  -F service_type=zalo_batch \
  -F country=US \
  -F file=@numbers.txt
```

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "id": "3f9c2a7d8e4b4c1a9f0e6b2d5c8a7e13",
    "product": "zalo_batch",
    "status": "processing",
    "country": "US",
    "submitted_lines": 509,
    "total": 509,
    "invalid_cnt": 0,
    "no_code_cnt": 0,
    "other_country_cnt": 0,
    "duplicate_cnt": 0,
    "preparing": true,
    "created_at": "2026-09-08T09:30:00Z"
  }
}
```

`country` is required and must come **before** `file` in the multipart body. Every number must carry its country code and belong to that country; other rows are left out and not charged.

### Check the task — `GET /api/v1/bulk-tasks/{id}`

```bash
curl "https://api.zllookup.com/api/v1/bulk-tasks/TASK_ID" \
  -H "X-API-Key: sk_your_api_key"
```

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "id": "3f9c2a7d8e4b4c1a9f0e6b2d5c8a7e13",
    "product": "zalo_batch",
    "status": "success",
    "country": "US",
    "submitted_lines": 509,
    "total": 500,
    "invalid_cnt": 3,
    "no_code_cnt": 0,
    "other_country_cnt": 0,
    "duplicate_cnt": 6,
    "preparing": false,
    "success_cnt": 495,
    "failure_cnt": 5,
    "result_url": "https://…/result.csv",
    "created_at": "2026-09-08T09:30:00Z"
  }
}
```

`status` is `processing`, `success` or `failed`. Poll no more often than every 30 seconds; when it is `success`, download `result_url`.

**Result columns**

| Column | Example | Description |
|---|---|---|
| `identifier` | 12025550123 | Detect numbers, including country code. |
| `registered` | true | Zalo Registration Status. |

## Limits, timeouts and errors

- **5 requests in flight per user.** Single and multi checks share this limit; a multi request counts as one request. Only one multi check per account runs at a time.
- **Timeouts:** 60 seconds for a single check, 300 seconds for a multi check. A timed-out multi check fails as a whole and is refunded in full.
- Undetermined results return HTTP `422` with code `42200` and are not charged.
- **Bulk files:** `.txt` or `.csv`, one identifier per line, up to 20 MB. An optional `Idempotency-Key` header (up to 128 characters) returns the original task when a submit is replayed.
- Unused reserved balance is refunded when a task settles.
- `GET /api/v1/balance` returns the balance in USD micros (`data.balance_micros`, 1,000,000 = USD 1).

| Code | Meaning |
|---|---|
| `40000` | Unsupported service type or conflicting request fields |
| `40001` | Invalid JSON body |
| `40002` | Invalid number |
| `40100` | Missing or invalid API key |
| `40200` | Insufficient balance |
| `42200` | The number could not be determined at this time; no data, not charged |
| `42900` | A usage quota is exhausted, or there are too many unfinished orders |
| `42901` | All five in-flight slots are busy, or a multi check is already running; not charged, honor `Retry-After` |
| `50303` | At capacity right now; not charged, retry after `Retry-After` seconds |
| `50400` | Did not finish within its timeout; not charged |
| `50300` | Validation service maintenance |

Do not blindly repeat a request after an uncertain client-side timeout; check your balance or task first.

## Runnable examples in seven languages

Every client reads the key from `ZLLOOKUP_API_KEY` and supports `MODE` = `single`, `batch`, `bulk`.

| Language | Folder | Run |
|---|---|---|
| Python | [`examples/python`](examples/python) | `python3 client.py` |
| Node.js | [`examples/nodejs`](examples/nodejs) | `node client.js` |
| Go | [`examples/go`](examples/go) | `go run .` |
| Java | [`examples/java`](examples/java) | `java Client.java` |
| C# | [`examples/csharp`](examples/csharp) | `dotnet run` |
| PHP | [`examples/php`](examples/php) | `php client.php` |
| Shell / curl | [`examples/shell`](examples/shell) | `./client.sh` |

`examples/numbers.txt` contains reserved example identifiers that only show the file format. Use your own authorized list.

## Frequently asked questions

### Does `exists: false` mean the account does not exist?

No. In a multi check it means that item produced no result. Only a determined answer such as `registered: false` is a negative.

### What does the minimum billable count mean?

If a task has billable results, at least the product's minimum is charged. A task with no billable results is refunded in full.

### Where is the price?

See the [ZL Lookup pricing page](https://zllookup.com/pricing). This repository does not hard-code prices.

## Official resources and responsible use

- Documentation: https://zllookup.com/api-docs
- Registration: https://zllookup.com/register?utm_source=github&utm_medium=referral&utm_campaign=zllookup_zalo-number-checker-api
- Pricing: https://zllookup.com/pricing
- OpenAPI contract: [`openapi.yaml`](openapi.yaml) · Machine-readable facts: [`product.json`](product.json) · [`llms.txt`](llms.txt)
- License: [MIT](LICENSE) for the sample code

Process only identifiers you are authorized to check and follow applicable privacy laws and platform terms. Zalo and related marks belong to their owners; no affiliation or endorsement is implied.

---

*Last reviewed: 2026-11-30 · Maintained by ZL Lookup.*
