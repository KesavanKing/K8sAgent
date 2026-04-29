# Product Requirements Document (PRD)

**Title:** Kubernetes Monitoring and Auto-Remediation Agent  
**Date:** 2026-04-29  
**Owner:** Platform Engineering / SRE Team  
**Solution Category:** AI Agent

---

## Product Purpose & Value Proposition

**Elevator Pitch:**  
Kubernetes clusters emit a continuous stream of operational events. When something goes wrong — a pod crashes, a node becomes unresponsive, or a deployment stalls — engineers must manually diagnose and fix each issue. This agent eliminates that toil by watching the cluster in real time, classifying every Warning/Error event, and autonomously applying the correct remediation action. When it cannot fix an issue, it immediately notifies operators via Slack or email.

**Business Need:**  
Platform and SRE teams face high operational burden from repetitive Kubernetes failure management. Mean time to recovery (MTTR) is inflated by manual triage, and on-call fatigue increases with cluster scale. No standard SAP product covers Kubernetes-native event watching or autonomous workload remediation — a custom AI agent is required.

**Expected Value:**
- Significant reduction in MTTR for common failure classes (pod restarts, node issues, deployment rollbacks)
- Reduction in manual on-call intervention for routine cluster failures
- Consistent, auditable remediation actions across all cluster namespaces

**Product Objectives (Prioritized):**
1. Continuously watch Kubernetes events in real time and detect all Warning/Error-level events
2. Autonomously classify events and apply appropriate remediation actions (pod restart, node cordon/drain, deployment rollback/scale)
3. Verify remediation outcomes and escalate unresolvable issues via Slack/email
4. Support both in-cluster (ServiceAccount) and external (kubeconfig) deployment modes
5. Provide full observability of agent actions via OpenTelemetry instrumentation

---

## User Profiles & Personas

### Primary Persona: Alex — Site Reliability Engineer

Alex is a 32-year-old SRE who manages a multi-namespace Kubernetes cluster running production workloads. They spend 30–40% of on-call hours responding to cluster alerts, most of which follow predictable patterns: restarting crashed pods, cordoning pressure-afflicted nodes, or triggering deployment rollbacks. Alex is highly technical, comfortable with kubectl and YAML, and wants the agent to handle routine remediations so they can focus on systemic improvements. Alex's key frustration is context-switching from project work to fix issues that a script could handle.

### Secondary Persona: Jordan — DevOps Engineer

Jordan is a 28-year-old DevOps engineer who deploys application updates to the cluster multiple times a day. Jordan cares about deployment reliability and wants fast notification when a rollout fails or replicas are not meeting desired state. Jordan is less focused on node-level operations and more on application-layer events. Jordan needs to know quickly when the agent has taken action on their deployments and whether it succeeded.

### Other User Types

- **IT Operations Manager** — reviews escalation alerts and audit logs to understand cluster health trends and agent activity.

---

## Goals and Non-Goals

### Goals (In Scope)

- Watch all Kubernetes events cluster-wide in real time via the Kubernetes Watch API
- Detect and classify pod failures: CrashLoopBackOff, OOMKilled, ImagePullBackOff
- Detect and respond to node conditions: NotReady, disk pressure, memory pressure
- Detect and resolve deployment issues: replica mismatches, stalled rollouts
- Execute autonomous remediation actions: pod deletion/restart, node cordon, deployment rollback, deployment scaling
- Verify remediation success by re-checking cluster state after each action
- Escalate with Slack and/or email notification when auto-remediation fails or no strategy applies
- Implement a back-off counter to prevent runaway remediation loops
- Support both in-cluster and external kubeconfig authentication
- Provide structured, auditable logs of all agent decisions and actions

### Non-Goals (Out of Scope)

- Cluster provisioning or infrastructure lifecycle management
- Custom application-level health checks beyond standard Kubernetes events
- Integration with SAP systems (S/4HANA, SAP Cloud ALM) in this initial version
- Full incident management workflow (ServiceNow, ITSM ticketing) — notification only
- UI dashboard or operator console

---

## Requirements

### Must-Have Requirements

**R1: Real-Time Event Stream Ingestion**

- **Problem to Solve**: Operators have no continuous, automated watch on cluster events; issues are caught reactively.
- **User Story**: As an SRE, I need the agent to continuously watch all Kubernetes events so that issues are detected immediately without manual monitoring.
- **Acceptance Criteria**:
  - Given the agent is running, when a Warning or Error-level event occurs in any namespace, then the agent receives and processes it within 5 seconds.
  - Given a connection interruption, when the watch stream reconnects, then the agent resumes from the correct resource version without duplicate processing.
- **Maps to Objective**: 1
- **Priority Rank**: 1

**R2: Event Classification**

- **Problem to Solve**: Not all events require the same response; the agent must understand event types to apply the right fix.
- **User Story**: As an SRE, I need the agent to classify each detected event so that the correct remediation strategy is selected automatically.
- **Acceptance Criteria**:
  - Given a detected event, when the agent processes it, then it correctly identifies the event type from the supported classes (CrashLoopBackOff, OOMKilled, ImagePullBackOff, NodeNotReady, DiskPressure, MemoryPressure, ReplicaMismatch, RolloutFailure).
  - Given an unrecognised event type, when the agent encounters it, then it logs the event and proceeds to the notification path without attempting remediation.
- **Maps to Objective**: 1, 2
- **Priority Rank**: 2

**R3: Autonomous Remediation Actions**

- **Problem to Solve**: Manual remediation of common failure patterns is time-consuming and error-prone.
- **User Story**: As an SRE, I need the agent to autonomously apply the appropriate fix for each classified event so that MTTR is reduced without human intervention.
- **Acceptance Criteria**:
  - Given a CrashLoopBackOff pod, when the back-off counter has not been exceeded, then the agent deletes the pod to trigger a clean restart.
  - Given an OOMKilled pod, when detected, then the agent restarts the pod and logs a memory advisory.
  - Given an ImagePullBackOff pod, when detected, then the agent logs the image reference and notifies operators (image fix requires human action).
  - Given a NodeNotReady condition, when detected, then the agent cordons the node and triggers pod rescheduling.
  - Given a replica mismatch, when detected, then the agent scales the deployment to the desired replica count.
  - Given a stalled rollout, when detected, then the agent triggers a rollback to the last stable revision.
- **Maps to Objective**: 2
- **Priority Rank**: 3

**R4: Remediation Outcome Verification**

- **Problem to Solve**: A remediation action may appear to succeed but leave the cluster in a degraded state.
- **User Story**: As an SRE, I need the agent to verify whether each remediation action succeeded so that unresolved issues are escalated promptly.
- **Acceptance Criteria**:
  - Given a remediation action has been applied, when a configurable verification interval elapses, then the agent re-checks the resource state and records the outcome (resolved / failed).
  - Given a failed verification, when detected, then the agent triggers the notification path.
- **Maps to Objective**: 3
- **Priority Rank**: 4

**R5: Alert Notification on Escalation**

- **Problem to Solve**: When auto-remediation fails or no strategy exists, operators must be notified immediately.
- **User Story**: As an SRE, I need to receive an alert when the agent cannot resolve an issue so that I can intervene before the situation escalates further.
- **Acceptance Criteria**:
  - Given an unresolvable event or a failed remediation, when the agent escalates, then a structured notification is sent via Slack (webhook) and/or email (SMTP) within 30 seconds.
  - Given a notification, when received, then it includes: cluster name, namespace, resource name, event type, remediation attempted (if any), and timestamp.
- **Maps to Objective**: 3
- **Priority Rank**: 5

**R6: Dual Connectivity Mode**

- **Problem to Solve**: The agent must be deployable both inside and outside the Kubernetes cluster.
- **User Story**: As a platform engineer, I need the agent to support both in-cluster and external kubeconfig authentication so that it can be deployed in any topology.
- **Acceptance Criteria**:
  - Given the agent is deployed as a Pod, when it starts, then it automatically uses the in-cluster ServiceAccount credentials.
  - Given the agent is run externally, when a KUBECONFIG environment variable or kubeconfig file is present, then it uses those credentials.
- **Maps to Objective**: 4
- **Priority Rank**: 6

**R7: Back-Off and Loop Prevention**

- **Problem to Solve**: Repeated remediation attempts on an irrecoverable resource could cause a remediation loop and mask root causes.
- **User Story**: As an SRE, I need the agent to stop retrying after a configurable number of failed attempts so that it does not create cascading side effects.
- **Acceptance Criteria**:
  - Given a resource has been remediated N times (configurable, default 3) without resolution, when the next event occurs, then the agent stops remediating and escalates instead.
  - Given back-off is triggered, when the agent escalates, then the notification includes the retry count and failure history.
- **Maps to Objective**: 2, 3
- **Priority Rank**: 7

---

## Solution Architecture

**Architecture Overview:**  
A Python-based AI agent running on SAP App Foundation (SAP AI Core runtime). The agent runs a continuous Kubernetes event watch loop, classifies events using an LLM (GPT-4o via SAP Generative AI Hub), invokes purpose-built remediation tools via the Kubernetes Python SDK, and emits structured OpenTelemetry traces for observability. Notifications are sent via Slack webhooks and/or SMTP.

**Key Components:**

- **Event Watcher**: Long-running Kubernetes Watch API consumer; handles reconnection and resource version tracking
- **Event Classifier**: LLM-backed classifier that maps raw Kubernetes events to known failure types and remediation strategies
- **Remediation Tool Library**: Set of Python tool functions (pod restart, node cordon/drain, deployment rollback, deployment scale); each is idempotent and logged
- **Outcome Verifier**: Post-action state checker that re-queries the Kubernetes API to confirm resolution
- **Notification Client**: Slack webhook and SMTP integrations for escalation alerts
- **Back-Off Registry**: In-memory (or persisted) counter tracking remediation attempts per resource

**Integration Points:**

- **Kubernetes API Server**: bidirectional; event stream (read) and remediation actions (write) — continuous
- **Slack Webhook**: outbound; escalation notifications — on-demand
- **SMTP Server**: outbound; escalation notifications — on-demand
- **SAP Generative AI Hub**: outbound; LLM inference for event classification — per event

**Deployment Environments:**

- **In-cluster**: Deployed as a Kubernetes Deployment with a dedicated ServiceAccount and RBAC ClusterRole
- **External**: Deployed on SAP App Foundation using kubeconfig credential injection

### Agent Extensibility & Instrumentation

**Agent Extensibility:**
- The remediation tool library is designed as a pluggable registry; new remediation strategies can be added by implementing the standard tool function interface
- Notification channels are extensible — new channels (PagerDuty, Teams, etc.) can be added without changing core agent logic
- Event classification prompts are configurable, allowing operators to tune classification behaviour without code changes

**Business Step Instrumentation:**
- All five key business milestones (see Milestones section) are instrumented with structured log statements
- Log statements follow the pattern: `[MILESTONE_ID].[achieved|missed]: [description]`
- OpenTelemetry spans wrap each milestone for distributed tracing and production observability

### Automation & Agent Behaviour

**Automation Level:** Autonomous agent with human-in-the-loop escalation for unresolvable cases

**Actions the system performs without human approval:**
- Pod deletion/restart (for CrashLoopBackOff, OOMKilled)
- Node cordon and pod rescheduling (for NodeNotReady, DiskPressure, MemoryPressure)
- Deployment scale-to-desired (for replica mismatches)
- Deployment rollback (for stalled rollouts)

**Actions that require human review or approval:**
- ImagePullBackOff remediation (image reference fix requires human intervention)
- Any action where the back-off counter has been exceeded
- Node drain (flagged for human review before execution, unless configured for full autonomy)

**Model or engine used:** GPT-4o via SAP Generative AI Hub (event classification); Kubernetes Python SDK (remediation execution)

**Knowledge & data sources accessed:**
- Kubernetes API Server: live cluster state, event stream, resource specs

**Tools or connectors invoked:**
- `watch_events`: streams Kubernetes events cluster-wide (read-only)
- `get_pod_status`: reads current pod state (read-only)
- `restart_pod`: deletes pod to trigger restart (write)
- `cordon_node`: marks node unschedulable (write)
- `drain_node`: evicts pods from node (high-risk write)
- `rollback_deployment`: triggers deployment rollback (write)
- `scale_deployment`: adjusts replica count (write)
- `send_slack_notification`: posts alert to Slack channel (write)
- `send_email_notification`: sends escalation email (write)

**Guardrails & fail-safes:**
- Back-off counter (default: 3 attempts) prevents runaway remediation loops
- All write actions are idempotent and logged with full resource context before execution
- Unrecognised event types are never remediated; they are logged and optionally notified
- Node drain is gated behind a configurable safety flag (default: requires explicit opt-in)
- Agent operates in dry-run mode when `DRY_RUN=true` environment variable is set — logs intended actions without executing them

---

## Milestones

### M1: Event Detected

- **Description**: The agent receives a Warning or Error-level Kubernetes event from the cluster watch stream.
- **Achieved when**: A qualifying event is parsed and enters the classification pipeline.
- **Log on achievement**: `M1.achieved: kubernetes event detected — type={event_type}, namespace={namespace}, resource={resource_name}`
- **Log on miss**: `M1.missed: event watch stream interrupted or no qualifying events received in interval`

### M2: Issue Classified

- **Description**: The agent determines the event type and whether a remediation strategy is available.
- **Achieved when**: The event is mapped to a known failure class with an associated remediation tool.
- **Log on achievement**: `M2.achieved: event classified — class={failure_class}, strategy={remediation_strategy}`
- **Log on miss**: `M2.missed: event classification failed or no matching strategy found — escalating`

### M3: Remediation Attempted

- **Description**: The agent executes the selected remediation action against the Kubernetes API.
- **Achieved when**: The remediation tool function completes without an exception.
- **Log on achievement**: `M3.achieved: remediation action executed — tool={tool_name}, resource={resource_name}, attempt={attempt_count}`
- **Log on miss**: `M3.missed: remediation action failed to execute — tool={tool_name}, error={error_message}`

### M4: Remediation Outcome Evaluated

- **Description**: The agent re-queries the cluster to verify whether the remediation resolved the issue.
- **Achieved when**: The resource returns to a healthy state within the verification window.
- **Log on achievement**: `M4.achieved: remediation verified successful — resource={resource_name}, elapsed={elapsed_seconds}s`
- **Log on miss**: `M4.missed: resource still unhealthy after remediation — resource={resource_name}, attempt={attempt_count}`

### M5: Escalation Triggered

- **Description**: The agent sends an alert notification when auto-remediation is not possible or has failed.
- **Achieved when**: At least one notification (Slack or email) is delivered successfully.
- **Log on achievement**: `M5.achieved: escalation notification sent — channels={channels}, resource={resource_name}`
- **Log on miss**: `M5.missed: notification delivery failed — channels={channels}, error={error_message}`

---

## Risks, Assumptions, and Dependencies

### Risks

- **Runaway remediation**: Aggressive retries could mask root causes or destabilise workloads. Mitigated by back-off counter and dry-run mode.
- **RBAC over-permissioning**: The agent requires broad cluster permissions; misconfigured RBAC could be a security risk. Mitigated by least-privilege role design and audit logging.
- **LLM classification latency**: Event classification via LLM adds latency. Mitigated by asynchronous processing and a rule-based fast path for well-known event patterns.
- **Notification delivery failure**: If Slack/SMTP is unavailable, escalations may be lost. Mitigated by retry logic and dead-letter logging.

### Assumptions (Validate These)

- The Kubernetes cluster is accessible from the SAP App Foundation runtime (network policy allows egress to the API server).
- The operator provides valid Slack webhook URL(s) and/or SMTP credentials at deployment time.
- The SAP Generative AI Hub (GPT-4o) is available in the target tenant.
- Kubernetes RBAC allows creation of a ClusterRole with event watch and workload management permissions.

### Dependencies

- SAP App Foundation (agent runtime)
- SAP Generative AI Hub (GPT-4o model)
- Kubernetes Python SDK (`kubernetes` package)
- Slack Incoming Webhooks API
- SMTP server for email notifications

---

## Appendix

### Glossary

- **CrashLoopBackOff**: A pod repeatedly crashes on startup; Kubernetes backs off restart attempts exponentially.
- **OOMKilled**: A container was terminated because it exceeded its memory limit.
- **ImagePullBackOff**: Kubernetes cannot pull the specified container image (bad reference, missing credentials, etc.).
- **NodeNotReady**: A node has lost contact with the control plane or failed its health checks.
- **Cordon**: Marks a node as unschedulable so no new pods are placed on it.
- **Drain**: Evicts all existing pods from a node, typically before maintenance or decommission.
- **Rollback**: Reverts a Deployment to its previous known-good revision.
- **Back-off counter**: Per-resource counter tracking how many remediation attempts have been made; prevents infinite retry loops.

### References

- [Kubernetes Event API documentation](https://kubernetes.io/docs/reference/kubernetes-api/cluster-resources/event-v1/)
- [Kubernetes Python Client](https://github.com/kubernetes-client/python)
- [SAP App Foundation Agent Runtime](https://help.sap.com/docs/sap-ai-core)
- [SAP Generative AI Hub](https://help.sap.com/docs/sap-ai-core/sap-ai-core-service-guide/generative-ai-hub)
- [OpenTelemetry Python SDK](https://opentelemetry.io/docs/languages/python/)
