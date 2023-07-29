<div align="center">
<img src="https://i.imgur.com/ZS38i7c.png" border="0">

Paradox is based on Scythe AntiCheat and can be found [here.](https://github.com/MrDiamond64/Scythe-AntiCheat "here.")</div>

<div align="left">

# <img src="https://i.imgur.com/qrmiA7I.png" border="0" width="220">
Paradox anticheat is a utility to fight against malicious hackers on Bedrock Edition. As long as gametest is enabled, it should be plug and play - but you can use it for so much more! A guide to modifying it, and customizing the modules can be found here! To see if gametest is enabled, use /function help.

<h2>Gaining Permission to Use Paradox</h2>
<p>To give yourself permission to use Paradox in your world you will need to:</p>
<ol>
  <li>Edit a file inside this project called <code>config.js</code>. It can be located at <code>/scripts/data/config.js</code>.</li>
  <li>In this file, towards the bottom, you will find a property called <code>encryption</code> and this property will contain an additional property called <code>password</code>.</li>
  <li>You MUST fill in your password or you will NOT gain permission to use Paradox during the initial process. There will be an example provided inside the file to show you how to do it.</li>
  <li>Once you have filled in your password then you will need to take note of your password. Do not share it with anyone, unless at your own risk.</li>
  <li>Install the Anti Cheat, load your world, then enter the command <code>!op &lt;password&gt;</code>. This will grant you permission to use Paradox and from here you can give others permission to use paradox with the command <code>!op &lt;username&gt;</code>.</li>
</ol>
<p>For more information about this Anti Cheat and its options then see the command <code>!help</code>.</p>

For additional help getting Paradox setup head over to <a href="https://github.com/Pete9xi/Paradox_AntiCheat/wiki/Getting-Started">Getting-Started</a> 

# <img src="https://i.imgur.com/5W2YXCD.png" border="0" width="150">
When applying the pack to your world make sure the addon is at the top of the behavior pack list and GameTest Framework is enabled. This is to ensure all checks and systems work properly. The versioning system for Paradox goes as follows. The first number denotes the pack version. This will rarely change unless there has been major changes to the code. The second number denotes the major revision of the pack version. These particular changes mostly involve around features being added or removed. The third number indicates the minor revision of the Pack. This evolves around bug fixes. By knowing this structure it should help understand what kind of changes have been made by knowing the version.

# <img src="https://i.imgur.com/a5pxx97.png" border="0" width="380">

# Paradox AntiCheat Command Help

## Moderation Commands
- `/help` - Shows this help page.
- `/ban <username> <reason>` - Ban the specified user.
- `/autoban` - Will ban players automatically if they have a violation above 50.
- `/unban <username>` - Allows specified players to join if banned (Doesn't include global ban).
- `/kick <username> <reason>` - Kick the specified user.
- `/mute <username> <reason>` - Mute the specified user.
- `/unmute <username> <reason>` - Unmute the specified user.
- `/notify` - Toggles cheat notifications.
- `/credits` - Shows credits, that's it.
- `/op <username>` - Op's player in Paradox AntiCheat features.
- `/deop <username>` - Revokes Op player in Paradox AntiCheat features.
- `/modules` - View all enabled or disabled modules.
- `/prefix <prefix>` - Change the prefix for commands. Max is two characters.
- `/prefix reset` - Reset the prefix for commands.
- `/lockdown` - Kicks players from the server excluding Staff for maintenance.
- `/punish <username>` - Removes all items from player's inventory and ender chest.
- `/tpa <username>` - Teleport to a player or vice versa.
- `/despawn <entityName>:all` - Despawns all or specified entities if they exist.

## Optional Features
- `/allowgma` - Toggles Gamemode 2 (Adventure) to be used.
- `/allowgmc` - Toggles Gamemode 1 (Creative) to be used.
- `/allowgms` - Toggles Gamemode 0 (Survival) to be used.
- `/removecb` - Toggles Anti Command Blocks (Clears all when enabled).
- `/bedrockvalidate` - Checks validation of bedrock.
- `/overridecbe` - Forces the commandblocksenabled gamerule to be enabled or disabled at all times.
- `/worldborder <value>` - Sets the World Border for Overworld, Nether or End.
- `/autoclicker` - Toggles Anti Autoclicker.
- `/jesusa` - Checks if players are walking on water and lava.
- `/enchantedarmor` - Toggles Anti Enchanted Armor for all players.
- `/antikillaura` - Toggles checks for attacks outside a 90-degree angle.
- `/antikb` - Toggles Anti Knockback for all players.
- `/badpackets1` - Checks message length for each broadcast.
- `/spammera` - Checks if a message is sent while moving.
- `/spammerb` - Checks if a message is sent while swinging.
- `/spammerc` - Checks if a message is sent while using items.
- `/antispam` - Checks for spamming in chat with 2-second cooldown.
- `/crashera` - Prevents Horion crasher.
- `/namespoofa` - Checks if players' names exceed character limitations.
- `/namespoofb` - Checks if players' names have Non-ASCII characters.
- `/reacha` - Checks if players place blocks beyond reach.
- `/reachb` - Checks if players attack beyond reach.
- `/noslowa` - Checks if players are speed hacking.
- `/flya` - Checks if players are flying in survival.
- `/illegalitemsa` - Checks if players have illegal items in inventory.
- `/illegalitemsb` - Checks if players place illegal items.
- `/illegalitemsc` - Checks for illegal dropped items in the world.
- `/illegalenchant` - Checks items for illegal enchants.
- `/illegallores` - Checks for illegal lores in items.
- `/invalidsprinta` - Toggles checks for illegal sprint with blindness.
- `/stackban` - Checks if players have illegal stacks over 64.
- `/antiscaffolda` - Checks players for illegal scaffolding.
- `/antinukera` - Checks players for nuking blocks.
- `/xraya` - Notifies staff when and where players mine specific ores.
- `/chatranks` - Toggles chat ranks.
- `/antishulker` - Toggles shulkers in the world.
- `/ops` - Toggles One Player Sleep (OPS) for all online players.
- `/salvage` - Toggles new salvage system [Experimental].
- `/badpackets2` - Toggles checks for invalid selected slots by player.
- `/clearlag` - Clears items and entities with a timer.
- `/antifalla` - Toggles checks for taking no fall damage in survival.
- `/showrules` - Toggles showing the rules when the player loads in for the first time.
- `/afk` - Kicks players that are AFK for a specified number of minutes.

## Tools and Utilities
- `/give <username> <item> <amount>` - Gives player items.
- `/ecwipe <username>` - Clears a player's ender chest.
- `/fly <username>` - Toggles fly mode in survival.
- `/freeze <username>` - Freeze a player and make it so they can't move.
- `/stats <username>` - View a specific player's anticheat logs.
- `/fullreport` - View everyone's anticheat logs.
- `/vanish` - Toggles vanish (Used for spying on suspects).
- `/clearchat` - Clears chat.
- `/invsee <username>` - Lists all the items in the username's inventory.
- `/sethome <name>` - Saves current coordinates as home.
- `/gohome <name>` - Teleport back to saved home coordinates.
- `/listhome` - Shows your list of saved locations.
- `/delhome <name>` - Deletes a saved location from the list.
- `/hotbar <optional>` - Toggles hotbar message for all players. Optional: Message
- `/paradoxui` - Shows GUI for the main menu.
- `/tpr` - Will send requests to tp to players.
- `/biome` - Sends the current biome and direction the player is facing.
- `/version` - Will print to chat the currently installed version of Paradox.

## Debugging Utilities
- `/listitems` - Prints every item in the game and their max stack.

For more info execute the command with help.

