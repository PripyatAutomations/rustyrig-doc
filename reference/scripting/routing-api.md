# Routing scripting APIs

These are current native contracts, not proposed API names. A true return from a queued operation indicates submission, not successful execution. [Block catalogue](../routing/blocks.md) documents utility class tokens and pin types.

## Generic block properties (all provider-backed families)

The reusable `routing.block.properties/get/set/configure` interface is the primary introspection and configuration contract for built-in and future add-on blocks. No fixed number of properties or per-block scripting namespace is required. Local state and server-owned graph state have different activation/permission semantics. See the full [Block property provider reference](block-properties.md), especially the transaction and server ownership sections.

| Function | Arguments | Result |
| --- | --- | --- |
| `routing.block.properties` | `(id)` | Array of typed descriptor dictionaries or null |
| `routing.block.get` | `(id,name)` | Typed observed value or null |
| `routing.block.set` | `(id,name,value)` | Boolean request acceptance |
| `routing.block.configure` | `(id,dict)` | Boolean atomic configuration request acceptance |
| `routing.server.audio.apply` | `()` | Boolean staged SrvRouting submission via revisioned APPLY |

## Utility API

| Function | Arguments | Return |
| --- | --- | --- |
| routing.utility.create | (kind,slot,rate_hz) | proc.utility.N string; queues creation |
| routing.utility.list | () | Array of active IDs |
| routing.utility.state | (id) | Dictionary or null |
| routing.utility.ports | (id) | Array of descriptors, including numeric id and display label |
| routing.utility.properties | (id) | Array of typed property descriptors |
| routing.utility.inputs | (id) | Array of id, channels, checked dictionaries |
| routing.utility.set | (id,property,value) | true on submission |
| routing.utility.wire | (id,port_id,source,connected) | true on submission |
| routing.utility.remove | (id) | true on submission |
| routing.utility.open | (id) | true on submission |
| routing.utility.listener | () | Existing or requested stereo listener ID |
| routing.utility.export | () | Replayable script string |

Slots 1–16; rates 0,16000,44100,48000; zero selects automatic HQ rate for a resampler. Existing matching slots may be reused; incompatible occupation raises. The state dictionary includes id, kind (character), route, route_b, rate_hz, rate_auto, muted_pcm, threshold, value, notch settings/telemetry, control, source_a, source_b, selected_source, manual_source, auto, mixer_running, cos, score. Port dictionaries contain id (numeric), label (display text), name (legacy display label), type (pcm/boolean/number), direction (in/out), multiplicity, unit, has_range, min, max, valid, current and rate_hz.

**Alpha socket migration:** the destination is now a numeric module-local port ID (1 = first PCM input, 2 = second PCM input, 16 = numeric control, 64 = threshold). Discover IDs using ports(id); labels are not accepted as wiring keys. IDs 4 and 8 identify PCM outputs, 32 a Boolean output, and 128 a numeric output. The source argument is still the legacy graph source string, not a universal numeric output endpoint. Core validates the requested input against the actual block after queued creation. A true result means request submitted, not execution acknowledged.

Property discovery uses the same descriptor catalog as the core inspector: id, label, unit, value, min, max, step, writable and type. A property descriptor does not imply a new setter beyond the current routing.utility.set implementation.

```rustyscript
script("/utility-list", "Inspect audio utilities", {
    log.info(string.str(routing.utility.list()))
})
```

In addition to properties in the block catalogue, set accepts auto and muted_pcm (Boolean), solo (source ID), checked (source-id:0 or source-id:1), route/route_b (L/R/S/M). Some logical properties are still numeric 0/1; notch toggles also accept Boolean. State and property metadata do not have identical field coverage.

## Local logic

| Function | Arguments |
| --- | --- |
| routing.logic.create | (kind), returns string ID |
| routing.logic.connect / disconnect | (from,to,input_index), 0–31 |
| routing.logic.connect_ports / disconnect_ports | (from,out_port,to,in_port) |
| routing.logic.blocks / wires | () |
| routing.logic.note | (text) |
| routing.logic.note_set | (id,text) |

Named Boolean output is out_a, input in_a…in_af. Logic blocks/wires return arrays; connection operations return Boolean. The local graph is distinct from the sequence and utility APIs.

## Pages and annotations

| Function | Arguments |
| --- | --- |
| routing.page.list | () |
| routing.page.add | (name,description) |
| routing.page.update | (id,name,description) |
| routing.page.move | (node,id) |
| routing.page.remove | (id) |
| routing.page.of | (node) |
| routing.annotation.list | () |
| routing.annotation.get / remove | (uuid) |
| routing.annotation.create | (text,x,y) |
| routing.annotation.update | (uuid,text,font,wrap,underline) |
| routing.annotation.move | (uuid,x,y) |
| routing.annotation.editor_active | (boolean) |

The saved-canvas annotation implementation requires GTK. Page IDs are numeric; labels and descriptions are not node identity. More registered functions, including graph inspection and server-local graph operations, are listed in the [native index](native-functions.md); their complete return schemas and argument validation still need a focused review.

## Source references

- [`rustyrig-fw/rrclient/script.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/7c152648b56e88841760b7aac089cefb3ca2b395/rrclient/script.c)
- [`rustyrig-fw/rrclient/audio.blocks.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/7c152648b56e88841760b7aac089cefb3ca2b395/rrclient/audio.blocks.c)
- [`rustyrig-fw/rrclient/logic.model.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/7c152648b56e88841760b7aac089cefb3ca2b395/rrclient/logic.model.c)
- [`rustyrig-fw/rrscripts/routing-utility-replay.rrs`](https://github.com/PripyatAutomations/rustyrig-fw/blob/7c152648b56e88841760b7aac089cefb3ca2b395/rrscripts/routing-utility-replay.rrs)
