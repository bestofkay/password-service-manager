# Connector Template

Hono + Bun starter with layered architecture and Zod validation.

## Setup

```sh
bun install
bun run dev
```

## API Documentation

See `docs/API.md`.

## Vault (minimal skeleton)

### Env

Create a `.env` (do not commit):

```sh
PORT=3000
DB1_MONGO_URI=mongodb://localhost:27017
DB1_MONGO_DB=vault_db1

DB2_MONGO_URI=mongodb://localhost:27018
DB2_MONGO_DB=vault_db2
MASTER_KEY_B64=<base64-encoded-32-bytes>
DEFAULT_TTL_SECONDS=604800
MAX_PAYLOAD_BYTES=65536
```

Generate a dev master key:

```sh
bun -e "console.log(Buffer.from(crypto.getRandomValues(new Uint8Array(32))).toString('base64'))"
```

### MongoDB TTL / collections

- DB1: collection `vault_part_a`
- DB2: collection `vault_part_b`
- TTL: an index on `expiresAt` with `expireAfterSeconds: 0` (created automatically on startup)

### Endpoints

- `POST /v1/vault/transactions` (`application/json` or `text/plain`)
- `GET /v1/vault/transactions/:transactionId`

## Vault API (requested endpoints)

### POST /store

- Accepts `text/plain` (raw string) OR `application/json` (any JSON)
- Optional auth:
  - `X-API-Key: <API_KEY>` if `API_KEY` is configured
- Returns `201`:
  - `{ "transaction_id": "tx_..." }`

PowerShell example (JSON):

```sh
powershell -NoProfile -Command ^
  "curl -X POST http://localhost:3000/store `
     -H 'Content-Type: application/json' `
     -d '{\"hello\":\"world\"}'"
```

### POST /retrieve

- Accepts JSON: `{ "transaction_id": "tx_..." }`
- Returns `200` with original plaintext (JSON or text)

## Security hardening notes

- **Rate limiting**: baseline per-IP limiter + per-`transaction_id` limiter on `/retrieve` to slow guessing/brute force.
- **Auth**: optional API key middleware (`API_KEY`). Prefer OAuth2/OIDC + scopes in production.
- **No secret logs**: request bodies are never logged; audit logs contain only metadata like `transactionId`.
- **TTL**: MySQL tables include `expires_at` (vault) and should be cleaned via scheduled job or DB event.

## Testing suite

### Unit tests (Bun)

```sh
bun test
```

### Unit/Security/Integration tests (Node + Jest)

Install deps:

```sh
bun install
```

Run all Jest projects:

```sh
bun run test:jest
```

Run unit only:

```sh
bun run test:jest:unit
```

Run security only:

```sh
bun run test:jest:security
```

Run integration (requires MongoDB DB1/DB2 env vars; otherwise auto-skips):

```sh
set DB1_MONGO_URI=...
set DB1_MONGO_DB=...
set DB2_MONGO_URI=...
set DB2_MONGO_DB=...
set MASTER_KEY_B64=...
bun run test:jest:integration
```

### Load test (high throughput)

Start the server with vault enabled, then:

```sh
bun run load
```

Tune:
- `LOAD_URL` (default `http://localhost:3000`)
- `LOAD_CONNECTIONS` (default `50`)
- `LOAD_DURATION` (default `20` seconds)

```sh
curl -X POST http://localhost:3000/retrieve ^
  -H "Content-Type: application/json" ^
  -d "{\"transaction_id\":\"tx_...\"}"
```

Example:

```sh
powershell -NoProfile -Command ^
  "curl -X POST http://localhost:3000/v1/vault/transactions `
     -H 'Content-Type: application/json' `
     -d '{\"hello\":\"world\"}'"
```

## Structure

```
src/
├── index.ts              # App entry, mounts routes
├── routes/               # Route definitions + validation
├── controllers/          # Request/response handling
├── services/             # Business logic
├── schemas/              # Zod schemas
└── middleware/            # Validate, error handler
```

## Endpoint

**POST /extraction** — multipart form

| Field     | Type   | Required | Description                          |
| --------- | ------ | -------- | ------------------------------------ |
| `file`    | File   | Yes      | Text file (.txt, .csv, .json, .html) |
| `pattern` | String | Yes      | Regex pattern to match               |
| `replace` | String | No       | Replacement string for transforms    |

Extracts all regex matches **and** returns the transformed content with replacements applied in a single response.

## Validation

Routes use `validate(target, schema)` from `middleware/validate.ts`, a wrapper around `@hono/zod-validator` that returns clean error responses:

```json
{
  "success": false,
  "errors": [
    { "field": "pattern", "message": "Pattern is required" }
  ]
}
```
