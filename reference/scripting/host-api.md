# Common RustyScript host APIs

Source-reviewed calling conventions from [rrscript/host.c](https://github.com/PripyatAutomations/rustyrig-fw/blob/ad6d30b089143769bdd8073f39eb6877b11dcb46/rrscript/host.c) at revision ad6d30b0. These are native functions supplied by the shared host, not language keywords. Client/server policy and registration context still apply. This chapter documents the validated argument forms; it does not yet exhaustively specify every return type, limit or error case.

## Script lifecycle and state

`event script.init` and `event script.fini` are VM-local lifecycle hooks; their event dictionary contains the script filename in `event.script`. A load/unload hook is not broadcast to other scripts. Use state APIs for intentional cross-handler state rather than relying on a local variable.

| API | Validated argument form |
| --- | --- |
| state.get | (key) |
| state.set | (key,value) |
| state.use | (namespace), accepts a name or empty string |
| state.namespace | () |
| state.namespaces | () |
| state.keys | () |

Choose namespaces intentionally; do not assume a namespace is a security boundary. Do not store credentials in ordinary script state.

## Timers

| API | Validated argument form |
| --- | --- |
| timer.after | (id,ms) |
| timer.every | (id,ms) |
| timer.cancel | (id) |
| timer.daily | (id,seconds), 0–86399 seconds since local midnight |
| timer.dawn, timer.dusk | (id,lat,lon,offset) |

Timer callbacks are host-managed, not busy loops. Consult the [timer handler](https://github.com/PripyatAutomations/rustyrig-fw/blob/ad6d30b089143769bdd8073f39eb6877b11dcb46/rrscript/host.c#L981) before relying on event field names, astronomical offset units, delivery timing or cancellation behavior.

## Strings and conversion

| API | Validated argument form |
| --- | --- |
| string.str | (value) |
| string.int | (text) |
| string.chr | (ASCII code), 1–127 |
| string.length | (text) |
| string.hash | (text) |
| string.slice | (text,start[,length]) |
| string.slug | (text) |
| string.regex | (text,pattern) |
| string.line | (text,index) |
| string.lines | (text) |

The host also registers string.capture, time.now, time.stamp and env.data_dir; see the [native index](native-functions.md) and handlers for the exact currently accepted forms and return values.

## HTTP, files and logging

The HTTP native validates `net.http.fetch(url)`, `net.http.post(url,body[,content_type])` and `net.http.result(id)`. HTTP requests and file operations are subject to host restrictions. File natives include read, write, append, exists, list, rename, remove, mkdir, rmdir and copy. Treat write/delete/rename operations as real changes; never run an untrusted script. The host registers log.info and log.warn for diagnostic messages. See [native index](native-functions.md) for direct links to these registration sites.

## Further reference

- [First script](../../handbook/03-scripting.md)
- [Script tools](../../handbook/07-scripting-tools.md)
- [Language and VM](language.md)
- [Widget handles and packing](ui.md)
- [Full native registration index](native-functions.md)

The earlier full native-reference snapshot remains upstream until its complete argument, return, ownership and error contracts are revalidated.
