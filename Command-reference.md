##
<center>![mcMMO Banner](http://i.imgur.com/1tX0i.png)</center>
---
All the commands explained here.   
**Looking for just the permissions?**    
[[List Of Permissions]]  

## <a name="top" href="#wiki-top">•</a>Index

   **General Commands**  

1. [mcmmo Command](#wiki-mcmmo)    
1. [mcstats Command](#wiki-mcstats)   
1. [inspect Command](#wiki-inspect) **X**   
1. [mctop Command](#wiki-mctop) **X**   
1. [mcrank Command](#wiki-mcrank) **X**   
1. [mcability Command](#wiki-mcability) **X**   
_Skill Commands_   
1. [acrobatics Command](#wiki-acrobatics) **X**  
1. [archery Command](#wiki-archery) **X**  
1. [axes Command](#wiki-axes) **X**  
1. [excavation Command](#wiki-excavation) **X**  
1. [fishing Command](#wiki-fishing) **X**  
1. [herbalism Command](#wiki-herbalism) **X**  
1. [mining Command](#wiki-mining) **X**  
1. [repair Command](#wiki-repair) **X**  
1. [swords Command](#wiki-swords) **X**  
1. [taming Command](#wiki-taming) **X**  
1. [unarmed Command](#wiki-unarmed) **X**  
1. [woodcutting Command](#wiki-woodcutting) **X**  
**Party Commands**  
1. [ptp Command](#wiki-ptp)  
1. [party Command](#wiki-party)  
1. [partychat Command](#wiki-partychat)  
**Admin Commands**  
1. [adminchat Command](#wiki-adminchat)  
1. [mcrefresh Command](#wiki-mcrefresh)  
1. [mcgod Command](#wiki-mcgod)  
1. [xprate Command](#wiki-xprate)  
1. [mmoedit Command](#wiki-mmoedit)  
1. [addxp Command](#wiki-addxp)  
1. [addlevels Command](#wiki-addlevels)  
1. [mcremove Command](#wiki-mcremove)  
1. [skillreset Command](#wiki-skillreset)  
1. [mcpurge Command](#wiki-mcpurge)  
1. [mcconvert Command](#wiki-mcconvert)  
1. [mcimport Command](#wiki-mcimport)  
 
_(Commands with an **X** are missing a description on this page.)_

[Back to Top](#wiki-top)

## <a name="mcmmo" href="#wiki-mcmmo">•</a>mcmmo Command
#### Description:
Shows a brief mod description and the available commands.
#### Usage:
`/mcmmo [commands]`
#### Aliases:
`none`   
#### Permission:
`none`
#### Details:
Shows a brief mod description and the available commands.        

[Back to Top](#wiki-top)

## <a name="mcstats" href="#wiki-mcstats">•</a>mcstats Command
#### Description:
Shows your mcMMO stats and xp.
#### Usage:
`/mcstats`
#### Aliases:
`/stats`   
#### Permission:
`none`
#### Details:
Shows your mcMMO stats and xp.   

[Back to Top](#wiki-top)

**Party Commands**   
## <a name="ptp" href="#wiki-ptp">•</a>ptp Command
#### Description:
Teleport to a party member.   
#### Usage:
`/ptp [name]`
#### Example:
`/ptp nossr50`
#### Aliases:
`none`     
#### Permission:
`mcmmo.commands.ptp`
#### Details:
With the ptp command, you can teleport to your party members.   

[Back to Top](#wiki-top)

## <a name="party" href="#wiki-party">•</a>party Command
#### Description:
Manage your party.   
#### Usage:
`/party`  Check party information.  
`/party create <party-name> <password>`  Create a party  
`/party join <player> <password>`  Join a players party  
`/party invite <player>`  Invite a player to join your party   
`/party accept <player>`  Accept a party invite   
`/party password <password>` Set a password for the party you currently own  
`/party kick <player-name>` Kick a player from the party.  
`/party owner <player-name>` Set a player as the party owner  
`/party expshare [none/equal]` Set the party share mode.  
`/party lock` Lock the party  
`/party unlock` Unlock the party  
`/party q` Quit the party you're currently in.  
`/party ?` More information about parties.  
#### Example:
`/party create CoolGrindersParty pass1234`
#### Aliases:
`none`     
#### Permission:
`mcmmo.commands.party`
#### Details:
With the party command, you can create parties and join existing ones.   

[Back to Top](#wiki-top)

## <a name="partychat" href="#wiki-partychat">•</a>partychat Command
#### Description:
Toggle Party chat or send party chat messages.   
#### Usage:
`/partychat [message]`
#### Example:
`/pc hello!`
`/partychat`
#### Aliases:
`p` 
`pc`     
#### Permission:
`mcmmo.chat.partychat`
#### Details:
With this command, you can chat with your fellow party members in a private channel. Only your party members can view these messages.  

[Back to Top](#wiki-top)

## <a name="adminchat" href="#wiki-adminchat">•</a>adminchat Command
#### Description:
Toggle admin chat or send a message in admin chat.
#### Usage:
`/adminchat` `/a [message]`
#### Aliases:
`/a`   
`/ac`   
#### Permission:
`mcmmo.chat.adminchat`
#### Details:
With this command, you can chat with your fellow admins in a private channel. Only players who can also use admin chat (have sufficient permissions) can view these messages.

[Back to Top](#wiki-top)

## <a name="mcrefresh" href="#wiki-mcrefresh">•</a>mcrefresh Command
#### Description:
Refresh all cooldowns for mcMMO
#### Usage:
`/mcrefresh [player]`
#### Aliases:
`none`   
#### Permission:
`mcmmo.commands.mcrefresh`  
`mcmmo.commands.mcrefresh.others`  
#### Details: 
With this command, you can refresh your own ability cool downs, or those of the targeted player.

[Back to Top](#wiki-top)

## <a name="mcgod" href="#wiki-mcgod">•</a>mcgod Command
#### Description:
Toggle mcMMO god-mode on/off
#### Usage:
`/mcgod [player]`
#### Aliases:
`none`   
#### Permission:
`mcmmo.commands.mcgod`  
`mcmmo.commands.mcgod.others`  
#### Details: 
With this command, you can toggle mcMMO god-mode on/off. While god-mode is enalbed you are invulnerable to all types of damage.

[Back to Top](#wiki-top)

## <a name="xprate" href="#wiki-xprate">•</a>xprate Command
#### Description:
Modify the xp rate or start an event
#### Usage:
`/xprate [rate]`
`/xprate reset`
#### Aliases:
`/mcxprate`   
#### Permission:
`mcmmo.commands.xprate.all`  
`mcmmo.commands.xprate`  
`mcmmo.commands.xprate.reset`  
`mcmmo.commands.xprate.set`    
#### Details: 
With this command, you can start an XP rate event. Type `/xprate 2` to multiply all XP gained with two while the XP event is active. More XP for everyone!

[Back to Top](#wiki-top)

## <a name="mmoedit" href="#wiki-mmoedit">•</a>mmoedit Command
#### Description:
Edit the mcMMO skill values for a user.
#### Usage:
`/mmoedit [player] <skill> <level>`
#### Aliases:
`none`   
#### Permission:
`mcmmo.commands.mmoedit`   
`mcmmo.commands.mmoedit.others`    
#### Details: 
This command is used to edit a player's skill level to a specific value. Using `/mmoedit nossr50 herbalism 613` will set nossr50's Herbalism level to 613.

[Back to Top](#wiki-top)

## <a name="addxp" href="#wiki-addxp">•</a>addxp Command
#### Description:
Add mcMMO XP to a user.
#### Usage:
`/addxp [player] <skill> <xp>`
#### Aliases:
`none`   
#### Permission:
`mcmmo.commands.addxp`   
`mcmmo.commands.addxp.others`    
#### Details: 
This command is used to add XP to a user. Using `/addxp nossr50 mining 45` will add 45 XP to nossr50's current Mining XP.

[Back to Top](#wiki-top)

## <a name="addlevels" href="#wiki-addlevels">•</a>addlevels Command
#### Description:
Add mcMMO levels to a user.
#### Usage:
`/addlevels [player] <skill> <levels>`
#### Aliases:
`none`   
#### Permission:
`mcmmo.commands.addlevels`   
`mcmmo.commands.addlevels.others`    
#### Details: 
This command is used to add levels to a user. Using `/addlevels nossr50 acrobatics 12` will add 12 levels to nossr50's current Acrobatics level.

[Back to Top](#wiki-top)

## <a name="mcremove" href="#wiki-mcremove">•</a>mcremove Command
#### Description:
Remove a user from the database.
#### Usage:
`/mcremove [player]`
#### Aliases:
`none`   
#### Permission:
`mcmmo.commands.mcremove`      
#### Details: 
This command is used to remove a user from the database. Using `/mcremove nossr50` will remove nossr50 from the database.

[Back to Top](#wiki-top)

## <a name="skillreset" href="#wiki-skillreset">•</a>skillreset Command
#### Description:
Reset the level of one or all of your skills.
#### Usage:
`/skillreset [player] <skill>`
#### Aliases:
`none`   
#### Permission:
`mcmmo.commands.skillreset`     
`mcmmo.commands.skillreset.acrobatics`
`mcmmo.commands.skillreset.archery`
`mcmmo.commands.skillreset.axes`
`mcmmo.commands.skillreset.excavation`
`mcmmo.commands.skillreset.fishing`
`mcmmo.commands.skillreset.herbalism`
`mcmmo.commands.skillreset.mining`
`mcmmo.commands.skillreset.others.all`
`mcmmo.commands.skillreset.repair`
`mcmmo.commands.skillreset.smelting`
`mcmmo.commands.skillreset.swords`
`mcmmo.commands.skillreset.taming`
`mcmmo.commands.skillreset.unarmed`
`mcmmo.commands.skillreset.woodcutting`
#### Details: 
This command is used to reset a users skill level. Using `/skillreset nossr50 herbalism` will set nossr50's Herbalism level and experience to 0. Using `/skillreset` will reset your own stats for every skill.

[Back to Top](#wiki-top)

## <a name="mcpurge" href="#wiki-mcpurge">•</a>mcpurge Command
#### Description:
Purge users with 0 powerlevel and/or who haven't connected in several months from the server DB.
#### Usage:
`/mcpurge`
#### Aliases:
`none`   
#### Permission:
`mcmmo.commands.mcpurge `  
#### Details: 
Using `/mcpurge` will immediately start a purge run using the settings in the config file. By default mcMMO will purge all powerless users and users who haven't connected in the last 6 months.

[Back to Top](#wiki-top)

## <a name="mcconvert" href="#wiki-mcconvert">•</a>mcconvert Command
#### Description:
Convert between different database and formula types.
#### Usage:
`/mcconvert database <flatfile|sql>`
`/mcconvert experience <linear|exponential>`
#### Aliases:
`none`   
#### Permission:
`mcmmo.commands.mcconvert`  
#### Details: 
This command can be used to convert a flatfile database to MySQL, or the other way round. It is also used to convert from a linear XP formula to an exponential shaped formula curve.

[Back to Top](#wiki-top)

## <a name="mcimport" href="#wiki-mcimport">•</a> mcimport Command
#### Description:
Automagically generate mod config files, ready to be filled in.
#### Usage:
`/mcimport`
#### Aliases:
`none`   
#### Permission:
`mcmmo.commands.mcimport`  
#### Details: 
This command can be used to import and generate mod config files from your Cauldron server's startup log. You need to use at least 1.7.x for this to work.

Create a folder called `import` inside `/mcMMO/mods/`. Place your latest Cauldron 1.7+ startup log in this folder and rename it to `import.log`.

__It is worth noting that it's advisable to create a short log by starting and stopping the server once, or by manually editing the log file to only include material mapping in order to speed up the import process.__

When the server is running, use the command `/mcimport`. You will see the import progress in the console, once it is done the files are created in `/mcMMO/mods/output/`.

Any item that wasn't recognised gets placed in a `.unknown.yml` config file, you need to handle these manually.

Now you should have a whole bunch of "empty" mod config files and you just need to fill in the XP gains.

[Back to Top](#wiki-top)