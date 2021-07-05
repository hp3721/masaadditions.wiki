# TweakerooAdditions
## **Warning: This mod will modify your Tweakeroo configuration file. It is recommended to create a backup of your configuration file before using.**

## Configuration Options
### blockBreakingParticleLimit
This controls the maximum number of block breaking particles produced per block broken if `tweakBlockBreakingParticleTweaks` is enabled. The default in vanilla is 64 particles per block. Ported from [1.12 Tweakeroo](https://github.com/maruohon/tweakeroo/tree/liteloader_1.12.2).
* Category: `Generic`
* Type: `Integer`
* Default Value: `8`
* Minimum Value: `1` 
* Maximum Value: `1024`

### blockBreakingParticleScale
This is just an extra option for some fun looking block breaking particles. Works if you have `tweakBlockBreakingParticleTweaks` enabled. Ported from [1.12 Tweakeroo](https://github.com/maruohon/tweakeroo/tree/liteloader_1.12.2).
* Category: `Generic`
* Type: `Double`
* Default Value: `1.0`
* Minimum Value: `0.0` 
* Maximum Value: `20.0`

### blockBreakingParticleSpeedMultiplier
This is just an extra option for some fun looking block breaking particles. Works if you have `tweakBlockBreakingParticleTweaks` enabled. Ported from [1.12 Tweakeroo](https://github.com/maruohon/tweakeroo/tree/liteloader_1.12.2).
* Category: `Generic`
* Type: `Double`
* Default Value: `1.0`
* Minimum Value: `0.0` 
* Maximum Value: `20.0`

### clickRecipeCraft
Craft a recipe by clicking on it in the recipe book while holding `CTRL` and `SHIFT` modifier keys. Hold `ALT` modifier key to throw crafted items. This feature is originally from [UsefulMod](https://github.com/Nessiesson/UsefulMod) by [nessie](https://github.com/Nessiesson).
* Category: `Generic`
* Type: `Boolean`
* Default Value: `False`

### derpyChicken
Makes chickens always face upwards. This feature is originally from [CutelessMod](https://github.com/Nessiesson/CutelessMod) by [nessie](https://github.com/Nessiesson).
* Category: `Generic`
* Type: `Boolean`
* Default Value: `False`

### scoreboardSidebarMaxLength
This controls the maximum length of the scoreboard sidebar. The default length in vanilla is 15.
* Category: `Generic`
* Type: `Integer`
* Default Value: `15`
* Minimum Value: `1` 
* Maximum Value: `30`

### miningGhostBlockFix
Reduces ghost blocks while mining by sending use item packets on the mined block. This feature is originally from [UsefulMod](https://github.com/Nessiesson/UsefulMod) by [nessie](https://github.com/Nessiesson).
* Category: `Fixes`
* Type: `Boolean`
* Default Value: `False`

### perimeterOutlineBlocksList
The block types checked by `tweakPerimeterWallDigHelper` if enabled.
* Category: `Lists`
* Required options: Block types specified by their name id (ex: `minecraft:glowstone`)

### disableBeaconBeamRendering
Disables rendering of beacon beams.
* Category: `Disable`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### disableBossBarRendering
Disables rendering of boss bars.
* Category: `Disable`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### disableDragonEggTeleporting
Prevents player from attacking (outside of creative mode) or using dragon eggs.
* Category: `Disable`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### disableFlowerBlockModelOffset
Disables the XZ offsetting of the flower block model. This feature is originally from [UsefulMod](https://github.com/Nessiesson/UsefulMod) by [nessie](https://github.com/Nessiesson).
* Category: `Disable`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### disableItemFrameFrameRendering
Disables rendering of item frame frames. This feature is originally from [UsefulMod](https://github.com/Nessiesson/UsefulMod) by [nessie](https://github.com/Nessiesson).
* Category: `Disable`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### disableRealmsButton
Disables the `Minecraft Realms` button on the title screen. This feature is originally from [UsefulMod](https://github.com/Nessiesson/UsefulMod) by [nessie](https://github.com/Nessiesson).
* Category: `Disable`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### disableScoreboardSidebarRendering
Disables rendering of scoreboard sidebar.
* Category: `Disable`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### disableSlimeBlockBouncing
Prevents player from bouncing on slime blocks.
* Category: `Disable`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### disableSprintingUnderwater
Prevents player from sprinting while underwater with `disableSwimming`. Note: Sprinting underwater is not possible in Vanilla Minecraft in 1.13+
* Category: `Disable`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### disableSwimming
Disables swimming while sprinting underwater.
* Category: `Disable`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### tweakBlockBreakingParticleTweaks
Allows tweaking the block breaking particles, such as reducing the number of particles produced per block broken. Set the limit in Generic -> 'Block Breaking Particle Limit'. Ported from [1.12 Tweakeroo](https://github.com/maruohon/tweakeroo/tree/liteloader_1.12.2).
* Category: `FeatureToggle`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### tweakPerimeterWallDigHelper
Prevents player from mining underneath the block types specified in the `perimeterOutlineBlocksList`.
* Category: `FeatureToggle`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### tweakOneHitKill
Enables one hit killing attacked living entities if player is in creative. Requires operator permission to use the /kill command.
* Category: `FeatureToggle`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### tweakItemNameCopy
Sets item name in anvil to string stored in clipboard.
* Category: `FeatureToggle`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### tweakRespawnOnDeath
Enables automatic respawning on death. This feature is originally from [UsefulMod](https://github.com/Nessiesson/UsefulMod) by [nessie](https://github.com/Nessiesson).
* Category: `FeatureToggle`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### blinkDrive
Teleports the player (using a tp command) to the location the player is looking at. Reqiures operator permission to use the /tp command. Ported from [1.12 Tweakeroo](https://github.com/maruohon/tweakeroo/tree/liteloader_1.12.2).
* Category: `Hotkeys`
* Default Hotkey: `None`

### blinkDriveYLevel
Teleports the player (using a /tp command) to the location the player is looking at, but it maintains the current y-position. Reqiures operator permission to use the /tp command. Ported from [1.12 Tweakeroo](https://github.com/maruohon/tweakeroo/tree/liteloader_1.12.2).
* Category: `Hotkeys`
* Default Hotkey: `None`

## Additional Features
* Fixes `tweakExplosionReducedParticles` so that it works as intended when Carpet Mod is present on the client and the `OptimizedExplosion` Carpet rule is enabled on the (local) server.