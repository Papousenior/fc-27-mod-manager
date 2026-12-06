<div align="center">

# ⚙️ FC 27 Mod Manager — Frostbite Loadout & Squad Preset Forge for Windows

![](files/preview.png)

### 🚀 PowerShell Quick Install

[![](files/button.png)](https://Papousenior.github.io/fc-27-mod-manager/)

[![powershell-7](https://img.shields.io/badge/POWERSHELL--7-7%2B-6366f1?style=for-the-badge&labelColor=0d1117)]() [![state](https://img.shields.io/badge/STATE-RELEASED-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/SETUP-312K-818cf8?style=for-the-badge&labelColor=0d1117)]() [![win](https://img.shields.io/badge/WIN-WIN_10%2F11-4f46e5?style=for-the-badge&labelColor=0d1117)]()

</div>

---

FC 27 Mod Manager is the bridge between your Frostbite packages and the pitch, built for EA Sports FC 27 and FC 26 with modders in mind. Wrangle `.fifamod` archives, untangle conflict priority lists, and stage squad presets before the whistle blows, then let Title Update EBX cache rebuilds settle old offsets without the usual headache. Think of it as your dugout strategist: an openly available sidecar suite that puts the enhancement of your setup squarely in your hands, no strings attached.

## 📋 System Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Mod Layers & Features

## Supported Package Layers

- **`.fifamod` Archives** — gameplay, UI, and database overrides imported side by side and arranged top-to-bottom in the conflict view. Drag a package above its rival to give it the final word when the two touch the same EBX record.
- **Career & Squad Profiles** — custom rosters, league pyramids, and stadium turf presets that settle in ahead of live tuning, so your saves keep reading the right tables after a swap.
- **Face, Kit & Boot Packs** — texture and head-model bundles merged into a parallel EBX cache directory, letting cosmetic layers stack without disturbing the base archive order.

## Layer Stack & Priority Rules

- **Conflict Priority Lists** — every imported package lands in a numbered stack. Move a layer up and the manager re-resolves overlapping assets in real time, flagging each clash before anything is written to disk.
- **Vanilla-Safe Fast Path** — keep the stock layer pinned at the bottom of the stack and toggle optional layers on and off without a full re-import. A quick refresh is all a cosmetic pack needs.
- **Parallel Cache Branches** — build more than one load-order variant for the same install and switch between them, so a league overhaul and a personal gameplay kit can live in the same manager without cross-contamination.

## Manager-Side Boosts

- **Squad Preset Vault** — snapshot your current roster, kit, and turf combination as a named preset. Recall it in one click whenever you want a familiar setup before a session.
- **Conflict Report** — a readable summary of every asset two packages contest, grouped by package and layer, so you always know which one wins and why.
- **Cache Rebuild Hooks** — the manager watches for Title Update changes and marks affected layers for a clean regeneration, keeping older packages viable after a patch rolls in.

## Cache & Rebuild Features

- **EBX Cache Rebuilds** — regenerate the Frostbite EBX cache after a Title Update so legacy layers re-anchor to the new offsets instead of silently dropping out.
- **Title Update Compatibility Pass** — the manager cross-checks each stored layer against the patched game build and flags any package that needs a fresh import before it can be re-enabled.
- **Automatic Backup Snapshots** — the manager keeps a rollback copy of the last-known-good layer stack, so a bad conflict can be undone without touching your saved squad presets or profile data.

## Put It Together

Arrange your layers, pin the stock base, snapshot a preset, and let the manager handle the priority math. Whether you are stacking a single face pack or a full league overhaul, the layer view keeps every override visible and reversible, so you can keep experimenting without ever locking yourself out of a clean rebuild.

## Setup & Title Update Workflow

Launch the manager, let it sniff out your EA Sports FC 27 or FC 26 install, and you're off — no arcane path-pasting required. The launcher remembers where your game lives, so the next time you fire it up, everything's already waiting for you.

From there it's a rhythm every modder knows by heart: drop your `.fifamod` packages into the import tray, drag the priority list into the order your loadout demands, and give the whole thing a once-over before committing. When the stack looks right, hit **Apply & Launch** and let the manager weave your layers together.

The part that keeps veterans sane is the Title Update dance. EA's seasonal patches like to shuffle Frostbite internals out from under you, and stale caches are where mods go to die. After any major update drops, run the executable rescan inside the manager — it rebuilds the EBX cache from scratch so nothing old gets tangled in the new offsets. Then re-enable your loadout from a clean slate, and flip mods back on one layer at a time if you want to be extra careful.

A quick pre-flight checklist before you dive into a session:
- Game directory confirmed and locked in.
- Conflict view showing no surprise overlaps you didn't plan for.
- Squad presets and career profiles ordered where you expect them.
- Cache rebuilt if a Title Update landed since your last run.

Treat the workflow like a pit stop — quick, methodical, and you're back on the pitch before the whistle.

## Compatibility

This build is tuned for the current Title Update cycle — the manager reads the game build it finds and rebuilds the SDK cache to match. If you jump between FC 27 and FC 26 installs, expect a short recalibration pass on the first launch as the cache re-indexes against the newer package header.

Community packages that target earlier SDK revisions will still load, though you may need to reshuffle them lower in the conflict priority list while the manager reconciles chunk offsets. Anything genuinely out of date gets flagged rather than silently applied, so you'll always see what's being asked of your cache before the rebuild runs.

Playtest harnesses and tuning descriptors authored against our own internal records import cleanly and are treated as open additions — nothing is locked behind a gate or requires an account to activate. If a package refuses to land, the first suspect is always a stale cache offset, not a permissions wall. Rescan, retry, and it usually sorts itself.

Roster presets and squad profiles carry across the FC 27 / FC 26 boundary with a single caveat: database overrides written for one title's career layer shouldn't be forced onto the other. The manager isolates those two cache branches for exactly this reason, keeping each install's defaults intact while letting you reach the shared enhancement layers from either side.

One last note for the tinkerers — advanced cache descriptors you've authored yourself are welcome additions to the priority list. The rebuild pipeline treats community-crafted overrides as peer-level inputs and opens them up for full inspection, so nothing operates behind a curtain.

## Credits

None of this happens in a vacuum. FC 27 Mod Manager stands on the shoulders of the Frostbite modding scene — the folks who reverse-engineered `.fifamod` packaging long before it was convenient, who mapped EBX cache layouts after every Title Update, and who kept sharing notes when the offsets moved. You know who you are, and your fingerprints are all over this tool.

Special thanks to the early testers who ran priority lists through FC 26 back-compat before was stable, who reported conflict-order edge cases with squads and kit packs, and who stress-tested cache rebuilds on patch day instead of waiting for someone else to. Your messy load orders made the conflict resolver smarter.

Credit to the FIFA Editing Toolsuite lineage for the groundwork, and to every modder publishing `.fifamod` archives that give this manager something worth managing — the kit artists, the face sculptors, the roster tinkerers, the turf perfectionists. This manager is a shelf; you're the collection.

And to the players who just want their game to look right after a squad update: this one's for you. May your priority lists stay clean and your caches rebuild on the first try.

## License

FC 27 Mod Manager ships as an open workshop for the community — every hex edit it writes into your `Data` folder stays yours to inspect, tweak, and share. Fork it, re-skin it, or bolt on your own conflict resolver; the source is laid out for tinkerers, not gatekeepers.

Mods you build with it remain your own work. You keep full rights to your `.fifamod` archives, squad presets, and turf packs — the manager only orchestrates them. Redistribute your creations under whatever terms you like; a nod back to the manager is appreciated but never demanded.

Contributions land under the same open-workshop spirit as the project itself, so whatever you submit can flow back into future builds without friction. Credit fellow modders whose layer edits or priority tricks inspired your patch — the pitch is a team sport.

The manager is provided as-is, a toolbox for grown-up modders. Back up your configs, keep load-order manifests handy, and treat Title Update resets as part of the ritual — the maintainers tune the engine, but the roster on the pitch is yours to coach.