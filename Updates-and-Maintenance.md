# Updates and maintenance

## Update manually

Keep a current Home Assistant backup. Review the [PowerSync release notes](https://github.com/bolagnaise/PowerSync/releases), install the available update through HACS and restart Home Assistant. Refresh the dashboard if it still shows cached controls.

After restart, check the loaded integration version and startup health. Confirm your price sources, site measurements and optimizer access before relying on automatic dispatch again. Check any recovery status before repeating a command. [Troubleshooting](Troubleshooting)

## Schedule updates

Open **Configure > Advanced settings > PowerSync auto-update**. The **PowerSync auto-update** control entity toggles the same schedule. Choose a local time when Home Assistant can restart.

## Field reference

### PowerSync auto-update — existing installation

| Field | How it works |
| --- | --- |
| **Enable scheduled auto-update** | Checks daily for an install-capable HACS update entity. If an update installs, Home Assistant restarts. |
| **Update time (HH:MM)** | Uses Home Assistant local time. The default is 03:00. |
