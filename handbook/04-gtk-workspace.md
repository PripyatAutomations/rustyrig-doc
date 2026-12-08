# GTK workspace, toolbar and Panels menu

> Source-reviewed December 8, 2026 at [rustyrig-fw ad6d30b0](https://github.com/PripyatAutomations/rustyrig-fw/commit/ad6d30b089143769bdd8073f39eb6877b11dcb46). GTK3 labels and callbacks are present in that revision; visibility depends on configuration, selection and privileges. This is not a live hardware/GUI test. See [verification](../verification.md).

## Main toolbar

The native GTK client uses an application toolbar and a wrapping room/tab strip, rather than a conventional File/Edit menubar. Toolbar labels may collapse to icons when space is limited. Hover over a control for its tooltip.

| Toolbar action | Opens or selects |
| --- | --- |
| Explorer | Cluster resource explorer |
| SDR Directory | Receiver discovery and connection |
| Channel Memories | Browse, edit and tune saved channels |
| Map | World map, Maidenhead grids and decoded station spots |
| Recordings | Client audio recordings |
| Scripts | Scripts Manager |
| Routing | Local audio/control/serial/virtual-rig routing |
| Admin | Administration for the selected server/cluster |
| Config | Client configuration |
| Debug | Debug and profiling settings popover |

Admin and Config are tool pages in the notebook, deliberately hidden from the ordinary room tab strip. The GTK Log page combines Client and Host streams. The toolbar's fixed right cluster contains Minimize, Panels and Quit. Quit requests application shutdown; it is not a PTT control.

## Panels menu

Click the Panels icon (tooltip: “Browse panels, show or hide them, and move them between docks”). The menu groups existing panels and available launchers:

| Group | Launchers in source |
| --- | --- |
| Radio & Audio | Add VFO widget; Add RF waterfall; Add AF waterfall; Routing / Patchbay; FM Settings; Channel Memories; Webcam |
| Scripting | Scripts Manager; Script Console |
| Connections | Server Picker; Server Configuration Wizard; Client Configuration Wizard |
| Resources | Explorer; Receiver Directory; Recordings; Remote Files |
| Window Tools | Saved Window States |
| Other Panels | Help; New Sticky Note |

An existing panel appears with Shown/Hidden status; its submenu offers **Show** or **Hide**, **Visible in this view**, and **Move to** with Floating, Left dock, Right dock, Top dock, Bottom dock and Top center. Connection-progress panels do not offer docking moves. A tool not yet opened may have a Not opened suffix. New-widget launchers create another instance rather than requiring the first to be closed.

These are actual menu launchers, not guarantees that a receiver, rig, or wizard operation succeeds.

## Tabs and keyboard navigation

Room tabs can be reordered by dragging. Right-click closable tabs for Close or Force close…; force closing is intended for exceptional cleanup, not normal disconnection. Alt+1 through Alt+0 select visible tab numbers 1–10; hidden tool pages do not consume tab numbers. The digit-prefix timeout is controlled by `ui.win-digit-wait` (default 500 ms in the GTK handler). Escape followed by a digit is also handled as a tab shortcut. Ctrl+Tab requests server cycling in shared views, rather than ordinary notebook traversal there.

Use Help in Panels or the command reference for available commands. Key assignments may be customized; don't infer a global default from an individual widget tooltip. See [scripting tools](07-scripting-tools.md) for the hotkey registry and script manager.

## Implementation references

- [`rrclient/gtk/gtk.window.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/ad6d30b089143769bdd8073f39eb6877b11dcb46/rrclient/gtk/gtk.window.c)
- [`rrclient/gtk/gtk.tabs.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/ad6d30b089143769bdd8073f39eb6877b11dcb46/rrclient/gtk/gtk.tabs.c)
- [`rrclient/gtk/gtk.tabs.menu.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/ad6d30b089143769bdd8073f39eb6877b11dcb46/rrclient/gtk/gtk.tabs.menu.c)
- [`rrclient/gtk/gtk.hotkey.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/ad6d30b089143769bdd8073f39eb6877b11dcb46/rrclient/gtk/gtk.hotkey.c)
- [`rrclient/gtk/gtk.help.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/ad6d30b089143769bdd8073f39eb6877b11dcb46/rrclient/gtk/gtk.help.c)
