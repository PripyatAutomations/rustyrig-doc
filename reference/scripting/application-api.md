# Application-native API contracts

These client natives are registered separately from the common language host. The native registration index links other functions whose contracts remain to be reviewed.

## Channel memories

| Function | Arguments | Result |
| --- | --- | --- |
| channel.list | () | Array |
| channel.get | (group,slot) | Dictionary or null |
| channel.save | (group,slot,name,freq_hz,mode,width_hz,tx_power[,notes]) | Boolean |
| channel.delete | (group,slot) | Boolean |
| channel.import | (path,replace) | true or VM error |
| channel.export | (path) | true or VM error |
| channel.apply | (group,slot,room,vfo[,profile]) | Boolean |

Slot 0–99999, frequency positive integer Hz, width 0–10000000 Hz, power integer 0–10000 accepted by the client validator. Backend limits and authorization still apply; accepted values are not permission to transmit. Import replace is Boolean, path nonempty and at most 4096 bytes. Use the actual room/VFO/profile IDs. Applying a memory is not PTT.

## Settings and lookup

setting.get(key) and setting.set(key,value) operate on persistent client settings; supported values are checked by the native. Distinguish this from script state.get/set. callsign.lookup(callsign) and callsign.grid(locator_or_coordinates) queue lookup work; invalid input can return false. Lookup text is nonempty, valid UTF-8, at most 128 bytes, no CR/LF. Callsigns have an additional ASCII character/length check.

## Soundboard

soundboard.request(action,board[,value[,value]]) uses board 1–8. Current action forms: add/size(board,cols,rows), select(board,pad), trigger(board,bool), play(board,pad), file(board,pad,path), remove(board). Rows/columns 1–8, pads 1–64. File action requires an absolute .ogg/.wav/.mp3 path. true indicates enqueued request rather than playback completion.

## Generic block control

`routing.block.properties(id)`, `routing.block.get(id,name)`, `routing.block.set(id,name,value)`, `routing.block.configure(id,dict)` and `routing.server.audio.apply()` are documented in the [provider reference](block-properties.md). These are designed to cover future add-ons as well as built-ins; the server is authoritative for remote hardware and server graphs.

## Server setup from client

server.config.profile() gives a selected profile identifier. server.config.refresh(profile) requests the snapshot. server.config.rig.save(profile,fields), server.config.setting.save(profile,fields), server.config.user.save(profile,fields), server.config.user.add(profile,fields) submit administrator requests. A request accepted by the client is not proof of server success. The separate audio helpers accept server.config.audio.cards(snapshot), server.config.audio.add(snapshot,rx,tx,rate,rx_channels,tx_channels), server.config.audio.wire(snapshot,uuid,rx,tx). Do not assume these helpers themselves commit a server graph. Field dictionaries, compare-and-swap revision rules, reply schemas and permissions require further review before using this as a complete setup automation specification.

See [native index](native-functions.md), [common host APIs](host-api.md) and [routing](routing-api.md).

## Source references

- [`rustyrig-fw/rrclient/script.c`](https://github.com/PripyatAutomations/rustyrig-fw/blob/7c152648b56e88841760b7aac089cefb3ca2b395/rrclient/script.c)
