# Super Ace Scratch — verified recovery findings

Repository: `yfastvpn/super-ace-game-1`
Branch: `super-ace-49-recovery`

## Automated run
- Workflow: Merge and inspect Super Ace Scratch archives
- Run ID: `52564335798`
- Commit: `33c3c06529b3b80c34d56303605c3bb36eff53d5`
- Result: **success**
- Artifact: `merged-super-ace-scratch-439` (expires 2027-01-05)

## Archive integrity and comparison
- Part 1: 18,413,830 bytes; 165 file entries.
- Part 2: 18,413,217 bytes; 695 file entries.
- Merged two-part capture: 860 unique files, 41,291,661 extracted bytes, zero conflicting duplicate paths.
- Separate 2026-12-28 complete-assets capture: 276 file entries.
- The separate capture has 271 paths absent from the two-part merge; the two-part merge has 855 paths absent from that capture.
- These are distinct captures/builds. Do not overlay or combine them blindly.

## Dependency scan
The scan checked all three source ZIPs for:
- `aeon-framework/scripts/utils/fflate.min.5fd4f.js`
- `assets/versions.json`
- `assets/aeon-script/`
- `assets/aeon-loading/`

All four are absent from all three ZIPs.

The two-part capture contains `src/chunks/bundle.52e4a.js`.
The separate 276-file capture contains `src/chunks/bundle.b7122.js`.
These different hashed bundles are further evidence that the captures are not interchangeable parts of one archive.

## Exact client bootstrap findings
Verified directly in the recovered files:
- `src/settings.ccc9d.json` identifies Cocos Engine 3.8.8 and sets `aeon-framework/scripts/utils/fflate.min.5fd4f.js` as a required plugin script. That exact local path is absent from the captures.
- The same settings file points the runtime script package to `../src/chunks/bundle.52e4a.js`, which is present in the two-part capture.
- `src/import-map.6a86b.json` maps `cc` to the local Cocos engine file `../cocos-js/cc.c04b5.js`.
- `application.acb61.js` enables the Aeon early-remote bootstrap. It derives the remote host from `LobbyData.cdnHost` when available (otherwise the current host), then builds a versioned Cocos web-mobile path using the engine major/minor version.
- It requests `assets/versions.json`; the returned manifest supplies the versioned filename for `src/chunks/bundle.<version>.js` and version numbers for `assets/aeon-script/config.<version>.json`, `assets/aeon-script/index.<version>.js`, `assets/aeon-loading/config.<version>.json`, and `assets/aeon-loading/index.<version>.js`.
- The source comments state these remote files are preloaded before the scene startup; the regular entry flow still expects them. Therefore, a local game bundle alone does not satisfy the full startup dependency chain.

This establishes the concrete blocker: the capture has its own local Cocos game bundle and assets, but its settings/bootstrap also depend on a missing local fflate plugin and a separately versioned Aeon runtime manifest/bundles. No version values for those remote assets can be safely inferred from the local bundle hash.

## Current status
The Cocos client bundle and substantial game assets are recovered, but the client is not yet a verified standalone playable build. The missing Aeon framework/versioned runtime files remain a launch dependency. The archive also does not provide the authoritative server-side session, balance, wager, settlement, or result services.

## Safe next step
Obtain the matching Aeon framework/versioned runtime files from the same authorized build/source, plus documented test-mode server integration if interactive sessions require it. Keep each capture separate until build identity and hashes prove compatibility.

No production wallet, live-money endpoint, external provider account, other repository, or deployment was changed as part of this audit.
