# AstralynLabs OpenAPI

The public OpenAPI 3.1 specification for the [AstralynLabs](https://astralynlabs.com) Vedic astrology and Panchang API, plus a Postman collection generated from that specification.

- Spec (this repo): [`openapi.json`](openapi.json)
- Live spec: [https://api.astralynlabs.com/openapi.json](https://api.astralynlabs.com/openapi.json)
- Postman collection: [`postman_collection.json`](postman_collection.json)
- Human docs: [https://astralynlabs.com/docs](https://astralynlabs.com/docs)
- Playground: [https://astralynlabs.com/playground](https://astralynlabs.com/playground)

## API basics

- Base URL: `https://api.astralynlabs.com`
- Authentication: project API key in the `X-API-Key` header (`Authorization: Bearer` is also accepted by the API)
- Successful responses: `{ data, meta }`
- The public documentation lists the `/api/v1/...` paths. The specification also contains `/api/developer/v1/...` paths for the same operations.

The Free plan includes 10,000 calls/month across all APIs, with no card required. Developer teams are onboarded by invitation: [request access](https://astralynlabs.com/signup).

## Import into Postman

1. Open Postman.
2. Choose **Import** and select `postman_collection.json`.
3. Open the collection variables and set `apiKey` to your key. Leave `baseUrl` as `https://api.astralynlabs.com`.
4. Send a request. Every request sends `X-API-Key: {{apiKey}}`.

Collection variables:

| Variable | Default |
| --- | --- |
| `baseUrl` | `https://api.astralynlabs.com` |
| `apiKey` | `YOUR_ASTRALYNLABS_API_KEY` |
| `subscription_id` | empty; fill in after creating a subscription |

## Import into Insomnia

1. Open Insomnia.
2. Choose **Import** and select `openapi.json` or `postman_collection.json`.
3. Set the API key header `X-API-Key` on the environment or on each request.

## Open in Swagger UI

1. Open [Swagger Editor](https://editor.swagger.io/).
2. Choose **File → Import file** and select `openapi.json`, or paste the contents of the live spec.
3. Use **Authorize** only if your Swagger UI build exposes the API key scheme. This specification describes the `X-API-Key` header in the operation text; it does not declare a `components.securitySchemes` entry. Add the header `X-API-Key` when you send a request.

You can also load the live URL directly:

```text
https://api.astralynlabs.com/openapi.json
```

## Sample widgets

See [astrology-panchang-widgets](https://github.com/astralynlabs/astrology-panchang-widgets) for HTML, React, Node and Python examples that call `GET /api/v1/astronomy/panchang` and `POST /api/v1/astrology/birth-chart`.

## License

[MIT](LICENSE) © 2026 AstralynLabs
