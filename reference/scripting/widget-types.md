# Executable GTK script widgets, dialogs and events

> Source-reviewed against [GTK widget construction](https://github.com/PripyatAutomations/rustyrig-fw/blob/ad6d30b089143769bdd8073f39eb6877b11dcb46/rrclient/gtk/gtk.script-gui.c#L683) and [client native registration](https://github.com/PripyatAutomations/rustyrig-fw/blob/ad6d30b089143769bdd8073f39eb6877b11dcb46/rrclient/script.c). Live rendering of every control has not been tested.

## Widget kinds

Use `ui.widget.create(parent, kind, id, label[, initial_value])` with an existing parent and a script-local ID. GUI requests are asynchronous; receiving a typed handle does not prove the renderer created a widget. Convenience factories and packing are described in [Widget handles and packing](ui.md). The declarative RustyUI layout host has a different factory signature.

| Kind | Purpose and initial value |
| --- | --- |
| row, column | Horizontal / vertical box |
| scroll | Vertically scrolling container |
| tabstrip | Notebook container |
| frame | Labelled frame with vertical inner box |
| label, irc-label | Plain / IRC-formatted label |
| labeler | Wrapped tape-style label |
| readonly, multiline | Read-only / editable text view; initial text from value |
| entry, password | Text entry; label is placeholder and value is initial text; password hides characters |
| button | Pushbutton |
| momentary | Press/release button |
| check, switch | Active initially when value is "true" or "1" |
| slider, spin, knob | Numeric range string, e.g. "0:100:1:50" (min:max:step:initial) |
| combo | Comma-separated choices; first initially selected |
| color | GTK color selector; parseable initial color |
| font-picker | Font selector; optional initial font |
| file, folder | GTK file/folder chooser |
| filelist | Local browser; value is a directory, optionally followed by a vertical bar and suffix |
| roomlist | Host-populated room selector |
| progress | Progress display |
| irc-preview | IRC drawing preview |
| key-input | Focusable printable-key surface |
| voltmeter | Explicit voltage display; not an automatic PCM-to-voltage conversion |
| separator | Horizontal separator |

For numeric ranges, the renderer uses default minimum 0, maximum 100 and step 1 unless a valid four-number range is supplied. For a four-number range the maximum must exceed the minimum, step must be positive, the values finite, and range width at most 1,000,000; the initial value is clamped.

```rustyscript
event script.init {
    widget panel = ui.panel.create("levels", "Levels")
    widget box = ui.column.create(panel, "level_box")
    widget gain = ui.widget.create(box, "slider", "gain", "Gain", "0:100:1:50")
    box.pack(gain, dict { fit_width=true; padding=6; })
    panel.show()
}

event ui.change {
    if (event.id == "gain") {
        log.info(event.value)
    }
}
```

This example illustrates the source-confirmed calling convention; it was not executed in a live GTK session during this review.

## Events

Every GTK widget event contains owner, id and kind. Owner-scoped delivery prevents another script from subscribing to your private controls. The additional payload fields are:

| Event | Additional fields |
| --- | --- |
| ui.change | value (text supplied by the renderer) |
| ui.click | button, count, interval_ms, time_ms, shift, ctrl, alt, super |
| ui.press / ui.release | Momentary left-button events |
| ui.key | key, hardware_keycode, down |
| ui.response | response (numeric GTK response), answer, accepted |
| ui.close | Panel close |

The renderer also emits legacy gui.change, gui.click and gui.response aliases. Use one event namespace rather than subscribing to both for the same action.

The key-input surface handles alphabetic keys and digits; it leaves Ctrl/Alt/Super shortcuts and ordinary focus/navigation keys to GTK. A momentary button reports press/release rather than storing a persistent on/off state. Do not implement a safety-critical PTT interlock using these asynchronous UI events alone.

## Dialogs and lifecycle

`ui.window.create(id,title)` creates a customizable dialog; `ui.panel.create` creates a floating panel. `ui.message` supports "ok" and "yesno" message button modes; see [native registration](https://github.com/PripyatAutomations/rustyrig-fw/blob/ad6d30b089143769bdd8073f39eb6877b11dcb46/rrclient/script.c) for its complete argument validation. A dialog response emits answer ("ok", "yes", "no", "close", or "cancel") and accepted (true for ok/yes); the renderer hides the dialog after response. Closing a script panel hides its existing widgets so it can be reopened with show(). Destroy and unload perform cleanup. Handler-local variables do not persist into a later event: retain stable IDs or obtain a handle with ui.widget.get.

## Additional appearance and layout commands

| API | Validated arguments |
| --- | --- |
| ui.background(id,color) | #RRGGBB |
| ui.font(id,font) | Valid Pango font name, at most 160 bytes |
| ui.text_style(id,flags) | B, I, U or empty text |
| ui.wrap(id,on) | Boolean or 1/0 |
| ui.root(id,"patchbay") | Supported alternate workspace |
| ui.place(id,location,x,y) | M/N/E/S/W, coordinates 0–8192 |
| ui.bind | Currently supports ui.patchbay.wire-sag only |

For all registered native names, see the [native index](native-functions.md). Source for the widget types, payloads and visibility behavior is [gtk.script-gui.c](https://github.com/PripyatAutomations/rustyrig-fw/blob/ad6d30b089143769bdd8073f39eb6877b11dcb46/rrclient/gtk/gtk.script-gui.c).
