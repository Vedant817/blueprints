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
| [#5141](https://github.com/kestra-io/blueprints/pull/5141)–[#5144](https://github.com/kestra-io/blueprints/pull/5144) | Pip→`dependencies:` batches 1–4 (same measured effect as #5136) | 121 | Lone `pip install requests|kestra` universe complete except knative/argo (excluded: overlap with #5133) |
| [#5145](https://github.com/kestra-io/blueprints/pull/5145) | `timeout: PT30M` on unbounded Python scan tasks (disjoint subset) | 6 files / 7 tasks | Insertions-only; remaining ~112 tasks sit in files already touched by the PRs above (follow-up post-merge to avoid conflicts) |
| [#5146](https://github.com/kestra-io/blueprints/pull/5146) | Pin `ghcr.io/kestra-io/dbt-*`/`pydata` images by digest (they publish only `:latest`) | 26 files / 36 usages | Digests fetched from GHCR manifests; pinned digest GET returns HTTP 200 |
| [#5147](https://github.com/kestra-io/blueprints/pull/5147)–#5150 | `concurrency: {limit: 1, behavior: QUEUE}` for Schedule-only sentinel flows | 240 | Batches 1–4 of 11 (613 sentinel-class candidates; 1,059 Schedule-only total) |
| [#5151](https://github.com/kestra-io/blueprints/pull/5151) | Legacy kubectl flows: verification on (`KUBE_CA_FILE`→`--certificate-authority`), images digest-pinned | 16 | Shell snippet tested (unset→no flag, set→flag argv); zero `insecure-skip-tls-verify` left in those files |

Timeout consolidation: +108 `timeout: PT30M` insertions pushed into the existing pip-batch
branches (#5136, #5141-#5144), #5133 and #5137 (no new PRs, no conflicts) — tasks calling
external APIs (requests) previously unbounded at task level.

| [#5159](https://github.com/kestra-io/blueprints/pull/5159) | Pin third-party `:latest` images by digest (26 images; minio/mc, pip-audit, azure-cli unresolvable, left tagged) | 38 | Digests from registry manifests, HTTP 200 verified |
| [#5160](https://github.com/kestra-io/blueprints/pull/5160) | Pip→`dependencies:` for remaining packages (boto3/pydantic/duckdb/Azure/Google/…), fred-forecast requirements.txt inlined | 55 | Pins = current PyPI releases, verified present; sling excluded (Pebble-conditional package) |
| #5152-#5158 | Concurrency batches 5-11 — sentinel sweep complete | 373 | Total sentinel-class 613/613 |

Maintainer decisions (MartinRst, 2026-12-14):
- Exact version pins across catalog: **declined** (#5136, #5141–#5144 closed) — welcomed instead as a *single* `dependencies:` PR *without* exact pins → superseded by [#5161](https://github.com/kestra-io/blueprints/pull/5161) (201 flows, unpinned names, source-pinned specs kept, 102 PT30M timeouts included; #5160 closed by author as superseded).
- Catalog-wide `concurrency:` blocks: **declined** (#5147–#5150 closed by maintainer; #5152–#5158 closed by author citing that guidance) — overlapping-run policy is each team's choice when adapting a template.
- Digest pins on Kestra's own dbt/pydata images: **declined** (#5146).
- Legacy kubectl (#5151): TLS change welcomed; digests → **version tags** requested; updated to `bitnamilegacy/kubectl:1.33.4` (bitnami/kubectl proper no longer publishes version tags) + `dtzar/helm-kubectl:4.3.3`.

Review fixes pushed after Codex bot review: #5133 gained Slack `errors:` handlers for the
four flows that now fail fast (cfbae0e7); #5137 null-safe commit parsing + regression test
(aee5dc31); #5139 `ANSIBLE_HOST_KEY_CHECKING` set to `"True"` so `accept-new` actually applies
(4f668d01 — it was the only `False` in the catalog). **Merged upstream 2026-12-14:** #5133 (TLS/fail-fast), #5134 (AWS argv/parallel), #5135 (verified downloads), #5138 (requests timeouts), #5140 (fail-fast batch 2), #5145 (PT30M timeouts) — present in upstream `main` @ `d863b0ba`.
Open at last check: #5137, #5139, #5151, #5159, #5161, #5162, #5163, #5164, #5165, #5166, #5167, #5168, #5169, #5170, #5171, #5172, #5173, #5174, #5175, #5176, #5177 (all MERGEABLE).

Turn 27: re-validated branches pushed since turn-16 validation on live Kestra —
#5151 16/16, #5166 8/8 clean; #5159 36/38, #5169 59/60, #5174 11/12 with only the
pre-existing EE-type failures. Evidence commented on those PRs. Upstream unchanged
since aac2fca1; no merges/conflicts/feedback across the series.

Turn 26: in-branch completions (secret→env + flag-value quoting + PT60M) pushed to
#5151 (16 files), #5159 (5), #5166 (3), #5169 (1 of 12 secret hits — rest in files whose
region tracking skipped them, restored untouched), #5174 (3). #5161/#5164 reported no
changes (remaining standalone hits are bare-arg patterns, intentionally not quoted).
Upstream unchanged; no merges/feedback/conflicts across the 21 open PRs.

Turn 25: azure-cli RESOLVED — MCR serves tags/manifests anonymously; pinned
2.94.1 (highest version tag) on #5176 (7 files) and #5164 (1 file), both re-validated
live on Kestra (18/18, 60/60). minio/mc and pyupio/pip-audit verified GONE from Docker
Hub (object not found; only unofficial mirrors exist) and unauthenticated-unavailable
on quay/GHCR — documented unresolvable, left on their tags.

Turn 24: TRUE end-to-end Kestra execution duel (Process runner, stub API 200 branches
x 100ms): OLD pip+sequential SUCCESS 25s server duration (27.2s client wall);
NEW cached-deps+parallel run1 54.1s wall (cold cache), steady-state run2 SUCCESS 2s
server duration (4.2s client wall) = ~12.5x total, ~177x setup stage. Posted to #5161.
Drive-by finding: Kestra 2.x defaults python tasks to Docker runner (socket needed).

Turn 23: end-to-end measurement in Docker (python:3.11-slim, 100ms stub latency):
OLD pip-install-every-run 18.62s + sequential = 38.66s (N=200) / 18.72s (N=1);
NEW warm-cache venv 0.105s + parallel = ~1.3s (N=200) / ~0.2-0.3s (N=1).
Stage ratio ~177x; total wall-clock ~30x (batch) to ~58-83x (single-probe).
Posted to #5161. Upstream unchanged; no new feedback/merges; Docker create-path
intermittent (worked this turn for the bench).

Turn 22: upstream unchanged, no merges/conflicts/feedback across the 20 open PRs.
Live-validation evidence comments are now posted on every flow PR (#5172 was the last
gap, 8/8 valid). Series is blocked on maintainer review/merge; Docker-daemon health
and new upstream flows are the two external triggers that would reopen local work.

Turn 21: SECRET-typed inputs censused (25 in 18 disjoint files) — Kestra masked-input
mechanism, by design; converting to namespace secrets would break schedule/webhook
input interfaces, so dispositioned no-change. All censused classes across flows/,
apps/, dashboards/ are now dispositioned: merged (6 PRs), open+validated (20 PRs),
maintainer-declined (concurrency/Kestra digests/exact pins), verified-zero, by-design,
or environment-blocked (unresolvable digests; Docker-daemon Kestra validation windows).
Remaining movement: maintainer review/merge, new upstream flows, Docker recovery.

Turn 20: per-branch tip census — 0 unbounded python tasks, remaining :latest only
Kestra images; [#5177](https://github.com/kestra-io/blueprints/pull/5177) pins
actions/checkout by SHA in validate-blueprint-tags.yml (workflow supply-chain).
Docker/Kestra validation already covers every current branch head (turn 16).

Turn 19: flows-archive/ (609 files) audited — explicitly unindexed/reference-only per
its README (archived for quality: fake-data and templated copies; return path is a
full rewrite per flow, not hardening). No PR filed there by design. Final-pattern
censuses in disjoint flows/ files: verify=False 0, shell=True 0, curl|sh 0, SSH-no 0,
chmod777-in-code 0, python secret-in-source 0, apt-get beforeCommands 0, keyless
webhooks 0, unbounded requests 0, no-timeout python tasks 0. Docker daemon intermittent
(create hangs in some sessions, healthy in others); all current branch heads were
live-validated in turn 16 and no pushes since need re-validation.

Turn 18 (final census classes, all dispositioned): keyless Webhook triggers 0 in
disjoint files; secrets in SQL text 2 (s3-trigger-duckdb region literal — benign;
clickhouse-dimension postgresql() password literal — needs named-collection redesign,
documented, not mechanical); allowFailure on Fail tasks 3 — all documented intentional
patterns (cosmetic marker / handled rollback / WARNING dead-letter iteration);
plaintext-http auth hits are internal-service defaults by design. Docker daemon
intermittently wedged (create hangs; worked turn 8/16) — live validation of any future
branches uses the prepared driver when healthy. Disjoint backlog: exhausted.

Turn 17: apps/ + dashboards/ audited (13 files) — EE UI/chart definitions with no
scripts, images, secrets, or shell/SQL execution; PUBLIC app access is documented
by-design for demos. No patterns found. Upstream unchanged since aac2fca1; disjoint
censuses stand at zero. Remaining movement is maintainer review/merge.

Turn 16: live Kestra validation COMPLETED for the remaining branches (#5173 46/46,
#5175 15/15, #5176 18/18 clean; #5174 11/12 with the sole failure being the pre-existing
EE-assets restriction in asset-onboard-vm-user). Every open PR branch has now been
validated on a live Kestra server; remaining failures anywhere are EE-only types that
also fail on unmodified main under OSS. Upstream main unchanged since aac2fca1, so the
disjoint censuses (all zero) stand.

Turn 15: feedback re-scan clean (no new maintainer/Codex items). Docker daemon now
unreachable (pipe missing / create hangs) — #5173-#5176 live validation remains blocked
locally; turn-8 live validation stands for the other branches. Final disjoint censuses
all zero: python secret-in-source, apt-get beforeCommands, sleep-polling (1 legitimate
rate-limit pagination), verify=False/shell=True/curl|sh/SSH-no/chmod777 in code.
Disjoint backlog is exhausted across every censused class; remaining movement is
maintainer review/merge of the open series.

Turn 14: [#5176](https://github.com/kestra-io/blueprints/pull/5176) secrets via task env
(34 interpolations/18 flows, zero secret( left in shell commands of those files).
In-branch census at tips: 0 unbounded python tasks, remaining :latest only Kestra
images. Kestra re-validation of #5173-#5176 blocked again: Docker daemon hangs on
container create this session (worked in turn 8; intermittent since) — local
YAML/AST/functional verification stands; maintainer EE validation is the gate.

Turn 13: [#5175](https://github.com/kestra-io/blueprints/pull/5175) SQL identifier
validation (Assert tasks, 15 flows/25 inputs; defaults regex-verified). Deepened census
found no other disjoint classes: verify=False/shell=True/curl|sh/SSH-no/chmod777/
pip-mixed/py-shell-exec all zero; privileged hits are docs recipes except copacetic
buildkit (deliberate). Kestra re-validation of #5174/#5175 blocked: Docker daemon hangs
on container create in this session (worked in turn 8) — local YAML verification only.

Turn 12: per-branch census at branch tips — unbounded python tasks: 0 across all open
branches (last one, terragrunt-output-inventory summarize_inventory, fixed on #5174);
remaining :latest refs in open branches are Kestra dbt/tools images only (declined
digests). Kestra validation of #5174 still blocked: Docker daemon hangs on container
create (image pulled; ps/logs work intermittently with API 1.44).

Turn 10: final disjoint census classes — curl without fail/timeout (6 sites/4 files),
untagged images (terragrunt x6 digest-pinned, zenml-server:0.99.0), PowerShell env fix
(asset-onboard-vm-user) — filed as [#5174](https://github.com/kestra-io/blueprints/pull/5174).
Zero disjoint hits remain for: pip mixed beforeCommands, python shell=True/os.system,
standalone STRING shell interpolations (beyond already-quoted/validated contexts).
Kestra re-validation attempt for #5174 blocked: Docker daemon hangs on container create
(>15 min, image already pulled) — YAML/local verification only for that PR.

Turn 9: in-branch PT60M completions (+88 across #5151/#5159/#5162/#5163/#5166 branches);
[#5173](https://github.com/kestra-io/blueprints/pull/5173) SQL string-literal escaping
(165 occurrences / 46 flows, quote-doubling; identifiers/whole-query/Assert-validated
excluded). Re-census: disjoint no-timeout Python tasks = 0 outside PR-covered files;
disjoint :latest = only declined/unresolvable/placeholder. Kestra re-validation of #5173
blocked by Docker daemon hang on container create (>15 min) — YAML + escape semantics
verified locally instead; driver remains ready.

Turn 8: in-branch timeout completion (+88 PT60M across #5151/#5159/#5162/#5163/#5166
branches) and in-branch digest pins (#5161 atlas/trivy/alpine, #5162 buf/squawk);
[#5172](https://github.com/kestra-io/blueprints/pull/5172) final disjoint timeout batch
(11 tasks — disjoint no-timeout census now zero outside PR-covered files). Re-validated
on live Kestra after these pushes: #5151 16/16, #5162 4/4, #5166 8/8, #5172 8/8 clean;
#5159/#5161 unchanged (only pre-existing EE-type failures). Disjoint :latest remainder:
only maintainer-declined Kestra images, unresolvable minio/azure/pip-audit, placeholders.

Turn 7: timeout batches 6-8 (#5169/#5170/#5171) complete disjoint coverage (248 files);
+126 PT60M insertions consolidated into #5161 branch and its remaining :latest refs
(atlas/trivy/alpine) pinned there; buf/squawk digests pinned on #5162 branch. Kestra
validation: image pulled (2nd attempt) and container started, but daemon wedged
(500s, logs hang >120s, health never responded) — validation driver ready, blocked on
environment. Remaining :latest on main is then only: Kestra dbt/pydata/tools (declined
digests), minio/mc + pip-audit + azure-cli (unresolvable), placeholders, and refs inside
files covered by the open PRs above (#5159/#5167 pin most third-party ones).

Turn 6: #5164/#5165 (PT60M probe batches 3-4, probe-class timeout sweep complete),
#5167 remaining :latest pins (bitnamilegacy kubectl:1.33.4 per #5151 guidance + 4 digests;
Kestra images/minio/azure intentionally untouched), #5168 timeout batch 5 (60 files).
Kestra validation: image `kestra/kestra:latest` finally pulled (digest 69b926bb…) and
container started, but health endpoint never responded within ~15 min and Docker daemon
intermittently returns 500s / hangs on logs — validation driver (kestractl + token dance)
is prepared at the operator's temp dir; rerunning it once the daemon is healthy is the
remaining local-validation step. Maintainer EE validation merged 6 PRs meanwhile.
RESOLVED (turn 8): Kestra OSS container brought healthy (config + basic-auth; Docker API
version pin 1.44 for daemon 500s; MSYS_NO_PATHCONV for config path). Ran
`kestractl flows validate` (v3.6.1, checksum-verified) over every open PR branch's changed
flows: #5137 3/3, #5151 16/16, #5162 4/4, #5163 57/57, #5164 60/60, #5165 88/88, #5166 8/8,
#5167 18/18 clean; #5139 2/6, #5159 36/38, #5161 199/201, #5168-#5171 59/60 each — every
failure is a pre-existing EE-only plugin type/absent-on-OSS feature (spot-verified
identical on unmodified main), none introduced by these diffs. Evidence commented on
each PR. Local container removed after validation.

Turn 5: #5164 PT60M probe batch (60 files/89 tasks), #5165 final probe-class batch
(88 files/115 tasks — probe-class timeout sweep complete), #5166 quoting standalone
STRING shell interpolations (8 files, per-hunk reviewed; naive sweep rejected after
hunk review showed SQL/prose/YAML-quoted contexts it would corrupt). Kestra 2.0 local
validation: kestractl 3.6.1 (windows, checksum-verified) prepared + validation driver
written, but `docker pull kestra/kestra:latest` did not complete in two bounded attempts
(900s timeout, then resume >10min; Docker daemon also intermittently 500s) — blocked on
environment network/daemon, documented here; maintainer EE validation remains the gate
(it merged #5133/#5134/#5135/#5138/#5140/#5145).

Turn 4: #5139 Proxmox exception restored per maintainer; #5151 version tags + Helm CA
propagation. New: #5162 webhook interpolation (SQL escape/env/quoting; census 10 files,
rest by-design safe), #5163 PT60M timeouts (78 tasks/57 files), #5164 PT60M probe-class
batch 3 (89 tasks/60 files). Remaining :latest on main: 135 occ/102 files — covered by
#5159/#5151 when merged except maintainer-declined Kestra dbt/pydata/tools digests and
unresolvable minio/mc, pip-audit, azure-cli.

Turn 3 additions:
- #5139: Proxmox sandbox exception per maintainer (known_hosts=/dev/null restored there; accept-new elsewhere). #5151: version tags (bitnamilegacy/kubectl:1.33.4, dtzar/helm-kubectl:4.3.3) + helmdriftwatch CA propagation into kubeconfig (both variants YAML-validated).
- #5161 grew webhook fixes for ai-math (env) + asyncapi (fetchType STORE/trigger.uri).
- [#5162](https://github.com/kestra-io/blueprints/pull/5162): webhook SQL escaping (llm-token-budget), env (ai-vulnerability), quoted paths (buf/squawk). Webhook census: 10 flows with trigger.* in code contexts; bigquery SQL passthrough/RAG/PromQL are by-design keyed inputs.
- [#5163](https://github.com/kestra-io/blueprints/pull/5163): PT60M timeouts, 78 network Python tasks / 57 disjoint files.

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
- `pip install` in `beforeCommands`: 234 Python tasks (139 lone `pip install requests|kestra`) — 137 migrated (#5136, #5137, #5141–#5144); knative/argo remain (overlap with #5133). Non-requests/kestra lone installs migrated in #5160 (54 files + fred-forecast manual); sling remains (Pebble-conditional). Multi-entry beforeCommands with apt/pip mixes remain.
- Fabricated-fallback ("simulated") blocks: ≥10 files — 8 fixed (Argo/Harbor/K3s/Knative/TruffleHog/Crawl4AI/Groq/SSL)
- `Pebble {{ inputs.* }}` inside script/command fields: 445 files; inside SQL/query fields: 251 files — mostly operator-supplied inputs by design (see Remaining)

## Remaining backlog (documented, not yet PR'd)

1. **`:latest` / untagged container images** — 135 occurrences / 42 distinct images / 109 files.
   Done: Kestra dbt/pydata digests (#5146, 26 files) + legacy kubectl/helm digests (#5151, 16 files).
   Done: third-party digests for 26 images (#5159, 38 files). Unresolvable: minio/mc, pyupio/pip-audit (401), azure-cli (MCR token unreachable) — left tagged. Remaining :latest occurrences are in files already covered by other open PRs (apply same pattern post-merge).
2. **Legacy kubectl watch flows** — TLS verification + digest pins done (#5151, optional
   `KUBE_CA_FILE`); residual: unquoted `{{ inputs.namespace }}` / `{{ secret('MASTERURL') }}`
   in shell (env-var migration follow-up, pattern in #5134/#5137). Self-signed clusters must
   now set `KUBE_CA_FILE` (fail-closed by design).
3. **Task timeouts** — 953/1,012 Python Script tasks have no `timeout:` field. Done: 7 tasks in #5145 (disjoint) + 108 insertions consolidated into pip-batch/#5133/#5137 branches. Remaining no-timeout Python tasks are non-`requests` tasks (boto3/CLI/LLM) — same PT30M insertion pattern applies as follow-up.
4. **Concurrency guards** — 1,624 Schedule files, 349 with `concurrency:`. Done: all 613 sentinel-class files (#5147–#5150, #5152–#5158, batches 1–11). Non-sentinel Schedule-only remainder (~440 files) still lacks concurrency blocks.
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
