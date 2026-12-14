# Blueprints security & performance audit — 2026-12-14

Fork-only evidence document (not proposed upstream). Base: `kestra-io/blueprints@main`
`d3ec1957` (local `main` and fork `origin/main` fast-forwarded to it before any work;
all PR branches fork from `upstream/main`).

Scope scanned: 2,269 YAML files (`flows/` 2,256 + `apps/` 10 + `dashboards/` 3),
0 parse failures. Methods: regex census + PyYAML structural walk + Python AST audit of
`io.kestra.plugin.scripts.python.Script` script bodies (1,012 tasks).

## Upstream PRs filed (kestra-io/blueprints)

| PR | Theme | Files | Measured / verified effect |
|----|-------|-------|----------------------------|
| [#5133](https://github.com/kestra-io/blueprints/pull/5133) | TLS verification restored (`verify=False`, unverified SSL, `curl -k`), fail-fast instead of fabricated findings | 9 | Census after fix: 0 insecure patterns in touched files; private-CA path documented (`REQUESTS_CA_BUNDLE` / `PVE_CA_BUNDLE` / in-cluster CA) |
| [#5134](https://github.com/kestra-io/blueprints/pull/5134) | AWS CLI via argv (no `shell=True`), ACM parallel describes, ECS batch-of-100 coverage | 2 | Stub bench: 30 subprocess calls 11.41s → 1.11s at 10 workers (**10.2×**); ECS coverage 15 → all tasks (150-task functional test) |
| [#5135](https://github.com/kestra-io/blueprints/pull/5135) | Pinned + SHA-256-verified TruffleHog (vs `curl\|sh` from `main`); Maven jar SHA-1 pins (Spark ×4 sites) | 2 | TruffleHog tarball SHA-256 verified byte-for-byte; both jar SHA-1s verified against downloaded jars |
| [#5136](https://github.com/kestra-io/blueprints/pull/5136) | `dependencies:` (UV, cached, pinned `requests==2.34.2`/`kestra==2.1.0`) vs per-run `pip install` | 12 | Docker `python:3.11-slim`: cold pip 20.9s/run every run vs warm-cache venv 0.13s (**~150× setup stage**); 139 candidate tasks total in catalog |
| [#5137](https://github.com/kestra-io/blueprints/pull/5137) | Parallelize per-item API loops (GitHub branches 20w, Vault leases 10w, PR files 8w); stale-branch pagination + token env fix | 3 | 200×100ms bench: 20.1s → 1.0s (**19.8×**); functional tests on stubbed APIs (150 branches/2 pages, Vault buckets, PR reports order) all pass |
| [#5138](https://github.com/kestra-io/blueprints/pull/5138) | `timeout=` on the only 8 unbounded `requests` calls (AST-audited) | 7 | Silent-server demo: `ReadTimeout` at 2.0s bounded vs still-blocked unbounded |
| [#5139](https://github.com/kestra-io/blueprints/pull/5139) | `StrictHostKeyChecking=accept-new` (drop `/dev/null` known_hosts) | 7 | Option parses (`ssh -G`); zero `=no` remaining in flows/apps/dashboards |
| [#5140](https://github.com/kestra-io/blueprints/pull/5140) | Fail-fast instead of fabricated crawl/triage/TLS results | 3 | Diffs inspected; outputs preserved; AST+YAML pass |

Contribution-rule compliance (README + PR template): all changes inside `flows/`,
`id` == filename, `extend` 9 fields intact, tags from taxonomy, `demo: false` unchanged,
secrets via `{{ secret(...) }}`, one thematic PR per concern, no new placeholder flows
(fixes *remove* simulated results). Fork PRs skip EE validation by design; maintainer
dispatches `validate-blueprints` per workflow docs.

## Census highlights (pre-fix, upstream main)

- `verify=False` / unverified SSL / `curl -k` (code): 8 files / 10 occurrences (+1 docs recommendation)
- `shell=True` f-string subprocess: 2 files — both fixed, 0 remaining
- `curl | sh`: 1 file (TruffleHog `main` branch) — fixed
- `StrictHostKeyChecking=no`: 7 files / 8 occurrences — fixed, 0 remaining
- Python `requests.*` without `timeout`: 9 calls / 8 files (AST) — fixed (incl. #5133's create-vm)
- `pip install` in `beforeCommands`: 234 Python tasks (139 lone `pip install requests|kestra`) — 13 migrated (12 + stale-branch), 126 remain as follow-up
- Fabricated-fallback ("simulated") blocks: ≥10 files — 8 fixed (Argo/Harbor/K3s/Knative/TruffleHog/Crawl4AI/Groq/SSL)
- `Pebble {{ inputs.* }}` inside script/command fields: 445 files; inside SQL/query fields: 251 files — mostly operator-supplied inputs by design (see Remaining)

## Remaining backlog (documented, not yet PR'd)

1. **`:latest` / untagged container images** — 135 occurrences / 42 distinct images / 109 files
   (`bitnami/kubectl:latest` 18, `ghcr.io/kestra-io/dbt-*:latest` 29, `minio/mc:latest` 9, …).
   Kestra's own dbt/pydata GHCR images expose no version tags (registry `tags/list` checked),
   so pinning needs digest pins (`@sha256:`) as a maintainer-owned migration.
2. **Legacy kubectl watch flows** (~15 files: certwatch/configjanitor/crony/jobjanitor/…)
   use untagged `bitnami/kubectl` + `--insecure-skip-tls-verify=true` + unquoted
   `{{ inputs.namespace }}` in shell. Removing the flag breaks self-signed clusters;
   needs a CA-input design per flow — deliberately not bundled blindly.
3. **Task timeouts** — 953/1,012 Python Script tasks have no `timeout:` field (only 218/2,269
   files have any `timeout` anywhere). A `PT10M`-style default per sentinel class is a
   follow-up sweep.
4. **Concurrency guards** — 1,624 files have Schedule triggers, 349 have a `concurrency:` block;
   overlapping executions of slow sentinels can pile up. Follow-up sweep.
5. **Pebble interpolation into scripts/SQL** (445 / 251 files): inputs are normally supplied by
   the (trusted) executor; risk concentrates in Webhook-triggered flows where trigger bodies
   reach shell/SQL. Targeted env-var migration is the pattern used in #5134/#5137; full sweep
   needs per-flow review.
6. **`asset-fleet-security-audit`** deliberately ships a documented simulated SSH probe
   ("Replace this simulated check…", EE assets) — left as-is by design.
7. **Already-verified downloads** (no action): cosign, kubeconform + kube-score (hashes match
   publisher checksums), kestra-migrate — all pin + `sha256sum -c` already.

## Validation performed for every PR

YAML parse (UTF-8) + `id`==filename + extend/tags checks; Python AST parse of embedded
scripts (Pebble-stripped where pre-existing); functional execution of rewritten scripts
against stubbed `requests`/`subprocess` (PR2/PR5); Docker benchmarks (PR4/PR5);
hash verification against publisher checksums / downloaded artifacts (PR3);
`ssh -G` option parse (PR7). **Not** run: live Kestra 2.0 executions (no EE/server in
this environment) — upstream's maintainer-dispatched `validate-blueprints` covers that.
