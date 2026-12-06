# DataPower Nano Gateway Policy Samples

11 sample APIs for the DataPower Nano Gateway, each packaged in its own
Product with an unlimited-quota Plan:

| API | Demonstrates |
|-----|--------------|
| nano-invoke | Invoke policy options: verbs, urlType (plain/switch/jsonata/variables), version switching, status exception handling |
| nano-switch | Switch policy: strings, numeric ranges, headers, resource matching, nested switches, case priority |
| nano-flow | Control flow: If, Throw, Return, Try/catch/finally, Or fallback, Block |
| nano-jsonata | JSONata expressions: header access, correlation IDs, JWT decoding, tenant extraction, pricing |
| nano-luascript | LuaScript policy: audit enrichment, token freshness, text normalisation, error handling |
| nano-message | Message shaping: parse (JSON/binary/detect), Set literals, Handlebars templates, URI rewrite |
| nano-shape | Payload shaping: validate against OpenAPI schema, redact, remove, transform |
| nano-ratelimit | Rate limiting: keyed limits, weighted counts, refunds, quota enforcement |
| nano-resilience | Resilience: retry, circuit breaker, round-robin and weighted load balancing |
| nano-traffic | Traffic control: response cache, count limits, SQL injection filter, CORS echo |
| nano-authz | Authorization: API key, Basic (static/minted/incoming), JWT, OAuth identity extraction and passthrough |

## Before you publish

Ensure that in the catalog where these products are going to be published,
in the catalog settings the TLS client profile
(**Default TLS client profile:1.0.0** / `tls-client-profile-catalog-default:1.0.0`)
is attached. The Invoke policies reference this profile; if it is attached
then the publish will automatically work.

Some Invoke policies target a specific backend host
(`api.apic12.apps.ocp.example.com`). Adjust the `url` in the
Invoke policies if that backend is not reachable from your environment.

The `nano-authz` samples mint a static upstream Basic credential. Publish
validation rejects literal passwords, so the `SetAuthorization` policies
reference a user-defined property instead: define a catalog property named
`svcPortalPassword` (value `example-password`) in *Catalog → Settings → Properties*
before calling the `/basic/static`, `/basic/mint` and `/probe` operations -
without it the gateway cannot resolve `$(svcPortalPassword)`.
