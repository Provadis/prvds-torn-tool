<div align="center">

# 🎃 Torn War Watchlist

**Keep an eye on your ranked war targets: who is online, who is in hospital, how strong they are and how much time the chain has left – all in one small panel right inside Torn. On the PC and on your iPhone.**

[![Version](https://img.shields.io/badge/version-2.48.0-ff7518?style=for-the-badge)](https://raw.githubusercontent.com/Provadis/prvds-torn-tool/main/torn-war-watchlist.user.js)
[![Tampermonkey](https://img.shields.io/badge/Tampermonkey-Userscript-00485B?style=for-the-badge&logo=tampermonkey&logoColor=white)](https://www.tampermonkey.net/)
[![Language](https://img.shields.io/badge/UI-EN%20%7C%20DE-1b1b1f?style=for-the-badge)](#-features)
[![License](https://img.shields.io/badge/license-MIT-2ea44f?style=for-the-badge)](LICENSE)
[![Built with AI](https://img.shields.io/badge/built%20with-AI-8A2BE2?style=for-the-badge)](#%EF%B8%8F-disclaimer)

<a href="https://raw.githubusercontent.com/Provadis/prvds-torn-tool/main/torn-war-watchlist.user.js"><img src="https://img.shields.io/badge/%E2%AC%87%EF%B8%8F%20Install%20now-Tampermonkey-ff7518?style=for-the-badge&labelColor=2a1a0e" height="38" alt="Install now"></a>

<br><br>

<img src="docs/images/demo.gif" width="320" alt="Animated demo: watchlist, chain alarm, tile view, honors, settings and Nyan Cat">

</div>

> [!NOTE]
> A fun project, **built entirely with AI**. Use at your own risk – see the [disclaimer](#%EF%B8%8F-disclaimer) at the bottom.

---

## 📑 Contents

[Features](#-features) · [Screenshots](#-screenshots) · [Installation & updates](#-installation--updates) · [Setup](#-setup) · [Feature details](#-feature-details) · [API usage](#-api-usage) · [Legend](#-legend) · [API Terms of Service](#-api-terms-of-service) · [Privacy](#-privacy) · [FAQ](#-faq--troubleshooting) · [Changelog](#-changelog) · [Deutsch](#-kurzfassung-auf-deutsch) · [Disclaimer](#%EF%B8%8F-disclaimer)

---

## ✨ Features

<table>
<tr>
<td width="33%" valign="top">

**👥 Players & factions**<br>
Watch single players or whole factions – a faction costs just **one API call**, however big it is.

</td>
<td width="33%" valign="top">

**🟢🟠🔴 Last action colors**<br>
Green = away > 15 min, orange = 10–15 min, red = active right now.

</td>
<td width="33%" valign="top">

**🏥 Status & countdowns**<br>
Hospital and jail time left, traveling, abroad – attackable players on top.

</td>
</tr>
<tr>
<td valign="top">

**📊 FF Scouter**<br>
Fair fight score next to every player, colored from blue (easy) to red (hard). On the PC optionally also on Torn's pages: FF + battle stats on profiles and an arrow on every honor bar.

</td>
<td valign="top">

**⛓ Chain timer & alarm**<br>
Big timer, red alarm below 1:30 and an optional 💣 bomb sound.

</td>
<td valign="top">

**🎖 Honor & 🏅 medal tracker**<br>
Own pages in the menu: missing honors by difficulty with how-to guides, missing medals by type, both with progress bars. Plus 💪 training: your battle stats and gains over time.

</td>
</tr>
<tr>
<td valign="top">

**📱 Made for iPhone**<br>
P button in Torn's header, chain and FF badge, panel opens right below the header.

</td>
<td valign="top">

**🧱 List or tiles**<br>
Big 2-column tiles: tap = profile, long press = attack, copy, remove.

</td>
<td valign="top">

**⚔ Ranked war buttons**<br>
**+** (add to watchlist) and **📋 copy** right on the enemy list of a ranked war.

</td>
</tr>
<tr>
<td valign="top">

**🧭 Start menu & settings as tiles**<br>
Big tiles for watchlist, honors, medals, training, target finder and settings; English and German, ✨ custom API key in one click.

</td>
<td valign="top">

**💾 Export & backup**<br>
Move list and settings between devices; automatic browser backup.

</td>
<td valign="top">

**🔍 Target finder**<br>
One tap on the menu tile opens a matching target – from FFScouter or your watchlist, filtered by fair fight, level, inactive and factionless.

</td>
</tr>
</table>

---

## 📸 Screenshots

<table>
<tr>
<td align="center"><img src="docs/images/main.png" width="250" alt="Watchlist with factions, colors, status and FF scores"><br><sub>Watchlist</sub></td>
<td align="center"><img src="docs/images/tiles.png" width="250" alt="Tile view"><br><sub>Tile view</sub></td>
<td align="center"><img src="docs/images/chain-alert.png" width="250" alt="Chain alarm below 1:30"><br><sub>Chain alarm below 1:30</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/images/honors.png" width="250" alt="Honor tracker"><br><sub>Honor tracker</sub></td>
<td align="center"><img src="docs/images/settings.png" width="250" alt="Settings page"><br><sub>Settings</sub></td>
<td align="center"><img src="docs/images/german.png" width="250" alt="German UI"><br><sub>Deutsch</sub></td>
</tr>
</table>

### 📱 On the iPhone

<table>
<tr>
<td align="center"><img src="docs/images/ios-closed.png" width="230" alt="iPhone: P button and red chain badge in Torn's header"><br><sub>Closed: P + chain badge</sub></td>
<td align="center"><img src="docs/images/ios-open.png" width="230" alt="iPhone: watchlist open below the header, tile view"><br><sub>Open below the header</sub></td>
<td align="center"><img src="docs/images/ios-profile.png" width="230" alt="iPhone: FF score badge on a profile"><br><sub>FF badge on a profile</sub></td>
</tr>
</table>

---

## 📥 Installation & updates

1. Install **[Tampermonkey](https://www.tampermonkey.net/)** in your browser (Chrome, Edge, Firefox, Opera …).
2. **[Open this link](https://raw.githubusercontent.com/Provadis/prvds-torn-tool/main/torn-war-watchlist.user.js)** → Tampermonkey shows its install page → **Install**.
3. Reload [torn.com](https://www.torn.com) – the 🎃 panel appears on the right.

### 📱 iPhone / iPad
Works with [Tampermonkey for Safari](https://apps.apple.com/app/tampermonkey/id6738342400) (iOS 15+):
1. Install Tampermonkey from the App Store.
2. *Settings → Safari → Extensions → Tampermonkey*: turn it on and allow it for torn.com (or all websites).
3. Open the [install link](https://raw.githubusercontent.com/Provadis/prvds-torn-tool/main/torn-war-watchlist.user.js) in **Safari** and install.
4. Move your list and keys over with ⬇ Export on the PC and ⬆ Import on the phone.

**What's different on the iPhone:**
- An orange **P** sits right after Torn's ☰ menu. Tap it to open the watchlist right below the header, in full screen height. Tap again to close it. Every new page starts with it closed.
- While a chain runs, a **timer badge** sits next to the P (e.g. **⛓ 03:45**) and blinks red below 1:30. Torn's mobile chain bar has no timer, so it comes from the Torn API, every 6 s and only while a chain runs.
- On a **profile page** the badge shows that player's **FF score** in its color and FF Scouter's **battle stats estimate** (`BS 1.2b`), taking turns every 2 s. During a chain the timer joins the rotation.
- **Tile view** (⚙ → View): tap a tile = profile, long press = attack, profile, copy, remove.
- **Action menu in the list view too:** long press a row (or right click it next to the name on the PC) for attack, profile, copy, note, Halloween and remove.
- Bigger touch targets everywhere; the war list buttons are always visible. If the header layout isn't recognized, a floating **P** square takes over.

### Updates
- **Automatic:** Tampermonkey checks for new versions on its own, once a day by default. You can change the interval under *Tampermonkey → Settings → Script update check interval*.
- **Right away:** ⚙ → **🔄 Check for updates** shows whether a newer version is on GitHub. To install it, use *Check for userscript updates* in the Tampermonkey menu (on a PC the „Install“ link next to the result works too).
- **Your data survives updates:** list, keys and settings stay.

---

## 🔧 Setup

| What | Where | Note |
|---|---|---|
| **Torn API key** | ⚙ → ✨ Create custom key, then 🔑 Torn API key | **✨ Create custom key** opens Torn's API key page with a pre-filled key that has exactly the access this script needs. You click *Create* there and paste the key into 🔑 Torn API key. A *Public* key also works for the watchlist; **Today's hits** and the **Honors**, **Medals** and **Training** pages need more (*Limited* or the custom key). |
| **FF Scouter** | ⚙ → 📊 FF Scouter tile → 🔑 FF key | A Torn API key registered at [ffscouter.com](https://ffscouter.com). Leave empty to use the watchlist key. |
| **Update interval** | ⚙ → Update interval | 15 s – 5 min, default 1 min. |
| **Language** | ⚙ → Language | English / Deutsch |

---

## 📚 Feature details

The overview is [above](#-features); here is how each part works.

<details>
<summary><b>👥 Watchlist for players and whole factions</b></summary>

- **Single players:** add them by ID or right on their profile („+ Add player“).
- **Whole factions:** same thing, on the faction page or on a member's profile („+ Add faction“).
- **Cheap on calls:** a faction costs **one single API call** (`/v2/faction/{id}/members`), no matter how many members it has.
- **Hiding:** hide single faction members with ✕, bring them all back with ↺.
- **Groups:** players are grouped by faction, and each group can be collapsed. The colored counters in the group header show who has been away how long, even when the group is collapsed.
- **📝 Notes:** give any watched player a short note (📝 in their row, „📝 Add a note“ on their profile, or 📝 Note in the tile menu). It shows below the name; leave it empty to delete it. Notes stay when you remove a player, so re-adding brings them back, and they are part of export/import.
- **🎃 Halloween watchlist:** a second list on the same page – switch between *Watchlist* and *🎃 Halloween* above the ID field. Add players with „🎃 + Add player + Halloween watchlist“ on their profile, the **+ 🎃** button next to the ID field, or 🎃 + Halloween in the tile menu. Halloween players are on the normal watchlist too (marked 🎃), so they cost no extra calls; ✕ in the Halloween view only takes them off the Halloween list.

</details>

<details>
<summary><b>⚔ Buttons in the ranked war list</b></summary>

On the ranked war page, hovering an enemy's row pops up two small buttons over the right end of their name. On iPhone/iPad the two buttons sit in **Torn's mini profile** instead (it opens when you long press a player's name), next to Torn's own buttons, on the war page and everywhere else.
- **+** puts the player on your watchlist. Once they are on it, it turns into a green **✓** – click it again to remove them.
- **📋 Copy** puts `Name [ID]` into the clipboard as a link to their profile, plus a plain-text version (`Name [ID] – profile link`) for chats that only take text.

Both read name and ID straight from the row – no API calls. They also survive Torn redrawing the list and work alongside other scripts' columns (e.g. FF Scouter).

</details>

<details>
<summary><b>🟢🟠🔴 Colors by last action</b></summary>

| Color | Meaning |
|---|---|
| 🟩 Green | inactive for more than 15 min – probably offline |
| 🟧 Orange | inactive for 10–15 min |
| 🟥 Red | less than 10 min – active right now |

</details>

<details>
<summary><b>🏥 Hospital countdown & status</b></summary>

Instead of „offline for …“ every row shows the **status**:
- **Okay** = can be attacked
- **🏥 12m 30s** = hospital time left
- **⛓** = jail time left
- **✈** = traveling or abroad

The list is sorted so that attackable players come first (longest inactive on top). Players in hospital follow, whoever gets out next first.

</details>

<details>
<summary><b>📊 FF Scouter</b></summary>

Shows every player's **fair fight score** from [ffscouter.com](https://ffscouter.com):
- **Color:** blue = easy, green/yellow = moderate, red = difficult.
- **Tooltip:** estimated stats and how old the estimate is.
- **Requests:** up to 100 players per call, cached for 30 minutes.
- **🔄 Reload FF** (⚙ → FF Scouter) clears that cache and fetches all scores right away – handy after the gym, since FF depends on your own stats too.

**On Torn's pages (PC and iPhone/iPad, all off by default):** three switches below FF Scouter in ⚙ → Features.
- **👤 Profile line:** below the name on a profile: `Fair Fight 3.42 · moderate` in its color and FF Scouter's **battle stats estimate** (`~ 1.24b`), plus the age if the estimate is older than 14 days. One request for that player, then cached.
- **🏷 Arrow on honor bars:** a small colored arrow on top of every honor bar (chain, faction, war, lists, …). On the bounty list (no honor bars there) the name fields of the target and of the lister ("Listed by") get the same arrow. Left = easy, right = hard: FF 1–2 in the left third, 2–4 in the middle, 4–8 in the right third. The players of a page are loaded in **one** request (up to 100), at most every 10 s, and cached for 30 minutes.
- **📋 Est column:** an *Est* column after the level in faction member lists and both ranked war lists with FF Scouter's battle stats estimate (`1.15b`), colored by fair fight. Loaded together with the arrows (one request per page, max 100 players). Click *Est* to sort (strongest first, again = weakest first); a click on another column hands sorting back to Torn.
- **iPhone/iPad:** the same three features. Tap an arrow to see fair fight, battle stats and age for a moment (instead of a tooltip). On the bounty list the names get a small colored `FF 3.4` badge instead of an arrow. In faction member lists *Est* takes the place of *Days* (no room for both). In the ranked war, ➕ / copy are in Torn's mini profile (long press the name), so nothing covers the name and the arrow.
- If the FF Scouter V2 script is installed too, the tool leaves the bars and profiles it already marks alone, so nothing shows twice.

> The profile line and honor bar arrows are inspired by [FF Scouter V2](https://greasyfork.org/scripts/535292) by xentac, MAVRI, rDacted, Weav3r and Glasnost (GPLv3). Independent implementation, no code copied.

</details>

<details>
<summary><b>⛓ Chain timer with alarm</b></summary>

- The script reads the chain straight from the page (sidebar or attack page) and shows it big. This costs no API calls.
- **Below 1:30** the box blinks red and the whole panel glows.
- Optional **💣 bomb sound**: beeps from 1:30, faster and faster from 0:30, and explodes with a flash at 0. A landed hit defuses the bomb.

</details>

<details>
<summary><b>🎯 Today's hits</b></summary>

Counts your **successful attacks since 00:00 TCT**. This needs a key with Limited access.

</details>

<details>
<summary><b>🪟 Movable & resizable</b></summary>

- **Move:** drag the header. Double-click docks the panel back to the edge.
- **Resize** from any of the four corners (bigger handles on touch screens). A saved size that doesn't fit the screen – e.g. imported from a PC onto a phone – is shrunk to fit automatically.
- **Collapse** with –.

Everything is saved and shared across all Torn tabs.

</details>

<details>
<summary><b>⚙ Settings & language</b></summary>

The panel has a **start menu** with big tiles: 🎃 Watchlist, 🎖 Honors, 🏅 Medals, 💪 Training, 🛡 My Faction, 🔍 Target Finder, 📈 API Logging, 📄 Copy HTML and ⚙ Settings. Under ⚙ → **Menu tiles** you can switch off Watchlist, Honors, Medals, Training, My Faction and Target Finder: the tile disappears and makes no more requests (with the watchlist off, also no ➕ buttons on the war page), but the stored data stays and is back right away when you switch it on again. API Logging, Copy HTML and Settings always stay at the end. **📄 Copy HTML** puts the current page's HTML into the clipboard (without scripts, styles and the panel), so you can share it when asking for a new feature. Each tile shows its key number, e.g. players and how many are okay, or honors earned. **‹ Menu** in the header leads back from every page. Chain timer and today's hits stay on top of every page. Under *Start page* you choose whether the panel opens on the **last opened page** (default) or on the **menu**. The tiles keep their size: a wider panel fits more per row.

**UI scale** (settings): a slider from 80 % to 150 % makes text, buttons and tiles bigger or smaller together. 100 % is the original size, **Default** (or a double-click on the slider) goes back to it. It's for the PC only: on iPhone/iPad the size is fixed and the menu always shows 3 tiles per row. A size you dragged the panel to stays as it is; only tiles and text scale.

All options live on their own settings page behind the **⚙ Settings** tile, laid out as a grid: on/off options are tiles you click or tap (orange = on, grey = off), keys and data are dashed tiles, and language, view and update interval are switch bars. Hover a tile on the PC for a short explanation. The UI is available in **English and German** and switches instantly, without a reload. At the bottom of the settings page there is a **legend** explaining every marker.

</details>

<details>
<summary><b>🎖 Honor tracker</b></summary>

Its own page in the start menu (PC and iPhone) shows which **honors** you're still missing and how to get them:
- **Easy wins:** missing honors grouped by difficulty – *Instant, Easy, Costs money, Grind, Complex* – with a short **how-to guide** for each.
- **Categories** (as tappable chips) and **All**, plus search and sorting (easiest, rarest, A–Z).
- **Progress bars** from your personal stats, e.g. „Attacks won 184 / 250“.
- Mark honors as **done** or **hide** them; both are part of export/import. **🔄 Sync** loads your real state from Torn and resets the ✓ marks (hidden ones stay hidden).

It uses the same Torn API key (at least *Limited* access) and makes 3 requests every 5 minutes, **only while the page is open**. Honor bar images load from torn.com itself; there are no other servers involved. The guides are in English.

</details>

<details>
<summary><b>🏅 Medal tracker</b></summary>

Its own page in the start menu (PC and iPhone) shows which **medals** you're still missing:
- **Types** as chips (combat, commitment, crime, level, misc, networth, rank) and **All**, each with earned/total, plus search and sorting (up next, rarest, A–Z).
- **Progress bars** from your personal stats and profile, e.g. „Attacks won 742 / 1,000“, level, rank, days in faction, days married, years in Torn. *Up next* puts the medals you're closest to first.
- Old Crimes 1.0 medals that can't be earned any more are left out.
- **🔄 Sync** loads your real state from Torn.

It uses the same Torn API key (at least *Limited* access) and makes up to 4 requests every 5 minutes, **only while the page is open**. Personal stats are shared with the honor tracker, so they're not loaded twice.

> Guide data, difficulty tiers and progress mapping are adapted from [Torn City – Merit Tracker](https://greasyfork.org/scripts/579300) by [Solenya [4053619]](https://www.torn.com/profiles.php?XID=4053619) (MIT License). The Honors tab shows the same credit below the list.

</details>

<details>
<summary><b>🛡 My Faction</b></summary>

Its own page in the start menu (PC and iPhone) lists the members of **your own faction**:
- **Header** with name, tag, members / capacity, respect and rank.
- **Filter chips** with counts: online, idle, offline, okay, hospital, traveling, jail. A search box finds names, positions or an ID; sort by last action, name, level, position or days in faction.
- **Each member** shows a dot for online / idle / offline, position, level, days in faction, *in OC*, the status (hospital and jail with a countdown) and the last action. A tap on the name opens the profile.
- **📋 Copy** puts the names into the clipboard: everyone the list shows right now (so filter first, e.g. *Online* or *Hospital*), or only the members you ticked (✓). Formats: one per line, comma list, or `Name [ID]` per line. *Select all* ticks everyone shown.
- **1 call** (`v2/faction?selections=basic,members`) when you open the page and the data is older than a minute, then once a minute while it's open, plus 1 per 🔄 Sync. Nothing while the page is closed; the menu tile shows the last numbers from the cache.

</details>

<details>
<summary><b>💪 Training tracker</b></summary>

Its own page in the start menu (PC and iPhone) tracks your **battle stats** over time:
- **Cards** for strength, defense, speed and dexterity: current base value, gain in the chosen range (7 d, 30 d, 90 d, all) and the current modifier (merits, drugs, …). Below them the total.
- **Graph** of all four stats, as gains since the start of the range or as absolute values.
- **Auto sync** every 30 min, 1 h (default), 3 h or 6 h, or off – while any Torn tab is open, on whatever page. Open tabs share it, so it runs once. **🔄 Sync** fetches the stats right away.
- **History** by day with the gain per stat and the total (short numbers like +1.4k). Gains are put on the Torn day (UTC) they happened, from Torn's daily recorded stats, even if the sync runs days later.

**TornStats (optional):** with a TornStats key (⚙ → 📈 TornStats key) the page shows TornStats' history of the last ~3 months instead, synced at the same interval. Modifiers aren't shown then, since TornStats doesn't have them. Remove the key to go back to the Torn API.

A snapshot is only stored when a stat changed, and snapshots older than 90 days are thinned to one per day, so the history stays small. It's part of export/import and the backup; importing merges the snapshots of both devices instead of replacing them. Your stats stay in your browser and are not sent anywhere else (also not to FF Scouter).

</details>

<details>
<summary><b>📈 API logging</b></summary>

Its own page in the start menu shows how many requests **this script** really makes:
- **Range:** 1 h, 24 h, 7 d, 30 d or 90 d.
- **Cards:** average per minute (and per hour) while the script ran, the busiest minute next to Torn's limit of 100/min, the total, and errors (how often the limit was hit).
- **Graph** of the requests per minute, hour or day, and a breakdown **by feature** (watchlist, today's hits, chain, honors, medals, training, profile lookups). FF Scouter and TornStats are listed apart, since they don't count against Torn's limit.
- **On/off** and **Reset** at the bottom. The menu tile shows the 24 h average.

It stores counters, not single requests: per minute for the last hour, per hour for 7 days and per day for 90 days. That's at most about 15 KB, it doesn't grow, and the counters are written about once a minute. They aren't part of export/import. Torn's limit is per account, so requests from TornStats, Torn PDA or other scripts don't show up here.

</details>

<details>
<summary><b>🔍 Target finder</b></summary>

A tile in the start menu (PC and iPhone): **one tap opens the attack page** (or the profile) of a player that matches your filters. You attack by hand – the script only opens the link. The ⚙ in the tile's corner jumps to its own section in the settings:
- **Source:** *FFScouter* (players from FFScouter's database) or *Watchlist* (players from your watched factions and single players).
- **Filters:** fair fight range, level range, inactive only, factionless only (FFScouter), inactive for 1/7/30 days and status Okay only (watchlist). Options the chosen source doesn't support are greyed out.
- **On tap:** attack page or profile, in the same or a new tab. A target you opened is skipped for an hour, so you don't get the same one twice.

**Requests:** *FFScouter* needs FF Scouter switched on and uses your FF Scouter key. One request loads up to 50 targets, which are cached for an hour; the next taps use that list (players known to be in hospital are skipped), so a tap makes at most one request, usually none. **Reload** in the settings empties the list. *Watchlist* makes no requests at all: it uses the status, last action, level and FF values the panel already has. The FF filter needs FF Scouter; without it, FF is ignored.

</details>

<details>
<summary><b>💾 Export, import & backup</b></summary>

- **⬇ Export / ⬆ Import:** save settings, API keys, players and factions to a file and restore them.
- **Automatic backup:** everything is also backed up in the browser's storage and restored automatically on load if the Tampermonkey storage ever ends up empty.

</details>

<details>
<summary><b>🌈 Nyan Cat</b></summary>

Runs around the panel border every now and then, rainbow included – but not while the panel is collapsed. Can be switched off. Just because.

</details>

---

## 📈 API usage

Torn allows **100 requests per minute per account**, for all keys combined. Per update the watchlist needs:

- **1 call per watched faction**, no matter how many members
- **1 call per single player** not already covered by a faction
- **1 call** for today's hits (if enabled)
- Honor tracker: **3 calls every 5 minutes**, only while its page is open
- Medal tracker: **up to 4 calls every 5 minutes**, only while its page is open; for networth medals once up to 27 more (one per past day), then at most 1 a day
- My Faction: **1 call per minute**, only while its page is open
- Training tracker: **1 call per auto sync** (default once an hour), plus 1 per 🔄 Sync; when the stats changed, 1 more (plus 1 per further day with a change) to find the day

The current rate is shown **bottom right in the panel** (e.g. „≈ 4 requests/min“) and turns orange above 60/min. The **📈 API Logging** page shows what was really sent: averages, the busiest minute and a breakdown by feature over up to 90 days.

More ways the script saves calls:
- With several Torn tabs open, **only one tab** makes requests; the others get the data via the shared storage.
- ⏸ pauses all requests.
- FF Scouter requests go to ffscouter.com and don't count against Torn's limit. The target finder (FFScouter source) makes at most 1 request per tap, usually none (cached for an hour). The honor bar arrows (PC, opt-in) load the players of a page in one request, at most every 10 s.

---

## 📖 Legend

| Marker | Meaning |
|---|---|
| 🟩 / 🟧 / 🟥 row | last action: > 15 min / 10–15 min / < 10 min |
| ⬛ gray row | no data yet |
| `Okay` | not in hospital – can be attacked |
| `🏥 12m 30s` | in hospital, time left |
| `⛓ 5m 00s` | in jail, time left |
| `✈ Traveling` / `✈ Abroad` | currently flying / is abroad |
| FF **blue → red** | easy → difficult |
| `2.10?` | FF estimate older than 14 days |
| `–` / `…` | no FF data / loading |
| ★ | faction is on the watchlist |
| 🎃 before a name | player is on the Halloween watchlist |
| 📝 | player note (dim = no note yet) |
| ⛓ blinking red | chain timer below 1:30 |
| ✕ / ↺ | remove or hide / restore |

The same legend is built into the script under **⚙ → 📖 Legend**, with a made-up example player.

<details>
<summary>Screenshot: the legend in the panel</summary>
<p align="center"><img src="docs/images/legend.png" width="300" alt="Legend in the settings"></p>
</details>

---

## 📜 API Terms of Service

How this script uses your Torn API key, following [Torn's API ToS guidelines](https://www.torn.com/api.html):

| Data Storage | Data Sharing | Purpose of Use | Key Storage & Sharing | Key Access Level |
|---|---|---|---|---|
| `Only locally` | `Nobody` | `Not eligible – only the end user has access` | `Stored locally / Not shared` | `Custom` – `user: basic, profile, attacks, battlestats, honors, medals, personalstats` · `faction: basic, members, chain` · `torn: honors, medals` |

**In plain words:** everything stays in your browser. The key, your lists, settings and cached data (player status, faction members, FF values, honors, medals, your battle stats history) are kept in the Tampermonkey storage, with a backup in torn.com's `localStorage`. Nothing is sent to a server of the script author. There is none. The key is only used to read your own game data for your own panel.

**Custom key (recommended):** ⚙ → **✨ Create custom key** opens Torn's own key form, pre-filled with exactly the selections listed above, nothing more. The script never creates a key by itself. You check the access and click *Create* on Torn's page. Where you enter a key, the panel shows a short note on how it's used.

**Other keys work too:** a *Public* key is enough for the watchlist, factions and the chain timer. *Today's hits* and the *Honors*, *Medals* and *Training* pages need *Limited* (or the custom key). The table below shows which level covers each selection.

**Requests made with your key** go to `api.torn.com` only, each tagged with `comment=watchlist`. You can see them in your [API key log](https://www.torn.com/preferences.php#tab=api) (*key → log*):

<details>
<summary>Which requests, for what, with which access</summary>

| Selection | Used for | In the custom key / without it |
|---|---|---|
| `user/{id}?selections=profile` | Name, status, last action and faction of watched players / the profile you're viewing | ✓ / Public |
| `user/?selections=basic` | Your own player ID (once per key) | ✓ / Public |
| v2 `faction/{id}/basic`, `faction/{id}/members` | Watched factions and their members | ✓ / Public |
| v2 `faction?selections=basic,members` | My Faction page: your own faction and its members, only while the page is open | ✓ / Public |
| v2 `faction/chain` | Chain timer on iPhone/iPad (every 6 s while a chain runs, otherwise only on page load) | ✓ / Public |
| v2 `user/attacks` | Today's hits | ✓ / Limited |
| v2 `torn/honors`, `user/honors`, `user/personalstats` | Honors page, only while it's open | ✓ / Limited |
| v2 `torn/medals`, `user/medals`, `user/personalstats`, `user/?selections=profile` | Medals page, only while it's open | ✓ / Limited |
| v2 `user/personalstats?stat=networth&timestamp=…` | Medals page: days at a networth amount (once per past day, cached) | ✓ / Limited |
| v2 `user/battlestats` | Training page: auto sync (default 1×/hour, can be switched off) and 🔄 Sync | ✓ / Limited |
| v2 `user/personalstats?stat=strength,defense,speed,dexterity&timestamp=…` | Training page: the day a gain happened, only when a sync finds new stats | ✓ / Limited |

</details>

**Integrations:**
- **FF Scouter: opt-in, off by default.** When you switch it on, your FF Scouter key goes to `ffscouter.com` together with the IDs of the players shown in the panel, to fetch fair-fight estimates. If you didn't set a separate FF key, that's your watchlist key. With the target finder on *FFScouter*, a tap on its tile also sends the key and your filters (FF range, level range, inactive, factionless) to `ffscouter.com/api/v1/get-targets`, at most once per tap. On the PC, the optional profile line and honor bar arrows send the key and the IDs of the player whose profile you open, or of the players whose honor bars are on the page, to the same `get-stats` endpoint. FF Scouter's own terms apply, see [ffscouter.com](https://ffscouter.com).
- **TornStats: opt-in, off by default.** When you enter a TornStats key (⚙ → 📈 TornStats key), the training page gets your battle stats from TornStats instead of Torn: at each sync it calls `www.tornstats.com/api/v2/{key}/battlestats/record` (TornStats stores your current stats) and `…/battlestats/graph` (its history of the last ~3 months). Only your TornStats key is sent, nothing else. Without a key nothing goes to TornStats. TornStats' own terms apply, see [tornstats.com](https://www.tornstats.com).
- **Update check: GitHub, no key.** Only when you press *Check for updates* does the script ask `api.github.com` / `raw.githubusercontent.com` for the newest version. No key and no game data are sent.

---

## 🔒 Privacy

- **Your API keys and lists stay local:** in the Tampermonkey storage, plus a backup in torn.com's `localStorage`. They are not in the code and are never uploaded.
- **Network:** the script only talks to `api.torn.com`, `ffscouter.com` (if FF Scouter is on), `www.tornstats.com` (if a TornStats key is set) and GitHub (only when you check for updates, without key). Details: [API Terms of Service](#-api-terms-of-service).
- ⚠️ **The export file contains your API key in plain text.** Don't share it.
- ⚠️ Other userscripts running on torn.com could read the `localStorage` backup.

---

## ❓ FAQ & troubleshooting

<details>
<summary><b>The footer says „No API key set“ or shows an API error</b></summary>

Check your key under ⚙ → 🔑 Torn API key. „Incorrect key“ means the key is wrong or was deleted.
</details>

<details>
<summary><b>Today's hits shows „needs a Limited key“</b></summary>

Torn only returns the attack list for keys with at least *Limited access*. Create a new key in Torn under *Settings → API Keys* and enter it.
</details>

<details>
<summary><b>FF Scouter: „Key not registered with FF Scouter“</b></summary>

Register the key once at [ffscouter.com](https://ffscouter.com), or enter a key that is registered there under ⚙ → FF Scouter → **Key**.
</details>

<details>
<summary><b>The bomb sound stays silent</b></summary>

Browsers only play sound after you have clicked on the page or pressed a key once since it loaded. Try it with ⚙ → ▶ Test. With several tabs open, only one beeps, preferably the visible one.
</details>

<details>
<summary><b>The chain box is missing or shows nonsense</b></summary>

The chain is read from Torn's sidebar or the attack page. Check that ⚙ → Chain timer is ticked. If Torn changes its layout, reading may break – please open an issue with a screenshot.
</details>

<details>
<summary><b>iPhone: the install link only shows code / Tampermonkey finds no update</b></summary>

- **Code instead of an install screen:** Tampermonkey can only take over pages it is allowed on. Allow it for all websites (*Settings → Safari → Extensions → Tampermonkey*), or open the link and choose *Aa / puzzle icon → Tampermonkey → Always allow on this website*. If it still shows code, briefly turn off Safari's pop-up blocker while installing.
- **No update found:** GitHub serves the normal file address from a cache for up to ~5 minutes after a release, so Tampermonkey's own check may still see the old version – try again a little later, or use ⚙ → 🔄 Check for updates, which sees new releases right away and links the install to the fresh file. If the script was created by pasting the code, install it once via the link, so Tampermonkey keeps it updated.

</details>

<details>
<summary><b>My list is gone after a reload</b></summary>

The script restores its browser backup automatically. If something is still missing: ⚙ → ⬆ Import with your latest export file.
</details>

---

## 📝 Changelog

| Version | What's new |
|---|---|
| **2.48.0** | Travel page: after Torn's *Remaining Flight Time* the script adds the **landing time** as a clock time on your device (e.g. "· lands 17:21", "(tomorrow)" after midnight), read only from the page itself – no API call |
| **2.47.0** | Touch only: Torn's home page gets a **Total Battle Stats** block right below *Battle Stats*. It lists each stat with its buff/debuff already applied (value × (1 + modifier %)) and the total, read only from the page itself – no API call |
| **2.46.0** | Honors tab shows a credit line below the list: guide data adapted from *Torn City – Merit Tracker* by Solenya [4053619] (MIT), with links to the original script and the author's profile |
| **2.45.2** | Copy now puts only plain text into the clipboard: `Name [ID] – https://www.torn.com/profiles.php?XID=…`. Apps that preferred the rich-text version still showed only `Name [ID]` |
| **2.45.1** | Copy (ranked war ➕/copy, tile menu, mini profile): the profile link is now also visible text in the rich-text version, so apps that drop links no longer paste only `Name [ID]`. The war rows also find the name when Torn shows no honor bar text |
| **2.45.0** | New **🛡 My Faction** page in the start menu: your own faction's members with online / idle / offline, status and countdowns, last action, position, level and days in faction. Filter chips, search and sorting; **📋 Copy** puts the names of everyone shown – or only the ticked ones – into the clipboard (one per line, comma list or `Name [ID]`). 1 call per minute, only while the page is open; can be switched off under ⚙ → Menu tiles. No new key access |
| **2.44.0** | iPhone/iPad: ➕ (watchlist) and copy are now two extra buttons in **Torn's mini profile**, which opens on a long press on a name. Replaces the long press menu from 2.43.0, which opened together with the mini profile |
| **2.43.0** | iPhone/iPad, ranked war: ➕ / copy moved into a **long press menu** on an enemy's row (watchlist, copy, attack, profile); the faction badge is back. Rows of a list with the *Est* column now always start on their own line, also after switching between the two factions |
| **2.42.3** | Ranked war: Torn's *Total* row stays at the bottom when sorting by *Est* (it ended up on top and pushed the first row out of line) |
| **2.42.2** | Ranked war: sorting by *Est* no longer breaks the layout (Torn's *Total* row gets an empty Est cell, rows always clear), and the Est value box sits in line with the level instead of hanging below it |
| **2.42.1** | iPhone/iPad: the sort arrow of the *Est* column is smaller and stays inside the column; no sticking tooltip on the *Est* header |
| **2.42.0** | **FF Scouter on Torn's pages now on iPhone/iPad too:** profile line, honor bar arrows (tap for details), FF badge on bounty names and the sortable *Est* column (replaces *Days* in faction lists on the phone). The three switches show up in the settings on touch. Ranked war on touch: ➕ / copy moved to the faction badge's place so they don't cover the name |
| **2.41.0** | **Collapsible settings sections:** click *Menu tiles* or *Features* in the settings to fold or unfold the section. The state is remembered (and included in export/backup). Also fixes folds staying shut-height when the same element is reopened |
| **2.40.0** | **Est column can sort:** click *Est* = strongest first, click again = weakest first, players without an estimate last. Clicking one of Torn's own columns hands sorting back to Torn. In the ranked war both sides sort together |
| **2.39.0** | **Est column (PC, opt-in):** FF Scouter's battle stats estimate as its own column after the level in faction member lists and both ranked war lists, colored by fair fight. Same batched request as the honor bar arrows; lists where FF Scouter V2 already shows its column are left alone |
| **2.38.0** | **Menu tiles can be switched off** (⚙ → Menu tiles): Watchlist, Honors, Medals, Training and Target Finder. Off = the tile disappears and makes no more requests; stored data stays and is back right away when switched on again. API Logging, Copy HTML and Settings always stay, at the end of the menu. On the PC, every switch in the settings list shows where it works (**PC** / **Mobile**) |
| **2.37.0** | **FF Scouter on Torn's pages (PC):** fair fight + battle stats estimate below the name on profiles, and a colored arrow on every honor bar (left = easy, right = hard). Both opt-in, off by default, skipped where FF Scouter V2 already shows its data. ⚙ → Features is now a list on the PC with a short description and a small example per switch (iPhone unchanged) |
| **2.36.0** | New **📈 API Logging** page in the start menu: average requests per minute, the busiest minute next to Torn's 100/min limit, errors, a graph and a breakdown by feature, for 1 h up to 90 days. Stores only counters (max. ≈ 15 KB), can be switched off and reset. No extra requests |
| **2.35.0** | The player action menu (⚔ attack, 👤 profile, 📋 copy, 📝 note, 🎃 Halloween, ✕ remove) now also opens in the **list view**: long press on a row (touch) or right click on the row next to the name (PC; right click on the name keeps the browser's menu) |
| **2.34.0** | 📄 **Copy HTML** tile in the start menu: copies the current page's HTML to the clipboard (without scripts, styles and the panel), handy when building new features. No requests |
| **2.33.0** | iPhone/iPad: on a profile the header badge now also shows FF Scouter's **battle stats estimate** (`BS 1.2b`), taking turns with the FF score and the chain timer every 2 s – from the same FF Scouter response, no extra requests |
| **2.32.0** | 📝 Notes for watched players (row, profile, tile menu) and a 🎃 **Halloween watchlist**: switch above the ID field; add a player to the watchlist, to the watchlist + Halloween watchlist, or add their faction |
| **2.31.1** | Training with TornStats: if TornStats' stats update fails, the status line now shows TornStats' message instead of hiding it |
| **2.31.0** | Training: optional **TornStats** source – with a TornStats key (⚙ → 📈 TornStats key) the page shows TornStats' battle stats history (~3 months) instead of the Torn API; without a key nothing changes |
| **2.30.1** | Attack links (target finder and the tile menu) use Torn's new attack page `page.php?sid=attack`; the old `loader.php` link only showed an error |
| **2.30.0** | 🔍 Target finder: new tile in the start menu, one tap opens a matching target (attack page or profile). Source FFScouter (`get-targets`, at most 1 request per tap, cached for 1 h) or your watchlist (no requests), with its own settings section: fair fight, level, inactive, factionless, status Okay. Watched players now also keep their level (no extra calls) |
| **2.29.0** | Training: gains land on the Torn day they happened, not on the day of the sync – from Torn's daily recorded stats (no new key access; 1 extra call per sync with new stats, plus 1 per further day with a change). The newest gain from before the update is moved once as well. The history shows totals per day only |
| **2.28.0** | iPhone/iPad: no UI scale any more; the menu and the feature tiles in the settings always show 3 tiles per row, filling the width. The scale slider stays on the PC |
| **2.27.4** | Medals: the days for networth medals now come from Torn's daily recorded networth, so days before the update count too (one-time catch-up of up to 27 calls, then at most 1 a day) |
| **2.27.3** | Medals: networth medals with a „for at least N days“ rule show the days once your networth reaches the amount (counted from the script's first check, the API has no day counter) |
| **2.27.2** | Training history: a **TOTAL** column per day and per sync; gains are shortened with k / m / b (e.g. +1.4k) |
| **2.27.1** | Medals: rank progress counts from 1 like Torn (e.g. *Competent* is 9 / 10, not 8 / 9); the *Done* and *Hide* buttons on single medals are gone |
| **2.27.0** | New **💪 Training** page in the start menu: battle stats with gains, a graph of all four stats over time, auto sync (30 min to 6 h or off), 🔄 Sync and a daily history. The ✨ custom key now also includes `battlestats` – create it once again to use the page |
| **2.26.0** | New **🏅 Medals** page in the start menu: missing medals by type with progress bars, search, sorting (up next, rarest, A–Z) and done/hide marks. The ✨ custom key now also includes `medals` – create it once again to use the page |
| **2.25.3** | iPhone/iPad: the UI scale slider can be dragged again (it jumped back to the saved value while the finger was on it) |
| **2.25.2** | Settings: version and update status sit in one box again (no gap, no wrapping apart); the shake animation works again (negative sizes were lost since the UI scale) |
| **2.25.1** | PC: header buttons keep the same size and position at every UI scale (the icons no longer jump); the % value next to the scale slider no longer flickers while dragging |
| **2.25.0** | **UI scale** slider in the settings (80–150 %, separate for PC and iPhone): text, buttons and tiles scale together. Settings tiles now keep a fixed size like the menu tiles |
| **2.24.1** | Honors page: the status line, the „show earned/hidden“ buttons and the list render right away again (they stayed empty until the first click) |

<details>
<summary>Older versions</summary>

| Version | What's new |
|---|---|
| **2.24.0** | **Start menu** with big tiles instead of the tabs: Watchlist, Honors, Settings (Medals coming soon), each with its key number. **‹ Menu** leads back; new setting *Start page* (last opened page or menu) |
| **2.23.3** | The GitHub repo is now called **prvds-torn-tool**: install, update and help links point to the new address (old links keep forwarding) |
| **2.23.2** | iPhone/iPad: the panel starts closed on every page (reload, opening a target …) – the P opens it. PC keeps remembering it |
| **2.23.1** | ToS: key access level is *Custom* with the exact selections; the tile is now called **✨ Create custom key** |
| **2.23.0** | **✨ Create custom key** in the settings opens Torn's pre-filled key form with only the needed access; key prompts and settings show how the key is used (API ToS) |
| **2.22.1** | Smoother on iPhone: panel no longer resizes while Safari's address bar slides, honor images keep their space before loading, lists don't pull the page along at their ends, far less background work |
| **2.22.0** | Soft fold/unfold animation for faction groups, honor difficulty sections and the how-to guides (off with „reduce motion“) |
| **2.21.4** | Honors: cards get a soft color glow from the left in their tier color (green when earned) |
| **2.21.3** | Honors: Sync (and ⟳) now resets your own ✓ marks to Torn's real state, so a wrongly ticked honor comes back |
| **2.21.2** | Honors: tap a difficulty header in „Easy wins“ to fold that section (remembered); orange **🔄 Sync** button right in the tab |
| **2.21.1** | Fix: the honors list no longer shows below the watchlist in a resized panel |
| **2.21.0** | New **Honors** tab: missing honors by difficulty with how-to guides, categories, search, progress bars, done/hide marks (based on the MIT-licensed Merit Tracker by Solenya) |
| **2.20.1** | iPhone: no more flash of the old floating P on page load – the fallback only shows if Torn's header really can't be found |
| **2.20.0** | iPhone: on a profile page the header badge shows that player's FF score in its color; while a chain runs it takes turns with the chain timer every 2 seconds |
| **2.19.0** | The tile grid settings page now on the PC too (with hover effects and tooltips); new settings screenshot |
| **2.18.1** | iPhone: the panel below the header ends at the bottom of the screen (no longer hidden behind Safari's address bar); no pause button in the header on touch screens (it is a tile in ⚙) |
| **2.18.0** | New view setting: list or 2-column tiles (tap = profile, long press = attack / profile / copy / remove). Refresh button with a real icon; on touch screens bigger ⚙ and refresh buttons, no dock button and no – while the header P toggles the panel |
| **2.17.0** | Touch settings as a grid: on/off tiles (orange = on), key tiles, tap bars for language and update interval; volume only shows while the bomb sound is on. Desktop keeps the classic rows |
| **2.16.5** | „Check for updates“ finds a new release right away (asks GitHub for the newest commit instead of the cached file) and links the install to exactly that file |
| **2.16.4** | Header timer badge (and its API requests) respect the chain timer setting |
| **2.16.3** | No tooltip on the header P button (it stuck on iPhone after a tap) |
| **2.16.2** | Smooth mobile chain timer: bypasses Torn's API cache and counts down to an absolute end time (no more jumping back up) |
| **2.16.1** | P button in the header reliably toggles on iPhone (reacts to the touch directly, sits above Torn's header elements) |
| **2.16.0** | Touch screens: P button and chain timer badge in Torn's header, watchlist opens inline below the header in full height, chain timer via API (every 6 s while a chain runs) |
| **2.15.0** | „P“ square for a collapsed panel on touch screens, Nyan Cat pauses while collapsed |
| **2.14.0** | Resize from all four corners (touch-friendly), panel always fits the screen, update check inside the script, iPhone instructions |
| **2.13.1** | War list buttons only appear on hover, as a small overlay |
| **2.13.0** | + and copy buttons next to every enemy in the ranked war list |
| **2.12.1** | „🔄 Reload FF“ button to refetch all FF scores right away |
| **2.12.0** | English as the default language, code comments and README in English |
| **2.11.0** | Automatic updates via GitHub, version display and „Check for updates“, anonymized legend |
| **2.10.x** | Legend in the settings, scrollbars in the panel style, requests/min in the footer |
| **2.9.0** | Separate settings page, English/German, status before the FF score |
| **2.8.0** | FF Scouter integration |
| **2.7.x** | Export/import, automatic browser backup, chain display fix |
| **2.6.0** | Bomb sound for the chain timer |
| **2.5.0** | Freely movable panel |
| **≤ 2.4** | Watchlist, factions with one call, groups, hospital countdown, today's hits, chain timer, Nyan Cat |

</details>

---

## 🇩🇪 Kurzfassung auf Deutsch

**Torn War Watchlist** ist ein Tampermonkey-Userscript für Ranked Wars in [Torn City](https://www.torn.com). Es zeigt ein kompaktes Panel mit deinen Gegnern:
- **Zeilenfarbe nach Last Action:** grün über 15 min, orange 10–15 min, rot unter 10 min.
- **Status:** Hospital-/Jail-Countdown, unterwegs, im Ausland.
- **FF-Scouter-Werte.** Am PC und auf dem iPhone optional auch auf Torn-Seiten: Fair Fight + Battle Stats unter dem Namen im Profil, ein farbiger Pfeil auf jeder Honor-Bar (links leicht, rechts schwer) und eine sortierbare Est-Spalte in Faction- und War-Listen. Alles standardmäßig aus.
- **Chain-Timer:** große Anzeige mit rotem Alarm (optional mit Bomben-Sound) unter 1:30.
- **Zähler für die heutigen Hits.**
- **Notizen und Halloween-Watchlist:** zu jedem Spieler auf der Watchlist eine kurze Notiz (📝), dazu eine eigene 🎃 Halloween-Watchlist zum Umschalten über dem ID-Feld. Auf dem Profil: Spieler auf die Watchlist, Spieler + Halloween-Watchlist oder seine Faction.
- **Startmenü mit Kacheln:** Watchlist, Honors, Medals, Training, My Faction, Target Finder, HTML kopieren (HTML der aktuellen Seite in die Zwischenablage) und Einstellungen auf einen Blick, „‹ Menü“ führt zurück. Am PC stellst du die Größe der ganzen Oberfläche in den Einstellungen ein (80–150 %), auf dem iPhone sind es immer 3 Kacheln pro Reihe. Watchlist, Honors, Medals, Training, My Faction und Target Finder lassen sich unter Einstellungen → Menü-Kacheln ausschalten (keine Abfragen mehr, Daten bleiben erhalten).
- **Honor-Tracker:** fehlende Honors nach Schwierigkeit, mit Anleitung (englisch), Kategorien und Fortschritt.
- **Medal-Tracker:** fehlende Medals nach Typ, mit Fortschritt (Level, Rang, Angriffe, Crimes, Tage in der Faction …). Wer schon einen eigenen Key hat, erstellt ihn einmal neu (✨ Eigenen Key erstellen), damit er `medals` lesen darf.
- **Target Finder:** Kachel im Startmenü, ein Tipp öffnet ein passendes Ziel (Attack-Seite oder Profil). Quelle FFScouter oder deine Watchlist, Filter für Fair Fight, Level, inaktiv und factionless in einem eigenen Abschnitt der Einstellungen.
- **API Logging:** zeigt, wie viele Abfragen das Script wirklich macht: Ø pro Minute, die Spitzen-Minute im Vergleich zu Torns Limit (100/min), Fehler, Graph und Aufteilung nach Funktion, für 1 h bis 90 Tage. Gespeichert werden nur Zähler (max. ca. 15 KB), abschaltbar und zurücksetzbar.
- **My Faction:** alle Mitglieder deiner eigenen Faction mit Online-Status, Status/Countdown, letzter Aktion, Position, Level und Tagen in der Faction. Filter, Suche, Sortierung – und **📋 Kopieren** der Namen (alle gezeigten oder nur die angehakten; pro Zeile, mit Komma oder `Name [ID]`). 1 Abfrage pro Minute, nur solange die Seite offen ist.
- **Training-Tracker:** deine Battle Stats mit Zuwachs, Graph über die Zeit, Auto-Sync (30 min bis 6 h oder aus) und Verlauf pro Tag. Dafür braucht der Key `battlestats` – einmal neu erstellen.

Ganze Factions kosten nur einen API-Call pro Update. Die Oberfläche gibt es auf **Englisch und Deutsch**: ⚙ → Sprache.

**Installation:** [Tampermonkey](https://www.tampermonkey.net/) installieren und den [Installations-Link](https://raw.githubusercontent.com/Provadis/prvds-torn-tool/main/torn-war-watchlist.user.js) öffnen. Updates kommen danach automatisch. Deine API-Keys bleiben in deinem Browser und gehen nur an `api.torn.com` und `ffscouter.com`.

---

## ⚠️ Disclaimer

> [!CAUTION]
> ### 🤖 Built entirely with AI · 🎉 Just for fun · 🛡️ Use at your own risk
>
> - **AI-generated:** this project – code, texts and images – was **created entirely with AI**. There was no professional code review and no extensive testing on Torn itself.
> - **Just for fun:** the script was made **for fun** for a Halloween ranked war. It is not an official Torn tool and has no affiliation with Torn or ffscouter.com.
> - **No liability:** you use it **at your own risk**. I accept **no liability whatsoever** – not for bugs, wrong data, missed chains or hits, locked or used-up API keys, data loss or any other consequences.
> - **Rules:** you are responsible for making sure your use complies with the [Torn rules](https://www.torn.com/rules.php) and the API terms of use.
> - **No warranty:** the software is provided as is, without any warranty (see the [MIT license](LICENSE)).
>
> ---
>
> **🇩🇪 Deutsch:** Dieses Projekt wurde **vollständig mit KI entwickelt**, ist **nur aus Spaß** entstanden und wird **auf eigene Gefahr** benutzt. Es steht in keiner Verbindung zu Torn oder ffscouter.com. Ich übernehme **keinerlei Haftung**. Ohne Gewähr.

<div align="center">

Made with 🎃 and 🤖 for the Halloween war

</div>
