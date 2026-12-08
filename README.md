# RustyRig documentation

Current, source-reviewed documentation for RustyRig Remote server and client. The project is in active development. **Source-reviewed does not mean end-to-end verified:** see [verification and limitations](verification.md).

## User Handbook

1. [Getting started and installation](handbook/01-getting-started.md)
2. [Operating and listening](handbook/02-operating.md)
3. [Start scripting](handbook/03-scripting.md)

## Reference

- [RustyScript language and VM](reference/scripting/language.md)
- [Widget handles and packing](reference/scripting/ui.md)
- [Client UI native API inventory](reference/scripting/native-ui.md)
- [Wire protocol v2 and compatibility](reference/protocol/wire-v2.md)

## Maintaining this documentation

[sources.json](sources.json) is the explicit input list for the future generated handbook. Every migrated chapter identifies reviewed source revisions. [Verification and limitations](verification.md) records what has actually been tested. Old and unreviewed documents remain in the original repositories, not in the handbook inputs. [Licenses and attribution](LICENSES.md).

The upstream [RustyRig source](https://github.com/PripyatAutomations/rustyrig-fw) and [packaging toolkit](https://github.com/PripyatAutomations/rrpk) remain the authoritative source and build repositories.
