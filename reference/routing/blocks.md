# Routing blocks and pins

Source-reviewed December 8, 2026. Core descriptors are documented here, not guessed UI labels. Hardware availability and successful rendering are separate. See [names and signal types](names-and-signals.md).

## Client DSP utilities

Utility IDs are proc.utility.N (slots 1–16). The case-sensitive factory token differs from the internal character returned by utility.state. IN_L/IN_R and OUT_L/OUT_R are PCM; CONTROL, THRESHOLD and REDUCTION_DB are NUMBER; COS and NOTCH ACTIVE are Boolean; VALUE is NUMBER. L/R names are legacy descriptor names even when the block is mono or A/B.

| Factory token | Code | Block purpose | Inputs | Outputs |
| --- | --- | --- | --- | --- |
| gate | G | Noise gate | IN_L, CONTROL | OUT_L |
| squelch | S | Squelch | IN_L, CONTROL | OUT_L |
| comfort | C | Comfort-noise processing | IN_L, CONTROL | OUT_L |
| limiter | L | Peak limiter | IN_L | OUT_L |
| resampler | R | Rate conversion | IN_L | OUT_L |
| mono-mixer | M | Mono mixing | IN_L | OUT_L |
| multi-selector | P | Multiple-source selection | IN_L | OUT_L |
| autonotch | F | Beep Buster | IN_L, REDUCTION_DB | OUT_L, NOTCH ACTIVE |
| listener | E | Stereo listener / Active Ears | IN_L, IN_R | OUT_L, OUT_R |
| speech | V | Speech detection | IN_L, THRESHOLD | OUT_L, COS, VALUE |
| noise | N | Noise generator | CONTROL | OUT_L |
| switch | W | A/B input selection | IN_L, IN_R, CONTROL | OUT_L |
| split | D | A/B output selection | IN_L, CONTROL | OUT_L, OUT_R |
| stereo-mixer | T | Stereo mixing | IN_L, IN_R | OUT_L, OUT_R |
| No factory token | AF view | Audio waterfall/view | IN_L | None |
| No factory token | VFO/RF views | Receiver-associated display | None | None |

Mixer/listener/selector input multiplicity comes from RR_AUDIO_MIX_INPUT_MAX; other utility inputs advertise one cable. Query routing.utility.ports(id) for current metadata, including a numeric id and a display label. Numeric IDs are 1/2 for PCM inputs, 4/8 for PCM outputs, 16 for control, 32 for the Boolean output, 64 for threshold, and 128 for the numeric output. Only present ports appear in the descriptor list. Display names in the table are not wiring keys. Use routing.utility.properties(id) for the core property catalog. A rate argument is a configuration, not a verified measured sample clock.

## Property keys

The following are core property descriptor ranges, not a guarantee every value appears in the script state dictionary. Read/write operations are queued; consult the actual state afterward.

| Block | Property | Unit / range |
| --- | --- | --- |
| All | rate_hz | Hz, descriptor 16000–48000, read-only |
| All | muted_pcm | Boolean |
| G | threshold | dBFS, −80–0 |
| S, V | threshold | Normalized, 0–1 |
| G, S | offset | dB, 3–36 |
| G, S | adaptive, comfort | Boolean |
| L | ceiling | dBFS, −40–0 |
| L | mode | 0–2 |
| N, C | level | dBFS, −100 to −18 |
| W, D | select | Normalized, 0–1 |
| F | reduction_db | dB, 0–60 |
| F | notch_cw_enabled, notch_carrier_enabled | Boolean |
| F | notch_cw_detect_ms | 40–2000 ms |
| F | notch_carrier_detect_ms | 100–10000 ms |
| F | notch_cw_tail_ms | 100–30000 ms |
| F | notch_carrier_tail_ms | 1000–120000 ms |
| F | notch_max_cw, notch_max_carriers | 0–4 and 0–2 |

CONTROL is generally normalized 0–1; REDUCTION_DB is 0–60 dB. The speech detector's COS is its own detection state, not authoritative RF carrier lock. Beep Buster's NOTCH ACTIVE is filter engagement, not TX or COS authority. The core exposes additional notch telemetry; utility.state includes notch_count, notch_hz, notch_width_hz, notch_active, cos and score. Do not infer a generic physical-voltage scale from these current ranges.

## Boolean logic and external devices

The shared Boolean evaluator supports AND, OR, XOR, NAND, NOR, XNOR (2–32 inputs), NOT (one input) and constant sources TRUE/FALSE. The client logic API uses named in_a through in_af and out_a, or zero-based input indices. Unconnected/stale inputs fail closed; Boolean fan-in uses wired-OR per pin. The threshold primitive compares inclusive min/max with an optional enable and invert control. Generic payload gates and A/B selectors also exist in the shared library. Their existence does not mean every primitive is creatable via routing.logic.create.

Trunks are paired nodes with dynamically typed and directed circuits and a spare socket. Either end may bind first; two unresolved ends cannot infer a type. The paired label is descriptive. Cross-page connectivity is a graph concern, not a change of signal type.

Server configured GPIO mappings use gpio:NAME and classes gpio, relay, led, transistor, mosfet, buzzer. A configured line has a chip, offset, direction, active-low setting and safe value. The GPIO link adapter currently uses numeric source pin indices 1, 3, 4 (3 and 4 for relays) and destination pin 0. These are not physical header pin numbers. External-device drawings represent logical state, not verified electrical load/contact state.

## Remaining catalogue coverage

Actual rig CAT/PTT capability, physical audio endpoints, SDRs, modems, LV2 and other plugins require their own provider descriptors. Do not infer pins from a product name. Script-created sequence blocks are documented in [sequencing](../scripting/sequence-api.md). The current catalogue is not a complete inventory of every plugin, backend or dynamically registered block.

## Source references

- [`rustyrig-fw/rrclient/audio.blocks.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/7c152648b56e88841760b7aac089cefb3ca2b395/rrclient/audio.blocks.c)
- [`rustyrig-fw/inc/rrclient/audio.blocks.h`](https://github.com/PripyatAutomations/rustyrig-fw/blob/7c152648b56e88841760b7aac089cefb3ca2b395/inc/rrclient/audio.blocks.h)
- [`rustyrig-fw/rrclient/script.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/7c152648b56e88841760b7aac089cefb3ca2b395/rrclient/script.c)
- [`rustyrig-fw/rrclient/logic.model.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/7c152648b56e88841760b7aac089cefb3ca2b395/rrclient/logic.model.c)
- [`rustyrig-fw/rrserver/gpio.blocks.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/7c152648b56e88841760b7aac089cefb3ca2b395/rrserver/gpio.blocks.c)
- [`rustyrig-fw/rrclient/gtk/gtk.server-gpio.inc`](https://github.com/PripyatAutomations/rustyrig-fw/blob/7c152648b56e88841760b7aac089cefb3ca2b395/rrclient/gtk/gtk.server-gpio.inc)
- [`librustyaxe/rustyscript/audio.logic.h`](https://github.com/PripyatAutomations/librustyaxe/blob/cb80f366d346889493a1974cae9471d19006458f/rustyscript/audio.logic.h)
- [`librustyaxe/rustyscript/signal.gate.h`](https://github.com/PripyatAutomations/librustyaxe/blob/cb80f366d346889493a1974cae9471d19006458f/rustyscript/signal.gate.h)
- [`librustyaxe/rustyscript/patchbay.h`](https://github.com/PripyatAutomations/librustyaxe/blob/cb80f366d346889493a1974cae9471d19006458f/rustyscript/patchbay.h)
