# SoyaPack v0 — `soyapack.yaml` Manifest Reference

The manifest is YAML. Field names are `snake_case`. Unknown top-level fields **must** be rejected by parsers; unknown fields nested under `x-` (RFC-7807-style extension prefix) are passthrough.

## Common (all KINDs)

| Field | Type | Required | Notes |
|---|---|---|---|
| `spec_version` | string | ✓ | Must be `"soyapack.v0"`. Parsers refuse other values. |
| `kind` | enum | ✓ | One of `Skill` / `Agent` / `Memory`. |
| `name` | string | ✓ | Slug. Lowercase, hyphens, 1–48 chars, must match `^[a-z][a-z0-9-]{0,46}[a-z0-9]$`. |
| `version` | string | ✓ | SemVer 2.0. Pre-1.0 packs use `0.x.y`. |
| `description` | string | ✓ | One paragraph, ≤ 280 chars. |
| `authors` | array of `{name, email?}` | ✓ | At least one entry. |
| `license` | SPDX id | ✓ | E.g. `"MIT"` / `"Apache-2.0"`. |
| `homepage` | URL | optional | Project page. |
| `runtime.compat` | SemVer range | ✓ | Compatible SoyaOS range, e.g. `">=0.1.0 <0.2.0"`. |
| `determinism` | enum | ✓ | `pure` / `read-only` / `stateful`. |
| `affinity` | enum | optional | `planet` / `moon` / `comet` / `any`. Default: `any`. |
| `deps.lockfile` | string | optional | sha256 hex of an in-archive lockfile. |
| `sbom` | string | optional | Filename relative to archive root; defaults to `sbom.spdx.json`. |
| `signatures` | array | server-injected | COSE signatures. Authors don't write this. |

## Agent-only

| Field | Type | Notes |
|---|---|---|
| `entry` | string | Path to entry prompt or handler script. |
| `source` | object | Signed Go source entry. See [Source Agent](#source-agent). |
| `expose.openai_compat` | enum | `chat` / `responses` / `both`. (DD-005) |
| `expose.virtual_model_id` | string | Must be of the form `soya:<slug>`. Defaults to `soya:{name}`. |
| `inputs` | array of `{name, type, optional?, items?}` | Input parameter schema. |
| `prompt.scaffold` | enum | `minimal-input-high-quality` / `chain-of-thought` / `…`. |
| `prompt.tools` | array of strings | Tool names the Agent may call. |
| `prompt.steps` | array of `{id, prompt}` | Optional N-stage prompt chain; mutually exclusive with `entry`. See [Prompt steps](#prompt-steps). (APP-550) |
| `prompt.upstream` | object | Optional per-Agent BYOK override. See [Prompt upstream](#prompt-upstream). |
| `artifacts` | array of `{kind, schema}` | Output forms. `kind ∈ {html, pdf, long_image, markdown, xlsx, mp4}`. (Proposed DD-012) |
| `schedules` | array of schedule entries | See [Schedules](#schedules). (DD-007) |
| `channels` | array of `{kind, binding_template}` | See [Channels](#channels). (DD-006) |
| `actions` | array of action entries | See [Actions](#actions). (DD-010) |
| `state` | object | See [State](#state). (DD-010) |
| `sandbox` | object | See [Sandbox](#sandbox). (DD-011) |
| `uses` | array of `"name@version"` | Skill / Memory pin-exact references. |

### Source Agent

A source Agent uses `source` as its executable entry. It is mutually exclusive
with `entry` and `prompt.steps`. A prompt-only Agent keeps its existing entry.

```yaml
source:
  toolchain: go1.23.12
  targets: [darwin/arm64, linux/amd64]
  profile: offline-v1
```

The module and its main package are at the archive root. `go.mod` declares
the module. Builds use the standard library and any locked, vendored
dependencies, with CGO, module downloads, workspace lookup, and automatic
toolchain downloads disabled. Build commands are determined by SoyaOS.
The source pack can include prompts, rules, examples, and build inputs. It
cannot include binaries, private keys, credentials, or generated collectors.

`source.sig` is an Ed25519 signature over the following UTF-8 byte sequence,
encoded as standard Base64 in the file:

1. The literal line `soyapack.source.v1` followed by a newline.
2. For each regular archive file except `source.sig`, in bytewise
   lexicographic order by path, its lowercase SHA-256 digest, two ASCII
   spaces, its slash-delimited archive path, and a newline.

Paths must be canonical and cannot contain control characters. The signer
must be trusted by the deployment environment. The signed inventory binds
the exact manifest bytes, source, and dependency files. Files added or changed
after signing invalidate the signature.

The deployment environment selects an approved Linux builder by pinned image
digest and checks that its Go version matches the declared toolchain. The
build cache binds the signed inventory digest, toolchain, builder image,
target, and execution profile. A publication records the build provenance
and output digest. A cache miss requires source verification before rebuilding.
An existing publication can only reuse a result with the recorded digest.
Scheduled runs use the published result and never invoke a compiler or model.
The build produces a WASI command. The target selects the platform hosting
the WASI runner. The command receives the request as JSON on stdin and returns
UTF-8 text on stdout.

Set `SOYA_SOURCE_BUILDER_IMAGE` to the preloaded Go image's digest reference and
`SOYA_SOURCE_TRUSTED_KEY` to the Base64 Ed25519 public key in the deployer's
configuration. The signing private key stays outside the pack and deployer.

`offline-v1` runs with no network or host filesystem access, no supplied
business credentials, and bounded memory, CPU, process count, and duration.
Subprocess capabilities are denied. This profile supports a single schedule.
Requests for capabilities outside the
profile fail publication. Record the selected target separately from the
builder platform and any downstream Pod. The approved builder may run under
a Linux virtual machine on macOS.

#### Trusted Moon native source

`trusted-moon-v1` uses the same signed inventory, exact Go toolchain,
vendored dependencies and isolated builder. It produces a native executable
for the target Moon. Supported targets are `darwin/arm64`, `darwin/amd64`,
`linux/arm64` and `linux/amd64`. If set, affinity is `moon`. Launch and
scheduling are configured locally on the Moon. Omit `expose`, `entry`,
`prompt` and manifest schedules.

```yaml
affinity: moon
source:
  toolchain: go1.23.12
  targets: [darwin/arm64]
  profile: trusted-moon-v1
  capabilities: [kubernetes.logs, dingtalk.send]
```

Each signed capability requires a matching local grant referring to an
absolute configuration file set by the Moon operator. The signature binds
the capability list. The local release identifies the Moon, source digest,
target, toolchain, builder and artifact SHA-256. Before each run the Moon
revalidates the signature, current grants and artifact digest. Connection
paths and credentials stay outside the archive and builder.

The Moon launches the reviewed native program as a local process with a
restricted environment and private working directory. `KUBECONFIG` points
to the granted Kubernetes configuration. The job defaults to
`SOYA_MOON_MODE=dry-run`. An explicitly enabled delivery run sets
`SOYA_MOON_MODE=deliver` and passes `SOYA_MOON_DINGTALK_CONFIG` if
`dingtalk.send` is signed and granted. The program writes the report to
stdout and must keep credential material out of that report. The host
starts the command directly, without a model call. Native code runs under
the Moon account's OS permissions, so the local trusted signing key must
be limited to reviewed programs. `offline-v1` retains its WASI isolation
and accepts no native capability declarations.

### Prompt steps

The `prompt.steps[]` segment expresses an Agent whose system prompt is
split across N sequential stages. The kernel runs each stage with the
previous stage's *full* response fed in as the user message of the
next stage; only the final stage's stream is forwarded to the caller.
This is how Compo (DD-008) reaches its grade-school-ready output
quality (APP-550 Phase B): analyze → generate → refine.

```yaml
prompt:
  steps:
    - { id: analyze,  prompt: prompts/analyze_sample.md }
    - { id: generate, prompt: prompts/generate_guide.md }
    - { id: refine,   prompt: prompts/refine_for_grade.md }
```

Rules:

- `prompt.steps[]` is **mutually exclusive** with `entry` and `source`.
  Specify exactly one Agent entry.
- Each step requires `id` (short stable handle for logs/traces) and
  `prompt` (path relative to the Pack root).
- Step `id`s must be unique within the chain.
- The chain runs sequentially with full responses (not deltas) between
  steps; long chains can therefore take O(sum-of-step-latencies). Pin
  reasonable upstream timeouts.

### Prompt upstream

The `prompt.upstream` segment lets an Agent author pin a specific
OpenAI-Compatible upstream (model + base URL + API key) so the Pack
runs identically on any operator's SoyaOS install. The runtime resolves
the upstream by merging this declaration over the operator's env
defaults:

```
manifest.prompt.upstream  >  env SOYA_MODEL_*  >  built-in defaults
```

```yaml
prompt:
  scaffold: minimal-input-high-quality
  tools: [tool.parse_input]
  upstream:
    provider: openai-compat          # only value accepted in v0
    base_url: https://api.deepseek.com/v1   # optional; overrides SOYA_MODEL_BASE_URL
    model: deepseek-chat                    # optional; overrides SOYA_MODEL_DEFAULT
    api_key_ref: ${MY_AGENT_API_KEY}        # optional; overrides SOYA_MODEL_API_KEY
```

Rules:

- `provider` is required when `upstream` is present and **must** be
  `openai-compat`. Other providers are reserved for later milestones.
- `base_url` and `model` are optional; either may be omitted to fall
  through to env defaults.
- `api_key_ref` **must** be of the form `${ENV_NAME}` matching
  `^\$\{[A-Z_][A-Z0-9_]+\}$`. Inline secrets (`api_key: sk-...`) are
  forbidden — the schema rejects unknown fields under `upstream`, so a
  literal `api_key` will fail to load.
- The env name referenced by `api_key_ref` is resolved at dispatch
  time on the SoyaOS host; if unset, the resolver falls through to the
  env-level `SOYA_MODEL_API_KEY`.

### Schedules (DD-007)

```yaml
schedules:
  - cron: "0 9 * * *"      # or `once: "2026-06-01T09:00:00Z"`
    tz: "Asia/Shanghai"
    payload: { sources: default, max_items: 8 }
    idempotency_key: "newsbeam:{date}"
    missed_fire: skip       # skip | once | backfill
```

### Channels (DD-006)

Two binding forms coexist:

- `binding_template` — free-form placeholder filled at deploy time
  (the original v0 shape; still valid).
- `binding_id` + `secrets` — deploy-time-locked binding plus an
  env-var-ref secret map. Used by NewsBeam (APP-552) so a Pack can
  declare which DingTalk robot it pushes to without embedding creds.

```yaml
channels:
  - kind: dingtalk          # dingtalk | feishu | wework | wechat-mp | wechat-cs | webhook
    binding_template: "<bound at deploy time>"

  - kind: dingtalk
    binding_id: news-beam-test
    secrets:
      access_token_ref: ${SOYA_DINGTALK_ACCESS_TOKEN}
      secret_ref:       ${SOYA_DINGTALK_SECRET}
```

Rules:

- `kind` is required and must be one of the enumerated channel kinds.
- Every value under `secrets` **must** be of the form `${ENV_NAME}`
  matching `^\$\{[A-Z_][A-Z0-9_]+\}$`. Inline secrets are forbidden;
  the schema rejects literals (same precedent as
  `prompt.upstream.api_key_ref`, APP-543).
- If the referenced env var is unset at dispatch time, the kernel
  logs a warning and refuses to deliver — schedule triggers will
  fail, but register-time registration is not blocked.

### Actions (DD-010)

```yaml
actions:
  - id: generate_post
    on: per_row             # per_row | button | api
    handler: prompts/generate_post.md
    timeout: 60s
    artifacts: [wechat_post.v1]
```

### State (DD-010)

```yaml
state:
  scope: agent              # agent | user | tenant
  store: kv                 # memory | kv | db
```

### Sandbox (DD-011)

```yaml
sandbox:
  isolation: container      # process | container | microvm
  image: video-base@0.1.0
  budget_seconds_max: 300
  cold_start_target_ms: 10000
  capabilities:
    network.out:
      - host: api.openai.com
        port: 443
        proto: https
    fs.read:
      - /workdir
    fs.write:
      - /workdir/out
    determinism_tier: read-only
```

## Skill-only

| Field | Type | Notes |
|---|---|---|
| `entry` | string | Path to `SKILL.md` (progressive disclosure: metadata ≤ 100 tok, body ≤ 5000 tok, scripts on-demand). |
| `capabilities` | (see capabilities.md) | Strict allowlist. Default deny. |
| `inputs`, `outputs` | JSON Schema | Required. |

## Memory-only

| Field | Type | Notes |
|---|---|---|
| `mount.partition` | string | Logical partition name. |
| `mount.access` | enum | `ro` / `rw`. |
| `mount.format` | enum | `embeddings` / `kv` / `json-lines`. |
| `mount.embedding.model` | string | E.g. `"text-embedding-3-large"`. |
| `mount.embedding.fingerprint` | sha256 | Pin against drift. |
| `mount.embedding.dim` | int | Vector dimension. |
| `contents` | array of `{path, sha256, size}` | Content-addressed manifest of data files. |

## Canonicalization

The signature in `signature.cose` is over **canonical JSON** of the YAML manifest:
- Keys sorted lexicographically at every level
- No comments
- No trailing whitespace
- LF line endings
- UTF-8 NFC normalization for string values

Implementations should treat parse-and-recanonicalize as the verification step.

## Compatibility & drift

Field additions in `v0.*` are non-breaking only if they have a default. Field removals or shape changes require a bump to `v1`.

## See also

- [Capabilities](./capabilities.md) — full capability vocabulary
- [Bundle layout](../../bundle/v0.md) — OCI mediaType + tar.zst archive
- [JSON Schema](../../../schemas/soyapack/v0/manifest.schema.json)
