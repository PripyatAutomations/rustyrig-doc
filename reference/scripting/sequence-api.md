# Script-local sequencing

The sequence graph belongs to a VM. It is distinct from the client audio/logic graph and from server rig control. Block names are supplied by the caller; duplicate names are rejected.

## Native functions

All functions have the routing.sequence. prefix.

| Function suffix | Arguments | Result |
| --- | --- | --- |
| create | (kind,name) | Name string |
| set | (name,property,value) | Boolean |
| connect | (from,out,to,in) | Boolean |
| drive | (name,level) | Boolean; INPUT only |
| fire | (name) | Boolean; EVENT or triggerable block |
| cancel, kick | (name) | Boolean; non-source block |
| state | (name) | Dictionary, or false for missing name |
| invalidate | (name) | Boolean; INPUT only |
| remove | (name) | Boolean; removes attached wires |
| stats | () | Dictionary |

State keys: valid and level (Boolean), rise, fall, done, expired (event counts). Stats keys: nodes, links, timer_active (Boolean), evaluations. Invalid arguments raise; not all otherwise well-formed connections are accepted. Boolean input and event input are distinct, and immediate combinational cycles are rejected.

## Block kinds

Case-insensitive create tokens: INPUT, EVENT, EDGE, DELAY-STRETCH, ONESHOT, WATCHDOG, LATCH, PULSE, PLAYBACK. INPUT carries a Boolean level and can be invalidated; EVENT is a discrete trigger. EDGE detects transitions; delay/stretch provides timing of a maintained signal. ONESHOT defaults to 1000 ms, WATCHDOG timeout to 3000 ms, PULSE duration to 100 ms. PLAYBACK is an audio playback control block; it does not directly transmit.

The current name-based dispatch recognizes these aliases, subject to each block's actual capabilities:

| Direction | Signal | Accepted spellings |
| --- | --- | --- |
| Output | Maintained Boolean | out, level, active, busy |
| Output | Event | rise/rising, fall/falling, done, expired/error, event |
| Input | Maintained Boolean | in |
| Input | Event | trigger/arm/set/play, cancel/reset/stop, kick |

set accepts numeric integer timing properties on_delay_ms, off_delay_ms, min_on_ms, debounce_ms, duration_ms, timeout_ms, with validation by the underlying logic configuration. retrigger takes ignore, restart or extend. PLAYBACK has melody and output strings plus gain 0–1 (default .30). Not every property applies to every kind.

The per-VM scheduler tracks event generations, distinguishing invalidation from a falling edge. Some timer/playback events break same-tick evaluation cycles. This is not an RF timing or safety certification. Keep actual transmitter authority in the hardware owner.

## Source references

- [`rustyrig-fw/rrscript/sequence.bindings.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/7c152648b56e88841760b7aac089cefb3ca2b395/rrscript/sequence.bindings.c)
