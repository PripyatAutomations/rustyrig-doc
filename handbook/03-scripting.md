# Start scripting

RustyScript is a C-like embedded language. The RustyRig host provides commands, events, registered native APIs and the UI. A standalone VM does not automatically expose the client/server APIs.

## A command

Save a script as `hello.rrs` in your configured client script directory and load it with the script manager or `/script load hello.rrs`. Every slash-command registration requires a description.

```rustyscript
script("/hello", "Write a greeting to the log", {
    log.info("Hello from RustyScript")
})
```

Run `/hello` in the client. Handler bodies execute when invoked, not merely when loaded. Use braces around control flow. A successful parse does not establish runtime success.

## A small panel

For executable client scripts:

```rustyscript
event script.init {
    widget win = ui.panel.create("hello_tools", "Tools")
    widget box = ui.column.create(win, "hello_box")
    widget button = ui.button.create(box, "hello_button", "Say hello")
    box.pack(button, dict { fit_width=true; padding=6; })
    win.show()
}

event ui.click {
    if (event.id == "hello_button") {
        log.info("Hello from the button")
    }
}
```

This illustrates source-reviewed API signatures; it has not been executed against a live GTK session during this migration. The script owns the panel; unload removes its UI. Widget variables are handler-local and event IDs provide stable names for later events. Declarative UI layout files use a separate descriptor-dictionary factory; do not mix the two signatures.

## References

- [Language syntax and runtime](../reference/scripting/language.md)
- [Widget factories, packing and lifecycle](../reference/scripting/ui.md)
- [Generic block properties and extension providers](../reference/scripting/block-properties.md)
- [Native UI function inventory](../reference/scripting/native-ui.md)
- [Complete current client/server native function index](../reference/scripting/native-functions.md)

Bundled client scripts are available in [rustyrig-client/rrscripts](https://github.com/PripyatAutomations/rustyrig-client/tree/main/rrscripts). Consult [verification notes](../verification.md) before treating experimental scripts as production-ready.
