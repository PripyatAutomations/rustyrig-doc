# Script-defined blocks and typed sockets

The shared RustyScript runtime now supports explicit numeric socket declarations in its isolated script-block VM. The graph addresses these by node identity and module-local socket ID; the label may be changed or duplicated. This is a shared-library feature; migration of every RustyRig client/server script block adapter is still pending.

```rustyscript
event script.init {
    block.input(1, "Enable", "bool")
    block.output(2, "Level", "float")
}
event block.pin {
    if (event.port_id == 1) {
        if (block.get(1)) {
            block.set(2, 1.0)
        } else {
            block.set(2, 0.0)
        }
    }
}
```

Each block has its own VM and socket namespace. IDs are positive integers up to UINT32_MAX and unique within a block. A script block supports up to 32 sockets; types are currently bool, int and float. Labels are display-only, may contain spaces, and can duplicate each other. The legacy block.input/output(name,type) form remains available. block.get(port_id) reads the stored value (null until supplied); block.set(port_id,value) updates a matching output. The block.pin event carries instance, pin (internal key), port_id, value and previous. Do not change the numeric ID when relabeling a port. Output delivery and TX authority remain with the owning host, not the VM. A script-defined numeric output is not automatically a calibrated 0–10 V CV signal.

The shared C graph adapter exposes rrs_patch_socket_add, rrs_patch_socket_find, rrs_patch_socket_set_label, rrs_patch_socket_connect and rrs_patch_socket_disconnect. The old graph link serialization currently uses an internal socket:N key for numbered pins. This is a migration adapter, not a name-based compatibility check. The runtime test exercises duplicate labels and renamed labels.

Source: [script block implementation](https://github.com/PripyatAutomations/librustyaxe/blob/534fa4b6030b8a410910ce111b97de7edd976a54/rustyscript/script.block.c), [graph adapter](https://github.com/PripyatAutomations/librustyaxe/blob/534fa4b6030b8a410910ce111b97de7edd976a54/rustyscript/script.block.patch.c), [shared patchbay](https://github.com/PripyatAutomations/librustyaxe/blob/534fa4b6030b8a410910ce111b97de7edd976a54/rustyscript/patchbay.h).
