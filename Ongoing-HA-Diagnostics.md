# Ongoing HA diagnostics and private regression

PowerSync provides ongoing, read-only MCP access to diagnostics across Home Assistant for support and private offline optimizer testing. The service is active, with initial enrollment arranged through a support ticket. Updating PowerSync does not enroll an installation or grant access.

After updating through HACS, restart Home Assistant and reload the PowerSync dashboard. An HA administrator opens the dashboard menu and chooses **HA diagnostics**, then **Create setup identity**. Share the displayed public setup information with the operator through the private support ticket; the operator verifies the owner/installation association and supplies an invitation and authority public key. This setup is separate from an existing ticket's Support invite.

The administrator pastes those details, reviews one combined invitation and chooses **Enable ongoing access**. The review explains both support and private testing and identifies the connected application and operator. Approval stays enabled across restarts until revoked. Choose **Revoke ongoing access** to stop both uses, or revoke all installation access from the same card. An operator invitation alone grants no access. Existing single-purpose approvals retain their original scope until the owner reviews a combined invitation.

Diagnostic coverage includes states, registries, integration configuration, automation/script definitions, dashboards, traces, history/statistics, logs and system metadata. Known credentials are redacted. Responses are bounded, optional sources may be unavailable, and unsupported HA versions are identified. Arbitrary free text may still contain personal information. The adapter baseline is Home Assistant Core 2026.11.1.

Optimizer contribution captures a subsequent normal optimization only after an exact baseline/candidate runner is ready. Raw captures are replayed privately and deleted, including after failure or cancellation. There is no raw archive or raw-bundle MCP retrieval. Clients receive bounded aggregate summaries. Uncertain cleanup is shown as pending and prevents more private work until reconciled.

Private regression includes solver reconstruction, selected reserve-restoration replay and independent calibrated simulation. Missing observations, unsupported code changes, inadequate calibration or incomplete cohort coverage cannot pass. Synthetic tests and forecast simulations do not establish real savings or physical behavior. Measured calibration and seven elapsed observation days remain separate pilot acceptance gates.

There are two reasons PowerSync uses an approved connection:

- **Test a specific code change:** compare an identified baseline and candidate privately against the participating installation's real inputs. This runs offline; candidate code is not installed on the customer's live HA. After initial ticket-assisted enrollment, participation can continue without an active bug ticket.
- **Investigate a reported bug:** read relevant diagnostics for a current active support ticket linked to the same owner and installation.

Each investigation or test records its purpose and ticket or code-change reference. Support starts with current code and focused evidence, then expands automatically through relevant approved settings, traces, history and logs when needed. The PowerSync support agent investigates; reporters do not have to select every log or approve every diagnostic query. This access cannot change settings or control hardware.

During setup, the operator records a verified private association between the reporter and their installation. The private enrollment index contains grant and ownership metadata, not credentials or HA diagnostic payloads. Ticket investigations check that index and current permission before reusing access; an old entry never authorizes a read.

The [operator runbook](https://github.com/bolagnaise/PowerSync/blob/main/docs/private-fleet-operations.md) covers the isolated authority, client setup, immutable runner, independent reaper, campaign reporting and recovery. Published bridge and runner packages are attached to the [release](https://github.com/bolagnaise/PowerSync/releases/latest). Installation and publication do not approve an owner grant.
