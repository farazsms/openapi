# Faraz SMS OpenAPI Specification

[![OpenAPI](https://img.shields.io/badge/OpenAPI-3.1.0-6BA539?logo=openapiinitiative&logoColor=white)](./openapi.yaml)
[![Validate](https://github.com/farazsms/openapi/actions/workflows/validate.yml/badge.svg)](https://github.com/farazsms/openapi/actions/workflows/validate.yml)
[![Postman](https://img.shields.io/badge/Postman-Collection-FF6C37?logo=postman&logoColor=white)](./postman_collection.json)
[![Docs](https://img.shields.io/badge/Docs-docs.farazsms.com-0A66C2)](https://docs.farazsms.com)

Machine-readable **OpenAPI 3.1** description of the official [Faraz SMS](https://farazsms.com) web service, plus a ready-to-import Postman collection.

- API base URL: `https://api.farazsms.com`
- Authentication: `Api-Key: <YOUR_API_KEY>` request header (the header name is case-sensitive)
- Full reference: <https://docs.farazsms.com>
- Website: <https://farazsms.com>

## Files

| File | Description |
| --- | --- |
| [`openapi.yaml`](./openapi.yaml) | OpenAPI 3.1.0 specification |
| [`postman_collection.json`](./postman_collection.json) | Postman Collection v2.1 (import into Postman, then set the `apiKey` variable) |

## Endpoints

| Method | Path | Description |
| --- | --- | --- |
| POST | `/ws/v1/sms/simple` | Send a simple SMS to numbers or phonebooks |
| POST | `/ws/v1/sms/pattern` | Send a pattern-based SMS (OTP / verification codes) |
| POST | `/ws/v1/sms/keywords` | Send personalized SMS with per-recipient variables |
| POST | `/ws/v1/sms/peer-to-peer` | Send a different text to each group of recipients |
| GET | `/ws/v1/send_request` | List send requests |
| GET | `/ws/v1/send_request/{send_request_id}` | Send request details |
| GET | `/ws/v1/send_request/{send_request_id}/items` | Per-recipient delivery status |
| GET | `/ws/v1/patterns` | List your patterns |
| GET | `/ws/v1/patterns/{code}` | Pattern details |
| GET | `/ws/v1/account/balance` | Account balance |
| GET | `/ws/v1/account/profile` | Account profile |
| GET | `/ws/v1/lines/accessible` | Sender lines available to the account |
| GET | `/ws/v1/inbox` | Inbound SMS |

The specification covers the endpoints above. Other endpoints of the web service are documented at <https://docs.farazsms.com>.

## Quickstart

Check your balance:

```bash
curl -X GET 'https://api.farazsms.com/ws/v1/account/balance' \
  -H 'Api-Key: <YOUR_API_KEY>' \
  -H 'Accept: application/json'
```

Send an OTP with an approved pattern:

```bash
curl -X POST 'https://api.farazsms.com/ws/v1/sms/pattern' \
  -H 'Api-Key: <YOUR_API_KEY>' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{
    "code": "YOUR_PATTERN_CODE",
    "recipient": "09120000000",
    "attributes": { "code": "482915" },
    "line_number": "3000505",
    "number_format": "english"
  }'
```

Send a simple SMS:

```bash
curl -X POST 'https://api.farazsms.com/ws/v1/sms/simple' \
  -H 'Api-Key: <YOUR_API_KEY>' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{
    "text": "Your order has been shipped.",
    "recipients": ["09120000000"],
    "line_number": "3000505",
    "number_format": "english"
  }'
```

Check per-recipient delivery status (`delivered` means the message reached the handset):

```bash
curl -X GET 'https://api.farazsms.com/ws/v1/send_request/6976329/items' \
  -H 'Api-Key: <YOUR_API_KEY>' \
  -H 'Accept: application/json'
```

## Use the specification

- **Postman**: *Import* -> select `postman_collection.json`, then set the collection variable `apiKey`.
- **Swagger UI / Redoc / Stoplight**: load `openapi.yaml`.
- **Code generation**: point OpenAPI Generator at `openapi.yaml`.

```bash
npx @redocly/cli lint openapi.yaml
```

## Validation

`openapi.yaml` is validated with [`openapi-spec-validator`](https://github.com/python-openapi/openapi-spec-validator) on every push (see `.github/workflows/validate.yml`).

## License

MIT
