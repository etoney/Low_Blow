# Low Blow

Kick/bass ducker by Castle Danger Music Company. Goes on the bass; the kick comes in on the sidechain. Every kick hit
ducks the bass (only below the crossover in LOWS ONLY mode) with attack / hold / release, a self-adjusting trigger
(SENSITIVITY) and optional lookahead. Part of the Mix System: The Master sets it over Castle Danger Link.

- JUCE 8.0.15, VST3 / AU, universal macOS (arm64 + x86_64, macOS 11+) and Windows
- `controls.txt` — every control and the sidechain setup; `readme.txt` — installing by hand
- CI builds on every push to `main`; release zips land on the `downloads-macos` / `downloads-windows` branches
- Local headless checks: `cmake -B build -DLOWBLOW_TESTS_ONLY=ON && cmake --build build --target LowBlowSnapshot && ./build/LowBlowSnapshot_artefacts/Release/LowBlowSnapshot snaps`

## Update checker

When the plugin window opens, the plugin checks <https://castledangermusic.com/wp-content/uploads/cdm/plugin-versions.json> on a background thread (at most once a day, shared by every Castle Danger plugin on the computer). If that file lists a newer version for this plugin, a small **UPDATE** lamp appears on the Castle Danger plate; clicking it opens the download page on castledangermusic.com. The plugin never downloads or installs anything, and stays silent when offline. The code is `Source/CDUpdate.h`, identical in every Castle Danger plugin.

**Releasing:** after a new build is downloadable on the site, raise this plugin's `version` in `wp-content/uploads/cdm/plugin-versions.json` on the site (CD Connect `write_file`). Don't raise it before the download is live, or users will be sent to the old build.

To turn the check off on a machine, create an empty file named `no-update-check` in `~/Library/Application Support/Castle Danger/` (macOS) or `%APPDATA%\Castle Danger\` (Windows).
