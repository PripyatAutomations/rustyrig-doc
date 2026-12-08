# RustyRig operator guide

> Source-reviewed operational overview. UI-specific procedures and hardware combinations still need live testing. Derived from RustyRig's GPL-2.0-only documentation; original attribution preserved.

RustyRig lets several people use radio and station resources over a network. The currently documented native operator interfaces are the Linux GTK desktop client and terminal client (`rrclient -T`). The separate browser WebUI needs protocol-v2 interoperability verification and is **not** a tested alternative for this guide. What you can control depends on the connected server, radio hardware, and your account permissions.

For installation and first login, start with [Getting started](01-getting-started.md). The configuration wizard is still being integration-tested; see [Verification and limitations](../verification.md).

## Connect to a station

Open the client and choose an enabled server profile. Once connected, the station lobby is a place for chat and finding available resources; joining a lobby does not key a transmitter.

Use the room list to find available radio rooms or type `/join #station-rig0` (substituting your station's name). `/part` leaves the current room. Use `/help` at any time for available commands.

If the station has more than one rig, choose the room belonging to the radio you want. Your controls and default audio follow the selected radio context. Some rooms are intentionally receive-only.

## Tune and listen

1. Join a room with a radio or SDR VFO and select the VFO you want.
2. Check the displayed frequency and mode against the radio before changing them.
3. Choose a receive codec supported by the server and client (Opus is a good initial choice).
4. Turn up the receive audio and check the per-stream mixer or routing settings if you hear nothing.

Supported SDR receivers appear in **SDR Directory**. You can connect to a receiver and listen in an SDR room. The receiver's available tuning controls depend on its backend and your permission to operate it.

An RX-only VFO has no PTT or transmit-only controls. Some receive rooms deliberately do not allow independent retuning, because one RF frontend may be shared among listeners.

## Transmit

Transmit only when the station and your account permit it. Confirm the selected rig, VFO, frequency, audio device, and PTT behavior first; start with receive tests. RustyRig coordinates transmit access, but it is not a substitute for the operator's regulatory obligations or hardware interlocks.

If PTT is disabled or unavailable, check that you are in the radio's controlling room and that the backend supports and authorizes TX. A receive-only room cannot gain TX access just by changing the client interface.

## Work with rooms and audio

Rooms organize chat, VFO access, and media subscriptions. They do not necessarily correspond one-to-one with physical radios. Multiple people may listen to the same stream; advanced setups can also mix several receive streams with separate volume and stereo placement.

VFO controls and routing are frontend-specific. Confirm the active server, room, rig and VFO before changing settings. Exact GTK docking and routing menu procedures are awaiting a new UI review.

## Common problems

| Symptom | Where to look |
| --- | --- |
| Cannot connect | Confirm profile URL, server status, account and TLS settings |
| Radio controls missing | Join an authorized radio/SDR room and select the correct VFO |
| No receive audio | Check room subscription, codec, local output, stream volume and server audio pipeline |
| Cannot tune | Confirm VFO permissions, receiver coverage and whether another operator holds control |
| Cannot transmit | Check TX-capable hardware, controlling room, account permission and active PTT interlocks |

For help with a bug, capture the release/build version, operating system, GTK or TUI frontend, relevant log messages, what you expected and what happened. Remove passwords, tokens and private account information before sharing logs.

## Next steps

- [Getting started](01-getting-started.md)
- [Protocol compatibility](../reference/protocol/wire-v2.md)
- [Verification and limitations](../verification.md)

See the [upstream changelog](https://github.com/PripyatAutomations/rustyrig-fw/blob/e951c7bc91324640ae162812262fcfe08efd9ebc/CHANGELOG) for changes to the reviewed source revision.
