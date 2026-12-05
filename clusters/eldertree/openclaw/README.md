# OpenClaw Deployment

## December 4 recovery configuration

The active chat path uses the native Ollama transport for `ollama-tailscale` at the Mac's Tailscale
endpoint (no `/v1` suffix), Qwen for agent turns, and Nemotron Nano 4B for
compaction. Model parameters explicitly request a 65,536-token context and
disable thinking. Output budgets are bounded in the provider definitions.
`configmap.yaml` is authoritative for the current route.

Scheduled heartbeats are disabled with `agents.defaults.heartbeat.every: "0m"`.
The December 4 incident produced hourly Telegram failures while the Mac model
endpoint was unavailable. Runtime `system heartbeat disable` stops the immediate
cycle but does not replace this persistent configuration.

The Mac must be awake, Tailscale connected, and Ollama listening beyond localhost.
`launchctl setenv OLLAMA_HOST 0.0.0.0:11434` affects newly launched GUI processes;
quit and reopen the actual Ollama application to apply it. Verify `/api/tags`
from the gateway pod rather than relying on a localhost test. This launchctl
setting is session-scoped and must be reapplied after a new login; this change
does not install another Mac daemon or promise Mac-independent availability.

Before repairing a full session, create and verify a private state backup outside
the source state directory, then retain it on persistent storage. Use normal
session compaction rather than `--max-lines` truncation or resetting user history.
Validate an isolated agent turn and compaction before compacting the user session.

Personal AI assistant powered by OpenClaw on Eldertree, with Elder for cluster
and repository operations. Chat and compaction run on the Mac through the
native Ollama transport. Automatic paid chat fallbacks remain disabled.

| Task | Model | Context / output budget |
| --- | --- | --- |
| Agent turns | `ollama-tailscale/qwen3.6:35b-mlx` | 65,536 / 4,096 tokens |
| Compaction | `ollama-tailscale/nemotron-3-nano:4b-mlx` | 65,536 / 2,048 tokens |

The smaller compactor is for summarization, not a general autonomous coding
fallback. Nano's earlier benchmark included stream-finalization recovery, so
validate actual compaction results rather than assuming equivalent agent quality.
The Pi-hosted model remains a separate deployment; its 16k context cannot hold
the full agent prompt and it is not in the automatic chat chain.

The provider uses `api: "ollama"` and `http://100.97.229.104:11434` without `/v1`.
`agents.defaults.models` supplies `num_ctx` and `thinking: false` for both models.
These native parameters control the actual request, while `contextWindow`
declares the gateway's budget. The Mac must remain available for both tasks.

## Cluster image releases

OpenClaw uses the workspace's existing [shared Docker workflow](https://github.com/raolivei/github-workflows/blob/main/README.md).
The caller is `.github/workflows/build-openclaw-arm64.yml`; GHCR login, image
metadata, tags, content hashes, caching and publishing remain owned by
`raolivei/github-workflows/.github/workflows/docker-build.yml@main`.

| File | Owns |
| --- | --- |
| Repository root `VERSION` | Published image version, as read by the shared workflow |
| `docker/build.lock.json` | Upstream OpenClaw tag/digest and kubectl version/checksum |
| `docker/Dockerfile` | Build instructions consuming those locked arguments |

The root pi-fleet version `1.4.0` publishes
`ghcr.io/raolivei/openclaw:v1.4.0`, containing upstream OpenClaw `2026.11.3`.
There is no separate component VERSION or custom publisher. The shared
workflow's existing semver, branch, SHA, content and latest tags are retained;
Flux selects full semver tags within the approved migration range.

Pull requests run the shared `version-check.yml` to enforce root VERSION and
CHANGELOG updates, plus OpenClaw-specific tests on a native ARM64 runner.
The latter build a local image, validate managed config, exercise Doctor and
repeated startup, and check gateway/Ollama health with disposable state.
They use placeholder credentials and disable Telegram in the test gateway.
These test helpers do not log in to GHCR or publish images.

All runs validate first, then call the shared Docker workflow with
`image-name: openclaw`, the Docker context, and its existing `build-args`
input. PRs pass `push: false`; main and manual runs publish the validated source.
`scripts/openclaw/build_inputs.py` only validates the lock file and emits its
arguments; it does not define a tagging, versioning or publishing policy.

Release procedure follows the workspace conventions:

1. Review upstream compatibility and migration requirements, update the lock
   file, and bump the repository root VERSION and CHANGELOG.
2. Let the PR checks validate the change. Publication uses the existing shared
   workflow on main or a manual run.
3. For this coordinated initial image/config migration, run **Build OpenClaw
   ARM64** on the branch and verify the shared build succeeds before merging
   the new HelmRelease tag. This follows the existing image-before-tag rule.
   There is no separate `publish_release` input or artifact promotion command.
4. Flux image automation follows published semver tags within the approved
   policy, commits the image update, and reconciles the HelmRelease.
5. Verify Doctor completion, a Telegram DM and an approved Elder operation.

The policy opens `>=1.4.0 <1.5.0` after the preceding `2026.9.5` runtime has
repaired and verified the live state. Fresh-state CI does not prove live-PVC
migration. If Doctor reports retired state requiring another intermediate
version, follow the [upstream migration policy](https://github.com/openclaw/openclaw/blob/v2026.11.3/docs/gateway/doctor/config-migrations.md)
from a preserved backup before promoting the upgrade.

kubectl `1.35.10` matches the cluster's declared `1.35` control-plane minor.
Ollama `0.40.16` is pinned by digest; Elder stays at its latest declared source
version `0.3.7`. Node and Bun are supplied by the selected upstream image.

`docker/startup.sh` applies the managed exec policy with `openclaw approvals set`
to the canonical SQLite store. It never recreates the retired state-directory
`exec-approvals.json`; leftover legacy files trigger Doctor even if an earlier
migration marker exists. The script preserves the actual PVC config before ConfigMap refresh,
seeds a private writable copy and runs Doctor once per runtime/config hash.
Doctor is bounded to 300 seconds; liveness waits 600 seconds. Failures leave
no success marker and a diagnostic log in
`~/.openclaw/migration-backups/`. Config validation runs on every start.
Take a PVC snapshot before a persisted-state upgrade; config backups alone
cannot reverse a database-schema migration.

Local checks (Python and PyYAML required):

```bash
python3 scripts/openclaw/build_inputs.py
python3 -m unittest discover -s scripts/openclaw -p 'test_*.py' -v
```

## Features

- **Telegram Integration**: Chat via `@eldertree_assistant_bot`
- **Local-first LLM chain**: Mac `qwen2.5:32b` primary (LAN, Tailscale fallback) → cluster `qwen2.5:3b` → OpenRouter/Groq cloud last resort (see [Model chain](#model-chain-local-first-with-on-demand-cloud-escalation))
- **Elder best-answer**: Elder can query Gemini + Groq + Ollama in parallel and judge the best answer; pass `"anthropic"` to opt in to Claude Sonnet 5 for harder investigations
- **SwimTO Integration**: Query Toronto pool schedules
- **Kubernetes Access**: Cluster-wide operator RBAC via in-pod `kubectl` (workloads, Flux, ingress, secrets, etc.); storage (PV/PVC/snapshots/StorageClass) and cluster control-plane APIs are read-only — see [rbac.yaml](rbac.yaml)
- **Elder Agent**: Code browsing, GitHub issues/PRs, FluxCD, project planning
- **Control Center**: Live cluster topology + health at `https://control.eldertree.local` (Elder SPA; LAN/Tailscale) — see [CONTROL_CENTER.md](../../../docs/CONTROL_CENTER.md)
- **Web Search**: Brave Search API
- **Web UI**: `https://openclaw.eldertree.local`

## Architecture

```
┌─────────────┐     ┌──────────────┐     ┌───────────────────────────────────────┐
│  Telegram   │────▶│   OpenClaw   │────▶│  1. Mac qwen2.5:32b  (LAN)           │
│   Web UI    │◀────│   Gateway    │◀────│  2. Mac qwen2.5:32b  (Tailscale)     │
└─────────────┘     └──────┬───────┘     │  3. Cluster qwen2.5:3b  (Pi5, local) │
                           │             │  4. OpenRouter/Groq     (cloud)       │
                           ▼             └───────────────────────────────────────┘
                    ┌──────────────┐     ┌──────────────┐
                    │    Elder     │────▶│  SwimTO API  │
                    │  (cluster,   │     │  (internal)  │
                    │   code, GH)  │     └──────────────┘
                    └──────────────┘
```

**Resilience:** OpenClaw tries the Mac over LAN first (fastest); a dead LAN path fails in ~7ms so it
falls through to the same Mac model over Tailscale near-instantly, then to the always-on cluster-local
`qwen2.5:3b`, then to cloud providers. Elder's `elder_best_answer` queries Gemini + Groq + Ollama in
parallel and judges the best answer for its normal tool calls; pass `"anthropic"` in `providers` to
explicitly escalate a hard investigation to Claude Sonnet 5 (see [Model chain](#model-chain-local-first-with-on-demand-cloud-escalation)).

## Quick Start

### 1. Get Credentials

1. **Telegram Bot**: Message [@BotFather](https://t.me/botfather), send `/newbot`
2. **OpenRouter API Key**: [openrouter.ai](https://openrouter.ai) (primary LLM for OpenClaw)
3. **Groq API Key** (optional): [console.groq.com](https://console.groq.com) (fallback)
4. **Gemini API Key** (optional): [aistudio.google.com](https://aistudio.google.com) (for Elder best-answer only)

### 2. Store Secrets

Run the setup script:

```bash
./scripts/setup-openclaw.sh
```

Prompts for: Telegram, OpenRouter, Groq (optional), Gemini (optional, for Elder).

### 3. Deploy

OpenClaw is enabled in `clusters/eldertree/kustomization.yaml`. Push to trigger Flux deployment.

## META Actions (Self-Upgrade)

Elder can upgrade itself or OpenClaw:

- **elder_upgrade**: Trigger GitHub Actions rebuild (requires approval)
- **elder_version**: Get current Elder and OpenClaw versions

OpenClaw upgrades follow the reviewed release procedure above. A workflow
dispatch validates the committed lock; it does not select an arbitrary upstream
version. Elder's legacy `version` request field is not a release-selection API.

## Secrets

| Path                          | Description                                      |
| ----------------------------- | ------------------------------------------------ |
| `secret/openclaw/telegram`    | Telegram bot token                               |
| `secret/openclaw/openrouter`  | OpenRouter API key (primary LLM)                 |
| `secret/openclaw/groq`        | Groq API key (optional fallback)                 |
| `secret/openclaw/gemini`      | Google AI key (optional; Elder best-answer only)|
| `secret/openclaw/gateway`     | Gateway authentication token (auto-generated)    |
| `secret/openclaw/brave`       | Brave Search API key (for web search)            |

## Verification (Post-Deploy)

After pushing changes and Flux reconciling:

```bash
export KUBECONFIG=~/.kube/config-eldertree

# 1. Pods running
kubectl get pods -n openclaw

# 2. Elder best-answer endpoint (requires ELDER API key or auth)
curl -X POST https://elder.eldertree.local/api/llm/best-answer \
  -H "Content-Type: application/json" \
  -d '{"prompt": "What is 2+2?", "providers": ["gemini", "groq"], "judge": false}'

# 3. Provider status
curl https://elder.eldertree.local/api/llm/providers
```

## Monitoring

```bash
kubectl get pods -n openclaw
kubectl logs -n openclaw -l app=openclaw -f
kubectl get externalsecret -n openclaw
```

## Web UI Access (Gateway Token)

The gateway uses **`auth.mode: token`** so **in-pod tools** (sessions list, internal WebSocket clients) authenticate with `OPENCLAW_GATEWAY_TOKEN` — trusted-proxy cannot work for those loopback connections (no `X-Forwarded-User`). Open https://openclaw.eldertree.local and **paste the gateway token** when prompted (value from Vault `secret/openclaw/gateway` property `token`, or `kubectl get secret openclaw-secrets -n openclaw -o jsonpath='{.data.OPENCLAW_GATEWAY_TOKEN}' | base64 -d`).

## Troubleshooting

### Bot not responding

1. Check pod: `kubectl get pods -n openclaw`
2. Check logs: `kubectl logs -n openclaw -l app=openclaw`
3. Verify secrets: `kubectl get externalsecret -n openclaw`

### Secret sync failed

1. Unseal Vault: `./scripts/operations/unseal-vault.sh`
2. Verify secret exists in Vault
3. `kubectl describe externalsecret openclaw-secrets -n openclaw`

### API rate limits

OpenRouter and Groq have their own limits. Fallback to Groq activates automatically when OpenRouter fails.

### Web UI "gateway token missing"

Paste the token from Vault `secret/openclaw/gateway` (synced into `openclaw-secrets` as `OPENCLAW_GATEWAY_TOKEN`). Ensure `gateway.auth.mode` is `token` and `gateway.auth.token` expands `${OPENCLAW_GATEWAY_TOKEN}` in [`configmap.yaml`](configmap.yaml), then restart the OpenClaw pod.
