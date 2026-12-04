# Zygor Guides Viewer Remaster for Conquest of Azeroth

[Zygor Guides Viewer Remaster](https://github.com/ErebusAres/ZygorGuidesRemaster-3.3.5a_WOTLK) (3.0.253, WotLK 3.3.5a) with changes that make it work on the **Conquest of Azeroth** (Ascension-based) client, plus a **CoA Talent Advisor** for the 21 CoA classes.

This is an unofficial compatibility fork. All credit for the viewer goes to the remaster project and the original Zygor authors.

What changed in each release: [CHANGELOG.md](CHANGELOG.md).

## Install

1. Close the game.
2. Download `ZygorGuidesViewerRM_COA_<version>.zip` from the Releases page (or this repository: Code → Download ZIP).
3. Copy the `ZygorGuidesViewerRM` folder into `<your client>\Interface\AddOns\`, replacing any existing copy.

If you use TomTom, use its CoA version as well (the `coa-tomtom` repository).

## What's changed for CoA

| Problem on CoA | Fix |
|---|---|
| ~50 extra maps (starting areas, caves, CoA zones) had no size data in Astrolabe, so the arrow had nothing to aim with | Map sizes taken from the client's own `WorldMapArea.dbc`; case-insensitive map names (`Libs/Astrolabe/AstrolabeCoAData.lua`) |
| The client's built-in `Astrolabe-0.4` numbers zones by area ID | Zygor's own Astrolabe copy also accepts an area ID |
| Starting areas and caves report as their own zone ("Northshire Valley" instead of "Elwynn Forest"), so "go to" steps never completed | They're folded into the parent zone (`CoAZones.lua`) |
| The route planner got CoA's native `C_Map` IDs | Positions come from Zygor's own map data (`LibRover-1.0.lua`, `MapCoords.lua`) |
| The Gear Advisor rejected all armor for CoA classes | CoA class specs (`Data-WOTLK/CoA-ClassSpecs.lua`); armor/weapon usability from the character's skills |
| The Gear Advisor didn't know which CoA spec you play, so it scored gear for the first spec built on your primary stat | It reads your active spec from the game (else your learned talents, else the last spec it saw) and follows spec switches; weights come from the spec's role and primary stats. `/zcoaspec` shows what it detected (`Data-WOTLK/CoA-ClassSpecs.lua`, `Item-ItemScore.lua`) |
| Weapon DPS weights were erased for every class (upstream bug) | Fixed in `Item-ItemScore.lua` |
| "AddOn 'ZygorGuidesViewerRM' prevented the call of the secure function 'ZygorItemPopup:Hide()'" (upstream bug): the gear upgrade popup holds a secure Equip button, so it can't be hidden in combat, but Zygor hid it when combat started, when bags changed mid-fight, and on Equip/Decline clicks | In combat the popup now stays up and closes when combat ends (`Item-Upgrades.lua`, `Item-ItemScore.lua`) |
| "N equippable item IDs not present in database. Please let the dev know." for CoA's own gear: Zygor's item database is a stock 3.3.5 export | Not shown on the CoA/Ascension client. The Gear Advisor already scores items with their live in-game stats (`Item-ItemScore.lua`) |
| 49 "Error loading" lines at startup | Empty placeholder entries dropped from the guide and build `Autoload.xml` files |
| CoA classes (and Wildcard) skipped shared starter quests such as Marshal McBride's "Investigate Echo Ridge": the guides only had them inside steps for the stock classes | The shared quests are added for every other class, and CoA's class letters (127 at the 8 starting-area quest givers) get their own steps, with the turn-in at your class trainer. A letter the giver doesn't offer your character hides its steps. The guide files stay untouched: the steps are added when the guides load (`CoAGuides.lua`, `Guides/CoAStarterSteps.lua`) |
| With "Reveal map" on, custom maps such as Pale Reach lost every explored area | Maps Zygor has no data for keep the game's own explored areas (`Foglight.lua`) |
| "Reveal map" couldn't reveal CoA's new maps and areas | Pale Reach, Dawnrise Island, and CoA's new areas in Arathi Highlands and the Wetlands are revealed too; Zul'Drak's Altar of Mam'toth has its new size. Taken from the client's own map tables (`FoglightCoAData.lua`) |
| No way to tell which CoA release of this fork is installed | Zygor's options, About page, now show a "CoA Version" line under Version and Revision (`Options.lua`) |
| The CoA launcher updates an addon when its version changes, but this fork kept upstream's `3.0.253` | The addon's version is now the CoA release (`coa1.3.1`) and changes with every release (`ZygorGuidesViewerRM.toc`) |
| The Gear Advisor kept equipped heirlooms (it doesn't suggest a regular item over them), but there was no switch for it | "Keep Heirlooms Equipped" under Gear Advisor → Prompting, on by default (`Options.lua`) |
| Auto-repair spent gold at every vendor, and low-level characters are often short on it | Below level 30 (adjustable), auto-repair shows the cost and your gold and asks first. Gear Advisor → Vendor & Convenience (`ZygorGuidesViewer.lua`, `Options.lua`) |
| Lag reports were hard to track down: there was no way to see what Zygor spends its time on | Zygor Profiler, modelled on Questie's: `/zperf` or Options → About → Open Profiler. While open, it lists Zygor's slowest functions and window scripts, with FPS, Zygor's time per frame and the game's slowest frame; Copy gives text for Discord. Nothing is timed until it opens, and closing it puts everything back (`CoAProfiler.lua`) |

## Gold and auction tools

Zygor's Gold tools (auction house window, Gold Guide) work on CoA. They are off until you turn them on: type `/zgold`, then `/reload`.

- **Quick Scan** reads the whole Auction House in one request. The game allows it once every 15 minutes; the button's tooltip says when it's available again.
- **Full Scan** reads the whole Auction House page by page. It's slower, but has no 15 minute wait.
- A scan replaces that day's prices, so scanning twice in one day doesn't double the counts.
- Before a scan, Zygor warns you if **Auctioneer** (or another addon that also handles every auction search) is running: scanning with both can freeze the game long enough to disconnect you. You can scan anyway or cancel.
- The Sell list leaves out items the Auction House won't take (soulbound, account bound, quest and conjured items), and updates as soon as your bags change.
- The Crafting tab shows the recipes your character knows.
- Trend data is kept per realm and faction, because each faction has its own Auction House. "Trend data is out of date" means that faction's Auction House hasn't been scanned for 4 days or more.

## CoA Talent Advisor

`ZygorTalentAdvisorCOA` adds leveling builds for all 21 CoA classes (70 specs):

- A panel beside the CoA talent window, with points/order numbers drawn on the talent trees.
- **Preview** another spec's tree without switching.
- **Load build** puts the build into the talent window as unsaved changes, trimmed to what your level and points allow. Nothing is learned until you click Apply. If the game refuses a talent, Load skips it, keeps going, tries it once more at the end, and names any it had to leave out.
- The builds follow the game's current talent trees: each talent sits on its current spot, in an order where every talent's prerequisites and row requirements come first. A build never takes two talents from one choice slot (a node with arrows), because the game accepts only one of them. Where a build's talent is no longer in the game, the talent now on that spot is shown with a note.
- A top row shows **Build complete** once every pick is learned, and any points the build doesn't use.
- Its own "CoA Talent Advisor" tab in Zygor's options (panel opacity, open with the talent window, tree numbers, preview).
- `/ztacoa` for commands.

It only appears on Conquest of Azeroth characters.

## Credits

- **Zygor Guides Viewer Remaster:** [ErebusAres/ZygorGuidesRemaster-3.3.5a_WOTLK](https://github.com/ErebusAres/ZygorGuidesRemaster-3.3.5a_WOTLK), based on the classic Zygor Guides Viewer.
- **Talent builds:** [Ascension Sidekick](https://ascensionsidekick.com). We tried to reach the Sidekick team to ask for permission but couldn't find a working contact. If you're from Sidekick and want the build data removed or credited differently, please open an issue.
- **CoA class spec data:** from Kui_Nameplates' CoA class database.
- **Helix:** the Gear Advisor's spec detection, the talent window hook after the client update, explored areas on custom maps, the Pale Reach map reveal request, and the Venomancer Vizier report and build.
- **PaperJim:** reported the starter quests CoA classes were missing.
- **candy88aa:** reported the talent points a loaded build left over, and asked for the heirloom switch and a low-level repair warning.

## License

The viewer is distributed under the GPL designation of the upstream project; see [LICENSE](LICENSE) (the remaster's licensing notice, kept unchanged). Bundled libraries, guides, data and artwork keep their own licenses and copyrights.
