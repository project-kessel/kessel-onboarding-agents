---
name: onboarding-schema-design
description: >
  Phase 2 schema design for Kessel service onboarding. Reads a ServiceProfile
  from the interview skill, conducts a short follow-up Q&A for reporter and
  permission naming details, then generates draft schemas. Permissions-only
  services get a single Starlark file for starlark-unified-schema; services that
  define their own resource type get the legacy pair (inventory-api JSON Schema +
  rbac-config KSL). Both get permissions.json + roles.json.
  All output is local files — no Jira or external writes.
---

# Onboarding schema design

## When to use

- After a service's onboarding interview is complete (Phase 0/1) and before Phase 2 schema modeling begins — gives the team a head start on resource and permissions schemas.
- Only when a codebase reference (repo URL, local path, or archive) is available — this skill stops and asks for one if it's missing, since schema generation without code access produces output that needs too much manual correction to be useful.

## What this skill does

Takes a completed ServiceProfile from the interview skill and generates the schema files a service needs for Kessel integration. **Which files depends on whether the service onboards permissions only, or also defines its own resource type** — see Step 1.5 for the eligibility rule.

**Permissions-only services (the common case — default to this when eligible):**

1. **Unified schema** — a single `schema/{app}.star` Starlark file for [starlark-unified-schema](https://github.com/project-kessel/starlark-unified-schema), which compiles to the downstream KSIL. No hand-authored `.ksl`, no inventory-api JSON Schema.
2. **RBAC registration** for rbac-config — `permissions.json` + `roles.json`

**Services that define a resource type / report to inventory:**

1. **Resource schemas** for inventory-api — `config.yaml` + JSON Schema files per resource type
2. **Permissions schemas** for rbac-config — `.ksl` file + `permissions.json` + `roles.json`

Conducts a short follow-up Q&A to fill in details the interview defers to Phase 2 (reporter naming, v2 permission names, reporter-specific fields, cross-service dependencies).

Does **not** create PRs, Jira issues, or any external resources. All output is local files under `artifacts/schemas/{slug}/`.

## Inputs

| Input | Required | Source |
|-------|----------|--------|
| ServiceProfile JSON path | yes | Interview output or `--profile` flag |
| `codebase_ref` | **yes** | From profile `interview.codebase_ref` or `--codebase_ref` flag |
| `rbac_config_path` | no | Local path to rbac-config repo root. Used by Step 8.5 for permissions/roles structural validation and the end-to-end KSL compile, and for the existing-namespace check (Step 0). Auto-discovered when omitted — see **Locating the companion repos**. |
| `unified_schema_path` | no | Local path or git URL to the `starlark-unified-schema` repo root. Used on the unified path for the existing-namespace check (Step 0), extension signature cross-check (Step 5A), and the interpreter build (Step 8.5). Auto-discovered when omitted — see **Locating the companion repos**. |
| `output_dir` | no | Default `./artifacts/schemas/{slug}/` |
| `test_mode` | no | When `true`, activates the Kessel blindfold and routes output to `{artifacts_dir}/test/{slug}/schemas/` |

## Prerequisites

- ServiceProfile must have `asset_types[]`, `v1_permissions`, and `patterns[]` populated (run the interview skill first)
- `dedup.status` should not be `duplicate_found`
- **Codebase access is required.** The service's source code provides essential context for resource type modeling, reporter field definitions, and permission mapping. If `interview.codebase_ref` is null and `--codebase_ref` is not provided, **stop and ask** for a repo URL, local path, or archive before proceeding. Do not attempt to generate schemas without codebase analysis — the output would require too much manual correction to be useful.

## Test mode

When `test_mode = true` (set via `--test-mode` flag or passed from the interview agent):

**Banner:** Display `⚗️ TEST MODE — Existing Kessel schemas and implementation will be ignored. Outputs written to artifacts/test/{slug}/schemas/`.

**Output routing:** Write all artifacts to `{artifacts_dir}/test/{slug}/schemas/` instead of `{artifacts_dir}/schemas/{slug}/`.

**Codebase blindfold — ignore during Step 0 analysis:**

| What to ignore | Examples |
|---|---|
| Existing KSL files for this service | Any `.ksl` in `rbac-config/configs/*/schemas/src/` matching the service namespace |
| Existing Starlark schema sources for this service | Any `schema/{app}.star` or `schema/*/reporters/{reporter}/*.star` in `starlark-unified-schema` matching the service namespace, and any matching `{app}.json` KSIL in `rbac-config/configs/*/schemas/src/` |
| Existing inventory-api resource schema dirs | Any `data/schema/resources/{type}/` dirs for this service's asset types |
| Existing Kessel permission class definitions | `KesselPermission`, `KesselResourceType`, v2 permission name constants |
| Existing Kessel client code | `lib/kessel.py`, `ClientBuilder` setup, `Check`/`CheckBulk` call sites, `kessel.rbac.v2.list_workspaces()` (Kessel SDK — distinct from `/api/rbac/v2/workspaces/` RBAC REST calls which are kept) |
| `migrated_apps.lst` entries for this service | Treat the service as not yet migrated |

**Still analyse — derive schemas from pre-Kessel signals:**

Every service onboarding will already be using the RBAC v1 service — read all of that integration code, not just enums and constants.

| What to keep | Why |
|---|---|
| Domain model classes, DB columns | Source of reporter-specific JSON Schema fields |
| **All RBAC service integration code (v1 and v2)** | The migration surface — read both v1 and v2 fully |
| v1 RBAC enums/constants | `RbacPermission`, `RbacResourceType` — the v1 permission surface |
| v1 RBAC middleware and permission-checking logic | Full middleware file — reveals the complete permission enforcement model |
| v1 RBAC client calls | `RBAC_ROUTE`, `get_rbac_filter()`, any function calling `/api/rbac/v1/access/` |
| v2 RBAC REST API calls | `get_rbac_workspace_by_id()`, `get_rbac_workspaces()`, `RBAC_V2_ROUTE`, any direct call to `/api/rbac/v2/workspaces/` — the RBAC service's own workspace API, not Kessel. Reveals whether the service already models workspace/group concepts. |
| Existing rbac-config permissions/roles files for this service | `permissions/{app}.json`, `roles/{app}.json` — the definitions being migrated into KSL |
| API resource names and endpoint handlers | Confirms asset type scope and permission surface |
| `patterns[]` rationale annotations from the interview | If the interview annotated an asset type as "uses existing rbac.workspace type — do NOT generate a public type", respect that instruction in Step 1 classification — do not generate a `public type` or inventory-api resource schema for that asset type |

**Reporter name in test mode:** Since existing Kessel client code is ignored, the reporter name cannot be inferred from namespace config. Ask the reporter Q&A question cold (Step 2) for all asset types that need a resource schema.

## Configuration

Read `~/.config/kessel-onboarding/config.json` for `artifacts_dir`. If missing, direct the user to [docs/configuration.md](../../docs/configuration.md).

`rbac_config_path` and `unified_schema_path` may also be set in that config file. A configured
value wins over auto-discovery.

## Locating the companion repos

`rbac-config` and `starlark-unified-schema` drive most of Step 8.5. When a path is not supplied
and not in config, search for it — do not fall through to "unvalidated" after two guesses. A
checkout that exists but goes unfound silently downgrades every validation that depends on it,
which is worse than not having one: the output looks equally finished either way.

Search, in order, stopping at the first hit that contains the expected marker file
(`schemas/permissions.schema` for rbac-config; `schema/kessel.star` for starlark-unified-schema):

1. The configured value, then the CLI flag.
2. Siblings of the service codebase and of this plugin's repo: `../{repo}`, `../../{repo}`.
3. Common checkout roots: `~/dev/{repo}`, `~/src/{repo}`, `~/git/{repo}`, `~/Projects/{repo}`,
   `~/Projects/*/{repo}`, `~/go/src/github.com/project-kessel/{repo}`.
4. A bounded filesystem search when the above miss — e.g.
   `find ~ -maxdepth 4 -type d -name {repo} -not -path '*/.*' 2>/dev/null`.

**If still not found, ask before proceeding:** "I could not find a local `{repo}` clone, so
{named checks} will be skipped. Path to one, or continue without those checks?" Report the
resolved paths in the Step 0 tool preflight so the user can correct a wrong guess early. Only
after the user declines should a check be reported as ⏭️ Unvalidated.

## Execution

### Step 0 — Load profile, validate codebase access, and load reference

Read the ServiceProfile JSON. Validate:

- `asset_types[]` is non-empty
- `v1_permissions.items` is non-empty (or explicit "unknown" flagged)
- `patterns[]` is non-empty and every `asset_types[]` entry appears in exactly one pattern's `asset_types[]`

**Codebase access gate:** Resolve `codebase_ref` from the profile's `interview.codebase_ref` field or the `--codebase_ref` flag. If neither is set, **stop and ask**: "Schema design requires access to the service's source code. Please provide a GitHub/GitLab URL, local path, or archive."

Once `codebase_ref` is available, attempt to access it. If access fails (private repo, no matching tool, unreadable path), **stop and report the error** — do not fall back to asking questions cold. The user must resolve access before continuing.

**URL inputs — clone before reading:** For each path input (`codebase_ref`, `rbac_config_path`, `inventory_api_path`, `unified_schema_path`): if the value is a GitHub or GitLab URL (contains `github.com` or `gitlab.com`), clone the repository to a local temp directory (`work/codebase/`, `work/rbac-config/`, `work/inventory-api/`, `work/unified-schema/` respectively) before any analysis. Do **not** fetch individual files via URL — rate limits, private repo auth, blob URL normalization, and lack of directory traversal make URL fetching unreliable. Use the local clone path for all subsequent reads within this skill run. If cloning fails, **stop and report the error** — do not fall back to URL fetching.

**Existing namespace check — non-test mode only:** Before generating any schema source, check **both** repos for an existing definition of the target namespace:

1. `{rbac_config_path}/configs/stage/schemas/src/` — look for `{namespace}.ksl` or `{namespace}.json`. A `.json` here may be generated KSIL released from starlark-unified-schema rather than hand-authored; check the unified-schema repo before assuming it is editable in place.
2. `{unified_schema_path}/schema/` — look for `{namespace}.star` at the top level, and for `{namespace}` as a reporter under `schema/*/reporters/{namespace}/`.

If found in either:
1. Read the file in full.
2. Generate only **additive** content — do not re-declare types, relations, or extensions already present in the existing file. Identical extension calls are deduplicated by the Starlark interpreter, but re-declaring them is still noise in review.
3. Note in the generated README which declarations were omitted because they already exist, and which file they live in.
4. **If the namespace already exists as Starlark, stay on the unified path** regardless of the Step 1.5 eligibility verdict, and generate an additive `{app}.star` edit. Do not introduce a competing hand-authored `.ksl` for a namespace already authored in Starlark — KSL is not forward-compatible with Starlark extensions.

In test mode, skip this check (the Kessel blindfold applies to existing KSL and Starlark schema files alike).

When access succeeds, perform initial codebase analysis before starting the Q&A:

| What to look for | Where to look |
|---|---|
| Domain models / resource types | Model classes, DB migrations, API resource definitions, protobuf messages |
| Reporter-specific fields | **Primary:** actual `ReportResource` call sites — outbox writers, gRPC client code, event publisher payloads. **Secondary (only when no call sites found):** DB columns, API response schemas, serializers, marshmallow/pydantic schemas, protobuf messages |
| Existing Kessel SDK usage | `kessel-sdk` imports, `ClientBuilder` calls, permission constants, `KesselPermission` classes |
| Existing permission definitions | rbac-config references, permission YAML/JSON, `@access` decorators |
| Service namespace / reporter name | App config, Kessel client setup, ClowdApp config |
| Cross-service dependencies | Stacked `@access` decorators, imports from other services' permission modules |

Carry all analysis results into Steps 1–3 as drafts for the confirm-or-correct pattern. **Never invent file contents** — only draft a value when the agent actually read a matching file.

Check for a schema-context snapshot at `{artifacts_dir}/profiles/{slug}-schema-context.md`. If present, this means the user deferred schema design from a prior interview session — load the snapshot for additional context (interview findings, codebase analysis notes, open questions). The snapshot supplements the profile but the profile JSON is always authoritative for field values.

Read [reference.md](reference.md) for schema format templates and naming conventions.

**Tool preflight:** Before generating any files, check which validators are available in the session environment and report their status. This determines what validation can be run in Step 8.5.

| Tool | Check command | Used for |
|---|---|---|
| `go` + `unified_schema_path` | `which go` and the resolved `unified_schema_path` | Building the Starlark interpreter to compile the generated `.star` (unified path) |
| `ksl` binary | `which ksl \|\| ls $GOBIN/ksl \|\| ls ~/go/bin/ksl` | KSL syntax + import check (legacy path) |
| `jq` | `which jq` | JSON syntax validation of all `.json` files |
| `python3` + `jsonschema` | `python3 -c "import jsonschema"` | Structural validation of permissions.json/roles.json against rbac-config schemas; draft-07 meta-validation of inventory-api JSON Schema files |

If `go` or `unified_schema_path` is unavailable, note: "Starlark compile check unavailable — clone https://github.com/project-kessel/starlark-unified-schema, run `make build-interpreter` (requires Go), then re-run schema-design or validate manually with `make build-shipped-schema`."

If `ksl` is not found, note: "KSL syntax check unavailable — install with `make init` in the rbac-config repo (requires Go), then re-run schema-design or manually validate with `make ksl-test-schema-stage`."

Do not block generation on missing tools — report availability and proceed. Validation happens in Step 8.5 after files are written.

### Step 1 — Classify each asset type

`patterns[]` is the sole authoritative source for classification. For each entry in `asset_types[]`, determine which schema artifacts it needs based on its matched pattern:

| Pattern | Needs inventory-api resource schema? | Needs KSL `public type` definition? |
|---|---|---|
| `native` or `native-ws-list` | Yes (when `inventory_migration_required = true`) | Yes — `public type` with workspace relation |
| `default-workspace` | Yes (when `inventory_migration_required = true`) | **Yes** — `public type` with workspace relation |
| `root-workspace` | No | No — workspace-level permissions only |
| `org-level` | No | No — workspace-level permissions only |

**Why `default-workspace` requires a `public type`:** When resources are reported to inventory-api, the consumer always writes a workspace relationship tuple of the form `{namespace}/{type}:{id}#workspace@rbac/workspace:{workspace_id}` into SpiceDB. SpiceDB will reject this write with `object definition not found` if the type is not declared in the schema. This is required regardless of whether the application calls `Check` on the resource directly or on the default workspace — SpiceDB must know the type exists to store the tuple.

If the interview narrative summary notes that an asset type "maps to rbac.workspace" (from the Group 5 ownership follow-up) but its pattern is `native` or `native-ws-list`, that is a contradiction — pause and ask the EM to confirm which is correct before proceeding. Do not silently override the pattern; pattern classification and platform-type ownership must agree.

**"New type vs workspace extension" — ask when language is ambiguous:** If the interview narrative uses language like "extends the workspace hierarchy," "workspace-aware," or "workspace-scoped" for an asset type without explicitly confirming it is a new standalone resource type, ask before generating: "Is `{asset_type}` a new resource type that will exist alongside workspaces (needs a `public type` block), or will it attach additional relations to the existing `rbac.workspace` type (needs a `public extension` on workspace)?" These require completely different KSL outputs and cannot be inferred from the description alone. Record the EM's answer as a classification annotation before proceeding.

Present a classification table to the EM/tech lead for confirmation before proceeding.

Asset types matched to `root-workspace` or `org-level` do not get inventory-api resource schemas — they use the existing `rbac.workspace` type for permission checks and do not report resources to inventory.

Asset types matched to `native`, `native-ws-list`, or `default-workspace` but with `inventory_migration_required = false` also skip resource schema and KSL type generation — flag this as a follow-up for when the team is ready to report to inventory.

**Record this as deferral, not absence.** An asset type in this state still means the service
**owns a resource type**; it has only postponed declaring it. Annotate it
`owns_resource_type = true, declaration_deferred = true` and carry that into Step 1.5, which
treats "owns a resource type" and "needs it declared now" as two separate tests. Do not let the
"No" in the `Needs KSL public type definition?` column stand in for "this service has no
resource type" — that conflation routes resource-defining services onto the unified path.

### Step 1.5 — Choose the schema source: unified Starlark or legacy KSL

Decide once, for the whole service, which schema generation to target. Read the
[Unified schema (Starlark)](reference.md#unified-schema-starlark--default-for-permissions-only-services)
section of reference.md before applying this rule.

Apply **two independent tests**. Do not collapse them — the Step 1 table's
`Needs KSL public type definition?` column answers only the second one.

**Test 1 — does the service own a resource type?** Yes if **any** asset type matched `native`,
`native-ws-list`, or `default-workspace`, *regardless of `inventory_migration_required`*. No only
when every asset type matched `root-workspace` or `org-level` — those use the existing
`rbac.workspace` type and the service declares nothing of its own, ever.

**Test 2 — does that type need declaring now?** Yes when `inventory_migration_required = true`
for any such asset type.

| Owns a resource type? | Declaration needed now? | Verdict |
|---|---|---|
| **No** | — | **Unified — default to this.** Genuinely permissions-only. |
| **Yes** | **Yes** | **Legacy.** Not eligible. |
| **Yes** | No — deferred | **Gated — ask the EM** (see below). Default to legacy. |

| Verdict | Generate | Skip |
|---|---|---|
| **Unified** | `{app}.star` (Step 5A), `permissions.json` (Step 6), `roles.json` (Step 7) | Step 4 (inventory-api resource schemas), Step 5B (KSL) |
| **Legacy** | inventory-api resource schemas (Step 4), `{namespace}.ksl` (Step 5B), `permissions.json`, `roles.json` | Step 5A |

**Why a resource-defining service does not simply default to unified.** Declaring a resource type
in Starlark is supported (`resource()`), but delivering one is not yet routine: inventory-api must
consume the generated JSON Schema for that type, and the repo's `KSL_RELEASE_FILES` allowlist
currently ships only the `features` namespace. Those are business and delivery prerequisites, not
a limitation of the DSL. Until they are in place, a service that owns a resource type belongs on
the legacy path even when its permissions alone would compile cleanly as Starlark.

**The gated case — resource type owned but declaration deferred.** The `{app}.star` would be valid
today, because it carries only permissions. The cost is deferred, not avoided: when the team does
switch inventory reporting on, the namespace needs a `resource()` declaration, and at that point
it hits the delivery prerequisites above. Ask:

> "`{service}` owns the `{asset_type}` resource type but has deferred inventory migration, so
> nothing needs declaring yet. A unified Starlark file would work today. But when you switch
> reporting on, `{asset_type}` needs a `resource()` declaration — and that path needs
> inventory-api to consume the generated JSON Schema plus a change to the release allowlist,
> neither of which is in place yet. The legacy pair keeps you on the supported delivery path.
> Which do you want?"

Also state the immediate consequence if the EM chooses unified: any `ReportResource` /
`DeleteResource` call already present in the service code stays non-functional, because the type
is registered nowhere. Record the EM's choice and the reason.

Overrides, in precedence order:

1. **Namespace already authored in Starlark** (found by the Step 0 existing-namespace check) →
   unified path, additive, regardless of eligibility. KSL is not forward-compatible with Starlark
   extensions, so a namespace must not be split across both.
2. **Namespace already hand-authored as `.ksl` in rbac-config** and the service is eligible →
   ask the EM: "`{namespace}.ksl` already exists in rbac-config. Add these permissions to the
   existing KSL file, or migrate the namespace to a Starlark `{app}.star` in
   starlark-unified-schema? Migrating moves the whole namespace at once — all existing
   declarations must come along, and the `.ksl` is removed in the same change." Default to adding
   to the existing `.ksl` unless the EM opts into the migration; a partial move produces two
   sources for one namespace.
3. **Legacy verdict** → legacy path. Record in the README that `resource()` in the unified schema
   is the forward direction for resource-defining services, and the team should confirm the
   current delivery path with the Kessel team before hand-authoring the next change.

**Unified** and **Legacy** verdicts are stated, not asked — one line to the EM before continuing:

> Schema source: **unified Starlark** (`schema/notifications.star`) — every asset type is
> `root-workspace` or `org-level`, so this service declares no resource type of its own.

> Schema source: **legacy pair** (`inventory-api/host/` + `hbi.ksl`) — `host` is a service-owned
> resource type with inventory migration required.

The **gated** verdict is the only one that asks. Having asked, state the resulting verdict the
same way, naming the EM's choice as the reason.

Record the verdict as `schema_source` (`unified` or `ksl`); Steps 4–9, the README, and
`migrate-context.md` all branch on it.

### Step 2 — Reporter Q&A (one question per turn per asset type needing a resource schema)

**Ask one question at a time and wait for the answer before asking the next.** Never combine multiple questions into a single message — this applies on both Claude and Codex. For each asset type classified as needing an inventory-api resource schema in Step 1, work through the following questions one at a time:

1. **Reporter name** — "What short name identifies your service as a reporter for `{asset_type}` resources? This becomes the reporter namespace in inventory-api (e.g. `hbi` for Host Based Inventory, `acm` for Advanced Cluster Management, `notifications` for Notifications). Must be lowercase, no hyphens."

2. **Reporter-specific fields — payload, not domain model:** "What fields does your service write into the `Reporter` struct of a `ReportResource` gRPC call for each `{asset_type}`? These are **not** all fields on the domain model or API response — reporter schemas are deliberately minimal. Typically a small set of correlation identifiers (e.g. satellite_id, subscription_manager_id, insights_id for HBI hosts) that other services use to cross-reference resources." Draft candidate fields from actual `ReportResource` call sites in the codebase (outbox writers, gRPC client code) rather than domain model classes or API serializers. If you cannot find actual reporting code, ask explicitly: "What fields do you include in the reporter section of a ReportResource call — just the identifiers or display fields sent to Kessel, not the full object?" For each confirmed field, collect:
   - Field name (snake_case)
   - Type: `string`, `number`, `integer`, `boolean`, `array`, or `object`
   - Required or optional
   - Any constraints: enum values, format (`uuid`, `date-time`, `uri`), pattern (regex), maxLength
   - Whether it can be null (adds `oneOf` with null type)

3. **Common representation fields** — "Does your `{asset_type}` need any common fields beyond `workspace_id`? (Common fields are shared across all reporters for this resource type. Most services only need `workspace_id`.)"

If `codebase_ref` produced model/schema analysis during the interview, draft answers from it (same confirm-or-correct pattern — never auto-accept). Look for:

| Signal | Where to look |
|---|---|
| Reporter name | Service slug, app config, or existing Kessel SDK client setup |
| Reporter fields | Actual `ReportResource` call sites (outbox writers, gRPC client code) — **not** domain model classes or API serializers |
| Common fields | Fields shared across different data sources for the same resource |

**Inferred types not in `asset_types[]` — require EM gate:** If codebase analysis reveals a resource type not listed in the profile's `asset_types[]` (e.g. an `assignment` type implied by permissions found in the codebase), do **not** add it to the generated schemas without EM confirmation. Ask: "I found evidence of a `{type}` resource in the codebase — should it be added as an inventoried Kessel asset type? If yes, it will be added to `asset_types[]` and given a resource schema and KSL type." Only proceed after explicit EM confirmation; update the profile's `asset_types[]` to match.

### Step 3 — Permission naming Q&A

**Step 3a — Namespace and file consolidation**

Ask: "What namespace should your schema use? Convention is a short lowercase identifier (hyphens become underscores). Examples: `hbi`, `notifications`, `content_sources`, `compliance`."

If `codebase_ref` analysis found Kessel SDK usage with a namespace, draft the answer.

The answer is load-bearing on both paths, in slightly different ways:

- **Unified path** — the namespace is the `reporter` argument passed to every extension wrapper **and** the `.star` file name stem (`schema/{namespace}.star`), which determines the output KSIL file (`{namespace}.json`). These three must agree or the app's references scatter across namespaces.
- **Legacy path** — the namespace is the `namespace` header of `{namespace}.ksl`.

Either way it is distinct from `app`, which must match the rbac-config permissions JSON filename.

**Multi-namespace consolidation:** If `v1_permissions.items` spans more than one v1 app namespace (e.g. both `inventory:*` and `staleness:*`), ask: "Are all of these v1 app namespaces owned and operated by the same deployable service? If yes, should they be consolidated into a single schema file under one namespace, or kept in separate files?" The answer determines whether to generate one combined file or one per namespace.

**Default:** If the EM confirms the same service owns all namespaces and does not specify, generate a single schema file using the primary namespace and consolidate secondary namespace declarations at the top of that file with a comment. Do not generate separate schema files for secondary namespaces unless the EM explicitly requests it or the namespaces are owned by different deployable services.

On the unified path the same consolidation applies, and it is purely about the `app` argument — one `{primary_namespace}.star` file with a single `reporter("{primary_namespace}")` declaration, and the secondary app's calls differing only in their `app` value (e.g. in `hbi.star`: `add_v1_based_permission("staleness", "staleness", "read", "staleness_staleness_view")` alongside the `inventory` calls). Do **not** override `reporter=` per app; that splits one service's output across two KSIL files.

**Step 3b — V2 permission name mapping**

**Check for existing v2 name evidence before proposing:** Before applying the naming convention, search the codebase and any available context for existing v2 permission names: Kessel SDK permission constants or enums, feature flag names referencing the permission (e.g. `hbi.rbac-v2`), prior KSL files, or migrate-context notes. If an existing v2 name is found, use it — do not rename to match convention. Apply the convention-derived name only when no existing name is found, and ask for explicit EM confirmation before finalizing any name that differs from what the convention would produce.

Present a proposed mapping table derived from `v1_permissions.items` using the naming convention `{app}_{resource_singular}_{action}`:

| v1 action | v2 action mapping |
|---|---|
| `read` | `view` |
| `write` | Ask: "Does `write` cover update, delete, move, or a combination? List which." |
| `create` | `new` |
| `delete` | `remove` or `delete` |
| `*` | `admin` (or expand to individual permissions) |

For each v1 permission, propose the v2 name and ask for confirmation **one permission at a time** — do not present the entire mapping table as a single prompt. Wait for confirmation on each before moving to the next. Example of a single-question turn:

```
v1: inventory:hosts:read   → v2: inventory_host_view          ✓ confirm?
v1: inventory:hosts:write  → v2: inventory_host_update         ✓ confirm?
                              → v2: inventory_host_delete       (if write includes delete)
                              → v2: inventory_host_move         (if write includes move)
```

**Step 3c — Cross-service dependencies**

Ask: "Do any of your permissions require the user to also have a permission from another service? For example, viewing patch results requires `inventory:hosts:read`. If yes, list which of your permissions depend on which external permission."

This determines whether the KSL file needs:
- `@rbac.add_contingent_permission(first, second, contingent)` calls
- `import hbi` and `@hbi.expose_host_permission(v2_perm, host_perm)` calls (for host-scoped permissions)

**Step 3d — Extension point (only for services defining `public type` resources)**

If any asset type requires a KSL `public type` definition (native, native-ws-list, or default-workspace pattern with inventory migration), ask:

> "Will other services in the platform need to check permissions on individual `{asset_type}` records your service manages — not just 'does the user have permission in this workspace', but 'does the user have permission on this specific `{asset_type}`?' If yes, your KSL needs a public extension so those services can scope their own permissions to your resource instances."

**Policy:**
- EM says **yes** → include `expose_{asset_type}_permission`.
- EM says **no** → omit.
- EM is **unsure** → omit. New services have no existing dependents; a missing extension does not cause KSL compilation failures. Note in the generated README that the extension can be added later if other services need to scope permissions to individual `{asset_type}` objects.

### Step 4 — Generate inventory-api resource schemas

**Skip this step entirely when `schema_source = unified`.** A permissions-only service reports nothing to inventory, so there is no resource schema to generate. Note the skip and its reason in the README (Step 8).

For each asset type needing a resource schema, generate the directory tree under `{output_dir}/inventory-api/`:

```
{asset_type}/
  config.yaml
  common_representation.json
  reporters/{reporter_name}/
    config.yaml
    {asset_type}.json
```

**config.yaml** (resource level):
```yaml
resource_type: {asset_type}
resource_reporters:
  - {reporter_name}
```

**common_representation.json**:
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "workspace_id": { "type": "string" }
  },
  "required": [
    "workspace_id"
  ]
}
```
Add any additional common fields from Step 2.

**reporters/{reporter_name}/config.yaml**:
```yaml
resource_type: {asset_type}
reporter_name: {reporter_name}
namespace: {reporter_name}
```

**reporters/{reporter_name}/{asset_type}.json**:
JSON Schema draft-07 from Step 2 reporter-specific fields. For nullable fields, use `oneOf` with null:
```json
{
  "field_name": {
    "oneOf": [
      { "type": "string", "format": "uuid" },
      { "type": "null" }
    ]
  }
}
```

### Step 5A — Generate the unified Starlark schema (when `schema_source = unified`)

Generate `{output_dir}/starlark-unified-schema/schema/{namespace}.star`. Skip Step 5B.

**Read the current wrapper signatures first — this step has no signature table of its own, by
design.** The wrappers live in the `starlark-unified-schema` repo and change there. A copy of
their signatures in this file is a copy that goes stale without anything failing until a
generated `.star` does not build. Resolve them, in this order:

1. `{unified_schema_path}/schema/API.md` — generated from the source docstrings by `make docs`.
   Authoritative and always current with the clone.
2. https://github.com/project-kessel/starlark-unified-schema/blob/main/schema/API.md — same file,
   when no local clone resolved.
3. https://project-kessel.github.io/docs/building-with-kessel/how-to/design-permissions/ — the
   how-to, with worked declarations for each wrapper.

If none is reachable, **say so and stop** rather than generating from memory; a wrong arity
compiles in review but fails the build. Read [reference.md](reference.md#unified-schema-starlark--default-for-permissions-only-services)
for the KSL→Starlark translation table and the gotchas — the migration mapping this skill owns,
as distinct from the DSL itself.

**Structure:**

```python
load("extensions/rbac.star", {only the wrappers actually used, each as a quoted name})
{load("extensions/hbi.star", "expose_host_permission")  — only when exposing host permissions}

reporter("{namespace}")

{extension calls, grouped by comment block: # App: {app} - Resource: {resource}}
```

No `version` line and no `namespace` line — `reporter("{namespace}")` carries that, declared once
near the top, before any extension call.

**Extension selection** — same decision as the legacy path, different call syntax:

| Situation | Wrapper |
|---|---|
| Standard v1→v2 migration (most common) | `add_v1_based_permission` |
| Permission that is v1-only and being deprecated | `add_v1only_permission` |
| Permission where v1 and v2 names are identical | `add_unified_permission` |
| Permission contingent on another service's permission | `add_contingent_permission` |
| Host-scoped permission (from `extensions/hbi.star`) | `expose_host_permission` |

Take each one's parameter list from API.md.

**Generation rules — read before writing any calls:**

1. **Declare `reporter("{namespace}")` once per file**, and make `{namespace}` equal the file name stem. A reporter that does not match the file name emits references into a KSIL file nobody ships. The default is file-scoped: it does not carry across `load()`, and a second `reporter()` call in the same file is an error.
2. **Do not pass the reporter as a positional argument.** Every wrapper accepts a keyword-only `reporter=` override, but a permissions-only file should use the file-level default rather than repeating it per call — including calls for a secondary app namespace (Step 3a), which differ only in their `app` value.
3. **Domain arguments are positional string literals.** Not KSL's `app:'x'` keyword form. Every parameter value must be a string.
4. **Do not declare permissions owned by `rbac.ksl`** (`rbac_workspace_edit`, `rbac_workspace_create`, `rbac_workspace_delete`, `rbac_workspace_move`). Same rule as the legacy path: they belong in `permissions.json` and `roles.json` only.
5. **Do not emit a `resource()` declaration.** If the Step 1 table called for a `public type`, the service is not eligible for this path — go back to Step 1.5.
6. **Discard return values.** The accessor a wrapper returns is only needed to wire a permission into a `resource()`. Assigning it to an unused variable is noise; call the wrapper as a statement.
7. **Do not repeat an identical call.** The interpreter deduplicates identical `(reporter, name, params)` tuples silently, so a duplicate is invisible at build time but still wrong in review.
8. **Starlark, not Python** — comments use `#`, no `import`, no f-strings, no classes.

**Arity is checked at build time; extension existence is not.** The Step 8.5 compile check catches
a wrong parameter list. It cannot catch a misspelled extension *name* or namespace — those emit a
reference that only fails later, in rbac-config's SpiceDB validation. Cross-check names against
`{unified_schema_path}/schema/extensions/rbac.star` when a clone resolved, and flag in Step 9 when
it did not.

**Also generate the Makefile change the PR needs.** Two edits, both required: `{namespace}.star`
goes in `SHIPPED_SCHEMA_FILES` (paths relative to `schema/`, so a permissions-only file is just
the file name) and `{namespace}.json` — the **output** KSIL, named by the `reporter("{namespace}")`
declaration — in `KSL_RELEASE_FILES`. Without the first the file is never compiled for release;
without the second the KSIL is never shipped to rbac-config.

**When `unified_schema_path` resolved — write a real patch**,
`{output_dir}/starlark-unified-schema/Makefile.patch`, produced by diffing an edited copy of that
clone's `Makefile`. **Never hand-write the diff**: `SHIPPED_SCHEMA_FILES` gains an entry whenever
another service onboards, so context lines and line numbers are only correct for the commit they
were taken from. Generate it mechanically:

```bash
rm -rf /tmp/makefile-patch && mkdir -p /tmp/makefile-patch/a /tmp/makefile-patch/b
cp {unified_schema_path}/Makefile /tmp/makefile-patch/a/Makefile
cp {unified_schema_path}/Makefile /tmp/makefile-patch/b/Makefile
# Edit /tmp/makefile-patch/b/Makefile only — two changes:
#   1. SHIPPED_SCHEMA_FILES: add a trailing ` \` to the current last entry, then a new
#      tab-indented line `{namespace}.star` (tab, not spaces — it is a make continuation).
#   2. KSL_RELEASE_FILES: append ` {namespace}.json` to the existing space-separated value.
cd /tmp/makefile-patch && diff -u a/Makefile b/Makefile > {output_dir}/starlark-unified-schema/Makefile.patch
```

`a/` and `b/` are deliberate — they make the patch apply with `git apply` or `patch -p1` from the
repo root. Prepend a short comment header to the file (leading `#` lines are skipped by both
tools) recording what it was generated against and what to do if it stops applying:

```
# starlark-unified-schema: add {namespace} to the release allowlists
# Generated {ISO date} against {unified_schema_path} @ {git rev-parse --short HEAD}
# Apply from the repo root:  git apply Makefile.patch
#
# If it no longer applies, another service has onboarded since. Make the two edits by hand:
#   SHIPPED_SCHEMA_FILES  += {namespace}.star     (path relative to schema/)
#   KSL_RELEASE_FILES     += {namespace}.json     (output KSIL, not source)
```

Confirm the patch applies before shipping it — see the Makefile patch check in Step 8.5.

**When no clone resolved**, write `{output_dir}/starlark-unified-schema/makefile-changes.md`
instead, and say in it why there is no patch. Do not fake one: a diff whose context lines were
invented will not apply, and the `.patch` extension invites someone to pipe it to `patch` and
trust the result.

```markdown
# Makefile changes — starlark-unified-schema

No patch could be generated — no local starlark-unified-schema clone was available, and the
`SHIPPED_SCHEMA_FILES` context lines differ per commit. Apply both edits by hand.

## 1. `SHIPPED_SCHEMA_FILES` — add `{namespace}.star`

Paths are relative to `schema/`. Keep the trailing backslash on the line above.

## 2. `KSL_RELEASE_FILES` — add `{namespace}.json`

This names the **output** KSIL, not the source. The name comes from the
`reporter("{namespace}")` declaration inside `{namespace}.star`.

## Verify

    make build-interpreter && make build-shipped-schema
    ls -l output/ksl/{namespace}.json    # must exist and be non-empty
```

### Step 5B — Generate KSL permissions schema (when `schema_source = ksl`)

Generate `{output_dir}/rbac-config/schemas/src/{namespace}.ksl`. Skip Step 5A.

**Structure:**

```
version 0.1
namespace {namespace}

import rbac
{import hbi  — only if using expose_host_permission or contingent with inventory_host_view}
```

**KSL generation rules — read before writing any declarations:**

1. **No redundant top-level declarations for `public type` permissions.** If a permission is declared inside a `public type` block, do NOT also emit a standalone `@rbac.add_v1_based_permission(...)` for it at the top level. The type block's extension auto-generates all required workspace-propagation chains. Emitting both produces duplicate/incorrect KSL.

2. **Do not emit permissions for types owned by `rbac.ksl`.** Asset types that map to `rbac.workspace` (identified in Step 1 via the interview's asset type ownership notes, or by a `KesselResourceType(namespace="rbac")` in the codebase) have their write-operation permissions (`rbac_workspace_edit`, `rbac_workspace_create`, `rbac_workspace_delete`, `rbac_workspace_move`) declared in `rbac.ksl`. The service's KSL should **not** re-declare these. Include them in `permissions.json` and `roles.json` as needed, but not in the KSL.

3. **Top-level declarations are only for workspace-level permissions that have no corresponding `public type` block.** Typical uses: secondary-namespace permissions (e.g. `staleness:staleness:*`), and any permission not associated with a service-owned resource type.

**Permission declarations** — select the extension based on the pattern and Step 3 answers:

| Situation | Extension to use |
|---|---|
| Standard v1→v2 migration (most common) | `@rbac.add_v1_based_permission(app:'{app}', resource:'{resource}', verb:'{verb}', v2_perm:'{v2_perm}')` |
| Permission that is v1-only and being deprecated | `@rbac.add_v1only_permission(perm:'{v2_perm}')` |
| Permission where v1 and v2 names are identical | `@rbac.add_unified_permission(app:'{app}', resource:'{resource}', verb:'{verb}')` |
| Permission contingent on another service's permission | `@rbac.add_contingent_permission(first: '{external_perm}', second: '{own_assigned_perm}', contingent: '{final_perm}')` |
| Host-scoped permission (requires hbi import) | `@hbi.expose_host_permission(v2_perm: '{final_perm}', host_perm: '{host_perm}')` |

**Resource type definition** — only for native/native-ws-list patterns:

```
public type {asset_type} {
    private relation workspace: [ExactlyOne rbac.workspace]
    relation tenant: workspace.tenant

    @rbac.add_v1_based_permission(app:'{app}', resource:'{resource}', verb:'{verb}', v2_perm:'{v2_perm}')
    relation {action}: workspace.{v2_perm}
}
```

**Extension point** — only if Step 3d confirmed other services need to attach permissions:

```
public extension expose_{asset_type}_permission(v2_perm, {asset_type}_perm) {
    type {asset_type} {
        public relation `${{{asset_type}_perm}}`: view and workspace.`${{v2_perm}}`
    }
}
```

Group permissions by comment block (e.g. `// App: {app} - Resource: {resource}`).

### Step 6 — Generate permissions.json

Generate `{output_dir}/rbac-config/permissions/{app}.json` for each distinct v1 app namespace in `v1_permissions.items`.

Group permissions by resource, list verbs:

```json
{
  "{resource}": [
    { "verb": "read" },
    { "verb": "write" }
  ]
}
```

If v1 permissions span multiple app namespaces (e.g. `inventory` and `staleness`), generate one file per app.

### Step 7 — Generate roles.json

**Check for existing deployed file first — non-test mode only:** Before generating, check `{rbac_config_path}/configs/stage/roles/{app}.json`. If it exists, read it fully and use it as the baseline. Present the existing roles to the EM alongside what the scaffold would add or change, and ask which additions are wanted. Do **not** replace the existing file with a scaffold — only generate additive or corrective content. In test mode, skip this check and generate the scaffold from scratch.

**`platform_default` confirmation — always ask:** Before finalizing the viewer role, ask: "Should read access be granted to all platform users by default (`platform_default: true`), or should it require explicit assignment (`platform_default: false`)? Platform-default grants read to every user on the platform without role assignment — appropriate for some services but not for workspace-scoped resources where access should be controlled." Record the EM's answer and apply it to the viewer role. Do not default to `true` without confirmation.

Generate `{output_dir}/rbac-config/roles/{app}.json` with scaffold roles:

1. **{App} administrator** — `system: true`, `admin_default: true`, access: `["{app}:*:*"]`
2. **{App} viewer** — `system: true`, `platform_default: {EM-confirmed value}`, access: all `read` permissions listed individually

Use this template for each role:
```json
{
  "name": "{App} administrator",
  "description": "Perform any available operation on {App} resources.",
  "system": true,
  "platform_default": false,
  "admin_default": true,
  "version": 1,
  "access": [
    { "permission": "{app}:*:*" }
  ]
}
```

Add a note in the README (not in the JSON file itself) that roles are scaffolded defaults — the team should customize role names, descriptions, and permission bundles. Do **not** add a `_comment` or any other extra key to the roles JSON file; `roles.schema` uses `additionalProperties: false` and will reject any key that is not `roles`.

If multiple app namespaces, generate one roles file per app.

### Step 8 — Generate README

Write `{output_dir}/README.md` with:

1. File tree of all generated artifacts
2. **Schema source and why** — one line naming the Step 1.5 verdict (`unified` or `ksl`) and the reason, so a reviewer who did not see the session knows why there is (or is not) a `.ksl` file. On the unified path, state explicitly that no inventory-api resource schema and no `.ksl` were generated because the service onboards permissions only.
3. **Omitted asset types — explain any gap:** If any entry in the profile's `asset_types[]` was not given a generated schema (inventory-api resource schema, KSL type, or Starlark `resource()`), list it explicitly with a one-line rationale. Examples: "`policy` — subsumed into `role_binding` in the v2 model; no separate inventory schema needed", "`permission` — root-workspace pattern; uses existing `rbac.workspace` type, no inventory schema". Never silently omit. If the rationale is uncertain, flag it as an open question.
4. Next steps — **include only the branch matching `schema_source`**:

   **Unified path:**
   - Review and adjust all generated files
   - Copy `{namespace}.star` to `starlark-unified-schema/schema/`
   - Apply the Makefile change: `git apply Makefile.patch` from the repo root — or, if no patch was generated, make the two edits described in `makefile-changes.md` by hand (add `{namespace}.star` to `SHIPPED_SCHEMA_FILES` and `{namespace}.json` to `KSL_RELEASE_FILES`)
   - Build and confirm the output: `make build-interpreter && make build-shipped-schema`, then check `output/ksl/{namespace}.json` exists and contains the expected extension references
   - For permissions/roles JSON: copy to `rbac-config/configs/stage/permissions/` and `rbac-config/configs/stage/roles/`, validate against JSON schemas in `rbac-config/schemas/`
   - Add app name(s) to `rbac-config/configs/stage/schemas/migrated_apps.lst`
   - Open the starlark-unified-schema PR (`.star` source + Makefile change) and the rbac-config PR (permissions, roles, `migrated_apps.lst`). Merging the first publishes a dated release whose `ksl.tar.gz` rbac-config consumes into `configs/{env}/schemas/src/` — do not hand-copy the generated `{namespace}.json` into rbac-config.
   - Land the schema change **before** the service code that checks the new permissions

   **Legacy path:**
   - Review and adjust all generated files
   - For resource schemas: copy `{asset_type}/` directories to `inventory-api/data/schema/resources/`, run `go run main.go preload-schema`, run `make build-schemas`
   - For KSL: copy `{namespace}.ksl` to `rbac-config/configs/stage/schemas/src/`, run `make ksl-test-schema-stage` to validate
   - For permissions/roles JSON: copy to `rbac-config/configs/stage/permissions/` and `rbac-config/configs/stage/roles/`, validate against JSON schemas in `rbac-config/schemas/`
   - Add app name(s) to `rbac-config/configs/stage/schemas/migrated_apps.lst`
   - Open PRs against both repos for review

5. Validation commands (see Step 8.5 results for what was already run; include remaining manual steps)
6. Testing resources — include the following links verbatim in the generated README, grouped by purpose. **Include the "Unified schema (Starlark)" block only on the unified path, and the "inventory-api resource schema" block only on the legacy path.** The "Permissions modelling" and "Ephemeral environment testing" blocks go in both — the `.ksl` reference implementations and the SpiceDB Playground are useful for calibrating a permission model regardless of which syntax it is authored in.

```markdown
## Testing and validation resources

### Unified schema (Starlark)

- **Add a permission to Kessel** (step-by-step how-to)
  https://project-kessel.github.io/docs/building-with-kessel/how-to/design-permissions/
  The end-to-end guide this schema was generated against: permission naming, registering
  user-facing names in rbac-config, declaring the permission in a `.star` file, and submitting.

- **Kessel schema reference**
  https://project-kessel.github.io/docs/building-with-kessel/reference/schema/
  The schema model — reporters, representations, extensions and accessors, resource types,
  fields and cardinality, permission expressions, and which artifacts are generated.

- **Schema DSL API reference**
  https://github.com/project-kessel/starlark-unified-schema/blob/main/schema/API.md
  Every DSL symbol with its signature, generated from the source docstrings. Check wrapper
  arities here before editing the generated `.star`.

- **starlark-unified-schema repository**
  https://github.com/project-kessel/starlark-unified-schema
  Source for the extension wrappers (`schema/extensions/`), worked examples under `schema/`,
  the Makefile allowlists, and `ARCHITECTURE.md` for how `.star` compiles to KSIL and JSON Schema.

### Permissions modelling (applies to both schema generations)

- **Migration guide — Model the permissions**
  https://project-kessel.github.io/docs/building-with-kessel/how-to/migrate-from-rbac-v1-to-v2/
  Explains KSL extension patterns (`add_v1_based_permission`, `add_contingent_permission`, `expose_host_permission`),
  role definitions, and how to check in permission definitions to rbac-config.

- **rbac-config stage schemas** (reference implementations)
  https://github.com/project-kessel/rbac-config/tree/master/configs/stage/schemas/src
  Browse existing `.ksl` files to see how other services (advisor, patch, compliance, content-sources) structured
  their permission schemas. Useful for calibrating your own KSL before opening a PR.

- **SpiceDB Playground** (interactive KSL/zed testing — no running Kessel required)
  https://play.authzed.com/schema
  Run `make ksl-test-schema-stage` in rbac-config to compile your KSL to a `.zed` schema, then paste the output
  here to interactively test relationship checks (e.g. "does user X have `view` on host Y?") before deploying.
  This is the fastest way to verify your permission model behaves as intended.

- **KSL-016: Migrating host and organization level permissions** (internal, Red Hat only)
  https://docs.google.com/document/d/1XnINsHuYeHEi22q_1cS0gUalX-eXl3V19gGf0Wr8NsE/
  The source design document for the five KSL-016 patterns. Authoritative rationale for pattern selection,
  cardinality rules, and the workspace hierarchy model.

- **RBAC Platform documentation** (internal, Red Hat only)
  https://consoledot.pages.redhat.com/docs/dev/services/rbac.html
  RBAC service internals, workspace lookup APIs (`/v2/workspaces?type=default|root`), and service account setup.

### inventory-api resource schema

- **Kessel Inventory API — gRPC reference**
  https://buf.build/project-kessel/inventory-api/docs/main:kessel.inventory.v1beta2
  Full protobuf reference for `Check`, `CheckForUpdate`, `StreamedListObjects`, and `ReportResource` calls.
  Use alongside your resource schema to confirm field names and types match what the API expects.

- **inventory-api repository**
  https://github.com/project-kessel/inventory-api
  Source for the schema loader (`data/schema/resources/`), validation logic, and `go run main.go preload-schema`.

### Ephemeral environment testing

- **Validate in ephemeral environment** (migration guide section)
  https://project-kessel.github.io/docs/building-with-kessel/how-to/migrate-from-rbac-v1-to-v2/#validate-in-ephemeral-environment
  Step-by-step guide to deploying your service + Kessel in an ephemeral environment via insights-service-deployer,
  setting up authentication, and running end-to-end permission checks.

- **insights-service-deployer**
  https://github.com/project-kessel/insights-service-deployer/tree/main
  Tool for spinning up Kessel + your service in an ephemeral environment for integration testing.
```

### Step 8.5 — Validate generated artifacts

Run whichever validators are available (from the Step 0 preflight). All checks are structural — they verify the files are syntactically and schema-conformant, not that permissions behave correctly at runtime.

**JSON syntax — all `.json` files** (requires `jq`):
```bash
jq . {file}.json
```
Run against every generated JSON file: `host.json`, `common_representation.json`, `permissions/{app}.json`, `roles/{app}.json`. A non-zero exit code means the file is malformed JSON. Fix before reporting results.

**permissions.json structural validation** (requires `python3` + `jsonschema` + `rbac_config_path`):
```bash
python3 -c "
import json, jsonschema
schema = json.load(open('{rbac_config_path}/schemas/permissions.schema'))
data   = json.load(open('{output_dir}/rbac-config/permissions/{app}.json'))
jsonschema.validate(data, schema)
print('OK')
"
```
Run for each generated permissions file. Validates structure against rbac-config's own JSON Schema.

**roles.json structural validation** (requires `python3` + `jsonschema` + `rbac_config_path`):
```bash
python3 -c "
import json, jsonschema
schema = json.load(open('{rbac_config_path}/schemas/roles.schema'))
data   = json.load(open('{output_dir}/rbac-config/roles/{app}.json'))
jsonschema.validate(data, schema)
print('OK')
"
```

**inventory-api JSON Schema meta-validation** — legacy path only (requires `python3` + `jsonschema`):
```bash
python3 -c "
import json, jsonschema
for path in ['{output_dir}/inventory-api/{type}/common_representation.json',
             '{output_dir}/inventory-api/{type}/reporters/{reporter}/{type}.json']:
    jsonschema.Draft7Validator.check_schema(json.load(open(path)))
    print(f'OK: {path}')
"
```
Confirms each inventory-api schema file is a valid JSON Schema draft-07 document (not that the schema content is semantically correct — that requires runtime validation via `go run main.go preload-schema`).

**Starlark compile check** — unified path only (requires `go` + `unified_schema_path`):

```bash
# Work on a scratch copy so the real repo is never modified
cp -r {unified_schema_path} /tmp/unified-schema-check
cp {output_dir}/starlark-unified-schema/schema/{namespace}.star /tmp/unified-schema-check/schema/
cd /tmp/unified-schema-check
make build-interpreter
JSONSCHEMA_OUTPUT_DIR=output/jsonschema KSL_OUTPUT_DIR=output/ksl \
  ./bin/interpreter {namespace}.star
test -s output/ksl/{namespace}.json && echo OK
```

Invoking `./bin/interpreter` with the file list directly is equivalent to `make build-shipped-schema` without having to edit `SHIPPED_SCHEMA_FILES` in the scratch copy; the argument is relative to `schema/`. A non-zero exit means a Starlark syntax error, a bad `load()` path, or a wrapper called with the wrong arity — include the interpreter output in the Step 9 report.

**The `test -s` is not optional.** A `.star` file that compiles but emits nothing (e.g. every call deduplicated away, or a reporter that does not match the file name) still exits 0. Confirm `output/ksl/{namespace}.json` exists, is non-empty, and lists one `extension_references` entry per permission you declared. If the reporter was wrong, the references land in a differently-named file — `ls output/ksl/` to catch that.

This check cannot verify that the referenced KSL extensions exist. Run the next check to cover that.

**Makefile patch check** — unified path, when a `Makefile.patch` was generated in Step 5A:

```bash
cd {unified_schema_path}
git apply --check {output_dir}/starlark-unified-schema/Makefile.patch && echo OK
```

`--check` writes nothing, so it is safe to run against the real clone. A failure means the patch
was hand-written or the clone moved between generation and validation — regenerate it from the
current `Makefile` rather than editing the diff. Report the status in Step 9; if no patch was
generated (no clone), report the artifact as `makefile-changes.md`, manual.

**End-to-end KSL compile** — unified path, when `rbac_config_path` also resolved (requires the
`ksl` and `generate-v1-only-permissions` binaries; `make init` in rbac-config installs both):

```bash
# Scratch copy — never modify the real rbac-config
cp -r {rbac_config_path} /tmp/rbac-config-check
cd /tmp/rbac-config-check

# Stage the generated artifacts exactly as a schema release would
cp /tmp/unified-schema-check/output/ksl/{namespace}.json configs/stage/schemas/src/
cp {output_dir}/rbac-config/permissions/{app}.json configs/stage/permissions/
cp {output_dir}/rbac-config/roles/{app}.json        configs/stage/roles/
echo "{app}" >> configs/stage/schemas/migrated_apps.lst

$(go env GOPATH)/bin/generate-v1-only-permissions \
  -ksl configs/stage/schemas -rbac-permissions-json configs/stage/permissions
mkdir -p _private/test-schema
$(go env GOPATH)/bin/ksl -o _private/test-schema/stage-schema.zed \
  configs/stage/schemas/src/*.ksl configs/stage/schemas/src/*.json

grep -oE '{namespace}_[a-z_]+' _private/test-schema/stage-schema.zed | sort -u
```

**This is the only check that verifies extension names.** The Starlark interpreter emits
extension *references* without resolving them, so a misspelled name or namespace compiles there
and surfaces only here, when the `ksl` transpiler binds them against the real `rbac.ksl` /
`hbi.ksl`. Confirm a non-zero exit is treated as a failure **and** that every declared v2
permission appears in the grep output — a reference that binds to nothing can still exit 0.

Also run the repo's own PR checks with the files in place, since they consider all services
together (role-name uniqueness is cross-file and cannot be checked on the generated file alone):

```bash
make validate-roles invariants test
```

Note for the generated README: rbac-config enforces `no-ai-coauthor`, `no-emojis`, and
`no-double-dash` invariants on its own commits — the PR opened there must not carry the
`Assisted-by:` trailer this program uses elsewhere.

**KSL syntax check** — legacy path only (requires `ksl` binary + `rbac_config_path`):
```bash
# Compile generated KSL alongside all existing KSL files and the v1 permissions JSON
$(GOBIN)/ksl -o /tmp/draft-{namespace}-schema.zed \
  {rbac_config_path}/configs/stage/schemas/src/*.ksl \
  {output_dir}/rbac-config/schemas/src/{namespace}.ksl \
  {rbac_config_path}/configs/stage/schemas/src/rbac_v1_permissions.json
```
This compiles the draft alongside the full real schema set so import resolution works. A non-zero exit means a KSL syntax or type error — include the compiler output in the Step 9 report.

Note: this command reads from but does not modify the real rbac-config repo. The generated `.ksl` is passed as an additional input file.

**After running all available checks**, set a validation status for each artifact type:
- ✅ **Validated** — check ran and passed
- ⚠️ **Partially validated** — some checks ran (e.g. JSON valid but structural schema check skipped due to missing tool)
- ❌ **Failed** — check ran and found errors (include error output; do not proceed to Step 9 without flagging)
- ⏭️ **Unvalidated** — required tool not available

### Step 9 — Present output and review

Show the EM/tech lead:

1. The schema source verdict from Step 1.5 (`unified` or `ksl`) with its one-line reason, then the full content of the generated `{namespace}.star` or `{namespace}.ksl`
2. Summary table of resource schemas generated — on the unified path, state "none — permissions-only service" instead
3. Permissions and roles overview; on the unified path, also name the two Makefile allowlist entries and whether they ship as an applicable `Makefile.patch` or a manual `makefile-changes.md` note, since the PR is incomplete without them
4. **Validation results** — one line per artifact type with its status from Step 8.5; if any check failed, show the error output before anything else
5. Any flags or warnings (e.g. "write verb was not split — confirm whether delete/move are separate operations")
6. **Unresolved decisions tracker (UX: "unresolved decisions invisible" feedback):** Always show a dedicated section after the output summary:

> **⚠️ Unresolved schema decisions — review before opening PRs**
>
> | Item | Current value | Impact |
> |---|---|---|
> | {any TBD/unknown/deferred item} | {value} | {one-line consequence} |
>
> _If none: "✅ No unresolved schema decisions."_

Populate from: any v2 permission name that was proposed but not explicitly confirmed; any reporter field marked "TBD"; any open Q&A question deferred to Phase 2; v1 permissions listed as "unknown — Phase 1 follow-up"; roles with `platform_default` not yet confirmed. This gives the team a clear list of what to revisit before filing PRs, without having to re-read all generated files.

Then ask: **"Would you like to proceed with migrating the service's v1 RBAC call sites to Kessel v2 code now?"**

- **Migrate now** — invoke `skills/onboarding-migrate-rbac-v1/SKILL.md` with `--profile {profile_path} --rbac-config {rbac_config_path}` and the service codebase; add `--unified-schema {unified_schema_path}` when `schema_source = unified`. Pass `{output_dir}` so the migrate skill reads v2 permission names directly from the generated `{namespace}.star` or `{namespace}.ksl`.
- **Migrate later** — write `{output_dir}/migrate-context.md` (see below) and stop.
- **Skip** — no migration needed (e.g. no existing v1 call sites, or migration will be done manually).

#### Migration context file (when "migrate later" is chosen)

Write `{output_dir}/migrate-context.md`:

```markdown
# Migration context: {service.name}

**Generated:** {ISO date}
**ServiceProfile:** {profile_path}
**Schema artifacts:** {output_dir}
**Codebase:** {codebase_ref}
**Schema source:** {unified | ksl} — {one-line Step 1.5 reason}
**rbac-config:** {rbac_config_path or "not provided"}
**inventory-api:** {inventory_api_path or "not provided"}
**starlark-unified-schema:** {unified_schema_path or "not provided"}

## Resume command

/kessel-onboarding:migrate-rbac-v1 \
  --context {output_dir}/migrate-context.md \
  {codebase_ref}

## v2 permission name mapping

{for each v1 permission → v2_perm, read from the generated `{namespace}.star` (5th argument of
add_v1_based_permission, or `{app}_{resource}_{verb}` for add_unified_permission) or from the
generated `{namespace}.ksl`, whichever was produced}

## Patterns applied

{for each asset_type: pattern_id, confidence, rationale}

## Open questions

{any medium/low-confidence items or unresolved write-verb splits}
```

## Outputs

| Output | Path | Path |
|--------|------|------|
| | **unified** | **ksl** |
| Unified Starlark schema | `{output_dir}/starlark-unified-schema/schema/{namespace}.star` | — |
| Makefile allowlist change | `{output_dir}/starlark-unified-schema/Makefile.patch` — or `makefile-changes.md` when no clone resolved | — |
| Resource schemas | — | `{output_dir}/inventory-api/{asset_type}/` (one per asset type) |
| KSL schema | — | `{output_dir}/rbac-config/schemas/src/{namespace}.ksl` |
| Permissions JSON | `{output_dir}/rbac-config/permissions/{app}.json` (one per v1 app) | same |
| Roles JSON | `{output_dir}/rbac-config/roles/{app}.json` (one per v1 app) | same |
| README | `{output_dir}/README.md` | same |
| Migration context (when "migrate later") | `{output_dir}/migrate-context.md` | same |

Return all paths to the orchestrating agent or user.

After presenting outputs and Gate 2 options, if the user is not immediately proceeding to migrate or another skill, read `context/implementation-topics.json` and offer 3–5 relevant follow-up implementation topics (see `AGENTS.md` for the selection and presentation pattern).

## MCP policy

| Tool | Allowed |
|------|---------|
| `create_issue` / `update_issue` | **No** |
| `search_issues` / `get_issue` | No (not needed) |
| File reads (codebase_ref) | Yes |
| File writes (output_dir) | Yes — local artifacts only |

## Codebase analysis signals

When `codebase_ref` is available, look for these to draft Step 2–3 answers:

| Field to draft | Signals to look for |
|---|---|
| Reporter name | Kessel SDK `ClientBuilder` calls, reporter config, app short name |
| Reporter fields | DB model/migration columns, API response schemas, protobuf messages, marshmallow/pydantic schemas |
| Schema namespace | Existing `.ksl` files or `schema/{app}.star` sources, Kessel SDK namespace config, app identifier |
| V2 permission names | `KesselPermission` or equivalent classes, Kessel SDK permission constants |
| Contingent permissions | Cross-service API calls, stacked `@access` decorators, permission dependencies |

## Changelog

- 2026-12: Companion-repo discovery and an end-to-end validation. A live run reported
  permissions/roles validation as unvalidated while an `rbac-config` clone sat two directories
  outside the two paths the skill checked, silently downgrading output that looked equally
  finished either way; discovery is now a documented search with an explicit ask before
  degrading, and both paths can be set in config. Added an end-to-end KSL compile to Step 8.5 for
  the unified path — staging the generated KSIL into a scratch rbac-config and compiling the full
  stage schema set is the only check that resolves extension *names*, which the Starlark
  interpreter emits unverified. Also runs rbac-config's own `validate-roles` / `invariants` /
  `test`, since role-name uniqueness is cross-file, and notes that repo's `no-ai-coauthor` and
  `no-emojis` invariants.
- 2026-12: Step 5A no longer carries its own wrapper signature table. The copy in `reference.md`
  had gone stale (reporter as first positional argument, rather than the file-level
  `reporter(name)` declaration the DSL actually uses), and a `.star` generated from it fails to
  build. Step 5A now resolves signatures at generation time from `schema/API.md` in the
  starlark-unified-schema clone, the same file on GitHub, or the public design-permissions
  how-to — and stops rather than generating from memory if none is reachable. Generation rules
  and the Step 3a multi-namespace example updated to the `reporter()` form.
- 2026-12: Fixed Step 1.5 routing resource-defining services onto the unified path. Eligibility
  was defined as "the Step 1 table said *No* to `Needs KSL public type definition?` for every
  asset type", but Step 1 returns `No` both for a service that owns no resource type and for one
  that owns a type and has merely deferred declaring it (`inventory_migration_required = false`),
  so the two were indistinguishable. Step 1.5 now applies two separate tests — *owns a resource
  type?* and *needs it declared now?* — yielding three verdicts (unified / legacy / gated-ask).
  The delivery prerequisites that gate `resource()` in Starlark moved from `reference.md` into
  Step 1.5 where the verdict is made; `reference.md`'s eligibility list, which contradicted its
  own gating paragraph ten lines below, was corrected to match.
- 2026-12: The Makefile allowlist change ships as a real `Makefile.patch` again, generated
  mechanically — Step 5A copies the resolved clone's `Makefile`, applies the two edits to the
  copy, and `diff -u`s it with `a/`/`b/` prefixes so `git apply` works from the repo root; a
  header comment records the base commit and the hand-edit fallback. The earlier objection
  (context lines differ per clone, so a diff cannot apply cleanly) only holds for a hand-written
  diff — one cut from the clone in hand applies to that clone, and Step 8.5 now proves it with
  `git apply --check` before the patch is handed over. The prose `makefile-changes.md` is kept
  as the no-clone fallback, where context lines genuinely cannot be known.
- 2026-11: Default to the unified Starlark schema for permissions-only services. New Step 1.5 decides `schema_source` (`unified` vs `ksl`) from the Step 1 classification: a service that needs no `public type` for any asset type now gets a single `schema/{namespace}.star` for starlark-unified-schema instead of a hand-authored `.ksl` plus inventory-api JSON Schema. Added Step 5A (Starlark generation rules and extension call syntax), split the old Step 5 into 5A/5B, gated Step 4 and the inventory-api validation on the legacy path, added a Starlark compile check to Step 8.5, added `unified_schema_path` input, extended the Step 0 existing-namespace check to cover both repos, and branched the README next-steps and testing links. Format details live in `reference.md`.
- 2026-09: Test-day user feedback: Step 9 now shows an unresolved schema decisions tracker after the output summary — surfaces all TBD/unknown/deferred items (unconfirmed v2 names, deferred reporter fields, unknown permissions, unconfirmed platform_default) with one-line impact descriptions so the team knows what to fix before opening PRs.
- 2026-09: Test-day gap fixes: KSL generation now checks for existing namespace in rbac-config and generates only additive content; README must list any asset_types[] entries omitted from generated schemas with explicit rationale; types inferred from codebase but absent from asset_types[] require EM confirmation before schemas are generated; Step 7 checks for existing deployed roles file before scaffolding; Step 2 Q&A explicitly distinguishes reporter payload from domain model, with guidance to check ReportResource call sites; Step 3b checks for existing v2 permission names (SDK constants, feature flags, KSL context) before applying naming convention; Step 1 asks "new type vs workspace extension" when interview language is ambiguous; Step 7 confirms platform_default on viewer role with EM before finalizing; all URL inputs (codebase_ref, rbac_config_path, inventory_api_path) are cloned locally before analysis.
- 2026-09: Updated the follow-up implementation topic guidance to use the shared workflow in `AGENTS.md`.
- 2026-08: Step 9 now offers 3–5 contextually relevant follow-up implementation topics from `context/implementation-topics.json` when the user is not immediately proceeding to migration, so users are guided toward implementation next steps without leaving the conversation.
- 2026-08: Step 9 extended with Gate 2 — after presenting schema output, offers to invoke migration immediately, write a `migrate-context.md` context file for later, or skip. `migrate-context.md` added to Outputs table. Context file carries v2 permission name mapping, applied patterns, and open questions so `onboarding-migrate-rbac-v1` can skip re-derivation.
- 2026-07: Steps 0/3a/3d/5/7/8/8.5 — tool preflight (ksl, jq, jsonschema); multi-namespace KSL consolidation; concrete extension-point question (omit when unsure, new services have no dependents); three KSL generation rules (no redundant top-level declarations, no rbac.ksl-owned permissions, top-level for workspace-level only); roles.json must not use _comment (additionalProperties:false); real testing/validation resource links in README; structural validation step after generation.
- 2026-07: Initial version.

Assisted-by: Claude (Anthropic)
