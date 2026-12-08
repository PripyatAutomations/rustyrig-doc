# Scripts Manager, editor, console and settings

> Source-reviewed December 8, 2026 at [rustyrig-fw ad6d30b0](https://github.com/PripyatAutomations/rustyrig-fw/commit/ad6d30b089143769bdd8073f39eb6877b11dcb46). GTK3 labels and callbacks are present in that revision; visibility depends on configuration, selection and privileges. This is not a live hardware/GUI test. See [verification](../verification.md).

## Scripts Manager

Open **Scripts** from the toolbar or **Panels → Scripting → Scripts Manager**. The manager is a resizable floating panel titled Scripts.

| Action | Behavior |
| --- | --- |
| Refresh | Rescan the file catalog and status |
| Load | Load a selected eligible script |
| Unload | Unload a selected loaded script |
| Reload | Reload a selected eligible script |
| Edit | Open the selected file in the editor |
| Debugger | Open Script Console; selected script can prime its trace command |
| Move / Rename | Move or rename an eligible local file |
| Delete | Delete an eligible local file |

The catalog uses the configured `security.scripting.path` or the XDG user configuration directory's `rustyrig/scripts` default. It enumerates root .rrs files, autoload/, rackbay/, client/ui/ and client/ui/cfgwizard/ names, including system and packaged client roots under /etc/rustyrig/scripts/client and /usr/share/rustyrig/scripts/client. The catalog displays the size of the effective file, respecting overrides. Names with arbitrary absolute paths or traversal are not accepted.

Different script contexts have different registered natives. The restricted UI layout files are not normal executable autoload scripts; wizard pages run under a wizard controller. See [language](../reference/scripting/language.md), [UI API](../reference/scripting/ui.md), and [native function index](../reference/scripting/native-functions.md).

## File / Script Editor

Edit opens the File Editor. For script editing the source creates **Validate**, **Copy Errors**, **Indent**, **Save**, **Save As** and **Discard** controls. Validation is a syntax/host-validation aid, not proof that every handler will execute or that every native operation will be authorized. Save updates the file; use Reload where applicable to activate edits. Prefer copying a packaged/system example into your user configuration instead of modifying installed files directly.

## Script Console / Debugger

Open Panels → Scripting → Script Console or use Debugger in the manager. The console contains diagnostic rows, Copy, Open Script, Clear and Evaluate. A diagnostics row can identify a script and source location. Evaluate runs a snippet in the console VM's scope, which is not automatically the scope of a selected handler. Handler-local values are not global variables; use documented state/debug APIs. The startup-error dialog offers a Scripts Manager shortcut. Avoid pasting untrusted scripts into Evaluate.

## Config

The Config toolbar tool contains Settings, Theme, Audio Devices, Watched Calls and Window State sections. Settings has Filter: with ordinary key/description text search, =key matching and ^prefix matching, and Save Config. Theme has Save Theme… and per-setting Reset (Auto for map settings). Audio Devices has Refresh devices and Apply selections; client devices are not remote server devices.

Watched Calls contains Add…, Edit…, Remove, Global CQ only, and per-rule CQ only and Already worked controls. The form's “Mark worked when a matching QSO is logged (future)” is explicitly future functionality, not a completed logging integration.

Window State supports Open only, Refresh, Mark, Save Changes, Discard Changes and Delete. It edits saved window geometry and state, not station hardware configuration. The Debug toolbar popover enumerates debug/profiling settings and has Save Config.

## Logs and diagnostics

The GTK Log page combines Client and Host streams. Export ▾ includes Diagnostic Bundle (ZIP)…. Logger Settings provides log-level rule controls (Add rule, Load, Save as…), file Browse…, Start capture, Stop and Apply / Reopen. Log table context actions include Select All and Find Related…. Export a relevant diagnostic bundle and remove secrets before sharing it. The exact cause of a routing or setup problem usually requires both client and server logs.

## Implementation references

- [`rrclient/gtk/gtk.scripts.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/ad6d30b089143769bdd8073f39eb6877b11dcb46/rrclient/gtk/gtk.scripts.c)
- [`rrclient/gtk/gtk.file-editor.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/ad6d30b089143769bdd8073f39eb6877b11dcb46/rrclient/gtk/gtk.file-editor.c)
- [`rrclient/gtk/gtk.logview.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/ad6d30b089143769bdd8073f39eb6877b11dcb46/rrclient/gtk/gtk.logview.c)
- [`rrscript/host.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/ad6d30b089143769bdd8073f39eb6877b11dcb46/rrscript/host.c)
- [`rrclient/script.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/ad6d30b089143769bdd8073f39eb6877b11dcb46/rrclient/script.c)
