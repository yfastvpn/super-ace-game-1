# Super Ace ID49 client dependency audit

Audited from the merged two-part archive (860 unique files).

## Local client pieces present
- Cocos Creator engine 3.8.8: `cocos-js/cc.c04b5.js`
- Application bootstrap: `application.acb61.js`
- SystemJS and polyfills
- Main, internal, and game bundles/configs
- Scene and native/import assets (including audio and image resources)

## Hard blockers confirmed in the client bootstrap
1. `src/settings.ccc9d.json` declares a plugin at `aeon-framework/scripts/utils/fflate.min.5fd4f.js`; that file is absent from the archive.
2. `application.acb61.js` requests a remote `assets/versions.json`, then expects versioned remote files:
   - `src/chunks/bundle.<version>.js`
   - `assets/aeon-script/config.<version>.json`
   - `assets/aeon-script/index.<version>.js`
   - `assets/aeon-loading/config.<version>.json`
   - `assets/aeon-loading/index.<version>.js`
   None of these versioned aeon framework files are included in the two-part archive.
3. `index.html` optionally injects third-party casino client adapters when `clientApiMode=1` or `clientApiMode=3`. These are external platform integrations, not local game assets.
4. The archive does not include server-side session, account, balance, wager, settlement, or game-result service source.

## Decision
Do not silently substitute another provider's backend or guess undocumented endpoints. Do not call a live casino platform, create wagers, or connect any production wallet.

## What is needed to finish an authentic launch
- The matching aeon framework release files and their redistribution/use authorization, or an authorized local replacement compatible with this exact Cocos build.
- The intended platform's documented demo/test adapter contract, or an authorized mock adapter contract for a local-credit-only practice mode.
- A deterministic local practice session implementation can be built only after the client adapter interface is identified; it must never contact live account, balance, wager, or settlement endpoints.

## Verification status
- ZIP integrity and CRC: passed for both parts.
- Merge: passed, 860 unique files, no conflicting duplicate paths.
- Browser launch: blocked by missing framework dependencies.
- Real gameplay/server integration: not present in the archive and not verified.
