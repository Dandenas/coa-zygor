# Changelog

All changes in this CoA fork of Zygor Guides Viewer Remaster. Releases before 1.3.0 are listed on the Releases page.

## 1.3.0 (2026-12-04)

Built on Helix's fixes from the CoA launcher's copy of 1.2.3. Fully restart the game after updating (not `/reload`).

### Talent Advisor

- **The panel attaches to the talent window again.** CoA's 11/26 client update renamed its `Ascension_*` addons to `Descension_*`, so the advisor never saw the talent window load. It now hooks both names. (Helix)
- **Builds follow the game's current talent trees.** The Ascension Sidekick builds were made before a CoA talent tree rework, and our old copy of the tree was older than the live one, so on reworked trees the numbers and Load put points on the wrong talents.
  - The tree now comes from the client's own data (`CharacterAdvancement.dbc`).
  - Each pick is matched to its talent's current spot by name and spell description, within the same tree.
  - Where a talent is no longer in the game, the pick stays on its spot and shows the talent there now, with a note.
- **Picks come in an order the game accepts.** Every talent comes after the talent it hangs from, and after the points its row needs (0, 8 or 23 in that tree). Free talents the game grants are taken into account.
- **Build fixes where the live tree no longer fits the build:**
  - Ranger Archery: adds Opportunist (Deadshot and Neurotoxin Arrow hang from it now) and leaves out Hunting with Precision to pay for it.
  - Templar Crusader: Templar's Might takes Holy Tempest's point (Holy Tempest now needs two other talents first, and Focused hangs from Templar's Might).
  - Sun Cleric Valkyrie: adds Solar Empowerment, which Knight of Dawn now hangs from.
  - Cultist Dreadnought: Entropic Retaliation takes Malignant Armor's point (Malignant Armor now hangs from it).
  - Sun Cleric Blessings: adds Everglow, so the last row's 23 points are reached.
  - Necromancer Rime: adds Blood and Ice, for the last row.
  - Venomancer Vizier: adds Lifemender, for the last row.
  - Barbarian Ancestry: adds Ancestral Spirit (2 ranks), for the last row.
- **Load build no longer stops at the first talent the game refuses.** It skips it and keeps going, tries each skipped talent once more at the end (the points after it may have opened its row), and the chat line names any it had to leave out. `/ztacoa debug` lists them too.
- **New top row in the panel:** "Build complete" once every pick is learned, and the points the build doesn't use ("1 talent point free"), with a tooltip. (reported by candy88aa)

### Gear Advisor

- **Detects your CoA spec.** It reads the active spec from the game; while a spec switch isn't saved yet, or the game doesn't say, it uses your learned talents, then the last spec it saw on that character. It re-checks when you switch specs or learn and unlearn talents. (Helix)
- Weights per role (tank, healer, support, melee, ranged, caster) built from the spec's primary stats, and re-weighted when you change your chosen primary stat. (Helix)
- `/zcoaspec` shows what was detected and the weights in use. `/zdps`, `/ztank` and `/zheal` override the detection until your spec changes. (Helix)

### Starter guides

- **CoA classes get the shared starter quests.** In 9 starter guides, quests every class can do (Marshal McBride's "Investigate Echo Ridge" and others, 21 in all) sat inside steps for the stock classes only, so CoA classes and Wildcard characters never got them. (reported by PaperJim)
- **CoA class letters are in the guides:** 127 letters at the 8 starting-area quest givers, each with a step to accept it and a step to hand it in at your class trainer.
- A letter the giver doesn't offer your character (checked when you talk to the giver after finishing the quest that unlocks it) hides both of its steps. If the letter shows up later, the steps come back.
- The guide files themselves are unchanged; the steps are added when the guides load (`CoAGuides.lua`, `Guides/CoAStarterSteps.lua`).

### World map

- **With "Reveal map" on, custom maps such as Pale Reach kept no explored areas.** Maps Zygor has no data for now keep the game's own explored areas. (Helix)
- **"Reveal map" covers CoA's new maps and areas**, taken from the client's own map tables: Pale Reach, Dawnrise Island, 3 new areas in Arathi Highlands, 9 in the Wetlands, and the resized Altar of Mam'toth in Zul'Drak. (requested by Helix)

### Gold and auction tools

Turn them on with `/zgold`, then `/reload`.

- **Two scan buttons:**
  - **Quick Scan** reads the whole Auction House in one request, as the game allows once every 15 minutes. Before, the one-request option was dropped and every scan went page by page. The list is read a few hundred rows per frame, so the game keeps drawing.
  - **Full Scan** reads the whole Auction House page by page and has no 15 minute wait.
  - The tooltip says when Quick Scan is available again.
- **Correct counts.** On items the game hadn't cached yet, a page scan asked for the same page again up to 5 times and stored its rows each time, so quantities came out about 4 times too high. It now waits up to 5 seconds on a page for item details and leaves out the rows that never got them (a chat line says how many).
- **A scan replaces that day's prices.** A second scan on the same day used to add its counts on top of the first.
- **Searches are paced** at 4 a second at most.
- **Warning before scanning with Auctioneer.** Addons that replace the game's auction search (Auctioneer's core, Auc-Advanced, among them) also process every search Zygor sends. On CoA, a scan with Auctioneer running froze the game for minutes and disconnected. Zygor now names the addon and asks: Scan anyway (remembered until `/reload`) or Cancel. The scan buttons' tooltips show the warning too.
- **After a scan, prices and the Gold Guide update.** This port's message system left out the message name, so the auction window and the Gold Guide never heard that a scan had finished.
- **Trends are worked out before the Gold Guide's chores,** which used the previous scan's trends before. The heavy steps after a scan are spread over several frames.
- **The Sell list leaves out items the Auction House won't take:** soulbound, account bound, quest and conjured items (the check always said "not bound" before).
- **The Sell list updates as soon as your bags change.** It waited for an event 3.3.5 doesn't have, so it refreshed only now and then (about every 15 seconds).
- **The Crafting tab shows the recipes you know.** 3.3.5 doesn't tell what skill a recipe needs, and recipes learned after login had no level until `/reload`, so the skill check hid every known recipe.
- **Status messages give 3.3.5 advice.** "Trend data is out of date" and similar messages said to use the Zygor desktop client, which doesn't exist for 3.3.5. They now say to scan at an Auctioneer.
- The Gold Guide's "?" help button is hidden: its tutorials were written for retail. To show it again: `/run ZygorGuidesViewer.db.profile.gold_show_help=true`, then `/reload`.

### Other

- Zygor's options, About page, show "CoA Version: 1.3.0".

### Known issues

- Dragging the Zygor window can lag on some setups. Not reproduced yet; being looked into for the next release.
