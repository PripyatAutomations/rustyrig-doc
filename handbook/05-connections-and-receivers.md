# Connections, receivers, map and channel memories

> Source-reviewed December 8, 2026 at [rustyrig-fw ad6d30b0](https://github.com/PripyatAutomations/rustyrig-fw/commit/ad6d30b089143769bdd8073f39eb6877b11dcb46). GTK3 labels and callbacks are present in that revision; visibility depends on configuration, selection and privileges. This is not a live hardware/GUI test. See [verification](../verification.md).

## Server Picker

Open **Panels → Connections → Server Picker**. Select a configured server, then Connect. The window includes New Server, Edit Server and New/Edit Network. Right-click a server for Connect / Disconnect, Edit, Move to…, Delete and Set Priority…. Network/group actions include Delete Group…, Connect Sequential and Connect Random where applicable. Online, Flags, Proxy and Status columns describe the listed profiles.

### New Server / Edit Server

The editor offers Proxies, Manage Keys, Networks, Prefer direct RTP audio, Auto-Connect on startup, Ignore TLS hostname and Allow self-signed certificates, with Save and Cancel. These TLS options relax normal trust checks; keep secure defaults unless you have an explicitly verified trust configuration. A proxy selection does not replace TLS verification. Save persists the profile; a successful save does not prove the server is reachable.

The Proxies dialog has Save proxy and Delete proxy actions. Review shared profiles before deleting one used by other connections.

## SDR Directory

Open **SDR Directory** from the toolbar or **Panels → Resources → Receiver Directory**. Discovery and connection are distinct: a listing is not proof of native playback, upstream authorization, or current capacity.

| Control | Purpose |
| --- | --- |
| Edit Directories… | Configure directory sources |
| Show Web-only | Include browser-only entries |
| Show unavailable | Include entries otherwise filtered as unavailable |
| Connected? / Favorites only | Filter the list |
| Random SDR | Choose a candidate through the directory |
| Add SDR… | Enter a manual receiver; optional Connect after adding |
| Connect | Start the selected eligible native connection |
| Add to favorites | Retain the receiver in Favorites |
| Tune Slice… | Cluster SDR tuning action when applicable |
| New Favorites Group… / Favorites Import/Export… | Organize and transfer favorite lists |
| Import JSON… / Copy URL | Import entries or copy the selected endpoint |
| Update Directory (Network) | Request directory refresh |

Right-click receiver entries for connection, browser opening (HTTP/S endpoints), marking and applicable group actions. **Mark** offers Unreachable, Restricted, Good and Clear Mark. **Move to Favorites Group** and **Move to User SDR Group** appear for eligible records. Multi-selection connection actions include Connect Sequential, Connect Random and Cancel Connection Attempts. Optional Kiwi-compatible connection actions are explicitly conditional on upstream emulation being enabled; do not treat them as a bypass for access restrictions.

### SDR Directory Settings

- Show unreachable? includes failed entries; the tooltip describes a one-hour retry exclusion.
- Proxy rrbridge via connected rrserver uses the existing rrprotocol connection to the server, which runs rrbridge. It is not a SOCKS proxy.
- Directory updates (HTTP) and SDR connections (Kiwi / OpenWebRX) select separate proxies. Edit Proxies… opens the proxy editor. Connection-proxy coverage is limited to the local connector paths described in the dialog, not every SDR protocol.
- Save applies the selections; Cancel dismisses the dialog.

## Map

Open **Map** in the toolbar. Place Marker opens the Maidenhead lookup dialog; History opens retention controls. Map Data and Install/Repair maps handle offline map resources. Zoom uses +/−. The Layers & Filters controls include 110m basemap, 50m detail, Maidenhead grid, APRS positions, Modem Decodes, SDR receivers, APRS trails, CQ Only, Hide unlocated, Log all decodes and Show map legend. Show/Hide Decodes controls the decodes pane.

Right-click a receiver marker to Connect, Disconnect or Cancel Connection according to state; Add to Favorites/Remove from Favorites reflects saved state. The Organize SDR Favorite dialog supports group creation, renaming and deletion. Station details are separate from receiver markers.

## Channel Memories

Open **Channel Memories** from the toolbar or Radio & Audio. The manager presents Group, Name, Frequency (Hz), Mode, Width (Hz), TX power and Notes; its model also tracks a slot number. Use Current Receiver reads the selected receiver context. Import channel memories has a Replace existing memories (matching group and slot) checkbox; review the import scope before replacing records. Tune/apply operations depend on the selected authorized receiver, and are not a transmission command.

## Troubleshooting

For a failed SDR connection, inspect the Log page, confirm the provider/transport and access restrictions, and use Open in Browser only for a receiver's own web interface. This is distinct from RustyRig's own experimental WebUI. Live provider compatibility varies; the source tree's receiver transport notes remain pending a separate protocol-by-protocol test review.

## Implementation references

- [`rrclient/gtk/gtk.serverpick.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/ad6d30b089143769bdd8073f39eb6877b11dcb46/rrclient/gtk/gtk.serverpick.c)
- [`rrclient/gtk/gtk.serveredit.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/ad6d30b089143769bdd8073f39eb6877b11dcb46/rrclient/gtk/gtk.serveredit.c)
- [`rrclient/gtk/gtk.receiver-directory.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/ad6d30b089143769bdd8073f39eb6877b11dcb46/rrclient/gtk/gtk.receiver-directory.c)
- [`rrclient/gtk/gtk.map.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/ad6d30b089143769bdd8073f39eb6877b11dcb46/rrclient/gtk/gtk.map.c)
- [`rrclient/gtk/gtk.channel-presets.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/ad6d30b089143769bdd8073f39eb6877b11dcb46/rrclient/gtk/gtk.channel-presets.c)
