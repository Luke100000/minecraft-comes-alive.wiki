The configuration file is available under `.minecraft/config/mca.json`. Delete the file to reset the config. The config is not protected from invalid inputs, if the game crashes, redo what you did. This documentation is not complete, fields which are self explanatory are excluded.

```java
// Overwrite newly spawned villagers
"overwriteOriginalVillagers": true,
"overwriteOriginalZombieVillagers": true,

// Chances are usually given in percentages
"chanceToHaveTwins": 2,

// Time is usually given in ticks, with 20 ticks per second and a Minecraft day of 24000 ticks
"babyItemGrowUpTime": 24000,
"villagerMaxAgeTime": 192000,

// Whenever villagers are stuck, they could teleport. Disabled as it may cause villagers disapearing
"allowVillagerTeleporting": false,
"villagerMinTeleportationDistance": 144.0,

// Villagerr percentage with biome-independent skin color
"immigrantChance": 20,

// The chance a villager has one trait, with exponential less chance to have more
"traitChance": 0.25,
"traitInheritChance": 0.5,

// For every n hearts, you may hit a villager without having guards attack you
"heartsForPardonHit": 30,
"pardonPlayerTicks": 1200,

// If guards should attack all Monsters. Can be helpful in modded environments, can also cause Guards to attack passive monsters. Fine tune with the priority list.
"guardsTargetMonsters": false,

// Voices enable sound in general, vanilla voices use the vanilla sounds instead of the new
"useVoices": false,
"useVanillaVoices": false,

// Each interaction adds one fatigue, with each fatigue making the next interaction harder
"interactionChanceFatigue": 1,
"interactionFatigueCooldown": 4800,

// Trading level increases max health
"villagerHealthBonusPerLevel": 5,

// Use the vanilla models
"useSquidwardModels": false,

// Every n villager will become a guard
"guardSpawnRate": 6,

// Control the amount of taxes villager provide, 0 disables them
"taxesFactor": 0.5,

// Once a minute, the village is updated. 5% of each update marriages or births happen.
"marriageChance": 5,
"childrenChance": 5,

// Bounty hunters Attack you once a day if you have a bad reputation (bountyHunterThreshold)
"bountyHunterInterval": 24000,
"bountyHunterThreshold": -5,

// Villagers remember their last gift and will respond less happy about repetitions.
// The formula is occurrences * giftDesaturationFactor * max(satisfaction, 0) ^ giftDesaturationExponent
// That means, each occurrence decreases satisfaction by 0.5, but the more expensive the gift, the smaller this impact is (as the exponent is smaller than 1)
// giftSatisfactionFactor then multiplies satisfaction to get the actual heart impact
"giftDesaturationQueueLength": 16,
"giftDesaturationFactor": 0.5,
"giftDesaturationExponent": 0.85,
"giftSatisfactionFactor": 0.33,

// How much a gift will influence the mood
"giftMoodEffect": 0.5f,
"baseGiftMoodEffect": 2,
"giftDesaturationReset": 24000,

// Bigger buildings may cause small lag spikes on a rescan
"maxBuildingSize": 8192,
"maxBuildingRadius": 320,

// Grim reaper altar min pillar size
"minPillarHeight": 2,

// Chopping-chore max tree height, validgiftMoodEffect logs and valid tree-bottom-blocks
"maxTreeHeight": 8,
"maxTreeTicks": {
  "#minecraft:logs": 60
},
"validTreeSources": [
  "minecraft:grass_block",
  "minecraft:dirt"
],

// Detailed control over the initial destiny screen
"launchIntoDestiny": true, // Launch into it when a new player joins
"allowDestinyCommandOnce": true, // Allow to modify your destiny via command once
"allowDestinyCommandMoreThanOnce": false, // Allow to redo your destiny whenever you want
"allowDestinyTeleportation": true, // Allow teleportation, e.g. the last pages on the destiny
"enableVillagerPlayerModel": true, // Allow players to look like villagers
"forceVillagerPlayerModel": false, // Force them to look like villagers (the player button is not available)
"allowPlayerEditor": true, // Allow to reopen the editor (will only show name, gender, etc, as clothing and hair are changable via items)
public boolean useModernUSANamesOnly = false; // use names as in pre 7.3.2 instead of international names

// A detailed priority list of targets guards will attack
// Negative means ignore
// The higher, the more dangerous, the higher the priority
"guardsTargetEntities": {
  "minecraft:creeper": -1,
  "minecraft:drowned": 2,
  "minecraft:evoker": 3,
  "minecraft:husk": 2,
  "minecraft:illusioner": 3,
  "minecraft:pillager": 3,
  "minecraft:ravager": 3,
  "minecraft:vex": 0,
  "minecraft:vindicator": 4,
  "minecraft:zoglin": 2,
  "minecraft:zombie": 4,
  "minecraft:zombie_villager": 3,
  "minecraft:spider": 0,
  "minecraft:skeleton": 0,
  "minecraft:slime": 0,
  "mcafemale_zombie_villager": 3,
  "mcamale_zombie_villager": 3
},

// Currently only used to define valid places to teleport on
"villagerPathfindingBlacklist": [
  "#minecraft:climbable",
  "#minecraft:fence_gates",
  "#minecraft:fences",
  "#minecraft:fire",
  "#minecraft:portals",
  "#minecraft:slabs",
  "#minecraft:stairs",
  "#minecraft:trapdoors",
  "#minecraft:walls"
]