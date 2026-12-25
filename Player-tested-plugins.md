# Player-tested plugins

These 86 plugins were used by real client connections on Sugarcane's Canvas branch. Each result covers only the version, Minecraft version and features listed. A plugin that is not listed has not had this kind of test, which does not mean it fails.

Last updated 25 December 2026. The fixes are in the source of `canvas/26.4.1`, and some are also in `canvas/26.4`. No download has been published for them yet.

## Known problems

- **Do not use BattlePass 1.3.0 (ResistanceCore) on builds from before 24 December 2026**, up to commit `a8b462c861`. Players can claim the same reward again and again there. It is fixed in the source.
- On those same builds, `Bukkit.broadcast` reaches only the console, and the logout command of CombatLog 1.21 is refused.
- **LuckPerms with its default settings can stop the whole server** as soon as an operator joins. This affects 26.4.1 builds up to commit `fd9a46ec87` and 26.4 builds up to `40f1497066`. It is fixed in the source. On older builds, set `register-command-list-data: false` in the LuckPerms config.
- **AdvancedBan 2.3.0** does not kick online players who are banned from the console on 26.4.1 builds from `883b84110f` to `f33d564d1f`. The ban itself is saved. It is fixed in the source. On those builds, kick the player as well.
- HeadDatabase, Kingdoms, NotBounties, UltimateAutoRestart and UltraCosmetics pets need the 26.4.1 fixes made after `fd9a46ec87`.
- **PlayerAuctions 3.1.0 (MinekartaStudio)** does not start on 26.4.1, on Paper either.
- Canvas does not call `PlayerTeleportEvent` for most teleports, including `/tp`. Plugins that wait for it may react late or not at all.
- **BetterTeams and Multiverse-Core** were not tested again after the newest changes. Problems caused by those changes are not ruled out.

## Results

"Canvas support" says who adapts the plugin to regions. *Its own* means the plugin says it supports Folia or Canvas. *Sugarcane* means Sugarcane routes its work. "This exact build only" means another version, or an edited jar, does not get the support that was tested.

| Plugin | Version | Minecraft | Canvas support | What was checked, and limits |
| --- | --- | --- | --- | --- |
| AdvancedBan | 2.3.0 | 26.4, 26.4.1 | Sugarcane | This exact build only. Bans from the console and from a player in another region kicked the target at once. The refused login, the ban after a restart and rejoining after an unban worked. The other player was unaffected. See the known problem above for older builds. |
| Anti-Silverfish-Farm | 1.0 | 26.4.1 | Sugarcane | Silverfish from infested blocks were stopped in two regions, and ordinary silverfish stayed. The reload command worked. |
| AuraSkills | 2.4.2 | 26.3, 26.4, 26.4.1 | Its own | Two players opened the full /skills menu many times on every version. Needs the [`bridge.auraskills-fill` setting](https://github.com/castledking/Sugarcane/blob/canvas/26.4.1/dev/compat/README.md). NBT features untested. |
| AuthMe | 6.0.1-b2770 | 26.4.1 | Its own | Registering, logging in again, logging out and restrictions on guests worked. Local database only. GeoIP and premium logins untested. |
| Badwords | 1.0 | 26.4.1 | Sugarcane | The build by GFelberg. A blocked word never reached the other player and ordinary chat did. An added word survived a restart. |
| BattlePass | 1.3.0 | 26.4.1 | Sugarcane | The build by ResistanceCore. Two players each got a reward once, with its console command, and it stayed claimed after a restart. See the known problem above for older builds. |
| BestTools | 2.3.0 | 26.4.1 | Sugarcane | Built from the public source. Tool selection, refills and saved toggles worked. Turn its update check off, because it is refused. The published jar is untested. |
| BetonQuest | 3.4.0-DEV-59 | 26.4, 26.4.1 | Sugarcane | Two players finished a quest on opposite sides of a restart and were rewarded once. Links to other plugins untested. |
| BetterRTP | 3.4.2-1 | 26.4 | Sugarcane | Two operators used `/betterrtp:rtp` across regions. Two players can be given the same queued destination. Paid use untested. Version 3.6.13 does not work. |
| BetterTeams | 5.1.9 | 26.4.1 | Its own | This exact build only, with `useTeams: false` in its config. Invites, membership, `/team info`, saving and leaving worked. Extensions untested. Not retested on the newest changes. |
| ChatBubbles | 1.21.0.a.1 | 26.4.1 | Sugarcane | The build by TheTealViper, with the DecentHolograms 2.10.3 snapshot 4c03c4a. Nearby players saw a bubble, and a player in another region did not. Players need its permissions by default. |
| ChatColor2 | 1.14.2 | 26.4.1 | Sugarcane | RGB and named chat colors reached both players before and after a restart. SQL and the menu untested. |
| ChatControl | 5.9.6 | 26.4.1 | Sugarcane | The free 5.9.6 with ProtocolLib 5.5.0-SNAPSHOT. Formatting, duplicate refusal and the movement check worked for unsigned chat. 12.3.0 does not work. |
| Codex | 2.13.2 | 26.4, 26.4.1 | Sugarcane | This exact build only. History menus, unlocks, the shipped 50 XP reward and a restart worked. Custom commands untested. |
| CoinsEngine | 2.7.0 | 26.4.1 | Sugarcane | Payments and saved balances worked for two ordinary players, and an overdraft was refused. Tested with nightcore 2.15.1 and VaultUnlocked 2.21.0. |
| CombatLog | 1.21 | 26.4.1 | Sugarcane | The build by Nikey. Combat tags, timers, the logout command, its broadcast and the logout kill worked. A timer followed its player into another region. |
| CombatLogX | 11.7.0.0.1357 | 26.4.1 | Its own | Both players saw combat timers end. Quitting while tagged killed the player once, and quitting afterwards was safe. Expansions untested. |
| DecentHolograms | 2.10.1 | 26.4.1 | Sugarcane | This exact build only. Two players saw the text, lost it at range and could click it. NBT features unavailable. The separate 2.10.3 snapshot supports Folia itself. |
| DeluxeMenus | 1.14.1-Release | 26.4, 26.4.1 | Sugarcane | This exact build only. Two players tested denied access, navigation, live placeholders, refresh, closing and reopening. Paid actions untested. |
| DonutOrders | 1.0.3 | 26.4, 26.4.1 | Sugarcane | Browsing only. Sorting, filters and personal orders worked for two players. Purchases, deliveries and payouts untested. |
| EasyCommandBlocker | 1.20.1 | 26.4.1 | Sugarcane | Blocking `/plugins` and `/bukkit:pl`, the bypass permission and the `/ver` kick worked. Its console commands are not supported in general. |
| eco | 2026.50 | 26.3 | Its own | Saved skill and pet levels survived a restart. Does not start on 26.4. 26.4.1 untested. |
| EcoJobs | 2026.50 | 26.3 | Its own | Both players got the full Jobs menu. Joining a job and pay untested. |
| EconomyShopGUI | 7.3.2 | 26.3 | Its own | XP economy only. Two players sold items and were paid correctly. Buying and Vault untested. Does not start on 26.4. |
| EcoPets | 2026.50 | 26.3 | Its own | Both players got the pet menu, and only the owner saw the pet. Summoning untested. Does not start on 26.4. |
| EcoSkills | 2026.50 | 26.3 | Its own | Both players got the skills menu. An XP grant changed one player only and survived a restart. Does not start on 26.4. |
| Essentials | 2.22.0 | 26.4, 26.4.1 | Sugarcane | EssentialsX. Balance, home, random teleport, day and teleport cancellation worked. Other commands untested. It warns that the server version is unsupported. |
| EssentialsSpawn | 2.22.0 | 26.4 | Sugarcane | EssentialsX. Setting the spawn and arriving there from 8,192 blocks away worked. Default join settings only. |
| ExcellentCrates | 6.6.1 | 26.4.1 | Its own | Only opening the editor was tested. Crates, rewards and holograms untested. |
| ExperienceTome | 1.2.0 | 26.4.1 | Sugarcane | The recipe worked. Two players stored and withdrew XP, and got their own balances back after a restart. |
| FastAsyncWorldEdit | 2.16.4-SNAPSHOT+947c8c5 | 26.4, 26.4.1 | Sugarcane | Experimental, and this exact build only. Tested with chunk preloading off and one queue thread. Small edits in loaded chunks, light and undo worked. Large pastes and overlapping edits untested. |
| GPAccruals | 1.1 | 26.4.1 | Sugarcane | With GriefPrevention 16.18.8. Active, idle, capped, cancelled and saved claim blocks were checked for two players far apart. |
| GriefPrevention | 16.18.8 | 26.4 | Sugarcane | Claiming, listing, protection inside a claim and mining outside it worked across a restart. |
| GrimAC | 2.3.74 | 26.3 | Its own | Both players were registered with the right checks. Cheat detection untested. Does not start on 26.4. |
| HeadDatabase | 4.24.0 | 26.4.1 | Its own | The menu, a search, taking a head and a console gift worked for two players in different regions. Tested with made-up heads, so the online head list is untested. |
| HMCCosmetics | 2.9.3 | 26.3 | Sugarcane | Assembled locally with HibiscusCommons 0.9.4, so the sold jar is untested. Two hats could be worn, saved and removed. Wardrobes, reload and viewers in other regions untested. |
| InteractionVisualizer | 2026.1.6.0 | 26.4.1 | Its own | Two players saw the display above a furnace, and a distant player did not. After a teleport, displays appear once the player walks into another chunk. |
| InteractiveChat | 2026.1.4.0 | 26.4.1 | Its own | With ProtocolLib, PlaceholderAPI, VaultUnlocked and LuckPerms. A shared item and a shared inventory opened for a player in another region. |
| InventoryRollbackPlus | 1.8.6 | 26.4, 26.4.1 | Sugarcane | Backup and restore from the menu worked for an inventory, a worn helmet and an ender chest. MySQL and the other buttons untested. |
| InvSeePlusPlus | 0.31.25 | 26.4 | Sugarcane | Inventory and ender chest windows opened for the viewer only. Editing offline players untested. |
| InvSeePlusPlus_Clear | 0.31.25 | 26.4 | Its own | Clearing one item type worked and survived a restart. For ender chests, only the reply was checked. |
| InvSeePlusPlus_Give | 0.31.25 | 26.4 | Its own | Giving items worked. For ender chests, only the reply was checked. |
| ItemJoin | 6.1.9-RELEASE-b1154 | 26.3 | Its own | All default items loaded beside AuraSkills. Item animations do not work on 26.4.1. |
| Kingdoms | 1.17.28 | 26.4.1 | Its own | This exact build only. Creating two kingdoms at once, land protection and `/k home` across regions worked. Turrets, invasions and structures untested. It does not start on plain Paper 26.4.1. |
| LibsDisguises | 26.12.15 | 26.4, 26.4.1 | Its own | Build 1858, free and premium, and free build 1860. Another player saw the disguise, and clearing it worked. Self-view after long teleports untested. |
| LifeStealZ | 2.21.1 | 26.4.1 | Sugarcane | Withdrawing and using hearts, dying to a player, `/hearts` and saved data worked. Only melee kills in one region were tested. |
| LiteBans | 2.19.0 | 26.4.1 | Its own | With its H2 library already downloaded. Kicks, temporary bans, refused logins and unbans worked. Proxies, natural expiry and external databases untested. |
| LPC | 3.7.2 | 26.4.1 | Sugarcane | Unsigned chat between regions, with colored LuckPerms 5.5.96 prefixes, arrived once for each player. |
| LuckPerms | 5.5.96 | 26.4.1 | Its own | Prefixes and opposite permission values for two players survived a restart. A Vault plugin read the permission correctly. |
| MendingBeGone | 1.3.2 | 26.4.1 | Its own | Opening an inventory replaced Mending with Unbreaking III and kept the other enchantments. Villager trades untested. |
| Minepacks | 2.5.9.1-T20261001205004 | 26.3 | Its own | Items stored by clicking survived reopening and a restart. It disables itself on 26.4.1. |
| Multiverse-Core | 5.8.1 | 26.4.1 | Sugarcane | Creating a flat world, refusing it without permission, and a saved Nether spawn worked. EssentialsX handled the travel. Not retested on the newest changes. |
| NotBounties | 1.22.38 | 26.4.1 | Its own | This exact build only, with a Vault economy. Each bounty was charged once and paid out once, also after a restart. Item payments untested. **Do not use 1.22.8**, which could take payment without setting a bounty. |
| OldCombatMechanics | 2.8.1 | 26.3 | Sugarcane | Sword blocking reduced damage as configured on both starts. On 26.4 it falls back to a simpler blocking mode, and combat is untested there. |
| OpenInv | 5.3.5 | 26.3 | Its own | Moving items in an online player's inventory worked when both players were in the same region. It reports 26.4 as unsupported. |
| Oraxen | 1.222.1 | 26.4.1 | Its own | The item menu, giving a custom block, placing it and keeping it after a restart worked. Sending its resource pack is untested. |
| osNewbie | 1.9.6 | 26.4.1 | Its own | The build by Origin Studios. Protection blocked attacks and falls, players could opt out, and the remaining time survived a restart. SQLite only. |
| packetevents | 2.15.2+4c03c4a6-SNAPSHOT | 26.4.1 | Its own | The 2.15.2 snapshot recognizes 26.4.1. Version 2.15.1 reports the wrong version. |
| Parties | 3.2.9 | 26.4.1 | Sugarcane | With its libraries already downloaded. Creating, inviting, accepting, party chat and saving worked. |
| PetTeleport_Improved | 1.0.0 | 26.4.1 | Sugarcane | `/callpet` across regions and pets following between worlds worked. Sitting pets and other players' pets stayed put. Loaded pets only. |
| PlaceholderAPI | 2.12.3 | 26.4.1 | Its own | Two players in different regions resolved placeholders for themselves and each other. Cloud downloads untested. |
| Plan | 5.9 build 3945 | 26.4.1 | Its own | Sessions were saved correctly across two starts. Geolocation and update checks were off. The web page is untested. |
| PlayerKits2 | 1.25.2 | 26.4, 26.4.1 | Sugarcane | Two players claimed a kit from the menu, and the cooldown held through repeat clicks and a restart. Local storage only. |
| PlayerPoints | 3.3.5 | 26.4 | Its own | Giving points and paying a player in another region worked, and balances survived a restart. |
| PlayerWarps | 2.1 | 26.4.1 | Sugarcane | The build by Mamtak. Command, menu and search teleports arrived across regions. Another player could not rename a warp. |
| PlayTimeManager | 4.0.0 | 26.4.1 | Sugarcane | Playtime for two players in different regions was counted, and it was saved across quits and a restart. |
| PotionStacker | 1.0.0 | 26.4.1 | Sugarcane | Stacking, throwing, cooldowns, drinking and offhand use worked. |
| PrimeSeller | 3.0.1 | 26.4.1 | Sugarcane | Built from the public source. Manual and automatic sales paid the right player. |
| PrimeSeller-Fork | 2.1.2 | 26.4.1 | Sugarcane | A separate community fork. Manual and automatic sales worked with fixed, unlimited stock. Needs nightcore 2.15.1. |
| PurpurBars | 4.0.0 | 26.4.1 | Its own | The menu opened and `/tpsbar` showed and removed its bar. The accuracy of the numbers is untested. |
| ResourcePackManager | 2.4.6 | 26.4, 26.4.1 | Sugarcane | Player-tested with limits. See [ResourcePackManager](ResourcePackManager). |
| RocketPlaceholders | 2.4 | 26.4.1 | Its own | With its libraries already downloaded. Two placeholders that depend on permissions worked before and after a restart. |
| RoseLoot | 1.4.4-SNAPSHOT | 26.4.1 | Its own | One custom loot table worked across a restart. Do not enable the bundled examples. Version 1.4.3 crashed while converting them. |
| SetModelData | 1.0.0 | 26.4.1 | Sugarcane | An operator set a model number on a held item. An ordinary player was refused. |
| ShopGUIPlus | 1.115.0 | 26.4.1 | Its own | The default ores shop without HeadDatabase. Buying and selling worked, and a player without money got nothing. It failed to start with HeadDatabase on 26.4. |
| Skript | 2.17.2 | 26.4 | Sugarcane | A script replied and gave items to two players in different regions. |
| skript-placeholders | 1.7.1 | 26.4.1 | Sugarcane | With Skript 2.17.2 and PlaceholderAPI 2.12.3. Two players in different regions resolved each other's names. |
| TradePro | 2.4 | 26.4, 26.4.1 | Sugarcane | Trading, cancelling and a restart worked for two players in the same region. Trading across regions untested. |
| UltimateAutoRestart | 2026.11 | 26.4.1 | Its own | The countdown reached both players, and the start script ran once per restart. |
| UltraCosmetics | 3.17-DEV-b3 | 26.4.1 | Its own | This exact build only, with LibsDisguises, PacketEvents and VaultUnlocked. A pet followed its owner across regions and worlds. Another player saw a morph start and end. Other cosmetics untested. |
| Vault | 1.7.3-b131 | 26.4.1 | Sugarcane | With LuckPerms and EssentialsX. Permissions, prefixes, deposits and withdrawals worked, and balances survived a restart. |
| ViaBackwards | 5.13.2 | 26.4.1 | Its own | With ViaVersion 5.13.2. Clients on 26.3 and 26.4.1 joined, and each got its own command replies. |
| ViaVersion | 5.13.2 | 26.4.1 | Its own | With ViaBackwards 5.13.2. Clients on 26.3 and 26.4.1 joined, and each got its own command replies. |
| VoidWorld | 1.0.0 | 26.4.1 | Sugarcane | This exact build only, set as the world's generator before the first start. Empty chunks, void biomes and placed blocks survived a restart. |
| WorldEdit | 7.4.7-beta-01+113916974 | 26.4 | Its own | Two players set, counted, replaced and undid separate selections, with the same result as on Paper. |
| WorldGuardExtraFlagsPlus | 4.4.7 | 26.4.1 | Its own | Flags that deny breaking stone and allow breaking dirt worked for two players and survived a restart. |

[Canvas compatibility](Canvas-compatibility) explains refusals and settings. The [test descriptions](https://github.com/castledking/Sugarcane/blob/canvas/26.4.1/dev/compat/README.md) cover how many of these checks work.
