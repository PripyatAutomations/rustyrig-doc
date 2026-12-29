# RustyScript native function and method index

**Current source-derived inventory — December 28, 2026.** This replaces the December 8 pre-split inventory. Extracted from active native registrations in the split RustyRig source repositories on `main`. **274 named registrations** in seven source files: Shared host 32; Shared audio 9; Script-local sequence 11; Client 200; Server 11; Server graph 8; Server GPIO 3. Every name below links to the registration site in the actual source repository.

> **Availability is scoped.** Shared-host, shared-audio and sequence natives are registered in both client and server through the shared script host. Client natives are not available on the server; server and GPIO natives are not available in the client. Executable GUI natives require a GTK-capable client host. A listing means the native is registered in this source revision—not that it is safe for transmission, that hardware is present, or that a live integration test passed.

## How to use this reference

- [Language, functions, values and VM](language.md), including user-defined functions, `widget` handles and statements.
- [Host API](host-api.md): files, state, timers, time, networking, strings and logging.
- [Audio and local routing](routing-api.md), [script-local sequencing](sequence-api.md), [generic properties](block-properties.md), [application services](application-api.md).
- [UI widget factories and handle methods](ui.md), [widget types and events](widget-types.md), and [script-defined blocks](script-blocks.md).
- [Handbook introduction](../../handbook/03-scripting.md), [script manager](../../handbook/07-scripting-tools.md), [verification status](../../verification.md).

**Important semantics:** `true` for a queued command often means accepted for dispatch, not completed. Calls touching server configuration, TX/PTT, SDR control, files, and GPIO may have additional permissions or ownership checks. Script-local sequence operations are not audio-graph rewires. Some APIs are experimental or provider-dependent; consult the linked contract and source before depending on exact arguments and return shapes. Full signature/return/error documentation for every native remains an open audit item.

**Not included in these 274 names:** script-defined `function` declarations, `script(...)`/event/hotkey declarations, `widget` instance methods (`.show()`, `.hide()`, `.destroy()`, `.set()`, `.val()`, `.pack()`), RustyUI layout declarations, dynamic plugin-provided natives or parser/runtime internals. Those are covered separately in the language/UI/layout documentation. Registrations are listed rather than treating the advertised `api.capabilities()` subset as the entire method surface.

## Shared host (32)

Source: [`librustyrig/src/script.host.c`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c).

### `env` (1)

[`env.data_dir`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1042)

### `net` (3)

[`net.http.fetch`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1032) · [`net.http.post`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1032) · [`net.http.result`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1032)

### `script` (1)

[`script.uptime`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1041)

### `state` (6)

[`state.get`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1043) · [`state.set`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1043) · [`state.use`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1044) · [`state.namespace`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1044) · [`state.namespaces`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1045) · [`state.keys`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1045)

### `string` (11)

[`string.regex`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1033) · [`string.capture`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1033) · [`string.chr`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1034) · [`string.slug`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1034) · [`string.hash`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1035) · [`string.length`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1035) · [`string.slice`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1036) · [`string.str`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1036) · [`string.int`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1037) · [`string.line`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1037) · [`string.lines`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1038)

### `system` (1)

[`system.uptime`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1040)

### `time` (3)

[`time.now`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1038) · [`time.monotonic`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1039) · [`time.stamp`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1042)

### `timer` (6)

[`timer.every`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1046) · [`timer.after`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1046) · [`timer.cancel`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1047) · [`timer.daily`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1047) · [`timer.dawn`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1048) · [`timer.dusk`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.host.c#L1048)


## Shared audio (9)

Source: [`librustyrig/src/script.audio.c`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.audio.c).

### `audio` (5)

[`audio.block`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.audio.c#L460) · [`audio.output`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.audio.c#L460) · [`audio.input`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.audio.c#L460) · [`audio.stop`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.audio.c#L460) · [`audio.busy`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.audio.c#L461)

### `sound` (4)

[`sound.play`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.audio.c#L460) · [`sound.beep`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.audio.c#L460) · [`sound.stop`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.audio.c#L461) · [`sound.busy`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.audio.c#L461)


## Script-local sequence (11)

Source: [`librustyrig/src/script.sequence.c`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.sequence.c).

### `routing` (11)

[`routing.sequence.create`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.sequence.c#L630) · [`routing.sequence.set`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.sequence.c#L630) · [`routing.sequence.connect`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.sequence.c#L630) · [`routing.sequence.drive`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.sequence.c#L630) · [`routing.sequence.fire`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.sequence.c#L631) · [`routing.sequence.cancel`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.sequence.c#L631) · [`routing.sequence.kick`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.sequence.c#L631) · [`routing.sequence.state`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.sequence.c#L631) · [`routing.sequence.invalidate`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.sequence.c#L632) · [`routing.sequence.remove`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.sequence.c#L632) · [`routing.sequence.stats`](https://github.com/PripyatAutomations/librustyrig/blob/main/src/script.sequence.c#L632)


## Client (200)

Source: [`rustyrig-client/rrclient/script.c`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c).

### `api` (3)

[`api.version`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3640) · [`api.capabilities`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3641) · [`api.supports`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3642)

### `callsign` (2)

[`callsign.lookup`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3748) · [`callsign.grid`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3749)

### `channel` (7)

[`channel.list`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3665) · [`channel.get`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3666) · [`channel.save`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3667) · [`channel.delete`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3668) · [`channel.import`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3669) · [`channel.export`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3670) · [`channel.apply`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3671)

### `chat` (3)

[`chat.print`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3755) · [`chat.send`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3758) · [`chat.cancel`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3759)

### `command` (1)

[`command.run`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3750)

### `control` (2)

[`control.set`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L841) · [`control.val`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L842)

### `geo` (1)

[`geo.path`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3750)

### `gui` (7)

[`gui.panel`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L834) · [`gui.dialog`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L835) · [`gui.message`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L836) · [`gui.add`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L837) · [`gui.show`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L838) · [`gui.hide`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L839) · [`gui.destroy`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L840)

### `hotkeys` (12)

[`hotkeys.list`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3628) · [`hotkeys.register`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3629) · [`hotkeys.set`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3630) · [`hotkeys.reset`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3631) · [`hotkeys.unregister`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3632) · [`hotkeys.context`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3633) · [`hotkeys.gui`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3634) · [`hotkeys.text`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3635) · [`hotkeys.active`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3636) · [`hotkeys.get`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3637) · [`hotkeys.command`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3638) · [`hotkeys.at`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3639)

### `modem` (4)

[`modem.get`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3760) · [`modem.get_config`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3761) · [`modem.get_schema`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3762) · [`modem.configure`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3763)

### `note` (4)

[`note.new`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3672) · [`note.set`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3672) · [`note.get`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3673) · [`note.remove`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3674)

### `panel` (4)

[`panel.find`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3775) · [`panel.move`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3776) · [`panel.zoom`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3777) · [`panel.opacity`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3778)

### `pcm` (3)

[`pcm.provenance`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3661) · [`pcm.vfo`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3662) · [`pcm.frequency`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3663)

### `rackbay` (5)

[`rackbay.module`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3643) · [`rackbay.control`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3644) · [`rackbay.modules`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3645) · [`rackbay.get`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3646) · [`rackbay.midi.note`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3647)

### `routing` (78)

[`routing.graph.ready`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3648) · [`routing.graph.nodes`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3649) · [`routing.graph.links`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3650) · [`routing.graph.ports`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3651) · [`routing.graph.blocks`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3652) · [`routing.graph.block`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3653) · [`routing.graph.pins`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3654) · [`routing.graph.pin`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3655) · [`routing.graph.upstream`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3656) · [`routing.graph.downstream`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3657) · [`routing.graph.incoming`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3658) · [`routing.graph.outgoing`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3659) · [`routing.graph.origins`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3660) · [`routing.trace`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3664) · [`routing.logic.create`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3677) · [`routing.logic.connect`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3678) · [`routing.logic.disconnect`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3679) · [`routing.logic.move`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3680) · [`routing.logic.remove`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3681) · [`routing.logic.set`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3682) · [`routing.logic.state`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3683) · [`routing.logic.blocks`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3684) · [`routing.logic.wires`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3685) · [`routing.logic.connect_ports`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3686) · [`routing.logic.disconnect_ports`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3687) · [`routing.logic.configure`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3688) · [`routing.annotation.list`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3689) · [`routing.annotation.get`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3690) · [`routing.annotation.create`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3691) · [`routing.annotation.update`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3692) · [`routing.annotation.move`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3693) · [`routing.annotation.remove`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3694) · [`routing.annotation.editor_active`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3695) · [`routing.logic.note`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3696) · [`routing.logic.note_set`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3697) · [`routing.logic.note_size`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3698) · [`routing.logic.note_list`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3699) · [`routing.logic.note_get`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3700) · [`routing.logic.note_remove`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3701) · [`routing.page.list`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3702) · [`routing.page.add`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3703) · [`routing.page.update`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3704) · [`routing.page.move`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3705) · [`routing.page.remove`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3706) · [`routing.page.of`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3707) · [`routing.vrig.audio`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3708) · [`routing.voltmeter.create`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3709) · [`routing.voltmeter.bind`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3710) · [`routing.voltmeter.remove`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3711) · [`routing.voltmeter.get`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3712) · [`routing.voltmeter.list`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3713) · [`routing.utility.create`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3714) · [`routing.utility.set`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3715) · [`routing.utility.wire`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3716) · [`routing.utility.remove`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3717) · [`routing.utility.ports`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3718) · [`routing.utility.properties`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3719) · [`routing.utility.state`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3720) · [`routing.utility.list`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3721) · [`routing.utility.export`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3722) · [`routing.utility.inputs`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3723) · [`routing.utility.open`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3724) · [`routing.utility.listener`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3725) · [`routing.server.audio.refresh`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3742) · [`routing.server.audio.save`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3743) · [`routing.server.audio.default`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3744) · [`routing.server.audio.apply`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3745) · [`routing.server.rig_group.list`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3746) · [`routing.server.rig_group.get`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3747) · [`routing.block.create`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3764) · [`routing.block.set`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3765) · [`routing.block.configure`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3766) · [`routing.block.get`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3767) · [`routing.block.properties`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3768) · [`routing.block.remove`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3769) · [`routing.connect`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3770) · [`routing.disconnect`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3771) · [`routing.control.set`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3772)

### `sdr` (5)

[`sdr.connect_favorite`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3751) · [`sdr.parse`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3751) · [`sdr.favorites`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3752) · [`sdr.list`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3753) · [`sdr.disconnect`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3754)

### `server` (9)

[`server.config.profile`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3733) · [`server.config.refresh`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3734) · [`server.config.rig.save`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3735) · [`server.config.setting.save`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3736) · [`server.config.user.save`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3737) · [`server.config.user.add`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3738) · [`server.config.audio.cards`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3739) · [`server.config.audio.add`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3740) · [`server.config.audio.wire`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3741)

### `setting` (2)

[`setting.get`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3756) · [`setting.set`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3757)

### `soundboard` (2)

[`soundboard.info`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3675) · [`soundboard.request`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3676)

### `ui` (40)

[`ui.sound`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L801) · [`ui.edit`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L802) · [`ui.panel`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L803) · [`ui.utility`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L804) · [`ui.dialog`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L805) · [`ui.message`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L806) · [`ui.add`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L807) · [`ui.pack`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L808) · [`ui.widget.get`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L809) · [`ui.widget.create`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L810) · [`ui.column.create`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L811) · [`ui.row.create`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L812) · [`ui.button.create`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L813) · [`ui.entry.create`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L814) · [`ui.window.create`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L815) · [`ui.panel.create`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L816) · [`ui.utility.create`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L817) · [`ui.show`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L818) · [`ui.hide`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L819) · [`ui.destroy`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L820) · [`ui.set`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L821) · [`ui.bind`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L822) · [`ui.background`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L823) · [`ui.font`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L824) · [`ui.text_style`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L825) · [`ui.wrap`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L826) · [`ui.root`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L827) · [`ui.shrinkwrap`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L828) · [`ui.size`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L829) · [`ui.place`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L830) · [`ui.zoom`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L831) · [`ui.opacity`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L832) · [`ui.val`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L833) · [`ui.wizard.pages`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3726) · [`ui.wizard.entries`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3727) · [`ui.wizard.module`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3728) · [`ui.wizard.attach`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3729) · [`ui.wizard.signal`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3730) · [`ui.wizard.count`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3731) · [`ui.wizard.at`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3732)

### `waterfall` (2)

[`waterfall.af.snapshot`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3626) · [`waterfall.rf.snapshot`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3627)

### `window` (4)

[`window.find`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3773) · [`window.move`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3773) · [`window.zoom`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3774) · [`window.opacity`](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c#L3775)


## Server (11)

Source: [`rustyrig-rrserver/rrserver/script.c`](https://github.com/PripyatAutomations/rustyrig-rrserver/blob/main/rrserver/script.c).

### `cluster` (9)

[`cluster.site.info`](https://github.com/PripyatAutomations/rustyrig-rrserver/blob/main/rrserver/script.c#L288) · [`cluster.site.rigs`](https://github.com/PripyatAutomations/rustyrig-rrserver/blob/main/rrserver/script.c#L289) · [`cluster.node.send`](https://github.com/PripyatAutomations/rustyrig-rrserver/blob/main/rrserver/script.c#L290) · [`cluster.rpc.request`](https://github.com/PripyatAutomations/rustyrig-rrserver/blob/main/rrserver/script.c#L291) · [`cluster.rpc.reply`](https://github.com/PripyatAutomations/rustyrig-rrserver/blob/main/rrserver/script.c#L292) · [`cluster.rpc.parse`](https://github.com/PripyatAutomations/rustyrig-rrserver/blob/main/rrserver/script.c#L293) · [`cluster.rpc.pending`](https://github.com/PripyatAutomations/rustyrig-rrserver/blob/main/rrserver/script.c#L294) · [`cluster.rpc.cancel`](https://github.com/PripyatAutomations/rustyrig-rrserver/blob/main/rrserver/script.c#L295) · [`cluster.rpc.stats`](https://github.com/PripyatAutomations/rustyrig-rrserver/blob/main/rrserver/script.c#L296)

### `routing` (2)

[`routing.server.tone.detect`](https://github.com/PripyatAutomations/rustyrig-rrserver/blob/main/rrserver/script.c#L287) · [`routing.server.message.emit`](https://github.com/PripyatAutomations/rustyrig-rrserver/blob/main/rrserver/script.c#L297)


## Server graph (8)

Source: [`rustyrig-rrserver/rrserver/script.graph.c`](https://github.com/PripyatAutomations/rustyrig-rrserver/blob/main/rrserver/script.graph.c).

### `routing` (8)

[`routing.server.graph.nodes`](https://github.com/PripyatAutomations/rustyrig-rrserver/blob/main/rrserver/script.graph.c#L204) · [`routing.server.graph.links`](https://github.com/PripyatAutomations/rustyrig-rrserver/blob/main/rrserver/script.graph.c#L206) · [`routing.server.graph.origins`](https://github.com/PripyatAutomations/rustyrig-rrserver/blob/main/rrserver/script.graph.c#L208) · [`routing.server.graph.upstream`](https://github.com/PripyatAutomations/rustyrig-rrserver/blob/main/rrserver/script.graph.c#L210) · [`routing.server.graph.downstream`](https://github.com/PripyatAutomations/rustyrig-rrserver/blob/main/rrserver/script.graph.c#L212) · [`routing.server.selector.get`](https://github.com/PripyatAutomations/rustyrig-rrserver/blob/main/rrserver/script.graph.c#L214) · [`routing.server.selector.set`](https://github.com/PripyatAutomations/rustyrig-rrserver/blob/main/rrserver/script.graph.c#L216) · [`routing.server.selector.cv`](https://github.com/PripyatAutomations/rustyrig-rrserver/blob/main/rrserver/script.graph.c#L218)


## Server GPIO (3)

Source: [`rustyrig-rrserver/rrserver/script.gpio.c`](https://github.com/PripyatAutomations/rustyrig-rrserver/blob/main/rrserver/script.gpio.c).

### `gpio` (3)

[`gpio.list`](https://github.com/PripyatAutomations/rustyrig-rrserver/blob/main/rrserver/script.gpio.c#L45) · [`gpio.get`](https://github.com/PripyatAutomations/rustyrig-rrserver/blob/main/rrserver/script.gpio.c#L46) · [`gpio.set`](https://github.com/PripyatAutomations/rustyrig-rrserver/blob/main/rrserver/script.gpio.c#L47)

## Audit boundary

This index is generated from literal `rrs_vm_register_native(..., "name", ...)` registrations and the `REG("name", ...)` wrappers in the seven reviewed sources. It does not prove registration is enabled in every package or runtime, nor exhaust names supplied by future plugins. **No build, runtime call, or hardware integration test was executed for this documentation pass.**

If a method appears in `api.capabilities()` it is an advertised client capability subset; use `api.supports(name)` for that subset at runtime, not as evidence that every registered method or hardware backend is functional.

For the maintained documentation, use these live split-repository source links, not the historical `rustyrig-fw` links.
