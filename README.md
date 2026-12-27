<div align="center">

<img src="images/forevercore-banner.png" alt="ForeverCore - Progress Together" width="860">

# Progress Together

**Quest and level as one group, led by the group leader.**

![Status](https://img.shields.io/badge/status-beta-E9B95C)
![For](https://img.shields.io/badge/for-ForeverCore-0078D6)
![License](https://img.shields.io/badge/license-GPL--2.0-8E6CC8)

</div>

Made for friends who play as a fixed group, and for players who level with their own alts or bots.

An optional module for [ForeverCore](https://github.com/Karrz1/ForeverCore), a server for WoW Forever.

## What it does

| | | |
|---|---|---|
| 📜 | **Shared quests** | A quest the leader accepts goes to every member who may take it |
| ⏩ | **Catching up** | With `CompletePreviousQuests = 1`, members that miss earlier quests of a line get them marked as done, without rewards, and go on with the leader. Class, race, level, profession and reputation still count |
| 🎯 | **Shared progress** | Kills, quest items, used objects and talks of one member count for all, at any distance |
| ✅ | **Shared completion** | When the leader's quest is complete, everyone can turn it in and gets their own reward |
| 🤝 | **Level cap** | Nobody out-levels the leader. When the leader levels up, the members follow |
| 💬 | **Talking bots** | Bots say in chat what they did for a shared quest and how many are left |

## What it needs

- Nothing else. No core hooks, no database changes and no add-on

## Install

1. In your ForeverCore source folder, get the module:

   ```
   git clone https://github.com/OxideGer/ForeverCore-ProgressTogether.git src/modules/ProgressTogether
   ```

2. Configure with the module and build the worldserver:

   ```
   cmake -DBUILD_PROGRESS_TOGETHER=1 ...
   ```

3. In `worldserver.conf.d`, rename `progress_together.conf.dist` to `progress_together.conf` and set:

   ```ini
   ProgressTogether.Enable = 1
   ```

Every feature has its own switch in the same file.

## State

Played on a beta server with the game client, except catching up, which is not confirmed in game yet. Unit tests cover which earlier quests are missing.

- With `CompletePreviousQuests = 1` members skip whole quest lines, attunements included, and lose the rewards of the skipped quests
- With `LevelCap = 1` a low member jumps to the leader's level when the leader levels up. On a public realm that allows boosting
- `ShareTradableItems = 1` lets players copy tradable quest items. Use it only where everybody trusts each other

## More details

- [ProgressTogether](conf/progress_together.conf.dist)

The notes in the module folders come from the ForeverCore source. Where they differ about testing, this page is newer.

## Credits and license

Made by Tempritscher (OxideGer) with the help of Claude Code.

Licensed under the [GNU General Public License, version 2](LICENSE), like TrinityCore and ForeverCore.

<sub>An unofficial fan project. Not affiliated with or endorsed by Blizzard Entertainment. World of Warcraft is a trademark of Blizzard Entertainment, Inc.</sub>
