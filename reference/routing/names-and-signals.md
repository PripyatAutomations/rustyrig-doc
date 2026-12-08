# Routing names, identities and signal types

Source-reviewed December 8, 2026. These are existing contracts, not proposed new names. An identifier addresses a resource; a label describes it. A device selector, immutable object UUID, graph node, port, property, setting and page ID are distinct values.

## Existing identifiers

| Pattern | Meaning |
| --- | --- |
| hq.mix, rx.mix, rx16.resample | Local PCM buses and rate conversion |
| rig.sink, tx.transport | Client TX path; not TX permission |
| proc.utility.N | Client utility slot 1–16 |
| audio.utility.N.KEY | Persisted utility setting |
| osc.N | Oscillator slot |
| gate.N, constant.N, timer.N | Local logic objects |
| soundboard.N | Local soundboard |
| rigN | Rig public alias, distinct from UUID |
| gpio:NAME | Configured server GPIO mapping |
| User-supplied sequence name | Private per-script graph object |

The generic patchbay stores separate node and port identifiers, each in a 64-byte C field, with limits of 128 nodes, 32 ports per node, 512 links and 64 pages. These are not limits of every routing engine. Client and server PCM graphs have their own storage and IDs. Page titles and coordinates are presentation state; moving a block must not be treated as changing its signal identity.

## Shared signal contract

| Signal | Meaning |
| --- | --- |
| ANY | Unresolved polymorphic port, not a runtime payload |
| BOOL | Logical state |
| NUMBER | Numeric control |
| PCM | Real audio samples |
| SERIAL | Serial data |
| SPECTRUM | Frequency-domain samples |
| STRING | Text |
| IQ | Complex samples |

The shared rr_signal_type_t enumerates these types. EVENT exists in the separate sequencing model, not in that enum. PTT and COS are semantic roles of BOOL. The generic signal compatibility helper and shared patchbay graph now compare payload types without requiring matching semantic roles. Existing hardware-facing/GTK restrictions remain pending migration and sink authorization audit. This is not a universal authorization mechanism. PTT safety and authority must be enforced by the physical TX sink.

Connection direction is output to input; ANY must resolve to a concrete type. A valid value has a type, validity flag and borrowed data. No implicit reinterpretation of PCM, IQ or control payloads. In the PCM graph channel masks are 1=left, 2=right, 3=both, not channel counts. The generic graph also stores direction, units and optional numeric ranges. The shared graph now supports explicit numeric module-local socket IDs with independent labels through rrs_patch_socket_add/find/connect/disconnect/set_label. Legacy string-key endpoints remain in the adapter; not all live graph engines use numeric endpoints.

## Naming across subsystems

Configuration keys use dotted scopes, hyphenated words and occasional colon-qualified instances (gpio:name, si5351:name). Wire v2 uses operation names such as cap.ls and object.snapshot, a compact operation registry, and separate request.id/stream fields. These namespaces must not be substituted for graph IDs. Use exact registered API names and discover endpoint IDs instead of manufacturing them from captions.

The current code does not yet have one universal descriptor/port registry. [Block catalogue](blocks.md) explains the current utility names; [routing API](../scripting/routing-api.md) describes the present wire function. The [alpha architecture backlog](https://github.com/PripyatAutomations/rustyrig-fw/blob/7c152648b56e88841760b7aac089cefb3ca2b395/doc/NAMING-AND-PORT-REWORK.md) separately describes the desired name-independent typed sockets.

## Source references

- [`rustyrig-fw/inc/rrclient/audio.graph.h`](https://github.com/PripyatAutomations/rustyrig-fw/blob/7c152648b56e88841760b7aac089cefb3ca2b395/inc/rrclient/audio.graph.h)
- [`rustyrig-fw/rrclient/audio.blocks.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/7c152648b56e88841760b7aac089cefb3ca2b395/rrclient/audio.blocks.c)
- [`rustyrig-fw/rrclient/logic.model.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/7c152648b56e88841760b7aac089cefb3ca2b395/rrclient/logic.model.c)
- [`rustyrig-fw/rrserver/gpio.blocks.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/7c152648b56e88841760b7aac089cefb3ca2b395/rrserver/gpio.blocks.c)
- [`rustyrig-fw/rrclient/defconfig.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/7c152648b56e88841760b7aac089cefb3ca2b395/rrclient/defconfig.c)
- [`rustyrig-fw/rrserver/defconfig.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/7c152648b56e88841760b7aac089cefb3ca2b395/rrserver/defconfig.c)
- [`librustyaxe/rustyscript/signal.gate.h`](https://github.com/PripyatAutomations/librustyaxe/blob/cb80f366d346889493a1974cae9471d19006458f/rustyscript/signal.gate.h)
- [`librustyaxe/rustyscript/patchbay.h`](https://github.com/PripyatAutomations/librustyaxe/blob/cb80f366d346889493a1974cae9471d19006458f/rustyscript/patchbay.h)
- [`librrprotocol/wire-schema.json`](https://github.com/PripyatAutomations/librrprotocol/blob/11d4621c6c953f0cac44838a880f06bec67b6cc0/wire-schema.json)
