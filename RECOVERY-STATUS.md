# Super Ace ID49 recovery status

## Scope and location
- Work stays in this repository: `yfastvpn/super-ace-game-1`.
- Source ZIPs remain at the repository root; they have not been moved or deleted.
- Working branch: `super-ace-49-recovery`.
- No other repository, account, hosting target, Sharika app, wallet, or production service is touched.

## Archive validation
The two source archives were validated and merged by the repository's existing GitHub Actions workflow:
- `super-ace-49-part1-of-2.zip` — 18,413,830 bytes
- `super-ace-49-part2-of-2.zip` — 18,413,217 bytes
- Both ZIPs passed integrity/CRC validation.
- Merge result: 860 unique files, 41,291,661 extracted bytes.
- Identical duplicates: 0.
- Conflicting duplicate paths: 0.
- Workflow run: https://github.com/yfastvpn/super-ace-game-1/actions/runs/52514830910 (success).

## What the archive contains
- Super Ace, game ID 49, route `fullhouse/`.
- Cocos Creator 3.8.8 browser client, game bundle/configuration, images, atlases, fonts, and audio.
- The separate 8.9 MB `2026-12-28-slot113-super-ace-scratch-439-public-client-complete-assets.zip` is a different asset capture/build: its bundle hashes differ from the merged two-part archive. It must not be blindly overlaid on the two-part source.
- The asset README reports 5/5 import assets and 838/838 native assets in that separate capture, but explicitly says server logic is not included and launch/gameplay were not tested.

## Blocking items before a playable integration
- The two-part archive is a public client capture, not a complete server package.
- The captured bootstrap references remote `aeon` framework files and a `bundle.js` dependency that are not present in the archive.
- The game platform/session, balance, wager, and result services are not supplied as server source in this repository.
- Therefore, the successful ZIP merge is not proof that the original game launches or is playable.

## Safe completion path
1. Keep the original ZIPs unchanged and preserve each capture as a separate version.
2. Resolve or replace only the missing client bootstrap dependencies with components we are authorized to use.
3. Build an isolated practice-only runtime using local demo credits and a clearly separated local game-result engine if the original server services cannot be supplied.
4. Test launch, asset loading, mobile layout, rounds, and bonus behavior before calling it complete.
5. Do not connect real-money payments, external casino transactions, or any production wallet.
