# SDK Migration Review Report

**Repository**: `/Users/kyra.wulffert/telco_customer_support/agentic-customer-support`
**Review Date**: 2026-04-27
**Reviewer**: `sdk-reviewer` subagent

---

## Executive Summary

| Severity | Count |
|---|---|
| Critical | 1 |
| High | 4 |
| Medium | 5 |
| Low | 3 |
| **Total** | **13** |

### Highest-Priority Items
1. **Critical**: `mlflow[databricks]==3.9.0rc0` is a release candidate pin; current stable is **MLflow 3.11.1** (released 2026-04-07), with 3.10.x and 3.11.x containing security/observability fixes.
2. **High**: `databricks-sdk==0.73.0` is a hard pin on a release from mid-2025; current stable is **0.105.0** (2026-04-23). ~30 minor versions behind, likely missing serving/workspace API parity.
3. **High**: `databricks-agents==1.9.3` pinned vs. current **1.9.4** (latest available on PyPI per `uv` resolver as of 2026-04-27). Bundled deploy/permissions/monitoring APIs continue to evolve.
4. **High**: `databricks-openai==0.6.1` pinned, current is **0.15.0** (2026-04-22). Major lag.
5. **High**: `databricks-mcp==0.4.0` vs. current **0.9.0** (2026-02-20).

---

## Findings

### Finding 1 — `mlflow[databricks]` pinned to a release candidate
- **Severity**: Critical
- **Files**:
  - `pyproject.toml` line 12
  - `requirements.txt` line 6
- **Current pin**: `mlflow[databricks]==3.9.0rc0` (a pre-release, January 2026)
- **Latest stable**: `mlflow==3.11.1` (released 2026-04-07); also `3.12.0rc0` available
- **Recommended**: pin to `mlflow[databricks]>=3.11,<4` (or at minimum `>=3.10`)
- **Rationale**: Pinning to a release candidate `rc0` in production dependencies is fragile and pulls a build that pre-dates stable bug fixes for tracing, OpenTelemetry GenAI conventions, scorer registration, and pickle-free serialization. Several APIs used in this repo (`mlflow.genai.scorers`, `make_judge`, `mlflow.genai.evaluate`, `ScorerSamplingConfig`) reached stable status only in 3.10/3.11.

### Finding 2 — `databricks-sdk` pinned multiple major versions behind
- **Severity**: High (breaking risk)
- **Files**:
  - `pyproject.toml` line 11
  - `requirements.txt` line 5
- **Current pin**: `databricks-sdk==0.73.0`
- **Latest**: `databricks-sdk==0.105.0` (2026-04-23)
- **Recommended**: `databricks-sdk>=0.105,<1`
- **Rationale**: The SDK is used in `telco_support_agent/ops/deployment.py` (lines 7-11), `telco_support_agent/agents/base_agent.py` (line 12), `telco_support_agent/utils/databricks_workspace.py` (line 23), and `telco_support_agent/tools/registry.py` (line 76). Pinned `0.73.0` is roughly 30 minor versions behind; older versions of `EndpointStateConfigUpdate` / `EndpointStateReady` enums and `serving_endpoints` methods may be missing fields used by current Databricks workspaces.

### Finding 3 — `databricks-agents` slightly behind current
- **Severity**: High
- **Files**:
  - `pyproject.toml` line 18
  - `requirements.txt` line 12
- **Current pin**: `databricks-agents==1.9.3`
- **Latest**: `1.9.4` (latest on PyPI per `uv` resolver, 2026-04-27)
- **Recommended**: `databricks-agents>=1.9.4,<2`
- **Rationale**: `databricks.agents.deploy`, `set_permissions`, `get_deployments`, `delete_deployment`, `set_review_instructions` (used in `telco_support_agent/ops/deployment.py` lines 89, 98, 165, 223, 356) are all still supported in 1.10, but bug fixes (notably workload_size enforcement and improvements to deploy semantics) ship continuously.

### Finding 4 — `databricks-openai` major version lag
- **Severity**: High
- **Files**:
  - `pyproject.toml` line 20
  - `requirements.txt` line 14
- **Current pin**: `databricks-openai==0.6.1`
- **Latest**: `0.15.0` (2026-04-22)
- **Recommended**: `databricks-openai>=0.15,<0.16`
- **Rationale**: Part of the `databricks-ai-bridge` family. Newer versions ship the current `VectorSearchRetrieverTool` API and reranker support. Must remain compatible with `databricks-agents` and `mlflow.genai`.

### Finding 5 — `databricks-mcp` major version lag
- **Severity**: High
- **Files**:
  - `pyproject.toml` line 21
  - `requirements.txt` line 15
- **Current pin**: `databricks-mcp==0.4.0`
- **Latest**: `0.9.0` (2026-02-20)
- **Recommended**: `databricks-mcp>=0.9,<0.10`
- **Rationale**: Five minor versions behind; MCP managed-server APIs and authentication shape have iterated significantly across 2026.

### Finding 6 — `databricks-vectorsearch` minor version behind
- **Severity**: Medium
- **Files**:
  - `pyproject.toml` line 19
  - `requirements.txt` line 13
- **Current pin**: `databricks-vectorsearch>=0.62.0,<0.63`
- **Latest**: `~0.66` (released 2026-02-19)
- **Recommended**: `databricks-vectorsearch>=0.66,<1`
- **Rationale**: `VectorSearchClient` API used in `telco_support_agent/data/vector_search/manager.py` (lines 12, 39, 138-160, 251-262, 304-315) is still supported, but newer releases include deprecation of `budget_policy_id` (replaced by `usage_policy_id`) and updated index API surfaces.

### Finding 7 — `mlflow.utils.databricks_utils.dbutils` import in notebooks
- **Severity**: Medium (deprecated / private API)
- **Files**:
  - `notebooks/03_log_register_agent/log_register_agent.py` line 32
  - `notebooks/00_data_generation/data_generation.py` line 36
  - `notebooks/00_data_generation/delta_to_volume.py` line 37
- **Current usage**: `from mlflow.utils.databricks_utils import dbutils`
- **Recommended replacement**: rely on the implicit `dbutils` provided by the Databricks notebook runtime, or use `from databricks.sdk.runtime import dbutils` (`databricks-sdk>=0.20`).
- **Rationale**: `mlflow.utils.databricks_utils` is internal/private MLflow code (no public API guarantee). Importing private MLflow internals across MLflow 3 minor versions is fragile.

### Finding 8 — `databricks.agents.PermissionLevel` lookup via `getattr`
- **Severity**: Medium (cosmetic / docstring)
- **File**: `telco_support_agent/ops/deployment.py` line 359
- **Current usage**: `permission_level=getattr(agents.PermissionLevel, permission_level)`
- **Latest API**: `agents.PermissionLevel` is still exposed (NO_PERMISSIONS, CAN_VIEW, CAN_QUERY, CAN_REVIEW, CAN_MANAGE) in databricks-agents 1.10. The docstring (lines 320-323) only mentions `CAN_VIEW, CAN_QUERY, CAN_MANAGE` and is now incomplete.
- **Rationale**: Pattern works, but docstring is out-of-date and missing `CAN_REVIEW` / `NO_PERMISSIONS`.

### Finding 9 — `mlflow.deployments.get_deploy_client` for endpoint testing
- **Severity**: Medium (still supported; safer alternatives exist)
- **File**: `notebooks/05_deploy_agent/deploy_agent.py` lines 256, 260, 297-300
- **Current usage**: `from mlflow.deployments import get_deploy_client; client.predict(endpoint=..., inputs=...)`
- **Latest**: `mlflow.deployments.get_deploy_client("databricks")` is still public, but `update_endpoint` is deprecated in MLflow 3 in favor of `update_endpoint_config`/`update_endpoint_tags`/`update_endpoint_rate_limits`/`update_endpoint_ai_gateway`. The `route_optimized` parameter is deprecated.
- **Recommended**: For testing inference, prefer `WorkspaceClient().serving_endpoints.query(...)` from databricks-sdk.
- **Rationale**: This file uses only `predict()`, which is fine, but the entry point for the deployments API is being narrowed.

### Finding 10 — `ResponsesAgent` interface usage
- **Severity**: Low (informational — confirming current)
- **Files**:
  - `telco_support_agent/ops/logging.py` lines 19, 143
  - `telco_support_agent/agents/base_agent.py` lines 14-19
  - `telco_support_agent/agents/supervisor.py` lines 10-14
- **Current usage**: `mlflow.pyfunc.ResponsesAgent` and `mlflow.types.responses.ResponsesAgent{Request,Response,StreamEvent}`
- **Status**: Still the recommended interface in MLflow 3.11; Databricks docs explicitly recommend authoring agents via `ResponsesAgent` and skipping signature inference. **No action required.**

### Finding 11 — `mlflow.pyfunc.log_model` parameters
- **Severity**: Low (compliant)
- **File**: `telco_support_agent/ops/logging.py` lines 114-122
- **Current usage**: `mlflow.pyfunc.log_model(python_model=..., name=name, ...)`
- **Status**: MLflow 3 deprecated `artifact_path` in favor of `name`. This file already uses `name=`. ✓
- **Note**: File still wraps the call in `with mlflow.start_run():` (line 101) — in MLflow 3 a run is no longer required for `log_model`. Optional simplification, not a bug.

### Finding 12 — `mlflow.set_registry_uri("databricks-uc")` redundant in MLflow 3
- **Severity**: Low (cosmetic)
- **File**: `telco_support_agent/ops/registry.py` line 12
- **Current usage**: `mlflow.set_registry_uri("databricks-uc")`
- **Status**: In MLflow 3, the default registry URI is already `databricks-uc` on Databricks workspaces. Setting it explicitly is harmless but unnecessary.

### Finding 13 — `unitycatalog-ai` and `unitycatalog-openai` tightly bounded
- **Severity**: Medium
- **Files**:
  - `pyproject.toml` lines 16-17
  - `requirements.txt` lines 10-11
- **Current pins**: `unitycatalog-ai[databricks]>=0.3.2,<0.4` and `unitycatalog-openai[Databricks]>=0.2.0,<0.3`
- **Recommended**: Verify against the latest 0.3.x line for `unitycatalog-ai` (0.3.2 is current). Ranges are acceptable, but tight upper bounds will block adopting `0.4.x` once published. Re-evaluate when bumping `databricks-agents` to ≥1.10.

---

## Summary of Recommended Version Changes

```
databricks-sdk:           0.73.0        -> >=0.105,<1
mlflow[databricks]:       3.9.0rc0      -> >=3.11,<4
databricks-agents:        1.9.3         -> >=1.9.4,<2
databricks-vectorsearch:  >=0.62,<0.63  -> >=0.66,<1
databricks-openai:        0.6.1         -> >=0.15,<0.16
databricks-mcp:           0.4.0         -> >=0.9,<0.10
```

### APIs to Watch (no action needed today, but track)
- `mlflow.genai.scorers.ScorerSamplingConfig`, `delete_scorer`, `list_scorers` (used in `telco_support_agent/ops/monitoring.py` lines 3, 44, 50, 76 and `notebooks/06_monitoring/setup_monitoring.py` line 114) — current API in MLflow 3.11; the `scorer.register(...).start(...)` chain has had churn through 3.10→3.11.
- `mlflow.genai.judges.make_judge` (`telco_support_agent/evaluation/scorers.py` line 6) — uses `feedback_value_type=Literal[...]` which is current 3.11 syntax.
- `mlflow.genai.evaluate` (`notebooks/04_evals/run_offline_evals.py` line 130) — current entry point in MLflow 3 (replacing `mlflow.evaluate`).

---

## Sources
- [databricks-sdk on PyPI](https://pypi.org/project/databricks-sdk/)
- [databricks-agents on PyPI](https://pypi.org/project/databricks-agents/)
- [databricks-vectorsearch on PyPI](https://pypi.org/project/databricks-vectorsearch/)
- [databricks-openai on PyPI](https://pypi.org/project/databricks-openai/)
- [databricks-mcp on PyPI](https://pypi.org/project/databricks-mcp/)
- [MLflow releases](https://mlflow.org/releases/)
- [MLflow 3 for GenAI on Databricks](https://docs.databricks.com/aws/en/mlflow3/genai/)
- [Migrate to MLflow 3 from Agent Evaluation](https://docs.databricks.com/aws/en/mlflow3/genai/agent-eval-migration)
- [MLflow deployments API](https://mlflow.org/docs/latest/python_api/mlflow.deployments.html)
- [Databricks Agents API docs](https://api-docs.databricks.com/python/databricks-agents/latest/databricks_agent_framework.html)
