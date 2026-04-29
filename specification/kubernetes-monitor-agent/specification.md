# Specification: kubernetes-monitor-agent

> **Guidelines**: Read [guidelines.md](../guidelines.md) and [guidelines-agent.md](../guidelines-agent.md) before executing ANY tasks below. Follow all constraints described there throughout execution.

## Basic Setup

- [ ] Read `product-requirements-document.md` and `intent.md` as primary inputs
- [ ] Bootstrap agent code in `assets/kubernetes-monitor-agent/` using skill `sap-agent-bootstrap` (invoke from inside `assets/kubernetes-monitor-agent/`, use copy commands — do NOT create files manually)
- [ ] Install dependencies, validate the agent starts and responds at `/.well-known/agent.json`

## Kubernetes Client Integration

- [ ] Add `kubernetes` Python SDK to `requirements.txt` (package: `kubernetes`)
- [ ] Create `assets/kubernetes-monitor-agent/app/k8s_client.py`:
  - Implement `get_k8s_client() -> client.CoreV1Api` that auto-detects connection mode:
    - If running in-cluster (`/var/run/secrets/kubernetes.io/serviceaccount/token` exists), use `config.load_incluster_config()`
    - Otherwise, load from `KUBECONFIG` env variable or default `~/.kube/config` via `config.load_kube_config()`
  - Expose `get_apps_client() -> client.AppsV1Api` for deployment/replicaset operations
  - Expose `get_core_client() -> client.CoreV1Api` for pod/node operations
  - All clients are created lazily and cached as module-level singletons

## Event Watcher

- [ ] Create `assets/kubernetes-monitor-agent/app/tools/watch_events_tool.py`:
  - Implement `watch_kubernetes_events(namespace: str = "") -> list[dict]` — uses the Kubernetes `Watch` object to stream events from all namespaces (empty string = all) or a specific namespace
  - Filter to only `Warning` type events
  - Return list of event dicts with keys: `name`, `namespace`, `reason`, `message`, `involved_object_kind`, `involved_object_name`, `count`, `first_time`, `last_time`
  - Handle `ResourceVersionTooOldError` by resetting and restarting the watch
  - Timeout after `WATCH_TIMEOUT_SECONDS` (env var, default 30) per watch cycle

## Event Classification

- [ ] Create `assets/kubernetes-monitor-agent/app/tools/classify_event_tool.py`:
  - Implement `classify_kubernetes_event(reason: str, message: str, involved_object_kind: str) -> dict` that returns `{"failure_class": str, "strategy": str, "requires_human": bool}`
  - Supported failure classes and their strategies:
    - `CrashLoopBackOff` → strategy `restart_pod`
    - `OOMKilled` → strategy `restart_pod`
    - `BackOff` with image context → `ImagePullBackOff` → strategy `notify_only`
    - `Failed` with image pull context → `ImagePullBackOff` → strategy `notify_only`
    - `NodeNotReady` → strategy `cordon_node`
    - `NodeHasDiskPressure` → strategy `cordon_node`
    - `NodeHasMemoryPressure` → strategy `cordon_node`
    - `ScalingReplicaSet` with mismatch context → strategy `scale_deployment`
    - `ProgressDeadlineExceeded` → strategy `rollback_deployment`
    - Any unrecognised reason → `Unknown` → strategy `notify_only`, `requires_human: true`
  - Classification is rule-based (no LLM call needed for this tool — fast path for well-known patterns)

## Remediation Tools

- [ ] Create `assets/kubernetes-monitor-agent/app/tools/restart_pod_tool.py`:
  - Implement `restart_pod(namespace: str, pod_name: str, dry_run: bool = False) -> dict`:
    - If `dry_run` or `DRY_RUN` env var is `"true"`, log intended action and return `{"action": "restart_pod", "status": "dry_run", ...}`
    - Otherwise delete the pod via `core_v1.delete_namespaced_pod(pod_name, namespace)` to trigger a clean restart
    - Return `{"action": "restart_pod", "status": "executed", "namespace": namespace, "pod_name": pod_name}`
    - Log the action before and after execution

- [ ] Create `assets/kubernetes-monitor-agent/app/tools/cordon_node_tool.py`:
  - Implement `cordon_node(node_name: str, dry_run: bool = False) -> dict`:
    - If `dry_run` or `DRY_RUN` env var is `"true"`, return dry-run result
    - Otherwise patch the node with `{"spec": {"unschedulable": True}}` via `core_v1.patch_node`
    - Return result dict with action, status, node_name
    - Log the action

- [ ] Create `assets/kubernetes-monitor-agent/app/tools/rollback_deployment_tool.py`:
  - Implement `rollback_deployment(namespace: str, deployment_name: str, dry_run: bool = False) -> dict`:
    - If `dry_run` or `DRY_RUN` env var is `"true"`, return dry-run result
    - Get current deployment and its `rollout.kubernetes.io/revision` annotation
    - Patch the deployment to trigger a rollback by updating annotation `deployment.kubernetes.io/revision` to previous revision
    - Return result dict with action, status, namespace, deployment_name
    - Log the action

- [ ] Create `assets/kubernetes-monitor-agent/app/tools/scale_deployment_tool.py`:
  - Implement `scale_deployment(namespace: str, deployment_name: str, desired_replicas: int, dry_run: bool = False) -> dict`:
    - If `dry_run` or `DRY_RUN` env var is `"true"`, return dry-run result
    - Patch deployment spec replicas to `desired_replicas` via `apps_v1.patch_namespaced_deployment_scale`
    - Return result dict with action, status, namespace, deployment_name, desired_replicas
    - Log the action

## Outcome Verification

- [ ] Create `assets/kubernetes-monitor-agent/app/tools/verify_remediation_tool.py`:
  - Implement `verify_pod_health(namespace: str, pod_name: str) -> dict`:
    - Read pod status via `core_v1.read_namespaced_pod_status(pod_name, namespace)`
    - Return `{"healthy": bool, "phase": str, "reason": str}` based on pod phase and container statuses
  - Implement `verify_node_health(node_name: str) -> dict`:
    - Read node conditions via `core_v1.read_node_status(node_name)`
    - Return `{"healthy": bool, "conditions": list}` based on `Ready` condition status
  - Implement `verify_deployment_health(namespace: str, deployment_name: str) -> dict`:
    - Read deployment status; return `{"healthy": bool, "available_replicas": int, "desired_replicas": int}`

## Back-Off Registry

- [ ] Create `assets/kubernetes-monitor-agent/app/backoff_registry.py`:
  - Implement in-memory `BackOffRegistry` class with:
    - `increment(resource_key: str) -> int` — increments and returns the current count for a resource key (`{namespace}/{name}`)
    - `get(resource_key: str) -> int` — returns the current attempt count (0 if never seen)
    - `reset(resource_key: str)` — resets count after successful remediation
    - `has_exceeded(resource_key: str, max_attempts: int) -> bool` — returns True if count >= max_attempts
  - `MAX_REMEDIATION_ATTEMPTS` constant: read from `MAX_REMEDIATION_ATTEMPTS` env var, default `3`

## Notification Tools

- [ ] Create `assets/kubernetes-monitor-agent/app/tools/notify_tool.py`:
  - Implement `send_slack_notification(message: str, resource_name: str, namespace: str, event_type: str, remediation_attempted: str = "") -> dict`:
    - Read `SLACK_WEBHOOK_URL` from environment; if not set, log a warning and return `{"status": "skipped", "reason": "SLACK_WEBHOOK_URL not configured"}`
    - POST JSON payload to Slack webhook with fields: cluster name (from `K8S_CLUSTER_NAME` env var, default `"unknown"`), namespace, resource_name, event_type, remediation_attempted, timestamp
    - Return `{"status": "sent", "channel": "slack"}` on success or `{"status": "failed", "error": str}` on failure
  - Implement `send_email_notification(subject: str, body: str) -> dict`:
    - Read `SMTP_HOST`, `SMTP_PORT`, `SMTP_FROM`, `SMTP_TO` from environment; if any missing, log warning and skip
    - Send email via `smtplib.SMTP`; return status dict
  - Implement `send_escalation_alert(namespace: str, resource_name: str, event_type: str, failure_class: str, remediation_attempted: str, attempt_count: int) -> dict`:
    - Composes a structured message and calls both `send_slack_notification` and `send_email_notification`
    - Returns combined result dict with statuses for each channel

## Agent System Prompt & Orchestration

- [ ] Update `assets/kubernetes-monitor-agent/app/agent.py` `@prompt_section` to include:
  - The agent monitors Kubernetes cluster events and autonomously resolves failures
  - Supported failure classes and their remediation strategies (from classification tool)
  - Escalation behaviour: after `MAX_REMEDIATION_ATTEMPTS` failed attempts, always escalate via notification
  - Always verify remediation outcome before marking an issue resolved
  - When DRY_RUN is true, log intended actions without executing them
  - Never hallucinate cluster state — always use tools to read real data
  - For ImagePullBackOff: always escalate immediately (no auto-remediation possible)

- [ ] Wire all tools from `tools/` directory into the agent graph in `agent.py`:
  - `watch_kubernetes_events`
  - `classify_kubernetes_event`
  - `restart_pod`
  - `cordon_node`
  - `rollback_deployment`
  - `scale_deployment`
  - `verify_pod_health`, `verify_node_health`, `verify_deployment_health`
  - `send_escalation_alert`
  - Ensure tools are plain Python functions decorated with `@tool` (LangChain) — NOT MCP tools (no SAP API integration needed)
  - Add `kubernetes` to `requirements.txt` if not already present

## Business Step Instrumentation

- [ ] Implement milestones in the agent's core orchestration logic (`agent.py` or a dedicated `orchestrator.py`):

  **M1 — Event Detected:**
  - `@tracer.start_as_current_span("M1_event_detected")` wrapping event ingestion
  - On achievement: `logger.info("M1.achieved: kubernetes event detected — type=%s, namespace=%s, resource=%s", event_type, namespace, resource_name)`
  - On miss (watch timeout/error): `logger.warning("M1.missed: event watch stream interrupted or no qualifying events received in interval")`

  **M2 — Issue Classified:**
  - `@tracer.start_as_current_span("M2_issue_classified")` wrapping classification
  - On achievement: `logger.info("M2.achieved: event classified — class=%s, strategy=%s", failure_class, strategy)`
  - On miss (unknown class): `logger.warning("M2.missed: event classification failed or no matching strategy found — escalating")`

  **M3 — Remediation Attempted:**
  - `@tracer.start_as_current_span("M3_remediation_attempted")` wrapping tool execution
  - On achievement: `logger.info("M3.achieved: remediation action executed — tool=%s, resource=%s, attempt=%d", tool_name, resource_name, attempt_count)`
  - On miss (tool exception): `logger.error("M3.missed: remediation action failed to execute — tool=%s, error=%s", tool_name, error_message)`

  **M4 — Remediation Outcome Evaluated:**
  - `@tracer.start_as_current_span("M4_outcome_evaluated")` wrapping verification
  - On achievement: `logger.info("M4.achieved: remediation verified successful — resource=%s, elapsed=%ds", resource_name, elapsed_seconds)`
  - On miss: `logger.warning("M4.missed: resource still unhealthy after remediation — resource=%s, attempt=%d", resource_name, attempt_count)`

  **M5 — Escalation Triggered:**
  - `@tracer.start_as_current_span("M5_escalation_triggered")` wrapping notification dispatch
  - On achievement: `logger.info("M5.achieved: escalation notification sent — channels=%s, resource=%s", channels, resource_name)`
  - On miss: `logger.error("M5.missed: notification delivery failed — channels=%s, error=%s", channels, error_message)`

- [ ] Verify `auto_instrument()` is called at the top of `main.py` before any AI framework imports

## Environment Variables

- [ ] Document all required/optional environment variables in a comment block at the top of `assets/kubernetes-monitor-agent/app/agent.py`:
  - `KUBECONFIG` — path to kubeconfig file (optional; uses in-cluster config when running as pod)
  - `K8S_CLUSTER_NAME` — display name for the cluster in notifications (default: `"unknown"`)
  - `WATCH_TIMEOUT_SECONDS` — event watch cycle timeout in seconds (default: `30`)
  - `MAX_REMEDIATION_ATTEMPTS` — back-off threshold per resource (default: `3`)
  - `DRY_RUN` — set to `"true"` to log actions without executing them (default: `"false"`)
  - `SLACK_WEBHOOK_URL` — Slack incoming webhook URL for escalation alerts (optional)
  - `SMTP_HOST`, `SMTP_PORT`, `SMTP_FROM`, `SMTP_TO` — SMTP settings for email notifications (optional)

## Testing

- [ ] `conftest.py` only sets `IBD_TESTING=true` — this causes the agent to run with mock tool results during tests
- [ ] Write unit tests in `assets/kubernetes-monitor-agent/tests/`:
  - `test_watch_events_tool.py` — mock `kubernetes.Watch`, verify event filtering and reconnection logic
  - `test_classify_event_tool.py` — test all supported failure classes and the unknown fallback
  - `test_restart_pod_tool.py` — test dry-run mode and real execution path (mock `CoreV1Api`)
  - `test_cordon_node_tool.py` — test dry-run mode and real execution path
  - `test_rollback_deployment_tool.py` — test dry-run mode and real execution path
  - `test_scale_deployment_tool.py` — test dry-run mode and real execution path
  - `test_verify_remediation_tool.py` — test pod, node, and deployment health checks
  - `test_backoff_registry.py` — test increment, reset, and `has_exceeded` logic
  - `test_notify_tool.py` — test Slack and email with env vars set and unset (mock HTTP/SMTP)
  - Run each test immediately after writing it
- [ ] Write one integration test `tests/test_integration.py` executing an end-to-end agent flow with real LLM (mock Kubernetes API and notification channels; never mock the LLM)
- [ ] Run `pytest` from `assets/kubernetes-monitor-agent/` (no args, no extra flags)
- [ ] If coverage < 70%, add targeted tests until threshold met
- [ ] Verify `assets/kubernetes-monitor-agent/app/agent.py` has exactly 3 decorated functions: run `grep -c "^@agent_model\|^@agent_config\|^@prompt_section" assets/kubernetes-monitor-agent/app/agent.py` and confirm it returns 3
- [ ] Run `pytest` again from `assets/kubernetes-monitor-agent/` (no args) to generate final `test_report.json`
- [ ] Verify `test_report.json` exists in `assets/kubernetes-monitor-agent/`
