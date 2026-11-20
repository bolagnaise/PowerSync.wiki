# Ongoing HA diagnostics and private regression

A Home Assistant administrator can approve ongoing read-only diagnostics and private offline optimizer testing when included in the reviewed invitation. Enrollment starts in a private support ticket. Approval stays active across restarts until revoked. Temporary access for one ticket has its own approval process. [Temporary support](Troubleshooting#connecting-read-only-support)

## Review and enable access

1. In the PowerSync dashboard, open **Support** as a Home Assistant administrator and select **Allow ongoing support**.
2. Under **Ongoing support setup**, choose **Create setup identity** and send that identity in your private ticket. Support provides an invitation and an authority public key.
3. Paste the invitation into **Support invitation** and enter the supplied key. Choose **Review invitation**. Check the application, operator, processor, purposes and disclosure, then check the approval box and choose **Enable ongoing access** if you agree.

The setup identity and invitation prepare the review. Access begins only after you approve it. A combined invitation can cover both diagnostics and offline testing. Existing approvals keep their original scope until you approve a change.

## What you share

- **Support** can read bounded states, history, logs, registries, automation definitions, configuration, traces, dashboards and system metadata for an active ticket linked to your installation. Known credentials are redacted. Free text can still contain personal information.
- **Offline optimizer testing** compares specified code changes against captured inputs from a later normal optimization when a private runner is ready. Candidate code runs privately offline. During testing your installation continues to use its installed code. Raw captures are purged after testing, including failure or cancellation. Bounded summaries can be retained for seven days after confirmed purge.

These permissions authorize passive diagnostic reads and private testing. They grant no authority to change Home Assistant settings or control hardware. Check the approval disclosure for how the receiving application or processor uses diagnostic excerpts. [Diagnostics and privacy](https://github.com/bolagnaise/PowerSync/blob/main/docs/diagnostics-privacy.md)

## Revoke access or get help

Use **Revoke ongoing access** to stop both purposes in a combined approval, or **Revoke all ongoing access** to end all ongoing approvals. Access stops locally when you revoke. **Cleanup pending** means remote deletion still needs confirmation. If an invitation expires or refers to another identity, keep the current setup identity and ask support to replace the invitation through the same private ticket.
