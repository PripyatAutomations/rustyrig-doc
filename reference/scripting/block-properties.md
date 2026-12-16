# Block property providers and RustyScript

> Source review: 2026-12-16. Covers the shared provider contract and current client/server integrations. Code was not built or run as part of this documentation update. The *contract* is reusable; the list of migrated block families is not a guarantee that every installed add-on exposes properties.

## Purpose: one model, many kinds of blocks

RustyRig's built-in blocks are examples of a **provider-based extension model**. An oscillator, audio mixer, Boolean control, modem, rig backend, remote graph block or future DSP/SDR plugin should expose properties through the same typed interface. The consumer discovers a provider for the **instance**, enumerates descriptors, reads observations and submits changes. GTK, RustyScript and other frontends should not each invent independent settings schemas.

A block *type* has a stable category and factory/plugin identifier (for example `rr-core:audio/mixer.mono`); a created *instance* has its own stable graph ID. Human-facing labels are not identifiers. The built-in type catalogue in `librustyrig/block.registry.h` describes kinds, not a fixed list of live instances or a guarantee that the implementation/provider is installed. A dynamic property-provider resolver registry now exists: components register themselves at initialization and unregister before unloading. A future third-party add-on can supply a resolver without editing RustyScript or GTK. This is **provider registration**, not a claim that the complete loadable add-on or GNU Radio ABI is finished.

See [block families and pin metadata](../routing/blocks.md) and [names and signals](../routing/names-and-signals.md).

## Public scripting surface

| Native | Arguments | Result / behavior |
| --- | --- | --- |
| `routing.block.properties` | `(id)` | Array of discovered descriptor dictionaries, or `null` when unavailable |
| `routing.block.get` | `(id, property)` | Typed value, or `null` if missing, unknown or unavailable |
| `routing.block.set` | `(id, property, value)` | Boolean: request accepted for the selected provider (not necessarily hardware completion) |
| `routing.block.configure` | `(id, dict)` | Boolean: provider accepted a multi-field request; a provider without atomic bulk support may return false |
| `routing.server.audio.apply` | `()` | Boolean: an editable dirty SrvRouting document was submitted via the existing versioned APPLY path, not that server activation succeeded |

The scripts below use **RustyScript dictionary syntax**, `dict { key=value; }`. It is not JavaScript's `{key: value}` literal.

```rustyscript
var fields = routing.block.properties("proc.utility.1")
var old = routing.block.get("proc.utility.1", "threshold")
bool accepted = routing.block.set("proc.utility.1", "threshold", 0.35)
```

An instance may expose dozens or hundreds of descriptors. Scripts should enumerate `properties()` rather than assume fixed field counts, ordering or availability. Missing optional providers must not make generic code infer properties from the name alone.

### Descriptor fields

Each `properties(id)` element is a dictionary. Current RustyScript conversion includes:

| Key | Meaning |
| --- | --- |
| `id` | Stable property key **within that provider/instance** |
| `label`, `description`, `group`, `editor` | Optional display and editor metadata, when provided |
| `type` | `boolean`, `string`, `number`, or `integer` |
| `unit` | Unit label, or empty string |
| `readable`, `writable` | Descriptor permissions (separate from server-session permissions) |
| `available` | Whether a readable observation is currently known and available |
| `value` | Typed observed value, otherwise `null` |
| `min`, `max`, `step`, `default` | Present only if defined by the descriptor |
| `choices` | Space-separated stable string tokens, if an enum is defined |

The C descriptor retains the exact underlying `val_type_t`: `VAL_BOOL`, `VAL_STR`, `VAL_DOUBLE`, `VAL_FLOAT`, signed/unsigned integer widths, etc. The script-facing display type is coarser: `number` or `integer` does **not** erase the provider's signedness, width or precision checks. Values outside RustyScript's integer representation must not be silently rounded. The provider is the final authority on validity.

A descriptor may be readable but not writable; hardware may be offline, an observed value may be unknown, or a frontend may lack the correct privileges. The presence of a field does not grant permission to change it.

## Configuration and lifecycle

```rustyscript
// A provider-owned modem instance; no modem-specific scripting API is needed.
bool accepted = routing.block.configure("modem1", dict {
    type="olivia";
})
```

This is **one** provider configuration request, not four independent calls. The common dispatcher validates every supplied name, type and generic range/enum constraint before dispatching. When multiple properties are submitted, the provider must support an atomic `configure` method and any cross-field validation. There must be **no fallback** to a sequence of partially applied `set` operations. Providers may restart an underlying decoder or device while retaining the identity and graph connections if their implementation supports it.

`set()` submits one field; `configure()` submits a dictionary. Both may return an accepted/pending result before the asynchronous backend completes. Scripts needing authoritative feedback must observe the resulting property/state and/or the normal server reply, rather than assuming a true return proves successful hardware reconfiguration.

For the local modem provider, decoder type, mode, parameter, running, TX-enabled and audio source are exposed through the same generic interface. The existing `modem.configure()` operation shares that backend; the Modem Properties dialog now uses the common descriptor-driven GTK editor. Changing decoder type revokes inherited TX enablement; an alternate configuration API must not restore it implicitly.

## Client-owned versus server-owned state

**Client/local providers** operate on their owning local runtime. They include DSP utilities, oscillators, supported Boolean controls and local modems. GTK uses the common descriptor-driven editor for registered providers; separate creation wizards and purely visual block-label metadata are not runtime property catalogs.

**Live server rig/VFO properties** belong to `rrserver`, are observed separately from commanded values and are operated through its existing authenticated object-property/rig-control path. Their property iteration convention is adapted to the shared provider convention: the shared iterator returns **true to continue**, while the pre-existing rig iterator returns true to stop. The rig backend retains strict integer step validation and native Hamlib/Yaesu/flrig/virtual rig control handlers.

**Server PCM routing document properties** belong to a revisioned graph. The server is authoritative, not GTK or a script-owned shadow database. The common graph-document provider currently exposes families including `rig.<uuid>`, `tone.<id>`, `modem.<index>`, `sink.<index>`, `capture.<index>`, `sdr.<index>` and `trunk.<index>` within the current document. The `modem.<index>` notation here is a server routing override, not the identity of a local decoder slot. Provider coverage is not synonymous with every visual sub-block having a unique editable descriptor.

In SrvRouting, a script or dialog edits the **staged document**. For example:

```rustyscript
// Example requires a staged routing document containing trunk.0.
routing.block.set("trunk.0", "label", "RX monitor")
routing.server.audio.apply()
```

The `apply()` call follows the existing editor's editable/profile/dirty checks and delegates to the versioned `audio-routing-put` transaction. The server checks owner/superadmin permission, the expected revision, cross-field/document validity and live activation constraints, then persists the new revision; failed activation triggers rollback. A conflict requires refreshing the authoritative snapshot and reconciling the draft. Staging alone never activates a server graph, and graph wiring never grants PTT authority.

For direct authenticated server administration, the current protocol also has `audio-routing-property-list`, `audio-routing-property-get` and `audio-routing-property-put` operations. The `put` path must carry an expected document revision and reuse the exact graph transaction. These are **protocol actions**, not a promise of a second synchronous RustyScript server-control API.

## C provider contract for future add-ons

The shared C header is `<librustyrig/block.registry.h>`. A provider is scoped to an owner and a block instance, and supplies:

```c
typedef struct {
    bool (*foreach)(void *owner, const char *instance,
                    rr_property_iter_fn visit, void *user);
    bool (*describe)(void *owner, const char *instance,
                     const char *name, rr_property_descriptor_t *out);
    bool (*read)(void *owner, const char *instance,
                 const char *name, rr_property_snapshot_t *out);
    rr_control_result_t (*write)(void *owner, const char *instance,
                                const char *name, val_type_t type,
                                const dict_value_t *value,
                                rr_block_property_complete_fn complete, void *user);
    rr_control_result_t (*configure)(void *owner, const char *instance,
                                    const dict *changes,
                                    rr_block_property_complete_fn complete, void *user);
} rr_block_property_provider_t;
```

The underlying `rr_property_descriptor_t` provides property name, precise value type, readable/writable flags, optional range/step, enum tokens, label, description, group, editor and default. `rr_property_snapshot_t` has value, type, known/available/observed flags, version and observation timestamp. Lifetime of borrowed strings and pointers must not extend beyond the provider call or visitor without copying. Pointer and pseudo-types are not serializable public property values.

Useful shared entry points:

- `rr_block_properties_get(provider, owner, instance)` — typed snapshot dictionary; caller owns it.
- `rr_block_property_validate(descriptor, type, value)` — common validation; a provider may impose stricter constraints.
- `rr_block_property_set(...)` — validates and dispatches one change.
- `rr_block_properties_configure(...)` — validates all changes, then requires a provider transaction.

Results include `RR_CONTROL_OK`, `INVALID`, `NOT_FOUND`, `READ_ONLY`, `TYPE_MISMATCH`, `UNSUPPORTED`, `BACKEND_FAILED` and `PENDING`. A pending provider must copy queued data and call its completion callback at most once. Consumers must never mistake a pending command for a new observation.

### Dynamic provider registration and instance resolution

The runtime registry is declared alongside the provider in `<librustyrig/block.registry.h>`. Registration returns a token owned by the registering component, not by RustyScript or a GUI. There is no static slot count and no switch on a built-in block family in the generic consumers.

```c
/* Example resolver within a plugin or built-in module. */
static bool resolve_property_instance(const char *id, void *context,
                                      rr_block_property_binding_t *out) {
    struct my_addon *addon = context;
    if (!my_addon_has_instance(addon, id))
        return false;
    *out = (rr_block_property_binding_t){
        .provider = &my_addon_property_provider,
        .owner = addon
    };
    return true;
}

/* Module init: */
registration = rr_block_property_register(resolve_property_instance, addon);

/* Module stop: prevent new calls before freeing addon state/code. */
rr_block_property_unregister(registration);
registration = NULL;
```

The generic consumer requests `rr_block_property_resolve(instance_id, &binding)` and then uses the returned `provider` and `owner`. Optional `can_write` and `changed` hooks carry frontend-specific staging/permission policy without creating a new property catalog. A missing provider returns false; it must not cause the consumer to guess a property list from the block's display name. Providers remain responsible for owner lifetimes, thread affinity and authorization.

Built-in utilities, oscillators and local modems now self-register in their own initialization paths; GTK registers local controls and staged server-graph providers in its module lifecycle. This removes the earlier hardcoded utility/oscillator/modem selection from `routing.block.*` and the separate GTK frontend property dispatch table. The shared GTK editor also handles scalar Booleans, strings/enums, colors, floating point and exact-width signed/unsigned integers without a fixed number of properties. Descriptor-driven forms are used for modem, Boolean switch, knob/slider/selector control metadata, tone creation/editing and Routing/SrvRouting block properties. Local visual control metadata such as `label`, `minimum`, `maximum`, `step`, `unit`, `choices` and override flags is itself exposed by a provider; the generic editor no longer carries a separate control-type settings form.

For RustyScript dictionaries, `rrs_dict_length` and `rrs_dict_entry` now enumerate the **submitted keys**, not a hardcoded descriptor subset: unknown or misspelled property names fail rather than silently disappearing. The common dispatcher validates the typed dictionary before the provider can mutate state. Provider-specific validation still applies to dependent properties, backend capabilities and safe graph transactions.

### Extension-author checklist

1. Give the **type** a globally unambiguous plugin/factory ID and each **instance** a stable graph ID. Do not use localized labels as keys.
2. Expose every configurable/observable field through typed descriptors; do not cap the number of fields to suit a particular dialog.
3. Implement truthful reads, capability/availability reporting and required authorization. Do not report requested values as measured/observed hardware state.
4. Validate cross-field constraints and implement atomic multi-property configuration where supported; otherwise explicitly report unsupported.
5. Preserve graph identity and wiring through supported reconfiguration/restart. Reject mismatched ports and sample rates rather than creating hidden, unpredictable connections.
6. Use the same metadata to drive the GTK editor and RustyScript; a specialized UI may improve layout but must not fork the execution model.
7. For server-owned state, use the authenticated, revisioned server paths—**never** a local shadow config—and preserve PTT/TX security and rollback.
8. Provide tests for read-only fields, types, enums/ranges, invalid combinations, instance isolation, restart, and persistence/rollback as applicable.

This checklist is a **design standard for new built-ins and add-ons**, not a claim that the complete loadable-addon ABI or GNU Radio bridge has been implemented.

## Current limitations and verification

The shared metadata/provider model is present and several built-in families have adapters. The central family-switching property lookup has been replaced by registered instance resolvers; implementations still own their individual descriptor schemas and actual control behavior. Not all runtime block families or third-party add-ons have registered providers, and full dynamic add-on loading, sound/DSP graph plugin persistence and remote plugin registration remain separate architectural work. Cross-machine live success, hardware readback and the newly added integration tests have **not been confirmed by this documentation review**. The manual should distinguish source-implemented, build-verified and live-tested features as the project matures.

## Implementation sources

- [Shared descriptors and C provider contract](https://github.com/PripyatAutomations/librustyrig/blob/main/include/librustyrig/block.registry.h)
- [Shared property validation, dynamic resolver registry and graph-document providers](https://github.com/PripyatAutomations/librustyrig/blob/main/src/block.properties.c)
- [RustyScript runtime dictionary iteration](https://github.com/PripyatAutomations/librustyaxe/blob/main/rustyscript/runtime.h)
- [GTK module provider registration](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/gtk/module.c)
- [RustyScript block-property natives](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/script.c)
- [SrvRouting GTK editor and staged document](https://github.com/PripyatAutomations/rustyrig-client/blob/main/rrclient/gtk/gtk.server-routing.c)
- [Server versioned graph administration](https://github.com/PripyatAutomations/rustyrig-rrserver/blob/main/rrserver/events.admin.c)
- [Server rig/VFO property owners](https://github.com/PripyatAutomations/rustyrig-rrserver/blob/main/rrserver/rig.properties.c)
