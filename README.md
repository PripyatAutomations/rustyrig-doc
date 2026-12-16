# RustyRig documentation

Current, source-reviewed documentation for RustyRig Remote server and client. The project is in active development. **Source-reviewed does not mean end-to-end verified:** see [verification and limitations](verification.md).

## User Handbook

### Getting started and operating

1. [Getting started and installation](handbook/01-getting-started.md)
2. [Operating and listening](handbook/02-operating.md)
3. [GTK workspace, toolbar and Panels menu](handbook/04-gtk-workspace.md)
4. [Connections, receivers, map and channel memories](handbook/05-connections-and-receivers.md)
5. [Routing, server configuration and administration](handbook/06-routing-and-admin.md)
6. [Routing names, identities and signal types](reference/routing/names-and-signals.md)
7. [Routing blocks and pins](reference/routing/blocks.md)

### Protocol and verification

8. [Wire protocol v2 and compatibility](reference/protocol/wire-v2.md)
9. [Verification and publication status](verification.md)

### Automating With RustyScript

10. [Start scripting](handbook/03-scripting.md)
11. [Scripts Manager, editor and console](handbook/07-scripting-tools.md)
12. [RustyScript language and VM](reference/scripting/language.md)
13. [Common host APIs: state, timers, strings and I/O](reference/scripting/host-api.md)
14. [Widget handles and packing](reference/scripting/ui.md)
15. [Widget types, dialogs and events](reference/scripting/widget-types.md)
16. [Client UI native API inventory](reference/scripting/native-ui.md)
17. [Routing scripting APIs](reference/scripting/routing-api.md)
18. [Generic block properties and add-on provider contract](reference/scripting/block-properties.md)
19. [Script-defined blocks and typed sockets](reference/scripting/script-blocks.md)
20. [Script-local sequencing](reference/scripting/sequence-api.md)
21. [Application-native API contracts](reference/scripting/application-api.md)
22. [Full native registration index](reference/scripting/native-functions.md)

## Maintaining this documentation

[sources.json](sources.json) is the explicit input list for the future generated handbook. Every migrated chapter identifies reviewed source revisions. [Verification and limitations](verification.md) records what has actually been tested. Old and unreviewed documents remain in the original repositories, not in the handbook inputs. [Licenses and attribution](LICENSES.md).

Active implementation lives in [librustyrig](https://github.com/PripyatAutomations/librustyrig), [rustyrig-client](https://github.com/PripyatAutomations/rustyrig-client), and [rustyrig-rrserver](https://github.com/PripyatAutomations/rustyrig-rrserver). [rustyrig-fw](https://github.com/PripyatAutomations/rustyrig-fw) preserves the historical combined tree; [rrpk](https://github.com/PripyatAutomations/rrpk) supplies packaging and build tools.
