# Player Events
Player events in ClashJ include a range of in-game activities. Register callbacks for these events to stay updated with player actions:

| Event Name                    | Description                                                                                     |
|-------------------------------|-------------------------------------------------------------------------------------------------|
| 👥 `JoinClan`                 | Event fires when a player joins a clan.                                                         |
| 👋 `LeftClan`                 | Event fires when a player leaves a clan.                                                        |
| 🏆 `League`                   | Event fires when a player's league changes.                                                     |
| 🔨 `BuilderBaseLeague`        | Event fires when a player's Builder Base league changes.                                        |
| 👪 `ClanMemberRole`           | Event fires when a player's role within a clan changes.                                         |
| ⚔️ `WarPreference`            | Event fires when a player's war preference changes.                                             |
| 🎯 `AttackWins`               | Event fires when a player's number of attacks wins changes.                                     |
| 🛡️ `DefenseWins`             | Event fires when a player's number of defense wins changes.                                     |
| 🏆 `VersusTrophies`           | Event fires when a player's number of versus trophies changes.                                  |
| 🥇 `BestVersusTrophies`       | Event fires when a player's best versus trophies change.                                        |
| 🏠 `TownHallLevel`            | Event fires when a player's Town Hall level changes.                                            |
| 🔫 `TownHallWeaponLevel`      | Event fires when a player's Town Hall weapon level changes.                                     |
| ⚔️ `VersusBattleWins`         | Event fires when a player's number of Versus Battle wins changes.                               |
| 🏅 `LegendStatistics`         | Event fires when a player's Legend statistics change.                                           |
| 🛡️ `Troops`                  | Event fires when new troops become available or existing spells level up in a player's profile. |
| 🦸 `Heroes`                   | Event fires when new heroes become available or existing heroes level up in a player's profile. |
| ✨ `Spells`                    | Event fires when new spells become available or existing spells level up in a player's profile. |
| 🏷️ `Labels`                  | Event fires when player labels change in a player's profile.                                    |
| 📛 `Name`                     | Event fires when the player's name changes.                                                     |
| 📈 `ExpLevel`                 | Event fires when the player's experience level changes.                                         |
| 🏆 `Trophies`                 | Event fires when the player's trophy count changes.                                             |
| 🥇 `BestTrophies`             | Event fires when a player's best trophy count changes.                                          |
| 🎁 `Donations`                | Event fires when a player donates troops.                                                       |
| 📩 `DonationsReceive`         | Event fires when a player receives troops.                                                      |
| 🏠 `BuilderHallLevel`         | Event fires when a player's Builder Hall level changes.                                         |
| 🏆 `BuilderBaseTrophies`      | Event fires when a player's Builder Base trophies change.                                       |
| 🥇 `BestBuilderBaseTrophies`  | Event fires when a player's best Builder Base trophies change.                                  |
| ⚔️ `WarStarts`                | Event fires when a player's war stars change.                                                   |
| ⭐ `Achievements`              | Event fires when a player achieves a new achievement.                                           |
| 🏦 `ClanCapitalContributions` | Event fires when a player's clan capital contributions change.                                  |
| 🏡 `PlayerHouse`              | Event fires when a player's player house changes.                                               |