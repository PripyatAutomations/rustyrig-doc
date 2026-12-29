# Verification and publication status

Reviewed on December 8, 2026. "Current" means the documented statement was checked against an identified source revision or an applicable test result; it does **not** mean every feature passed live integration testing. See [sources.json](sources.json) for pinned source paths and revisions.

| Scope | Evidence | Status |
| --- | --- | --- |
| RustyScript typed widget/runtime behavior | [runtime test run](https://github.com/PripyatAutomations/librustyaxe/actions) and [public header](https://github.com/PripyatAutomations/librustyaxe/blob/d34114ab6a758a1376ef6277434af5f678a1e266/rustyscript/runtime.h) | Source reviewed; standalone runtime tests passed in earlier CI |
| All eight executable wizard pages | [RustyRig integration run 48120159264](https://github.com/PripyatAutomations/rustyrig-fw/actions/runs/48120159264) | Mocked page initialization passed, not a fresh-server live GTK test |
| Shipped declarative layouts | Same integration run | **Fail:** `server-groups.rrs` invalid/duplicate widget ID in TUI and GTK model loading; no claim of complete frontend parity |
| Shared RustyUI model | [library run 48119845895](https://github.com/PripyatAutomations/librustyaxe/actions/runs/48119845895) | Model test passed; overall run failed on separate patchbay block-count assertion |
| Protocol v2 | Version header, schema, feature-mask declarations | Source reviewed; cross-version interoperability and browser parity not certified |
| Installation | rrpk root entry points and master branch docs | Source reviewed; fresh install not performed in this migration |
| Live radio/SDR/PCM graph, permissions, exact GUI paths | Prior source guides and open audit | Not certified for migration yet |

Do not treat a parser test, mocked event test, accepted configuration save or directory listing as evidence of actual radio/PCM functionality. Experimental UI APIs are included only with explicit support limits.

## December 28 split-repository RustyScript audit

The maintained [native function index](reference/scripting/native-functions.md) was rebuilt from the current `main` source registrations of `librustyrig` (host, audio and sequence), `rustyrig-client`, and `rustyrig-rrserver` (main, graph and GPIO): **274 registration names**. The index links to the registration sites; [sources.json](sources.json) pins all seven files to their reviewed revisions. This supersedes the December 8 native index derived from the retired combined `rustyrig-fw` tree.

**Verification performed:** static inspection and registration enumeration only; all 274 names were distinct within the seven source files. No build, packaged-script validation run, script execution, frontend session, hardware operation or server authorization test was performed. Registration does not imply runtime availability in a particular build.

**Outstanding before handbook release:**
- Re-review the signature, argument bounds, return value and error behavior of every native against its current handler; many old prose contracts still cite pre-split revisions.
- Verify packaged `.rrs` scripts with the current parser and client/server host; separate executable scripts from declarative RustyUI layouts and wizard pages.
- Check script lifecycle (load/reload/unload), event subscription cleanup, and provider/module hot-replacement with actual running hosts.
- Test headless/TUI versus GTK feature gating and server-side permission boundaries; success on an asynchronous request is not proof that the requested change took effect.
- Review and exercise dynamic plugin natives and widget methods separately; they are not counted in the 274 static native registrations.

## December 16 provider-registry migration (not yet built here)

Source changes add a shared dynamic provider registry in `librustyrig`, self-registration for client built-ins, GTK module registration/unregistration, a generic Properties editor and arbitrary-key RustyScript dictionary enumeration in `librustyaxe`. Unit tests were added for resolver registration/unregistration and dictionary iteration. **These tests were committed but not executed as part of this documentation update.** In particular, no live end-to-end plugin loading/unloading or multi-repository compilation has been certified here. The [provider reference](reference/scripting/block-properties.md) separates implemented interfaces from future add-on requirements.

## December 8 GTK and scripting documentation review

The new workspace, receiver, routing/admin and scripting-tool chapters were reviewed against menu construction, callbacks and dialog labels in firmware revision `ad6d30b089143769bdd8073f39eb6877b11dcb46`. The native-function index derives from the registration tables in that revision. Widget types and event fields were reviewed against the GTK script renderer. These are source-reviewed references, not live session verification. Native signatures and return/error contracts are still incomplete for functions not covered in the prose API chapters.

## Retained source documentation

The [December 8 upstream audit](https://github.com/PripyatAutomations/rustyrig-fw/blob/e951c7bc91324640ae162812262fcfe08efd9ebc/doc/DOCUMENTATION-AUDIT-2026-12-08.md) is historical context. Unreviewed detailed UI/native API, hardware setup, SDR, routing, modem, browser and release instructions remain upstream and are excluded from the handbook until individually revalidated. The `old-v1docs` index in the firmware repository identifies historical documents; old documents must not be harvested automatically.

## Publication rule

Generate only the ordered `sections` and `publication_order` in `sources.json`; **Automating With RustyScript** is the final book section. Chapter filenames are stable paths, not authoritative chapter numbers. Generate the current chapter list, not a recursive glob of upstream Markdown. Record the source revisions and distinguish source review from tested operation. Update the manifest when reviewing a source change. Check links and executable examples before publishing a release handbook.

## Naming and routing review

The routing signal, utility catalogue, sequence and application API chapters were source-reviewed at firmware revision 7c152648b56e88841760b7aac089cefb3ca2b395. The alpha utility input-name alignment is committed but not yet integration-tested. The future type-driven port architecture is deliberately excluded from current handbook contracts; see the [main-repo rework backlog](https://github.com/PripyatAutomations/rustyrig-fw/blob/7c152648b56e88841760b7aac089cefb3ca2b395/doc/NAMING-AND-PORT-REWORK.md). Hardware-specific and plugin port inventories, graph inspection schemas and complete native return/error contracts remain incomplete.

## Typed socket migration

The shared graph numeric socket tests passed in the RustyScript workflow at 58926647. RustyRig integration passed at 6f4f08c4 after fixing the duplicate Server Groups dialog ID. Numbered script-block declarations and the generic signal compatibility update are newer commits; their live adapters and hardware paths are not certified. Current utility wiring exposes numeric destination IDs, not a fully unified graph-wide source endpoint. No global 0–10 V conversion has been applied. See the firmware architecture backlog for pending work.
