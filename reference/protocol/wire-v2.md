# Wire protocol v2 and compatibility

The [generated version header](https://github.com/PripyatAutomations/librrprotocol/blob/2940957ebaea47922eb22edc197cad4c54e5cda7/wire-version.h) and [wire schema](https://github.com/PripyatAutomations/librrprotocol/blob/2940957ebaea47922eb22edc197cad4c54e5cda7/wire-schema.json) declare protocol major **2** and WebSocket subprotocol **rustyrig.v2**. Application release numbers and local bridge IPC versioning are separate. Version 1 peers cannot connect to v2 endpoints; do not plan a rolling upgrade across wire majors without coordinating nodes.

## Capability negotiation

The [public wire header](https://github.com/PripyatAutomations/librrprotocol/blob/2940957ebaea47922eb22edc197cad4c54e5cda7/wire.h) defines:

| Feature | Meaning | Mask bit |
| --- | --- | --- |
| `wire.json-v2` | Baseline JSON wire codec | 2 |
| `binframe.v2` | Baseline binary framing | 4 |
| `object.inventory-v2` | Baseline object inventory | 8 |
| `wire.optional-meta-v1` | Optional descriptor metadata | 1 |

The required feature mask for v2 includes all three baseline features. Optional metadata is separately negotiated. Unknown advertised features are ignored when finding an intersection; unknown requested features are rejected by the feature-request validation helper. These are implemented library contracts, not proof of every transport path's live enforcement.

## Compact codec

The registry is generated from the schema. Internal event dictionaries are not unrestricted wire JSON. The following C entry points are declared in the public header:

| Function | Contract |
| --- | --- |
| `rr_wire_encode(message)` / `rr_wire_decode(json)` | Convert between compact wire JSON and application dictionaries; caller owns the result |
| `rr_wire_required_features(version)` | Required baseline feature mask |
| `rr_wire_feature_request_valid(version, features, supported)` | Validate requested tokens against supported and required features |
| `rr_wire_peer_set(peer, features)` / `rr_wire_peer_features(peer)` / `rr_wire_peer_forget(peer)` | Maintain negotiated peer feature state; clear on teardown before identity reuse |
| `rr_wire_encode_peer(message, peer)` | Omit optional fields for peers that did not negotiate them |
| `rr_wire_decode_ex(json, diagnostic)` | Classify invalid, accepted and unsupported operations; unknown operations are never dispatched as application dictionaries |

Optional node capability descriptions do not confer authorization or replace negotiated immediate-peer capabilities.

## Release limitations

Current mixed-v2-client/server, mesh and browser interoperability remain release tests, not certified behavior. Upgrade native client, server and libraries together when possible. See the [upstream engineering checklist](https://github.com/PripyatAutomations/librrprotocol/blob/2940957ebaea47922eb22edc197cad4c54e5cda7/doc/wire-v2.md) for remaining implementation and integration work.
