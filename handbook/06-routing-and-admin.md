# Routing, server configuration and administration

> Source-reviewed December 8, 2026 at [rustyrig-fw ad6d30b0](https://github.com/PripyatAutomations/rustyrig-fw/commit/ad6d30b089143769bdd8073f39eb6877b11dcb46). GTK3 labels and callbacks are present in that revision; visibility depends on configuration, selection and privileges. This is not a live hardware/GUI test. See [verification](../verification.md).

## Routing and SrvRouting

The **Routing** toolbar opens the local graph. **SrvRouting** represents a selected server's resources and graph. Do not confuse a client's physical sound device with a remote server's card. Both have Patchbay/Rackbay representations; choosing Rackbay view? changes presentation, not permission to alter a server.

| Control or menu | Purpose / scope |
| --- | --- |
| Add | Add supported blocks/resources; choices depend on graph and privilege |
| Refresh | Request current graph state |
| AUTO | Automatic placement/layout action |
| + Page / Edit Page | Manage graph pages |
| Rackbay view? | Switch representation |
| Highlight cables of selected block | Emphasize selected block's connections |
| Show inactive blocks? | Show/hide inactive graph items |
| Wires | Connection-specific actions |
| Properties | Inspect/edit selected block or trunk where supported |
| Send to Page / Move to Page | Page relocation for eligible selections |
| Delete trunk pair | Remove the paired trunk rather than one arbitrary wire |

Local Routing also contains Load, Save, Remove, Export Layout, Import Layout, Automatically place newly discovered blocks, Auto-plumb, Restore hidden controls, and Clear. Its Add Routing Control and Block Properties dialogs expose editable properties; the exact options depend on block type.

### Sound and rig dialogs

Local **Active Ears — Stereo Listener** has Auto — follow active RX rig tab, per-input selection, Solo and Clear all — silence this listener. Multi-input Audio Selector is a separate selector dialog. Virtual Rig Audio exposes Export virtual sound device. New Modem and Modem Properties include Enable TX routing; leave this off until receive and authorization checks succeed.

SrvRouting exposes Server Audio Devices, Add physical sound device / Configure physical sound device, Add server rig backend / Configure rig backend, and Add sound device too? when adding a backend. Backend context actions include Configure backend and Disable rig / Enable rig. Rig-group actions include Add to rig group and Remove from Rig Group. The server owns actual backend activation; the presence of these dialogs is not proof the configured device opened successfully.

### Server-specific toolbar

Refresh, Scan RTL-SDRs, SDR Status, Add, Export, Import, APPLY, Advanced, + Page, Edit Page and Setup Wizard are created by the server graph editor. Its settings include Live Apply changes (Undo/Redo supported), Auto-place new sound devices, Auto-route new card capture to first RX rig, Auto-scroll canvas while dragging near edges and Reset viewport to origin.

**APPLY** is a server configuration operation. Live Apply does not establish that every hardware or graph change is safe to undo. Check the acknowledged revision and server logs; never repeatedly apply an unacknowledged change.

The Advanced dialog is explicitly titled **Advanced server control graph (stored, not executing)**. It exposes Refresh, Stage Client Graph, Validate, Save Control Graph, Export, Import, Copy and Apply to Client. Do not assume staging that graph executes logic on rrserver.

## Configuration Wizard

Open Panels → Connections → Server Configuration Wizard, or SrvRouting → Setup Wizard. The separate Client Configuration Wizard is also exposed through Panels. Source includes welcome, soundcards, rigs, users, settings, modules and review pages. All eight executable page initialization tests passed in mocked CI; fresh-server live configuration, save/reopen and device validation remain outstanding. This is a navigation reference, not a certified installation procedure. See [verification](../verification.md).

## Admin

Open Admin from the main toolbar. Select the intended server before making changes. The code creates Users, Sessions, Rooms, Quotas, Audit Log, PTT Log, Privileges (User Groups, Direct Grants, Groups), Controls, Security & Trust, and a separate access page. Access depends on authenticated server permissions.

Create User includes Password change required at first login. Add Privilege includes Invert Rule (Deny access) and Remote allowed — permit this grant to users accessing from linked sites. Manage User Groups supports creating/deleting groups, user assignment, and resource privilege changes. View Sessions… and Disconnect selected / Disconnect all are administrative session actions. Treat Remove, Purge Deleted… and credential resets as destructive or access-changing operations; verify the selected account or resource.

A UI grant does not supersede server authorization. Avoid granting broad TX, remote or administration permissions simply to make a control available.

## Modem decoder time tools

Time-capable decoder views create Sync Digimode Time Offset (approx.), Sync system time and Relinquish privileges controls. A demodulator offset is not the same as changing the OS clock. System-time synchronization may require authorization and should only be used with a trusted measurement and appropriate system policy.

## Implementation references

- [`rrclient/gtk/gtk.audio-routing.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/ad6d30b089143769bdd8073f39eb6877b11dcb46/rrclient/gtk/gtk.audio-routing.c)
- [`rrclient/gtk/gtk.server-routing.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/ad6d30b089143769bdd8073f39eb6877b11dcb46/rrclient/gtk/gtk.server-routing.c)
- [`rrclient/gtk/gtk.decoders.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/ad6d30b089143769bdd8073f39eb6877b11dcb46/rrclient/gtk/gtk.decoders.c)
- [`rrclient/gtk/gtk.admin.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/ad6d30b089143769bdd8073f39eb6877b11dcb46/rrclient/gtk/gtk.admin.c)
- [`rrclient/gtk/gtk.admin.access.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/ad6d30b089143769bdd8073f39eb6877b11dcb46/rrclient/gtk/gtk.admin.access.c)
