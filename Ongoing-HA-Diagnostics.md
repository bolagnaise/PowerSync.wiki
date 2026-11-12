# Ongoing HA diagnostics and private regression

PowerSync can provide separately approved, read-only HA diagnostics to Codex and Claude Code through a local MCP bridge. This is an optional operator-configured pilot. Updating PowerSync leaves remote participation disabled.

An HA administrator reviews invitations in the **HA diagnostics** card. Each client needs its own approval, and diagnostic reads and optimizer contributions require separate approvals. An operator invitation alone grants no access. Revoke one grant or all installation access from the same card.

Diagnostic coverage includes states, registries, integration configuration, automation/script definitions, dashboards, traces, history/statistics, logs and system metadata. Known credentials are redacted. Responses are bounded, optional sources may be unavailable, and unsupported HA versions are identified. Arbitrary free text may still contain personal information. The adapter baseline is Home Assistant Core 2026.11.1.

Optimizer contribution captures a subsequent normal optimization only after an exact baseline/candidate runner is ready. Raw captures are replayed privately and deleted, including after failure or cancellation. There is no raw archive or raw-bundle MCP retrieval. Clients receive bounded aggregate summaries. Uncertain cleanup is shown as pending and prevents more private work until reconciled.

Private regression includes solver reconstruction, selected reserve-restoration replay and independent calibrated simulation. Missing observations, unsupported code changes, inadequate calibration or incomplete cohort coverage cannot pass. Synthetic tests and forecast simulations do not establish real savings or physical behavior. Measured calibration and seven elapsed observation days remain separate pilot acceptance gates.

The [operator runbook](https://github.com/bolagnaise/PowerSync/blob/main/docs/private-fleet-operations.md) covers the isolated authority, client setup, immutable runner, independent reaper, campaign reporting and recovery. Published bridge and runner packages are attached to the [release](https://github.com/bolagnaise/PowerSync/releases/latest). Installation and publication do not approve an owner grant.
