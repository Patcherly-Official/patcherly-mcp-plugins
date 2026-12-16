# Patcherly

Patcherly watches your sites for application errors, proposes AI fixes, and applies the ones you approve. This plugin connects Claude to the hosted Patcherly server and adds two skills: one to triage an error, one to export workspace data.

## What the tools can do

The server works only in the workspace you choose at sign-in, with your own Patcherly role and the read, write and export permissions you allow. Tools outside those permissions are not offered.

### Read and export

These tools look up your sites, errors, proposed fixes, metrics, usage, audit trail, profile and notifications, or return them as CSV text. `mark_notification_read` also marks one of your own notifications as read.

### Send and publish

- `approve_fix`, `bulk_error_ops` and `retry_apply` send an approved fix out. Depending on the site's delivery setting, this changes files on your live site, opens a GitHub pull request, or both. `bulk_error_ops` handles up to 200 errors at once and can also change their status.
- `rollback_error` restores the backup of a changed file on your live site.
- `trigger_analysis` sends an error and its code context to Patcherly's AI analysis and can use your plan quota.
- `provide_analysis_materials` sends source files you supply to the same analysis.
- `trigger_protection_mode` stops error intake and fixes for a site, as Protection mode or Pause site. Protection mode also sends an email alert. `release_protection_mode` ends either one.

### Delete

- `delete_error` permanently deletes an error record.
- `manage_log_path` adds, changes or deletes a custom log path on a site.

No tool deletes a site. That is done in the Patcherly dashboard.

### Change access

- `approve_device_pairing` gives a connector access to a site in your workspace.
- `force_disconnect` ends a connector's access to a site.

### Change records and settings

- `create_target` and `update_target` add a site or edit its name, address, type or status.
- `manage_app_restart_config` saves the restart steps a connector runs after a fix is applied.
- `reject_patch`, `mark_fixed`, `ignore_error` and `unignore_error` change the state of an error.

### Pay

No tool makes a payment, changes your plan or edits billing details.

## Confirmation

`delete_error` and `force_disconnect` are refused unless the call carries an explicit confirmation. `manage_app_restart_config` needs an explicit opt-in. The triage skill tells Claude to use tools that change something only when you ask for that action.

## License

Apache License, Version 2.0. See LICENSE. Patcherly is a registered trademark, property of Shambix.
