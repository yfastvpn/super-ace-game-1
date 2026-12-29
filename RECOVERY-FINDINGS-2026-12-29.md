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

## Current status
The Cocos client bundle and substantial game assets are recovered, but the client is not yet a verified standalone playable build. The missing Aeon framework/versioned runtime files remain a launch dependency. The archive also does not provide the authoritative server-side session, balance, wager, settlement, or result services.

## Safe next step
Obtain the matching Aeon framework/versioned runtime files from the same authorized build/source, plus documented test-mode server integration if interactive sessions require it. Keep each capture separate until build identity and hashes prove compatibility.

No production wallet, live-money endpoint, external provider account, other repository, or deployment was changed as part of this audit.
