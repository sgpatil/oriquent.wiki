This list covers every permission explicitly or implicitly used by mcMMO. Within, you will find detailed explanations of each permissions' effects, as well as a list of permissions with children, and what those children are. Each list is in fully alphabetical order, which should allow for easy perusal.

## A Note on PermissionsEx
While mcMMO will work with PermissionsEx, we would like to note that we do not support its use. More specifically, we do not support the use of any permissions with an asterisk (the * character) in them. This is due to how PermissionsEx treats such permissions. If you use that character, it has the alarming tendency to treat any child permission as automatically inherited by that parent, regardless of whether or not you have subsequently denied that child permission. Note that while we have explicitly defined permissions with * characters in them, these permissions all inherit a related permission that replaces the asterisk with the word all. If you are using PermissionsEx, we highly recommend that if you must use such a permission, you use the ones that end in .all rather than the ones that end with an asterisk. This will not trigger the same effect, and will thus allow you to properly deny any child permissions you do not want players to have access to.

## Base Permissions
These permission nodes are used to determine whether or not a player has access to specific features of mcMMO. While some of these permissions may have children, they are all explicitly checked by some part of the plugin. Parent permissions will be covered by another section.

<table>
  <tr>
    <th>Permission Node</th>
    <th>Default</th>
    <th>Effect</th>
  </tr>
  
  <tr>
    <td>
      <code>mcmmo.ability.acrobatics.dodge</code>
    </td>
    <td>True</td>
    <td>Allows access to the acrobatics ability [[Dodge|Acrobatics]].</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.acrobatics.gracefulroll</code>
    </td>
    <td>True</td>
    <td>Allows access to the acrobatics ability [[Graceful Roll|Acrobatics]].</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.acrobatics.roll</code>
    </td>
    <td>True</td>
    <td>Allows access to the acrobatics ability [[Roll|Acrobatics]].</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.archery.bonusdamage</code>
    </td>
    <td>True</td>
    <td>Allows access to the archery ability [[Skill Shot|Archery]].</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.archery.daze</code>
    </td>
    <td>True</td>
    <td>Allows access to the archery ability [[Daze|Archery]].</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.archery.trackarrows</code>
    </td>
    <td>True</td>
    <td>Allows access to the archery ability [[Arrow Retrieval|Archery]].</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.axes.bonusdamage</code>
    </td>
    <td>True</td>
    <td>Allows access to the axes ability [[Axe Mastery|Axes]].</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.axes.criticalhit</code>
    </td>
    <td>True</td>
    <td>Allows access to the axes ability [[Critical Strikes|Axes]].</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.axes.greaterimpact</code>
    </td>
    <td>True</td>
    <td>Allows access to the axes ability [[Greater Impact|Axes]].</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.axes.impact</code>
    </td>
    <td>True</td>
    <td>Allows access to the axes ability [[Armor Impact|Axes]].</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.axes.skullsplitter</code>
    </td>
    <td>True</td>
    <td>Allows access to the axes ability [[Skull Splitter|Axes]].</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.excavation.gigadrillbreaker</code>
    </td>
    <td>True</td>
    <td>Allows access to the excavation ability [[Giga Drill Breaker|Excavation]].</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.excavation.treasures</code>
    </td>
    <td>True</td>
    <td>Allows access to the excavation ability [[Treasure Hunter|Excavation]].</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.fishing.fishermansdiet</code>
    </td>
    <td>True</td>
    <td>Allows access to the fishing ability [[Fisherman's Diet|Fishing]].</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.fishing.magic</code>
    </td>
    <td>True</td>
    <td>Allows access to the fishing ability [[Magic Hunter|Fishing]]. Has no effect if the player does not have access to the fishing ability [[Treasure Hunter|Fishing]].</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.fishing.shakemob</code>
    </td>
    <td>True</td>
    <td>Allows access to the fishing ability [[Shake|Fishing]].</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.fishing.treasures</code>
    </td>
    <td>True</td>
    <td>Allows access to the fishing ability [[Treasure Hunter|Fishing]].</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.fishing.vanillaxpboost</code>
    </td>
    <td>True</td>
    <td>Allows players to gain enchanting experience from fishing.</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.herbalism.doubledrops</code>
    </td>
    <td>True</td>
    <td>Allows access to the herbalism ability [[Double Drops|Herbalism]].</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.herbalism.farmersdiet</code>
    </td>
    <td>True</td>
    <td>Allows access to the herbalism ability [[Farmer's Diet|Herbalism]].</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.herbalism.greenterra</code>
    </td>
    <td>True</td>
    <td>Allows access to the herbalism ability [[Green Terra|Herbalism]].</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.herbalism.greenthumb.blocks.cobblestone</code>
    </td>
    <td>True</td>
    <td>Allows access to the herbalism ability [[Green Thumb|Herbalism]] for cobblestone.</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.herbalism.greenthumb.blocks.cobblewall</code>
    </td>
    <td>True</td>
    <td>Allows access to the herbalism ability [[Green Thumb|Herbalism]] for cobblestone walls.</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.herbalism.greenthumb.blocks.dirt</code>
    </td>
    <td>True</td>
    <td>Allows access to the herbalism ability [[Green Thumb|Herbalism]] for dirt.</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.herbalism.greenthumb.blocks.smoothbrick</code>
    </td>
    <td>True</td>
    <td>Allows access to the herbalism ability [[Green Thumb|Herbalism]] for stone brick.</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.herbalism.greenthumb.plants.carrot</code>
    </td>
    <td>True</td>
    <td>Allows access to the herbalism ability [[Green Thumb|Herbalism]] for carrots.</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.herbalism.greenthumb.plants.cocoa</code>
    </td>
    <td>True</td>
    <td>Allows access to the herbalism ability [[Green Thumb|Herbalism]] for cocoa.</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.herbalism.greenthumb.plants.crops</code>
    </td>
    <td>True</td>
    <td>Allows access to the herbalism ability [[Green Thumb|Herbalism]] for wheat.</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.herbalism.greenthumb.plants.netherwarts</code>
    </td>
    <td>True</td>
    <td>Allows access to the herbalism ability [[Green Thumb|Herbalism]] for netherwart.</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.herbalism.greenthumb.plants.potato</code>
    </td>
    <td>True</td>
    <td>Allows access to the herbalism ability [[Green Thumb|Herbalism]] for potatoes.</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.herbalism.hylianluck</code>
    </td>
    <td>True</td>
    <td>Allows access to the herbalism ability [[Hylian Luck|Herbalism]].</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.herbalism.shroomthumb</code>
    </td>
    <td>True</td>
    <td>Allows access to the herbalism ability [[Shroom Thumb|Herbalism]].</td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.mining.blastmining.biggerbombs</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.mining.blastmining.demolitionsexpertise</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.mining.blastmining.detonate</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.mining.doubledrops</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.mining.superbreaker</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.repair.arcaneforging</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.repair.armorrepair</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.repair.diamondrepair</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.repair.goldrepair</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.repair.ironrepair</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.repair.leatherrepair</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.repair.othermaterialrepair</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.repair.otherrepair</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.repair.repairbonus</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.repair.repairmastery</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.repair.salvage</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.repair.stonerepair</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.repair.stringrepair</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.repair.toolrepair</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.repair.woodrepair</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.smelting.doubledrops</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.smelting.fluxmining</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.smelting.fuelefficiency</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.smelting.vanillaxpboost</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.swords.bleed</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.swords.counterattack</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.swords.serratedstrikes</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.taming.beastlore</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.taming.callofthewild</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.taming.environmentallyaware</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.taming.fastfoodservice</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.taming.gore</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.taming.holyhound</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.taming.sharpenedclaws</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.taming.shockproof</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.taming.thickfur</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.unarmed.berserk</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.unarmed.blockcracker</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.unarmed.bonusdamage</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.unarmed.deflect</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.unarmed.disarm</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.unarmed.irongrip</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.woodcutting.doubledrops</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.woodcutting.leafblower</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.woodcutting.treefeller</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.bypass.arcanebypass</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.bypass.hardcoremode</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.chat.adminchat</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.chat.partychat</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.acrobatics</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.addlevels</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.addlevels.others</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.addxp</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.addxp.others</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.archery</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.axes</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.excavation</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.fishing</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.hardcore</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.hardcore.modify</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.hardcore.toggle</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.herbalism</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.inspect</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.inspect.far</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.inspect.offline</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mcability</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mcability.others</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mcgod</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mcgod.others</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mchud</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mcmmo.description</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mcmmo.help</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mcnotify</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mcpurge</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mcrank</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mcrank.others</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mcrank.others.far</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mcrank.others.offline</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mcrefresh</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mcrefresh.others</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mcremove</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mcstats</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mctop</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mctop.acrobatics</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mctop.archery</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mctop.axes</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mctop.excavation</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mctop.fishing</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mctop.herbalism</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mctop.mining</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mctop.repair</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mctop.smelting</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mctop.swords</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mctop.taming</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mctop.unarmed</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mctop.woodcutting</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mining</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mmoedit</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mmoedit.others</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mmoupdate</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.party</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.party.accept</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.party.create</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.party.disband</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.party.expshare</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.party.help</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.party.info</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.party.invite</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.party.itemshare</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.party.join</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.party.kick</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.party.lock</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.party.owner</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.party.password</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.party.quit</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.party.rename</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.party.unlock</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.ptp</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.ptp.accept</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.ptp.acceptall</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.ptp.toggle</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.ptp.world.all</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.repair</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.acrobatics</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.archery</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.axes</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.excavation</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.fishing</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.herbalism</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.mining</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.others</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.others.acrobatics</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.others.archery</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.others.axes</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.others.excavation</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.others.fishing</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.others.herbalism</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.others.mining</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.others.repair</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.others.smelting</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.others.swords</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.others.taming</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.others.unarmed</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.others.woodcutting</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.repair</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.smelting</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.swords</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.taming</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.unarmed</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.woodcutting</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.smelting</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.swords</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.taming</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.unarmed</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.vampirism</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.vampirism.modify</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.vampirism.toggle</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.woodcutting</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.xplock</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.xplock.acrobatics</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.xplock.archery</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.xplock.axes</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.xplock.excavation</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.xplock.fishing</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.xplock.herbalism</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.xplock.mining</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.xplock.repair</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.xplock.smelting</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.xplock.swords</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.xplock.taming</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.xplock.unarmed</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.xplock.woodcutting</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.xprate</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.xprate.reset</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.xprate.set</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.item.chimaerawing</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.motd</code>
    </td>
    <td>True</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.party.friendlyfire</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.activationtime.eightseconds</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.activationtime.fourseconds</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.activationtime.twelveseconds</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.cooldowns.halved</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.cooldowns.quartered</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.cooldowns.thirded</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.lucky.acrobatics</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.lucky.archery</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.lucky.axes</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.lucky.excavation</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.lucky.fishing</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.lucky.herbalism</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.lucky.mining</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.lucky.repair</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.lucky.smelting</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.lucky.swords</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.lucky.taming</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.lucky.unarmed</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.lucky.woodcutting</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.xp.150percentboost</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.xp.50percentboost</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.xp.double</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.xp.quadruple</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.xp.triple</code>
    </td>
    <td>False</td>
    <td></td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.tools.updatecheck</code>
    </td>
    <td>Op</td>
    <td></td>
  </tr>

</table>

## Parent Permissions
There are a lot of permissions in mcMMO that are never directly checked. These permissions are mostly intended as containers for the ones that are checked, so that permissions can be enabled and disabled with far more ease. Below is an alphabetical list of every permission in the project that has children, detailing what the children are, who gets it by default, and what it does. Some of these permissions have been deprecated, while others are directly checked. Those that are directly checked are in the list above as well. If you are using PermissionsEx and intend on using any of the defined permissions that have an asterisk (the * character), please scroll up to our note on PermissionsEx for information regarding why your permissions may not be working correctly. 

<table>
  <tr>
    <th>Permission Node</th>
    <th>Default</th>
    <th>Information</th>
  </tr>
  
  <tr>
    <td>
      <code>mcmmo.ability.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.acrobatics.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.acrobatics.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.acrobatics.all</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.acrobatics.dodge</code></li>

        <li><code>mcmmo.ability.acrobatics.gracefulroll</code></li>

        <li><code>mcmmo.ability.acrobatics.roll</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.all</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.acrobatics.all</code></li>

        <li><code>mcmmo.ability.archery.all</code></li>

        <li><code>mcmmo.ability.axes.all</code></li>

        <li><code>mcmmo.ability.excavation.all</code></li>

        <li><code>mcmmo.ability.fishing.all</code></li>

        <li><code>mcmmo.ability.herbalism.all</code></li>

        <li><code>mcmmo.ability.mining.all</code></li>

        <li><code>mcmmo.ability.repair.all</code></li>

        <li><code>mcmmo.ability.smelting.all</code></li>

        <li><code>mcmmo.ability.swords.all</code></li>

        <li><code>mcmmo.ability.taming.all</code></li>

        <li><code>mcmmo.ability.unarmed.all</code></li>

        <li><code>mcmmo.ability.woodcutting.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.archery.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.archery.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.archery.all</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.archery.bonusdamage</code></li>

        <li><code>mcmmo.ability.archery.daze</code></li>

        <li><code>mcmmo.ability.archery.trackarrows</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.axes.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.axes.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.axes.all</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.axes.bonusdamage</code></li>

        <li><code>mcmmo.ability.axes.criticalhit</code></li>

        <li><code>mcmmo.ability.axes.greaterimpact</code></li>

        <li><code>mcmmo.ability.axes.impact</code></li>

        <li><code>mcmmo.ability.axes.skullsplitter</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.blastmining.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.blastmining.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.blastmining.all</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.blastmining.biggerbombs</code></li>

        <li><code>mcmmo.ability.blastmining.demolitionsexpertise</code></li>

        <li><code>mcmmo.ability.blastmining.detonate</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.blastmining.biggerbombs</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.mining.blastmining.biggerbombs</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.blastmining.demolitionsexpertise</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.mining.blastmining.demolitionsexpertise</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.blastmining.detonate</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.mining.blastmining.detonate</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.excavation.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.excavation.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.excavation.all</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.excavation.gigadrillbreaker</code></li>

        <li><code>mcmmo.ability.excavation.treasures</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.fishing.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.fishing.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.fishing.all</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.fishing.fishermansdiet</code></li>

        <li><code>mcmmo.ability.fishing.magic</code></li>

        <li><code>mcmmo.ability.fishing.shakemob</code></li>

        <li><code>mcmmo.ability.fishing.treasures</code></li>

        <li><code>mcmmo.ability.fishing.vanillaxpboost</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.herbalism.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.herbalism.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.herbalism.all</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.herbalism.doubledrops</code></li>

        <li><code>mcmmo.ability.herbalism.farmersdiet</code></li>

        <li><code>mcmmo.ability.herbalism.greenterra</code></li>

        <li><code>mcmmo.ability.herbalism.greenthumb.all</code></li>

        <li><code>mcmmo.ability.herbalism.hylianluck</code></li>

        <li><code>mcmmo.ability.herbalism.shroomthumb</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.herbalism.greenthumb.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.herbalism.greenthumb.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.herbalism.greenthumb.all</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.herbalism.greenthumb.blocks.all</code></li>

        <li><code>mcmmo.ability.herbalism.greenthumb.plants.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.herbalism.greenthumb.blocks.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.herbalism.greenthumb.blocks.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.herbalism.greenthumb.blocks.all</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.herbalism.greenthumb.blocks.cobblestone</code></li>

        <li><code>mcmmo.ability.herbalism.greenthumb.blocks.cobblewall</code></li>

        <li><code>mcmmo.ability.herbalism.greenthumb.blocks.dirt</code></li>

        <li><code>mcmmo.ability.herbalism.greenthumb.blocks.smoothbrick</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.herbalism.greenthumb.plants.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.herbalism.greenthumb.plants.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.herbalism.greenthumb.plants.all</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.herbalism.greenthumb.plants.carrot</code></li>

        <li><code>mcmmo.ability.herbalism.greenthumb.plants.cocoa</code></li>

        <li><code>mcmmo.ability.herbalism.greenthumb.plants.crops</code></li>

        <li><code>mcmmo.ability.herbalism.greenthumb.plants.netherwarts</code></li>

        <li><code>mcmmo.ability.herbalism.greenthumb.plants.potato</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.herbalism.greenthumbblocks</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.herbalism.greenthumb.blocks.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.herbalism.greenthumbcarrots</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.herbalism.greenthumb.plants.carrot</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.herbalism.greenthumbcocoa</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.herbalism.greenthumb.plants.cocoa</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.herbalism.greenthumbnetherwart</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.herbalism.greenthumb.plants.netherwarts</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.herbalism.greenthumbpotatoes</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.herbalism.greenthumb.plants.potato</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.herbalism.greenthumbwheat</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.herbalism.greenthumb.plants.crops</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.mining.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.mining.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.mining.all</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.mining.blastmining.all</code></li>

        <li><code>mcmmo.ability.mining.doubledrops</code></li>

        <li><code>mcmmo.ability.mining.superbreaker</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.mining.blastmining.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.mining.blastmining.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.mining.blastmining.all</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.mining.blastmining.biggerbombs</code></li>

        <li><code>mcmmo.ability.mining.blastmining.demolitionsexpertise</code></li>

        <li><code>mcmmo.ability.mining.blastmining.detonate</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.repair.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.repair.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.repair.all</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.repair.arcaneforging</code></li>

        <li><code>mcmmo.ability.repair.armorrepair</code></li>

        <li><code>mcmmo.ability.repair.diamondrepair</code></li>

        <li><code>mcmmo.ability.repair.goldrepair</code></li>

        <li><code>mcmmo.ability.repair.ironrepair</code></li>

        <li><code>mcmmo.ability.repair.leatherrepair</code></li>

        <li><code>mcmmo.ability.repair.othermaterialrepair</code></li>

        <li><code>mcmmo.ability.repair.otherrepair</code></li>

        <li><code>mcmmo.ability.repair.repairbonus</code></li>

        <li><code>mcmmo.ability.repair.repairmastery</code></li>

        <li><code>mcmmo.ability.repair.salvage</code></li>

        <li><code>mcmmo.ability.repair.stonerepair</code></li>

        <li><code>mcmmo.ability.repair.stringrepair</code></li>

        <li><code>mcmmo.ability.repair.toolrepair</code></li>

        <li><code>mcmmo.ability.repair.woodrepair</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.smelting.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.smelting.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.smelting.all</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.smelting.doubledrops</code></li>

        <li><code>mcmmo.ability.smelting.fluxmining</code></li>

        <li><code>mcmmo.ability.smelting.fuelefficiency</code></li>

        <li><code>mcmmo.ability.smelting.vanillaxpboost</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.smelting.secondsmelt</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.smelting.doubledrops</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.swords.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.swords.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.swords.all</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.swords.bleed</code></li>

        <li><code>mcmmo.ability.swords.counterattack</code></li>

        <li><code>mcmmo.ability.swords.serratedstrikes</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.taming.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.taming.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.taming.all</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.taming.beastlore</code></li>

        <li><code>mcmmo.ability.taming.callofthewild</code></li>

        <li><code>mcmmo.ability.taming.environmentallyaware</code></li>

        <li><code>mcmmo.ability.taming.fastfoodservice</code></li>

        <li><code>mcmmo.ability.taming.gore</code></li>

        <li><code>mcmmo.ability.taming.holyhound</code></li>

        <li><code>mcmmo.ability.taming.sharpenedclaws</code></li>

        <li><code>mcmmo.ability.taming.shockproof</code></li>

        <li><code>mcmmo.ability.taming.thickfur</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.unarmed.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.unarmed.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.unarmed.all</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.unarmed.berserk</code></li>

        <li><code>mcmmo.ability.unarmed.blockcracker</code></li>

        <li><code>mcmmo.ability.unarmed.bonusdamage</code></li>

        <li><code>mcmmo.ability.unarmed.deflect</code></li>

        <li><code>mcmmo.ability.unarmed.disarm</code></li>

        <li><code>mcmmo.ability.unarmed.irongrip</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.woodcutting.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.woodcutting.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.ability.woodcutting.all</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.woodcutting.doubledrops</code></li>

        <li><code>mcmmo.ability.woodcutting.leafblower</code></li>

        <li><code>mcmmo.ability.woodcutting.treefeller</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.admin</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.mmoupdate</code></li>

        <li><code>mcmmo.commands.xprate.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.bypass.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.bypass.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.bypass.all</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.bypass.arcanebypass</code></li>

        <li><code>mcmmo.bypass.hardcoremode</code></li>

        <li><code>mcmmo.commands.inspect.far</code></li>

        <li><code>mcmmo.commands.inspect.offline</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.bypass.inspect.distance</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.inspect.far</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.bypass.inspect.offline</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.inspect.offline</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.chat.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.chat.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.chat.all</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.chat.adminchat</code></li>

        <li><code>mcmmo.chat.partychat</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.ability</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.mcability</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.all</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.defaults</code></li>

        <li><code>mcmmo.commands.defaultsop</code></li>

        <li><code>mcmmo.commands.mcpurge</code></li>

        <li><code>mcmmo.commands.mcremove</code></li>

        <li><code>mcmmo.commands.mmoupdate</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.defaults</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.acrobatics</code></li>

        <li><code>mcmmo.commands.archery</code></li>

        <li><code>mcmmo.commands.axes</code></li>

        <li><code>mcmmo.commands.excavation</code></li>

        <li><code>mcmmo.commands.fishing</code></li>

        <li><code>mcmmo.commands.herbalism</code></li>

        <li><code>mcmmo.commands.inspect</code></li>

        <li><code>mcmmo.commands.mcability</code></li>

        <li><code>mcmmo.commands.mchud</code></li>

        <li><code>mcmmo.commands.mcmmo.all</code></li>

        <li><code>mcmmo.commands.mcnotify</code></li>

        <li><code>mcmmo.commands.mcrank</code></li>

        <li><code>mcmmo.commands.mcstats</code></li>

        <li><code>mcmmo.commands.mctop.all</code></li>

        <li><code>mcmmo.commands.mining</code></li>

        <li><code>mcmmo.commands.party.all</code></li>

        <li><code>mcmmo.commands.ptp</code></li>

        <li><code>mcmmo.commands.ptp.accept</code></li>

        <li><code>mcmmo.commands.ptp.acceptall</code></li>

        <li><code>mcmmo.commands.ptp.toggle</code></li>

        <li><code>mcmmo.commands.repair</code></li>

        <li><code>mcmmo.commands.smelting</code></li>

        <li><code>mcmmo.commands.swords</code></li>

        <li><code>mcmmo.commands.taming</code></li>

        <li><code>mcmmo.commands.unarmed</code></li>

        <li><code>mcmmo.commands.woodcutting</code></li>

        <li><code>mcmmo.commands.xplock.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.defaultsop</code>
    </td>
    <td>Op</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.addlevels</code></li>

        <li><code>mcmmo.commands.addlevels.others</code></li>

        <li><code>mcmmo.commands.addxp</code></li>

        <li><code>mcmmo.commands.addxp.others</code></li>

        <li><code>mcmmo.commands.defaults</code></li>

        <li><code>mcmmo.commands.hardcore.all</code></li>

        <li><code>mcmmo.commands.inspect.far</code></li>

        <li><code>mcmmo.commands.inspect.offline</code></li>

        <li><code>mcmmo.commands.mcability.others</code></li>

        <li><code>mcmmo.commands.mcgod</code></li>

        <li><code>mcmmo.commands.mcgod.others</code></li>

        <li><code>mcmmo.commands.mcrank.others.all</code></li>

        <li><code>mcmmo.commands.mcrefresh</code></li>

        <li><code>mcmmo.commands.mcrefresh.others</code></li>

        <li><code>mcmmo.commands.mmoedit</code></li>

        <li><code>mcmmo.commands.mmoedit.others</code></li>

        <li><code>mcmmo.commands.ptp.world.all</code></li>

        <li><code>mcmmo.commands.skillreset.all</code></li>

        <li><code>mcmmo.commands.vampirism.all</code></li>

        <li><code>mcmmo.commands.xprate.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.hardcore.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.hardcore.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.hardcore.all</code>
    </td>
    <td>Op</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.hardcore</code></li>

        <li><code>mcmmo.commands.hardcore.modify</code></li>

        <li><code>mcmmo.commands.hardcore.toggle</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.inspect.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.inspect.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.inspect.all</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.inspect</code></li>

        <li><code>mcmmo.commands.inspect.far</code></li>

        <li><code>mcmmo.commands.inspect.offline</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mcc</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.mcmmo.help</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mcmmo.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.mcmmo.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mcmmo.all</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.mcmmo.description</code></li>

        <li><code>mcmmo.commands.mcmmo.help</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mcrank.others.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.mcrank.others.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mcrank.others.all</code>
    </td>
    <td>Op</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.mcrank.others</code></li>

        <li><code>mcmmo.commands.mcrank.others.far</code></li>

        <li><code>mcmmo.commands.mcrank.others.offline</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mctop.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.mctop.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.mctop.all</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.mctop</code></li>

        <li><code>mcmmo.commands.mctop.acrobatics</code></li>

        <li><code>mcmmo.commands.mctop.archery</code></li>

        <li><code>mcmmo.commands.mctop.axes</code></li>

        <li><code>mcmmo.commands.mctop.excavation</code></li>

        <li><code>mcmmo.commands.mctop.fishing</code></li>

        <li><code>mcmmo.commands.mctop.herbalism</code></li>

        <li><code>mcmmo.commands.mctop.mining</code></li>

        <li><code>mcmmo.commands.mctop.repair</code></li>

        <li><code>mcmmo.commands.mctop.smelting</code></li>

        <li><code>mcmmo.commands.mctop.swords</code></li>

        <li><code>mcmmo.commands.mctop.taming</code></li>

        <li><code>mcmmo.commands.mctop.unarmed</code></li>

        <li><code>mcmmo.commands.mctop.woodcutting</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.party.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.party.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.party.all</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.party</code></li>

        <li><code>mcmmo.commands.party.accept</code></li>

        <li><code>mcmmo.commands.party.chat</code></li>

        <li><code>mcmmo.commands.party.create</code></li>

        <li><code>mcmmo.commands.party.disband</code></li>

        <li><code>mcmmo.commands.party.expshare</code></li>

        <li><code>mcmmo.commands.party.help</code></li>

        <li><code>mcmmo.commands.party.info</code></li>

        <li><code>mcmmo.commands.party.invite</code></li>

        <li><code>mcmmo.commands.party.itemshare</code></li>

        <li><code>mcmmo.commands.party.join</code></li>

        <li><code>mcmmo.commands.party.kick</code></li>

        <li><code>mcmmo.commands.party.lock</code></li>

        <li><code>mcmmo.commands.party.owner</code></li>

        <li><code>mcmmo.commands.party.password</code></li>

        <li><code>mcmmo.commands.party.quit</code></li>

        <li><code>mcmmo.commands.party.rename</code></li>

        <li><code>mcmmo.commands.party.teleport</code></li>

        <li><code>mcmmo.commands.party.unlock</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.party.chat</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.chat.partychat</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.party.teleport</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.ptp</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.ptp.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.ptp.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.ptp.all</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.ptp</code></li>

        <li><code>mcmmo.commands.ptp.accept</code></li>

        <li><code>mcmmo.commands.ptp.acceptall</code></li>

        <li><code>mcmmo.commands.ptp.toggle</code></li>

        <li><code>mcmmo.commands.ptp.world.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.ptp.world.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.ptp.world.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.skillreset.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.all</code>
    </td>
    <td>Op</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.skillreset</code></li>

        <li><code>mcmmo.commands.skillreset.acrobatics</code></li>

        <li><code>mcmmo.commands.skillreset.archery</code></li>

        <li><code>mcmmo.commands.skillreset.axes</code></li>

        <li><code>mcmmo.commands.skillreset.excavation</code></li>

        <li><code>mcmmo.commands.skillreset.fishing</code></li>

        <li><code>mcmmo.commands.skillreset.herbalism</code></li>

        <li><code>mcmmo.commands.skillreset.mining</code></li>

        <li><code>mcmmo.commands.skillreset.others.all</code></li>

        <li><code>mcmmo.commands.skillreset.repair</code></li>

        <li><code>mcmmo.commands.skillreset.smelting</code></li>

        <li><code>mcmmo.commands.skillreset.swords</code></li>

        <li><code>mcmmo.commands.skillreset.taming</code></li>

        <li><code>mcmmo.commands.skillreset.unarmed</code></li>

        <li><code>mcmmo.commands.skillreset.woodcutting</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.others.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.skillreset.others.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.skillreset.others.all</code>
    </td>
    <td>Op</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.skillreset.others</code></li>

        <li><code>mcmmo.commands.skillreset.others.acrobatics</code></li>

        <li><code>mcmmo.commands.skillreset.others.archery</code></li>

        <li><code>mcmmo.commands.skillreset.others.axes</code></li>

        <li><code>mcmmo.commands.skillreset.others.excavation</code></li>

        <li><code>mcmmo.commands.skillreset.others.fishing</code></li>

        <li><code>mcmmo.commands.skillreset.others.herbalism</code></li>

        <li><code>mcmmo.commands.skillreset.others.mining</code></li>

        <li><code>mcmmo.commands.skillreset.others.repair</code></li>

        <li><code>mcmmo.commands.skillreset.others.smelting</code></li>

        <li><code>mcmmo.commands.skillreset.others.swords</code></li>

        <li><code>mcmmo.commands.skillreset.others.taming</code></li>

        <li><code>mcmmo.commands.skillreset.others.unarmed</code></li>

        <li><code>mcmmo.commands.skillreset.others.woodcutting</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.vampirism.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.vampirism.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.vampirism.all</code>
    </td>
    <td>Op</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.vampirism</code></li>

        <li><code>mcmmo.commands.vampirism.modify</code></li>

        <li><code>mcmmo.commands.vampirism.toggle</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.xplock.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.xplock.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.xplock.all</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.xplock</code></li>

        <li><code>mcmmo.commands.xplock.acrobatics</code></li>

        <li><code>mcmmo.commands.xplock.archery</code></li>

        <li><code>mcmmo.commands.xplock.axes</code></li>

        <li><code>mcmmo.commands.xplock.excavation</code></li>

        <li><code>mcmmo.commands.xplock.fishing</code></li>

        <li><code>mcmmo.commands.xplock.herbalism</code></li>

        <li><code>mcmmo.commands.xplock.mining</code></li>

        <li><code>mcmmo.commands.xplock.repair</code></li>

        <li><code>mcmmo.commands.xplock.smelting</code></li>

        <li><code>mcmmo.commands.xplock.swords</code></li>

        <li><code>mcmmo.commands.xplock.taming</code></li>

        <li><code>mcmmo.commands.xplock.unarmed</code></li>

        <li><code>mcmmo.commands.xplock.woodcutting</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.xprate.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.xprate.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.commands.xprate.all</code>
    </td>
    <td>Op</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.xprate</code></li>

        <li><code>mcmmo.commands.xprate.reset</code></li>

        <li><code>mcmmo.commands.xprate.set</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.defaults</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.chat.partychat</code></li>

        <li><code>mcmmo.commands.defaults</code></li>

        <li><code>mcmmo.motd</code></li>

        <li><code>mcmmo.skills.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.defaultsop</code>
    </td>
    <td>Op</td>
    <td>
      <ul>
        
        <li><code>mcmmo.chat.adminchat</code></li>

        <li><code>mcmmo.commands.defaultsop</code></li>

        <li><code>mcmmo.item.all</code></li>

        <li><code>mcmmo.tools.updatecheck</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.item.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.item.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.item.all</code>
    </td>
    <td>Op</td>
    <td>
      <ul>
        
        <li><code>mcmmo.item.chimaerawing</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.party.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.party.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.party.all</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.party.friendlyfire</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.perks.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.activationtime.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.perks.activationtime.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.activationtime.all</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.perks.activationtime.eightseconds</code></li>

        <li><code>mcmmo.perks.activationtime.fourseconds</code></li>

        <li><code>mcmmo.perks.activationtime.twelveseconds</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.all</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.perks.activationtime.all</code></li>

        <li><code>mcmmo.perks.cooldowns.all</code></li>

        <li><code>mcmmo.perks.lucky.all</code></li>

        <li><code>mcmmo.perks.xp.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.cooldowns.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.perks.cooldowns.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.cooldowns.all</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.perks.cooldowns.halved</code></li>

        <li><code>mcmmo.perks.cooldowns.quartered</code></li>

        <li><code>mcmmo.perks.cooldowns.thirded</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.lucky.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.perks.lucky.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.lucky.all</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.perks.lucky.acrobatics</code></li>

        <li><code>mcmmo.perks.lucky.archery</code></li>

        <li><code>mcmmo.perks.lucky.axes</code></li>

        <li><code>mcmmo.perks.lucky.excavation</code></li>

        <li><code>mcmmo.perks.lucky.fishing</code></li>

        <li><code>mcmmo.perks.lucky.herbalism</code></li>

        <li><code>mcmmo.perks.lucky.mining</code></li>

        <li><code>mcmmo.perks.lucky.repair</code></li>

        <li><code>mcmmo.perks.lucky.smelting</code></li>

        <li><code>mcmmo.perks.lucky.swords</code></li>

        <li><code>mcmmo.perks.lucky.taming</code></li>

        <li><code>mcmmo.perks.lucky.unarmed</code></li>

        <li><code>mcmmo.perks.lucky.woodcutting</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.xp.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.perks.xp.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.perks.xp.all</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.perks.xp.150percentboost</code></li>

        <li><code>mcmmo.perks.xp.50percentboost</code></li>

        <li><code>mcmmo.perks.xp.double</code></li>

        <li><code>mcmmo.perks.xp.quadruple</code></li>

        <li><code>mcmmo.perks.xp.triple</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.skillreset</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.skillreset.all</code></li>

        <li><code>mcmmo.commands.skillreset.others.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.skills.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.skills.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.skills.acrobatics</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.acrobatics.all</code></li>

        <li><code>mcmmo.commands.acrobatics</code></li>

        <li><code>mcmmo.commands.xplock.acrobatics</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.skills.all</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.skills.acrobatics</code></li>

        <li><code>mcmmo.skills.archery</code></li>

        <li><code>mcmmo.skills.axes</code></li>

        <li><code>mcmmo.skills.excavation</code></li>

        <li><code>mcmmo.skills.fishing</code></li>

        <li><code>mcmmo.skills.herbalism</code></li>

        <li><code>mcmmo.skills.mining</code></li>

        <li><code>mcmmo.skills.repair</code></li>

        <li><code>mcmmo.skills.smelting</code></li>

        <li><code>mcmmo.skills.swords</code></li>

        <li><code>mcmmo.skills.taming</code></li>

        <li><code>mcmmo.skills.unarmed</code></li>

        <li><code>mcmmo.skills.woodcutting</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.skills.archery</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.archery.all</code></li>

        <li><code>mcmmo.commands.archery</code></li>

        <li><code>mcmmo.commands.xplock.archery</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.skills.axes</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.axes.all</code></li>

        <li><code>mcmmo.commands.axes</code></li>

        <li><code>mcmmo.commands.xplock.axes</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.skills.excavation</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.excavation.all</code></li>

        <li><code>mcmmo.commands.excavation</code></li>

        <li><code>mcmmo.commands.xplock.excavation</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.skills.fishing</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.fishing.all</code></li>

        <li><code>mcmmo.commands.fishing</code></li>

        <li><code>mcmmo.commands.xplock.fishing</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.skills.herbalism</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.herbalism.all</code></li>

        <li><code>mcmmo.commands.herbalism</code></li>

        <li><code>mcmmo.commands.xplock.herbalism</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.skills.mining</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.mining.all</code></li>

        <li><code>mcmmo.commands.mining</code></li>

        <li><code>mcmmo.commands.xplock.mining</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.skills.repair</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.repair.all</code></li>

        <li><code>mcmmo.commands.repair</code></li>

        <li><code>mcmmo.commands.xplock.repair</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.skills.smelting</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.smelting.all</code></li>

        <li><code>mcmmo.commands.smelting</code></li>

        <li><code>mcmmo.commands.xplock.smelting</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.skills.swords</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.swords.all</code></li>

        <li><code>mcmmo.commands.swords</code></li>

        <li><code>mcmmo.commands.xplock.swords</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.skills.taming</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.taming.all</code></li>

        <li><code>mcmmo.commands.taming</code></li>

        <li><code>mcmmo.commands.xplock.taming</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.skills.unarmed</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.unarmed.all</code></li>

        <li><code>mcmmo.commands.unarmed</code></li>

        <li><code>mcmmo.commands.xplock.unarmed</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.skills.woodcutting</code>
    </td>
    <td>True</td>
    <td>
      <ul>
        
        <li><code>mcmmo.ability.woodcutting.all</code></li>

        <li><code>mcmmo.commands.woodcutting</code></li>

        <li><code>mcmmo.commands.xplock.woodcutting</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.tools.*</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.tools.all</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.tools.all</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.tools.mcgod</code></li>

        <li><code>mcmmo.tools.mcrefresh</code></li>

        <li><code>mcmmo.tools.mcremove</code></li>

        <li><code>mcmmo.tools.mmoedit</code></li>

        <li><code>mcmmo.tools.updatecheck</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.tools.mcgod</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.mcgod</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.tools.mcrefresh</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.mcrefresh</code></li>

        <li><code>mcmmo.commands.mcrefresh.others</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.tools.mcremove</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.mcremove</code></li>

      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <code>mcmmo.tools.mmoedit</code>
    </td>
    <td>False</td>
    <td>
      <ul>
        
        <li><code>mcmmo.commands.addlevels</code></li>

        <li><code>mcmmo.commands.addlevels.others</code></li>

        <li><code>mcmmo.commands.addxp</code></li>

        <li><code>mcmmo.commands.addxp.others</code></li>

        <li><code>mcmmo.commands.mcpurge</code></li>

        <li><code>mcmmo.commands.mmoedit</code></li>

        <li><code>mcmmo.commands.mmoedit.others</code></li>

      </ul>
    </td>
  </tr>

</table>

## Easy Permissions List
This is a full list of mcMMO permissions. It is not formatted, allowing for easy access to set up detailed permissions lists for a YAML-based permissions plugin. Each and every explicitly checked mcMMO permission is listed below, in alphabetical order.

```
mcmmo.ability.acrobatics.dodge
mcmmo.ability.acrobatics.gracefulroll
mcmmo.ability.acrobatics.roll
mcmmo.ability.archery.bonusdamage
mcmmo.ability.archery.daze
mcmmo.ability.archery.trackarrows
mcmmo.ability.axes.bonusdamage
mcmmo.ability.axes.criticalhit
mcmmo.ability.axes.greaterimpact
mcmmo.ability.axes.impact
mcmmo.ability.axes.skullsplitter
mcmmo.ability.excavation.gigadrillbreaker
mcmmo.ability.excavation.treasures
mcmmo.ability.fishing.fishermansdiet
mcmmo.ability.fishing.magic
mcmmo.ability.fishing.shakemob
mcmmo.ability.fishing.treasures
mcmmo.ability.fishing.vanillaxpboost
mcmmo.ability.herbalism.doubledrops
mcmmo.ability.herbalism.farmersdiet
mcmmo.ability.herbalism.greenterra
mcmmo.ability.herbalism.greenthumb.blocks.cobblestone
mcmmo.ability.herbalism.greenthumb.blocks.cobblewall
mcmmo.ability.herbalism.greenthumb.blocks.dirt
mcmmo.ability.herbalism.greenthumb.blocks.smoothbrick
mcmmo.ability.herbalism.greenthumb.plants.carrot
mcmmo.ability.herbalism.greenthumb.plants.cocoa
mcmmo.ability.herbalism.greenthumb.plants.crops
mcmmo.ability.herbalism.greenthumb.plants.netherwarts
mcmmo.ability.herbalism.greenthumb.plants.potato
mcmmo.ability.herbalism.hylianluck
mcmmo.ability.herbalism.shroomthumb
mcmmo.ability.mining.blastmining.biggerbombs
mcmmo.ability.mining.blastmining.demolitionsexpertise
mcmmo.ability.mining.blastmining.detonate
mcmmo.ability.mining.doubledrops
mcmmo.ability.mining.superbreaker
mcmmo.ability.repair.arcaneforging
mcmmo.ability.repair.armorrepair
mcmmo.ability.repair.diamondrepair
mcmmo.ability.repair.goldrepair
mcmmo.ability.repair.ironrepair
mcmmo.ability.repair.leatherrepair
mcmmo.ability.repair.othermaterialrepair
mcmmo.ability.repair.otherrepair
mcmmo.ability.repair.repairbonus
mcmmo.ability.repair.repairmastery
mcmmo.ability.repair.salvage
mcmmo.ability.repair.stonerepair
mcmmo.ability.repair.stringrepair
mcmmo.ability.repair.toolrepair
mcmmo.ability.repair.woodrepair
mcmmo.ability.smelting.doubledrops
mcmmo.ability.smelting.fluxmining
mcmmo.ability.smelting.fuelefficiency
mcmmo.ability.smelting.vanillaxpboost
mcmmo.ability.swords.bleed
mcmmo.ability.swords.counterattack
mcmmo.ability.swords.serratedstrikes
mcmmo.ability.taming.beastlore
mcmmo.ability.taming.callofthewild
mcmmo.ability.taming.environmentallyaware
mcmmo.ability.taming.fastfoodservice
mcmmo.ability.taming.gore
mcmmo.ability.taming.holyhound
mcmmo.ability.taming.sharpenedclaws
mcmmo.ability.taming.shockproof
mcmmo.ability.taming.thickfur
mcmmo.ability.unarmed.berserk
mcmmo.ability.unarmed.blockcracker
mcmmo.ability.unarmed.bonusdamage
mcmmo.ability.unarmed.deflect
mcmmo.ability.unarmed.disarm
mcmmo.ability.unarmed.irongrip
mcmmo.ability.woodcutting.doubledrops
mcmmo.ability.woodcutting.leafblower
mcmmo.ability.woodcutting.treefeller
mcmmo.bypass.arcanebypass
mcmmo.bypass.hardcoremode
mcmmo.chat.adminchat
mcmmo.chat.partychat
mcmmo.commands.acrobatics
mcmmo.commands.addlevels
mcmmo.commands.addlevels.others
mcmmo.commands.addxp
mcmmo.commands.addxp.others
mcmmo.commands.archery
mcmmo.commands.axes
mcmmo.commands.excavation
mcmmo.commands.fishing
mcmmo.commands.hardcore
mcmmo.commands.hardcore.modify
mcmmo.commands.hardcore.toggle
mcmmo.commands.herbalism
mcmmo.commands.inspect
mcmmo.commands.inspect.far
mcmmo.commands.inspect.offline
mcmmo.commands.mcability
mcmmo.commands.mcability.others
mcmmo.commands.mcgod
mcmmo.commands.mcgod.others
mcmmo.commands.mchud
mcmmo.commands.mcmmo.description
mcmmo.commands.mcmmo.help
mcmmo.commands.mcnotify
mcmmo.commands.mcpurge
mcmmo.commands.mcrank
mcmmo.commands.mcrank.others
mcmmo.commands.mcrank.others.far
mcmmo.commands.mcrank.others.offline
mcmmo.commands.mcrefresh
mcmmo.commands.mcrefresh.others
mcmmo.commands.mcremove
mcmmo.commands.mcstats
mcmmo.commands.mctop
mcmmo.commands.mctop.acrobatics
mcmmo.commands.mctop.archery
mcmmo.commands.mctop.axes
mcmmo.commands.mctop.excavation
mcmmo.commands.mctop.fishing
mcmmo.commands.mctop.herbalism
mcmmo.commands.mctop.mining
mcmmo.commands.mctop.repair
mcmmo.commands.mctop.smelting
mcmmo.commands.mctop.swords
mcmmo.commands.mctop.taming
mcmmo.commands.mctop.unarmed
mcmmo.commands.mctop.woodcutting
mcmmo.commands.mining
mcmmo.commands.mmoedit
mcmmo.commands.mmoedit.others
mcmmo.commands.mmoupdate
mcmmo.commands.party
mcmmo.commands.party.accept
mcmmo.commands.party.create
mcmmo.commands.party.disband
mcmmo.commands.party.expshare
mcmmo.commands.party.help
mcmmo.commands.party.info
mcmmo.commands.party.invite
mcmmo.commands.party.itemshare
mcmmo.commands.party.join
mcmmo.commands.party.kick
mcmmo.commands.party.lock
mcmmo.commands.party.owner
mcmmo.commands.party.password
mcmmo.commands.party.quit
mcmmo.commands.party.rename
mcmmo.commands.party.unlock
mcmmo.commands.ptp
mcmmo.commands.ptp.accept
mcmmo.commands.ptp.acceptall
mcmmo.commands.ptp.toggle
mcmmo.commands.ptp.world.all
mcmmo.commands.repair
mcmmo.commands.skillreset
mcmmo.commands.skillreset.acrobatics
mcmmo.commands.skillreset.archery
mcmmo.commands.skillreset.axes
mcmmo.commands.skillreset.excavation
mcmmo.commands.skillreset.fishing
mcmmo.commands.skillreset.herbalism
mcmmo.commands.skillreset.mining
mcmmo.commands.skillreset.others
mcmmo.commands.skillreset.others.acrobatics
mcmmo.commands.skillreset.others.archery
mcmmo.commands.skillreset.others.axes
mcmmo.commands.skillreset.others.excavation
mcmmo.commands.skillreset.others.fishing
mcmmo.commands.skillreset.others.herbalism
mcmmo.commands.skillreset.others.mining
mcmmo.commands.skillreset.others.repair
mcmmo.commands.skillreset.others.smelting
mcmmo.commands.skillreset.others.swords
mcmmo.commands.skillreset.others.taming
mcmmo.commands.skillreset.others.unarmed
mcmmo.commands.skillreset.others.woodcutting
mcmmo.commands.skillreset.repair
mcmmo.commands.skillreset.smelting
mcmmo.commands.skillreset.swords
mcmmo.commands.skillreset.taming
mcmmo.commands.skillreset.unarmed
mcmmo.commands.skillreset.woodcutting
mcmmo.commands.smelting
mcmmo.commands.swords
mcmmo.commands.taming
mcmmo.commands.unarmed
mcmmo.commands.vampirism
mcmmo.commands.vampirism.modify
mcmmo.commands.vampirism.toggle
mcmmo.commands.woodcutting
mcmmo.commands.xplock
mcmmo.commands.xplock.acrobatics
mcmmo.commands.xplock.archery
mcmmo.commands.xplock.axes
mcmmo.commands.xplock.excavation
mcmmo.commands.xplock.fishing
mcmmo.commands.xplock.herbalism
mcmmo.commands.xplock.mining
mcmmo.commands.xplock.repair
mcmmo.commands.xplock.smelting
mcmmo.commands.xplock.swords
mcmmo.commands.xplock.taming
mcmmo.commands.xplock.unarmed
mcmmo.commands.xplock.woodcutting
mcmmo.commands.xprate
mcmmo.commands.xprate.reset
mcmmo.commands.xprate.set
mcmmo.item.chimaerawing
mcmmo.motd
mcmmo.party.friendlyfire
mcmmo.perks.activationtime.eightseconds
mcmmo.perks.activationtime.fourseconds
mcmmo.perks.activationtime.twelveseconds
mcmmo.perks.cooldowns.halved
mcmmo.perks.cooldowns.quartered
mcmmo.perks.cooldowns.thirded
mcmmo.perks.lucky.acrobatics
mcmmo.perks.lucky.archery
mcmmo.perks.lucky.axes
mcmmo.perks.lucky.excavation
mcmmo.perks.lucky.fishing
mcmmo.perks.lucky.herbalism
mcmmo.perks.lucky.mining
mcmmo.perks.lucky.repair
mcmmo.perks.lucky.smelting
mcmmo.perks.lucky.swords
mcmmo.perks.lucky.taming
mcmmo.perks.lucky.unarmed
mcmmo.perks.lucky.woodcutting
mcmmo.perks.xp.150percentboost
mcmmo.perks.xp.50percentboost
mcmmo.perks.xp.double
mcmmo.perks.xp.quadruple
mcmmo.perks.xp.triple
mcmmo.tools.updatecheck

```