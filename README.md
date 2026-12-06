# DataPower Nano Gateway policy samples

Eleven worked sample APIs for the **DataPower Nano Gateway** in IBM API Connect
v12.1.x. Every API is packaged in its own Product with an unlimited-quota Plan,
and together the eleven cover the policies the Nano Gateway supports: invoke,
operation-switch, control flow, JSONata, LuaScript, message shaping, payload
shaping, rate limiting, resilience, traffic control and authorization patterns.

| API | Demonstrates |
|-----|--------------|
| `nano-invoke` | Invoke policy options: verbs, urlType (plain/switch/jsonata/variables), version switching, status exception handling |
| `nano-switch` | Switch policy: strings, numeric ranges, headers, resource matching, nested switches, case priority |
| `nano-flow` | Control flow: If, Throw, Return, Try/catch/finally, Or fallback, Block |
| `nano-jsonata` | JSONata expressions: header access, correlation IDs, JWT decoding, tenant extraction, pricing |
| `nano-luascript` | LuaScript policy: audit enrichment, token freshness, text normalisation, error handling |
| `nano-message` | Message shaping: parse (JSON/binary/detect), Set literals, Handlebars templates, URI rewrite |
| `nano-shape` | Payload shaping: validate against OpenAPI schema, redact, remove, transform |
| `nano-ratelimit` | Rate limiting: keyed limits, weighted counts, refunds, quota enforcement |
| `nano-resilience` | Resilience: retry, circuit breaker, round-robin and weighted load balancing |
| `nano-traffic` | Traffic control: response cache, count limits, SQL injection filter, CORS echo |
| `nano-authz` | Authorization: API key, Basic (static/minted/incoming), JWT, OAuth identity extraction and passthrough |

Each operation in each API's OpenAPI document is documented prose that explains
the policy it exercises and the behaviour to expect.

## Repository layout

```
.apistudio-projects          API Studio project registry (11 projects' resources, 1 namespace)
nanogw-policy-samples/       the API Studio project: 309 YAML resources in 11 APIs
  README.md                  what each API shows + what to check before you publish
  nano-<api>.yml             one API definition per sample
  nano-<api>-*.yml           its policies, sequences, plans and products
```

## Prerequisites

* The IBM API Connect toolkit (`apic`) v12.1.x. Download it from IBM (Entitled
  Support / Passport Advantage) or via the API Connect documentation for your
  installation, and put `apic` on your `PATH`.

## Lint

Check every project for errors and warnings:

```bash
apic lint -l . -a
```

## Build

Build all eleven sample APIs into a single archive:

```bash
apic build -l . -a -o nanogw-policy-samples.zip
```

The archive contains one combined YAML document per project
(`nanogw-policy-samples.yaml` - every policy, plan and product resource in the
namespace) plus the OpenAPI documents under `resources/nanogw-policy-samples/`.
Build a single named project instead with:

```bash
apic build -l . nanogw-policy-samples -o nanogw-policy-samples.zip
```

To publish the build, either open this folder in API Studio (it reads
`.apistudio-projects`) and publish each product to a catalog that has a Nano
Gateway service, or push the archive with the toolkit's `projects:publish`.
Read [`nanogw-policy-samples/README.md`](nanogw-policy-samples/README.md) first -
it lists the catalog settings (TLS client profile, `svcPortalPassword` property)
and backend reachability the samples assume.

## Releases

Each [GitHub release](../../releases) carries the `apic build` archive for that
revision, so you can publish the samples without building them yourself.

## License

[MIT](LICENSE). The samples are provided as-is: they demonstrate policy
behaviour on the DataPower Nano Gateway and are not intended for production
use without review.
