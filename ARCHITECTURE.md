# Architecture

High-level architecture for AI agents to efficiently understand api-parity without reading implementation code.

**Purpose:** Include information that helps agents understand the system's structure and behavior. Exclude implementation details only needed when reading a specific file—those are learned by reading that file.

---

## Summary

api-parity compares two deployments of a "theoretically identical" HTTP API to discover differences. Uses an OpenAPI spec to generate requests (including stateful chains via links), executes them against two base URLs, compares responses under configurable rules, and emits mismatch bundles for analysis and replay.

## Goals

1. **Stateful request generation** — Sequences like Create → Get → Update → Delete via OpenAPI links
2. **Dual-host comparison** — Execute same request against both targets, compare responses
3. **Actionable artifacts** — Mismatch bundles with request, responses, diff, and context for replay

## Non-Goals

- Universal response equivalence without configuration
- Installing software on targets
- Mocking downstream dependencies
- Eventually consistent APIs

---

## Component Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        CLI Frontend                          │
│  Parse args, load config/spec, orchestrate components        │
└─────────────────────────────────────────────────────────────┘
                              │
            ┌─────────────────┴─────────────────┐
            ▼                                   ▼
┌───────────────────────┐           ┌───────────────────────┐
│    Case Generator     │           │    Bundle Loader      │
│  (explore mode)       │           │  (replay mode)        │
└───────────────────────┘           └───────────────────────┘
            │                                   │
            └─────────────────┬─────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                         Executor                             │
│  Send request to Target A, then Target B                     │
│  For chains: each target uses its own extracted variables    │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                        Comparator                            │
│  Apply comparison rules, produce structured diff             │
│  Delegates CEL evaluation to CEL Evaluator                   │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┐
│               CEL Evaluator (Go subprocess)                  │
│  Evaluates CEL expressions via stdin/stdout NDJSON           │
└ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                     Artifact Writer                          │
│  Write mismatch bundles, redact secrets                      │
└─────────────────────────────────────────────────────────────┘
```

---

## CLI Commands

| Command | Purpose |
|---------|---------|
| `explore` | Generate tests from spec, find mismatches |
| `replay` | Re-execute saved bundles, classify results |
| `list-operations` | Show operationIds and links from spec |
| `graph-chains` | Visualize link graph or generated chains |
| `lint-spec` | Check spec for api-parity issues |
| `merge` | Deduplicate mismatch bundles from multiple runs |

**Exit codes:** `0` = success, non-zero = error. Finding mismatches is expected behavior, not an error.

### Replay Classifications

When replaying saved bundles, each is classified:
- **FIXED** — Previously mismatched, now matches (issue resolved)
- **STILL MISMATCH** — Same failure pattern persists (same mismatch_type and paths)
- **DIFFERENT MISMATCH** — Fails differently than before (comparison rules changed, or a different bug surfaced)

### Lint-Spec Checks

`lint-spec` analyzes an OpenAPI spec for api-parity-specific issues:
- **Link connectivity** — Identifies isolated operations, chain terminators, entry points, invalid link targets
- **Explicit links warning** — Warns if spec has no explicit OpenAPI links (api-parity disables inference)
- **Chain depth coverage** — Identifies operations only reachable at depth 3+ (less likely to be explored)
- **Link expression coverage** — Categorizes expressions (`$response.body#/...`, `$response.header.*`, etc.)
- **Response schema coverage** — Reports operations missing 2xx response schemas
- **Duplicate link names** — Detects YAML duplicate keys that get silently overwritten

### merge

Combines mismatch bundles from multiple explore runs into a single deduplicated directory. Only accepts explore output — replay output is rejected (contains `replay_summary.json`).

```
api-parity merge --in run1/ run2/ run3/ --out regression-suite/
```

| Option | Required | Description |
|--------|----------|-------------|
| `--in` | Yes | Input directories from explore runs (one or more) |
| `--out` | Yes | Output directory for merged bundles |

---

## Component Interfaces

### Case Generator

`api_parity/case_generator.py` — Wraps Schemathesis to generate test cases.

```python
class CaseGenerator:
    def __init__(self, spec_path: Path, exclude_operations: list[str] | None = None): ...
    def get_operations(self) -> list[dict[str, Any]]: ...
    def get_all_operation_ids(self) -> set[str]: ...
    def get_linked_operation_ids(self) -> set[str]: ...  # Ops that participate in links
    def get_link_edges(self) -> list[tuple[str, str]]: ...  # Directed (source, target) edges from links
    def get_link_fields(self) -> LinkFields: ...
    def generate(self, max_cases: int | None, seed: int | None) -> Iterator[RequestCase]: ...
    def generate_for_operations(self, operation_ids: set[str], *, cases_per_operation: int, seed: int | None = None) -> Iterator[RequestCase]: ...
    def generate_chains(self, max_chains: int | None, max_steps: int, seed: int | None) -> list[ChainCase]: ...
```

`get_linked_operation_ids()` returns operations that are source or target of at least one OpenAPI link. These are the operations Schemathesis can reach via its state machine. Operations not in this set are "orphans" — invisible to chain generation and only testable via `--ensure-coverage`. Used by the CLI for coverage-guided seed walking (see below).

Link field references are parsed from the OpenAPI spec at init. `LinkFields` contains:
- `body_pointers`: JSONPointer paths for body fields
- `headers`: `HeaderRef` objects for response headers

### Executor

`api_parity/executor.py` — Sends requests and captures responses.

`api_parity/path_rendering.py` renders path templates. Generated templates store serialized path parameters. Executed chain requests record their decoded logical values in `path_parameters` and the actual encoded path in `rendered_path`. For URI references the executor also retains the original separators and escapes in memory, so later links to that parameter address the same resource. Replay reconstructs this information by executing the chain template.

```python
class Executor:
    def __init__(
        self,
        target_a: TargetConfig,
        target_b: TargetConfig,
        default_timeout: float = 30.0,
        operation_timeouts: dict[str, float] | None = None,
        link_fields: LinkFields | None = None,
        requests_per_second: float | None = None,
    ): ...
    def execute(self, request: RequestCase) -> tuple[ResponseCase, ResponseCase]: ...
    def execute_chain(self, chain: ChainCase, on_step: Callable | None) -> tuple[ChainExecution, ChainExecution]: ...
    # on_step(resp_a, resp_b) -> bool: return False to stop chain, True to continue
    def close(self) -> None: ...
```

Requests execute serially (A first, then B)—no concurrency, which would introduce non-determinism. For chains, each target maintains its own extracted variables (if A's POST returns `id: "abc"` and B's returns `id: "xyz"`, subsequent steps use respective IDs).

**Link expression resolution:** For linked steps (those with `link_source.parameters`), the executor resolves OpenAPI runtime expressions (`$response.body#/path`, `$response.header.X`, `$request.path.X`, `$request.header.X`, `$request.query.X`, `$request.body#/path`) to actual values from prior step responses/requests, then overrides the fuzz-generated parameter values in the request template. Discovery maps the parent case ID on each Schemathesis transition to its captured step index and records the exact link used. Independent root cases have no link source. Explore and replay resolve both request and response expressions from that step on each target. Ordinary placeholders in other parameters can still use variables accumulated throughout the chain. The chain breaks early when neither target resolves any parameter or when both lack a usable value for the same required binding. Explore records a separate incomplete outcome. Replay counts a blocked chain as incomplete only if the original mismatch has yet to be compared. A generated link to an array or object path parameter carries the destination's serialization settings into the bundle. A JSON collection cannot supply a scalar path ID.

**Repeated request headers.** Each list entry is sent as a separate field in order. For `Content-Type`, `Authorization`, and `Cookie`, the executor sends the first supplied value across case-insensitive spellings of the name. To send several cookies, supply one `Cookie` value such as `a=1; b=2`, or use `RequestCase.cookies`.

**Request body serialization.** An explicit `RequestCase.media_type` selects the serializer. When it is absent, the executor uses the request’s case-insensitive `Content-Type` header for structured bodies. OpenAPI-generated cases normally carry their media type. If the caller supplies both fields, the explicit header is sent on the wire.

- JSON bodies use HTTPX’s JSON encoder. Single-root XML dictionaries use `dict_to_xml()`.
- URL-encoded dictionaries use form encoding. Multipart dictionaries use MIME parts and a boundary shared by the body and header.
- Callers supplying only a header can pass pre-encoded strings or bytes verbatim. An explicit JSON media type retains its existing handling of string values and byte inputs.

**Response parsing.** The response’s own content type selects JSON, XML, or plain text parsing. Other response bodies are stored as base64-encoded bytes.

**Error handling:**
- Connection errors/timeouts: skip test case, increment error count, continue run
- CEL evaluation errors: record as mismatch with `rule: "error: ..."`, continue run
- CEL subprocess crash: propagate exception, abort run

### Comparator

`api_parity/comparator.py` — Compares responses under rules.

```python
class Comparator:
    def __init__(
        self,
        cel_evaluator: CELEvaluator,
        comparison_library: ComparisonLibrary,
        schema_validator: SchemaValidator | None = None,
    ): ...
    def compare(
        self,
        response_a: ResponseCase,
        response_b: ResponseCase,
        rules: OperationRules,
        operation_id: str | None = None,
        *,
        request_method: str | None = None,
    ) -> ComparisonResult: ...
```

**Comparison order:** Status code → Headers → Body. Short-circuits on first mismatch.

**Error handling:** Rule errors (invalid JSONPath, CEL failure) record as mismatch with `rule: "error: ..."`. Infrastructure failures (subprocess crash) propagate as exceptions.

### CEL Evaluator

`api_parity/cel_evaluator.py` — Go subprocess for CEL expression evaluation. Uses cel-go because Python CEL libraries are untrusted dependencies; uses stdin/stdout pipes because single-client IPC doesn't need sockets.

```python
class CELEvaluator:
    MAX_RESTARTS = 3
    STARTUP_TIMEOUT = 5.0
    EVALUATION_TIMEOUT = 10.0

    def __init__(self, binary_path: str | Path | None = None): ...
    def evaluate(self, expression: str, data: dict[str, Any]) -> bool: ...
    def close(self) -> None: ...
```

Build the binary: `go build -o cel-evaluator ./cmd/cel-evaluator`

**Protocol (NDJSON over stdin/stdout):**

Request:
```json
{"id": "req-1", "expr": "a == b", "data": {"a": 1, "b": 1}}
```

Response:
```json
{"id": "req-1", "ok": true, "result": true}
{"id": "req-2", "ok": false, "error": "undeclared reference to 'x'"}
```

Each message is one line. The Go evaluator has a 5-second timeout per expression.

### Bundle Loader

`api_parity/bundle_loader.py` — Loads mismatch bundles for replay.

```python
def discover_bundles(directory: Path) -> list[Path]: ...
def load_bundle(bundle_path: Path) -> LoadedBundle: ...
def detect_bundle_type(bundle_path: Path) -> BundleType: ...
def extract_link_fields_from_chain(chain: ChainCase) -> LinkFields: ...
```

### Mismatch Classifier

`api_parity/mismatch_classifier.py` — Determines whether two mismatches represent the same failure pattern.

Provides `mismatch_dedup_key()` for grouping duplicates and `is_same_mismatch()`/`is_same_chain_mismatch()` for comparing patterns. Used by both replay (classification) and merge (deduplication).

### Bundle Merger

`api_parity/bundle_merger.py` — Merges mismatch bundles from multiple explore runs into deduplicated output.

Rejects replay output (detected by `replay_summary.json` presence). Groups bundles by dedup key (operation_id + mismatch_type + failing paths), keeps latest per group, copies to output preserving bundle structure. Used by the `merge` CLI command.

### Artifact Writer

`api_parity/artifact_writer.py` — Writes mismatch bundles to disk.

```python
class ArtifactWriter:
    def __init__(self, output_dir: Path, secrets_config: SecretsConfig | None = None, spec_path: Path | None = None): ...
    def write_mismatch(self, case, response_a, response_b, diff, ...) -> Path: ...
    def write_chain_mismatch(self, chain, execution_a, execution_b, ...) -> Path: ...
    def write_summary(self, stats: RunStats, seed: int | None = None) -> None: ...
```

Bundles named `<timestamp>__<operation_id>__<case_id>`. All writes are atomic (write to `.tmp`, then rename) to prevent partial writes if interrupted.

### Config Loader

`api_parity/config_loader.py` — Loads and validates configuration.

```python
def load_runtime_config(config_path: Path) -> RuntimeConfig: ...
def load_comparison_rules(rules_path: Path) -> ComparisonRulesFile: ...
def load_comparison_library(library_path: Path | None = None) -> ComparisonLibrary: ...
def get_operation_rules(rules_file: ComparisonRulesFile, operation_id: str) -> OperationRules: ...
def validate_targets(config, target_a_name, target_b_name) -> tuple[TargetConfig, TargetConfig]: ...
def validate_comparison_rules(rules, library, spec_operation_ids) -> ValidationResult: ...
```

Environment variables (`${VAR}`) substituted in YAML values. Paths resolved relative to config file.

**Full config example:**

```yaml
targets:
  production:
    base_url: https://api.example.com
    headers:
      Authorization: "Bearer ${PROD_TOKEN}"
      X-Custom-Header: "value"
    # TLS options (all optional)
    cert: /path/to/client.crt
    key: /path/to/client.key
    key_password: ${KEY_PASSWORD}
    ca_bundle: /path/to/ca-bundle.pem
    verify_ssl: true
    ciphers: "ECDHE+AESGCM"

  staging:
    base_url: https://staging.example.com
    headers:
      Authorization: "Bearer ${STAGING_TOKEN}"

comparison_rules: ./comparison_rules.json

rate_limit:
  requests_per_second: 10  # 2 requests per test case (one per target), so 10 req/s ≈ 5 cases/s

secrets:
  redact_fields:
    - "$.password"
    - "$.api_key"
    - "$.users[*].ssn"
```

### Schema Validator

`api_parity/schema_validator.py` — Validates responses against OpenAPI schemas.

```python
class SchemaValidator:
    def __init__(self, spec_path: Path): ...
    def validate_response(self, body, operation_id, status_code, content_type=None) -> ValidationResult: ...
```

Explore and replay select the response schema separately for each target using its status and Content-Type. The most specific declared media range wins, including matching parameters. With no Content-Type, the validator defaults to `application/json` for existing Python callers. If no declaration matches, a bare `application/json` declaration for that status supplies the legacy schema and extra-field checks. Matched text schemas can validate numeric and boolean scalars while field rules and artifacts retain the original string. Matched XML uses the captured XML tree for configured comparisons and skips JSON Schema body validation.

The validator uses `jsonschema`. OpenAPI 3.0 uses Draft 4 with response-specific required fields. OpenAPI 3.1 and 3.2 select the document or schema resource dialect and enforce explicit response requirements. Unsupported response dialects are contract errors. Repeated local references reuse a validator while the caller’s resolution scope is identical. Extra fields with `additionalProperties: false` are violations.

[Response schema rules and compatibility](docs/comparison-rules.md#schema-version-and-response-direction)

---

## Data Models

Pydantic v2 models in `api_parity/models.py`.

| Model | Purpose |
|-------|---------|
| `RequestCase` | HTTP request with path template, parameters, rendered path |
| `ResponseCase` | Captured response (status, headers, body, elapsed) |
| `ChainCase` / `ChainStep` | Chain template without execution data |
| `ChainExecution` / `ChainStepExecution` | Execution trace per target |
| `ComparisonResult` / `FieldDifference` | Comparison output |
| `RuntimeConfig` / `TargetConfig` | Config file structure |
| `ComparisonRulesFile` / `OperationRules` | Comparison rules |

### RequestCase Fields

```python
class RequestCase:
    case_id: str                    # Unique identifier
    operation_id: str               # From OpenAPI spec
    method: str                     # GET, POST, etc.
    path_template: str              # Path template: /widgets/{id}
    path_parameters: dict[str, Any]
    rendered_path: str              # Computed: /widgets/abc123
    query: dict[str, list[str]]     # Query params (list values!)
    headers: dict[str, list[str]]   # Headers (list values!)
    cookies: dict[str, str]
    body: Any | None                # JSON body
    body_base64: str | None         # Binary body (mutually exclusive)
    media_type: str | None          # Content-Type
```

### ResponseCase Fields

```python
class ResponseCase:
    status_code: int
    headers: dict[str, list[str]]   # List values for multi-value headers
    body: Any | None                # Parsed JSON, XML-converted dict, or text string
    json_body_state: str | None     # "null" for a parsed null, "invalid" for a JSON parse failure
    body_base64: str | None         # Binary body or unparseable bytes as base64
    elapsed_ms: float               # Response time in milliseconds
    http_version: str               # Protocol version (default "1.1")
```

### ChainCase / ChainExecution

```python
class ChainCase:
    chain_id: str
    steps: list[ChainStep]          # Template steps

class ChainStep:
    step_index: int
    request_template: RequestCase
    link_source: dict[str, Any] | None  # e.g., {"parameters": {"widget_id": "$response.body#/id"}, ...}

class ChainExecution:
    steps: list[ChainStepExecution]

class ChainStepExecution:
    step_index: int                 # Matches ChainStep.step_index
    request: RequestCase            # Actual request sent
    response: ResponseCase
    extracted: dict[str, Any]       # Values extracted for next step
```

**Key design notes:**
- Header/query values are lists (supports repeated params)
- `body` and `body_base64` are mutually exclusive
- A generated JSON null request uses `body_base64="bnVsbA=="` and retains its media type. Python callers can also send `body=b"null"` with `media_type="application/json"`. An omitted body or `body=None` still sends no bytes.
- Request artifacts store byte payloads in `body_base64` after redaction. For bytes supplied in a JSON media type's `body`, the artifact also records `body_encoding: "json-input-bytes"`. Loading restores those bytes for the executor's JSON parsing step. Explicit `body_base64` payloads are sent verbatim, including for JSON media types.
- Generated binary uploads use the bytes supplied by Schemathesis. Multipart and URL-encoded forms retain their fields through chain substitution and artifact redaction. Each multipart case reuses its boundary across targets and replay. A generated binary field inside a JSON object or array is represented as a base64 string on the wire.
- In structured request bodies, `binary_field_paths` identifies the individual base64-encoded fields. Other strings stay literal. Replay binary bundles with the writer's version or a version that supports its encoding fields.
- Earlier writers could record binary uploads as empty strings or Python byte literals. To obtain a reliable replay for an affected upload, record a fresh explore run.
- Chain templates separate from execution traces (enables replay)

---

## Mismatch Bundle Structure

```
mismatches/<timestamp>__<operation_id>__<case_id>/
  case.json        # RequestCase (stateless bundles)
  chain.json       # ChainCase (chain bundles — mutually exclusive with case.json)
  target_a.json    # Response/execution from Target A
  target_b.json    # Response/execution from Target B
  diff.json        # ComparisonResult
  metadata.json    # Run context (version, targets, seed)
  openapi.json     # Original JSON spec snapshot (or openapi.yaml for YAML input)
```

**diff.json:** `mismatch_type` (status_code|headers|body|schema_violation), `summary`, `details` with per-component differences. Chain diffs add `"type": "chain"`, `"mismatch_step"`, and `"steps"` (per-step comparison results).

The standalone `case.json` and each request template in `chain.json` carry a
`session_cookies` map. An entry for `target_a` or `target_b` identifies cookies
inherited from before that bundle. A null `cookies` value marks withheld inputs.
Opt-in entries include each selected cookie’s value, scope attributes, expiry
and original jar order. The execution trace records the dependency. An empty
map starts an isolated replay even in a reused Python `Executor`. Ordinary
unsaved inputs continue using the live client’s session.

On replay, Python callers can inspect `ResponseCase.session_replay` and
`ResponseCase.session_auth_rejected`. The CLI groups the session states by
bundle and target in its summary. For a chain with inherited cookies, `diff.json`
also records whether each original response was HTTP 401 or 403 so a denial
at a later step can be interpreted in context.

### Replay Output Structure

Replay writes only unresolved mismatches (STILL MISMATCH and DIFFERENT MISMATCH). FIXED bundles are not written — they represent resolved issues. This means the output directory contains only what still needs attention.

Replay uses an explicit `--spec` for the whole run when supplied, otherwise
it loads each bundle's optional snapshot. Replay and `replay --validate` share
validators within a run by snapshot format and SHA-256 digest. The writer
reuses the bytes already parsed. Unresolved outputs carry the effective spec
unless artifact redaction is configured. Malformed or ambiguous snapshots
are load errors when a snapshot is the selected contract.

Replay requires a schema for each bundle. Supply `--spec` for bundles without a snapshot.

```
<output_dir>/
  mismatches/             # Only STILL MISMATCH and DIFFERENT MISMATCH bundles
    <timestamp>__<op>__<id>/
      case.json or chain.json
      target_a.json, target_b.json, diff.json, metadata.json
      openapi.json or openapi.yaml  # Preserved when present in the input bundle
  replay_summary.json     # Run statistics and classification results
```

**replay_summary.json fields:**

| Field | Type | Description |
|-------|------|-------------|
| `timestamp` | string | ISO 8601 UTC timestamp of replay run |
| `tool_version` | string | api-parity version |
| `mode` | string | Always `"replay"` |
| `input_dir` | string | Path to input directory |
| `interrupted` | bool | True if run was interrupted (SIGINT) |
| `total_bundles` | int | Total bundles replayed |
| `still_mismatch` | int | Count of STILL MISMATCH |
| `now_match` | int | Count of FIXED |
| `different_mismatch` | int | Count of DIFFERENT MISMATCH |
| `errors` | int | Count of execution errors |
| `skipped` | int | Count of bundles that failed to load |
| `stateless_bundles` | int | Count of stateless bundles replayed |
| `chain_bundles` | int | Count of chain bundles replayed |
| `fixed_bundles` | list[str] | Bundle directory names classified as FIXED |
| `persistent_bundles` | list[str] | Bundle directory names classified as STILL MISMATCH |
| `changed_bundles` | list[str] | Bundle directory names classified as DIFFERENT MISMATCH |
| `incomplete_bundles` | list[str] | Bundles whose original failure could not be verified |
| `session_bundles` | object | Bundle name to target and observed states (`restored`, `configured`, `omitted`, `ignored`, `auth_rejected`) |

### Merge Output Structure

Merge deduplicates bundles by failure pattern and writes winners to output. The merged output is directly replayable.

```
<output_dir>/
  mismatches/             # Deduplicated bundles (latest per failure pattern)
    <timestamp>__<op>__<id>/
      case.json or chain.json
      target_a.json, target_b.json, diff.json, metadata.json
  merge_summary.json      # Deduplication statistics
```

**merge_summary.json fields:**

| Field | Type | Description |
|-------|------|-------------|
| `total_bundles_scanned` | int | Total bundles across all input directories |
| `unique_patterns` | int | Distinct failure patterns found |
| `bundles_kept` | int | Bundles written to output (= unique_patterns) |
| `bundles_deduplicated` | int | Duplicate bundles removed |
| `errors` | list[str] | Error messages for bundles that failed to process |
| `input_dir_counts` | dict[str, int] | Bundle count per input directory |

---

## Comparison Rules

JSON file referenced by runtime config.

```json
{
  "version": "1",
  "default_rules": { ... },
  "operation_rules": {
    "<operationId>": { ... }
  }
}
```

**Override semantics:** Operation rules completely replace defaults for any key they define (no deep merging).

**Rule types:**
- Predefined rules such as `{"predefined": "uuid_format"}` use expressions from the comparison library. Standard `exact_match` and `both_null_or_equal` compare parsed JSON directly to preserve integer precision.
- Custom CEL: `{"expr": "a == b"}` — variables `a` (Target A) and `b` (Target B)

**Presence modes:** `parity` (default), `required`, `forbidden`, `optional`

**Body rules** apply after the schema, status, and header checks pass. Parsed
JSON, XML, and text participate in field rules. Body presence defaults to parity.
An explicit rule on `$` can allow one target to omit the body. In that case,
descendant `parity` and `optional` checks skip the pair. Explicit `required`
and `forbidden` checks still run. When both responses are empty, required fields
fail unless HTTP or the selected OpenAPI response for each target specifies no
content. Two raw binary payloads use `binary_rule`.

---

## Stateful Chains

Chains auto-discovered from explicit OpenAPI links via `schema.as_state_machine()`. Link inference algorithms are disabled—only explicit links are used, because inferred relationships may not reflect actual API contracts and users should be able to see exactly which chains will be tested by reading their spec.

**Execution semantics:**
- Each target maintains its own extracted variables
- If A's POST returns `id: "abc"` and B's returns `id: "xyz"`, subsequent steps use respective IDs
- Chain stops at first mismatch between targets (comparing subsequent steps after divergence produces noise)

### Link Creation vs Free Transitions

Understanding Schemathesis's state machine behavior is important for interpreting chain output:

**Link Creation (Inference)** — Schemathesis has built-in algorithms that automatically create links between operations even when not explicitly defined in the spec:
- Parameter name matching: `POST /users` returns `{id: 123}` and `GET /users/{userId}` exists → Schemathesis infers a link
- Location headers: `POST /resources` returns `Location: /resources/abc` → Schemathesis infers a link to `GET /resources/{id}`

api-parity **disables these inference algorithms** (see `_create_explicit_links_only_config()` in case_generator.py) because it only tests explicit OpenAPI links defined in the spec.

**Free Transitions** — Even with inference disabled, Schemathesis's state machine can still transition between any operations. The state machine explores the API by calling various operations regardless of links. Links only provide **variable passing** — they tell Schemathesis "when you call operation B after A, use values from A's response to fill B's parameters."

Without a link, Schemathesis can still call B after A, but generates random parameter values instead of extracting them from A's response.

**"Unknown Link" in Output** — When chains show "via unknown link (not in spec)", this is normal. It means Schemathesis transitioned between operations without using an explicit link. The state machine made a free transition, not a linked one.

**Implications for Coverage:**
1. Running more chains improves link coverage (probabilistic exploration)
2. Operations reachable only via specific links may be undertested
3. Specs with incomplete link definitions will have gaps in stateful testing

See DESIGN.md "Explicit Links Only for Chains" for the rationale behind disabling inference.

### Coverage-Guided Seed Walking

When `--seed` is provided, the CLI walks seeds (seed, seed+1, seed+2, ...) to accumulate chains. **Stopping is coverage-guided**: seed walking continues until the coverage target is met, then stops.

The coverage target is defined by two parameters:
- **`--min-hits-per-op N`** (default: 1) — each linked operation must appear in at least N unique (deduplicated) chains.
- **`--min-coverage P`** (default: 100) — P% of linked operations must meet the min-hits-per-op threshold.

Common configurations:

| Configuration | Meaning | Use case |
|---|---|---|
| `--min-hits-per-op 1 --min-coverage 100` | Every linked op in at least 1 chain (default) | Quick coverage check |
| `--min-hits-per-op 5 --min-coverage 100` | Every linked op in at least 5 unique chains | Deeper testing with diverse inputs |
| `--min-hits-per-op 5 --min-coverage 80` | 80% of linked ops at 5+ chains | Tolerates hard-to-reach operations |

The stopping conditions are checked in priority order:
1. **Coverage met** — min_coverage% of linked operations have min_hits_per_op hits (primary goal)
2. **Max chains** — accumulated `--max-chains` unique chain sequences (secondary limit, if set)
3. **Plateau** — 20 consecutive seeds produced no new unique chains, and at least one seed previously contributed (search space likely exhausted)
4. **Max seeds** — tried 100 seeds without meeting the above (hard safety limit)

When `--min-hits-per-op > 1` and `--max-chains` is not explicitly set, the chain count limit is removed (unlimited), so seed walking is driven entirely by the coverage depth target.

A "hit" counts the number of unique (deduplicated) chains containing an operation, not the number of times the operation appears within a single chain. Chain deduplication uses the operation-ID signature (the ordered sequence of operation IDs in the chain).

Coverage tracking uses `CaseGenerator.get_linked_operation_ids()` to know the target set. Operations are classified as:
- **Linked** — participates in at least one OpenAPI link (source or target). These get state machine rules and are reachable via chains.
- **Orphan** — no link involvement at all. Invisible to the state machine. Only testable via `--ensure-coverage`, which runs single-request tests with random parameters.

Progress is printed during seed walking:
```
# Default (min_hits_per_op=1):
  Seed 42: 150 chains, 12/14 linked operations covered
  Seed 43: +47 new chains, 14/14 linked operations covered
  Full linked coverage in 2 seed(s) (197 unique chains)

# With --min-hits-per-op 5:
  Seed 42: 150 chains, 8/14 ops at 5+ hits
  Seed 43: +47 new chains, 14/14 ops at 5+ hits
  Coverage target met in 2 seed(s) (197 unique chains, all at 5+ hits)
```

See TODO.md "Chain Coverage: Behavior and Spec Design Guidance" for empirical data on how many seeds different spec sizes require.

---

## Data Flow

```
OpenAPI Spec ──→ Schemathesis ──→ RequestCase/ChainCase
                                         │
                    ┌────────────────────┴────────────────────┐
                    ▼                                         ▼
              Target A                                   Target B
              (execute)                                  (execute)
                    │                                         │
                    └────────────────────┬────────────────────┘
                                         ▼
                              Compare (rules + CEL)
                                         │
                         ┌───────────────┴───────────────┐
                         ▼                               ▼
                      Match                          Mismatch
                   (log only)                    (write bundle)
```

---

## Testing

Mock FastAPI server (`tests/integration/mock_server.py`) with two variants (A = standard, B = controlled differences).

**Key fixtures:**
- `tests/fixtures/test_api.yaml` — OpenAPI spec
- `tests/fixtures/comparison_rules.json` — Comparison rules
- `tests/conftest.py` — Pytest fixtures

**Test layers:**
- Unit tests: `tests/test_*.py` (`@pytest.mark.unit`)
- Integration tests: `tests/integration/` (`@pytest.mark.integration`)

**Always run tests with:** `python -m pytest tests/ -x -q --tb=short`
