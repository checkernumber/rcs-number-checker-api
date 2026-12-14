# RCS Number Checker API — official examples | CheckNumber

CheckNumber processes RCS checks in bulk. The `rcs` export contains two columns in order, `number` and `activated`. For operating system data, see the separate [RCS System Checker](https://docs.checknumber.ai/rcs-system-checker) product.

- Product page: https://checknumber.ai/products/rcs
- API base URL: `https://api.checknumber.ai`
- Authentication: `X-API-Key`
- API key environment variable: `CHECKNUMBER_API_KEY`
- License: MIT

## Processing model

This is a file-based asynchronous API. Submit an authorized text file, poll the task until `exported`, then download the result URL. It is not a realtime single-identifier endpoint.

```bash
curl -X POST "https://api.checknumber.ai/v1/tasks" -H "X-API-Key: ${CHECKNUMBER_API_KEY}" -F "file=@examples/numbers.txt" -F "task_type=rcs"
curl -X POST "https://api.checknumber.ai/v1/gettasks" -H "X-API-Key: ${CHECKNUMBER_API_KEY}" -F "task_id=YOUR_TASK_ID"
```

## Products and limits

| Code | Name | Input | Limits | Result fields | Documentation |
| --- | --- | --- | --- | --- | --- |
| `rcs` | Number Checker | phone | 1–10,000,000 rows | `number, activated` | [docs](https://docs.checknumber.ai/rcs-checker) |

## Response and boundaries

- Treat only an explicit determined result as a positive or negative classification; `undetermined`/`exists=false` is not a negative.
- Authentication keys must come from environment variables or a secret manager; never commit keys or call private/internal endpoints.
- Product prices can change. Check the official pricing page at runtime; this repository intentionally does not hard-code a price.
- Use only identifiers you are authorized to process and follow applicable privacy, platform, and data-protection requirements.

## Runnable examples

Seven self-contained examples are provided under `examples/`: Python, Node.js, Go, Java, C#, PHP, and Shell each implement the full submit → poll → download workflow with HTTP error handling. Set the server-side API-key environment variable before running them.

## Official resources

- `rcs`: https://docs.checknumber.ai/rcs-checker
- Pricing: https://checknumber.ai/pricing
- OpenAPI contract: [openapi.yaml](openapi.yaml)

## Upload and billing limits

| Task type | Minimum upload | Maximum upload | Minimum billable quantity |
| --- | ---: | ---: | ---: |
| `rcs` | 1 | 10,000,000 | 500 |

A fully failed or unprocessed task incurs no minimum charge. Check your account pricing before submitting a file.

## How long are results available?

Download results within 60 days of task creation. After that, the task query returns HTTP 410 (`task_expired`) without a download link.

Last reviewed: 2026-12-14.
