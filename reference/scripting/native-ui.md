# RustyRig client UI native-function inventory

Source-derived registration inventory, reviewed 2026-12-08. This is an index of names registered in [rrclient/script.c](https://github.com/PripyatAutomations/rustyrig-fw/blob/e951c7bc91324640ae162812262fcfe08efd9ebc/rrclient/script.c), not a guarantee that each operation works in every frontend or has the same argument shape in the declarative layout VM. See [widget and packing API](ui.md) for reviewed signatures. Legacy aliases remain listed deliberately.

## `ui.*`

- `ui.add`
- `ui.background`
- `ui.bind`
- `ui.button.create`
- `ui.column.create`
- `ui.destroy`
- `ui.dialog`
- `ui.edit`
- `ui.entry.create`
- `ui.font`
- `ui.hide`
- `ui.message`
- `ui.opacity`
- `ui.pack`
- `ui.panel`
- `ui.panel.create`
- `ui.place`
- `ui.root`
- `ui.row.create`
- `ui.set`
- `ui.show`
- `ui.shrinkwrap`
- `ui.size`
- `ui.text_style`
- `ui.utility`
- `ui.utility.create`
- `ui.val`
- `ui.widget.create`
- `ui.widget.get`
- `ui.window.create`
- `ui.wizard.at`
- `ui.wizard.attach`
- `ui.wizard.count`
- `ui.wizard.entries`
- `ui.wizard.module`
- `ui.wizard.pages`
- `ui.wizard.signal`
- `ui.wrap`
- `ui.zoom`

## `gui.*`

- `gui.add`
- `gui.destroy`
- `gui.dialog`
- `gui.hide`
- `gui.message`
- `gui.panel`
- `gui.show`

## `control.*`

- `control.set`
- `control.val`

## `panel.*`

- `panel.find`
- `panel.move`
- `panel.opacity`
- `panel.zoom`

## `window.*`

- `window.find`
- `window.move`
- `window.opacity`
- `window.zoom`

## `api.*`

- `api.capabilities`
- `api.supports`
- `api.version`

The complete older host reference contains additional unrelated APIs and is awaiting a full source review. It is deliberately not included as a current handbook chapter. [Earlier reference snapshot](https://github.com/PripyatAutomations/rustyrig-fw/blob/e951c7bc91324640ae162812262fcfe08efd9ebc/doc/RUSTYSCRIPT.md).
