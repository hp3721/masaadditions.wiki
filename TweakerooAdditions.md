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

### cloudHeight
This controls the height of clouds in the Overworld dimension. Ported from [1.12 Tweakeroo](https://github.com/maruohon/tweakeroo/tree/liteloader_1.12.2).
* Category: `Generic`
* Type: `Double`
* Default Value: `128.0`
* Minimum Value: `0.0` 
* Maximum Value: `256.0`

### derpyChicken
Makes chickens always face upwards. This feature is originally from [CutelessMod](https://github.com/Nessiesson/CutelessMod) by [nessie](https://github.com/Nessiesson).
* Category: `Generic`
* Type: `Boolean`
* Default Value: `False`

### handRestockContinuous
If enabled, then hand restocking is attempted every tick, whereas normally it only happens before and after left/right clicks or in the fast block placement mode. Ported from [1.12 Tweakeroo](https://github.com/maruohon/tweakeroo/tree/liteloader_1.12.2). It is recommended to have this disabled, unless you know you will need it for some specific use case.
* Category: `Generic`
* Type: `Boolean`
* Default Value: `False`

### gridRestrictX
If enabled, then grid restriction will work along the X axis.
* Category: `Generic`
* Type: `Boolean`
* Default Value: `True`

### gridRestrictY
If enabled, then grid restriction will work along the Y axis.
* Category: `Generic`
* Type: `Boolean`
* Default Value: `True`

### gridRestrictZ
If enabled, then grid restriction will work along the Z axis.
* Category: `Generic`
* Type: `Boolean`
* Default Value: `True`

### scoreboardSidebarMaxLength
This controls the maximum length of the scoreboard sidebar. The default length in vanilla is 15.
* Category: `Generic`
* Type: `Integer`
* Default Value: `15`
* Minimum Value: `1` 
* Maximum Value: `30`

### skyTimeOverride
The day time to use when overriding the time used for rendering the sky if `tweakOverrideSkyTime` is enabled.
* Category: `Generic`
* Type: `Integer`
* Default Value: `0`
* Minimum Value: `0` 
* Maximum Value: `24000`

### windowTitleOverride
The title used to override the default instance window title if `tweakOverrideWindowTitle` is enabled.
* Category: `Generic`
* Type: `String`
* Default Value: `""`

### miningGhostBlockFix
Reduces ghost blocks while mining by sending use item packets on the mined block. This feature is originally from [UsefulMod](https://github.com/Nessiesson/UsefulMod) by [nessie](https://github.com/Nessiesson).
* Category: `Fixes`
* Type: `Boolean`
* Default Value: `False`

### perimeterOutlineBlocksList
The block types checked by `tweakPerimeterWallDigHelper` if enabled.
* Category: `Lists`
* Type: `String List`
* Required options: Block types specified by their name id (ex: `minecraft:glowstone`)

### preventAttackEntitiesList
The entity types checked by `tweakPreventAttackEntities` if enabled.
* Category: `Lists`
* Type: `String List`
* Required options: Entity types specified by their name id (ex: `minecraft:villager`)

### disableBeaconBeamRendering
Disables rendering of beacon beams.
* Category: `Disable`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### disableBedExplosions
Prevents player from using beds while in the Nether or End which would cause the bed to explode. See this [GitHub issue](https://github.com/maruohon/tweakeroo/issues/224) for more info.
* Category: `Disable`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### disableBlockAttackedParticles
Removes block particles that are rendered on sides of blocks when attacked.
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
Prevents player from attacking (outside of creative mode) or using dragon eggs while not shifting.
* Category: `Disable`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### disableFarmlandMaking
Disables making farmland with a hoe. **Fast right click is disabled while this is enabled.**
* Category: `Disable`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### disableFootstepParticles
Removes players' footstep particles.
* Category: `Disable`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### disableHoneyBlockSlowdown
Removes the slowdown from walking on honey blocks. Inspired by this [GitHub pull request](https://github.com/maruohon/tweakeroo/pull/218) by [Kerb](https://github.com/kerbaras).
* Category: `Disable`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### disableHoneyBlockJumping
Prevents player from jumping while on honey blocks. Inspired by this [GitHub pull request](https://github.com/maruohon/tweakeroo/pull/218) by [Kerb](https://github.com/kerbaras).
* Category: `Disable`
* Type: `Boolean`
* Default Value: `True`
* Default Hotkey: `None`

### disableItemFrameFrameRendering
Disables rendering of item frame frames. This feature is originally from [UsefulMod](https://github.com/Nessiesson/UsefulMod) by [nessie](https://github.com/Nessiesson).
* Category: `Disable`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### disableOtherPlayerRendering
Disables rendering of other players.
* Category: `Disable`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### disablePathMaking
Disables making path blocks with a shovel.
* Category: `Disable`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### disablePlantBlockModelOffset
Disables the random XZ offsetting of plant block models. Toggling this feature reloads the renderer. This feature is originally from [UsefulMod](https://github.com/Nessiesson/UsefulMod) by [nessie](https://github.com/Nessiesson).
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

### disableSleepingNotification
Prevents the sleeping status from being displayed in the action bar.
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

### disableSnowLayerStacking
Prevents player from placing multiple snow layers in a block.
* Category: `Disable`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### disableSprintingUnderwater
Prevents player from sprinting while underwater with `disableSwimming`. Note: Sprinting underwater is not possible in Vanilla Minecraft in 1.13+. **Also, prevents player from sprinting in one block tall water with the Permanent Sprint tweak, which is not possible in Vanilla, if enabled. See this [GitHub issue](https://github.com/maruohon/tweakeroo/issues/214) for more info.**
* Category: `Disable`
* Type: `Boolean`
* Default Value: `true`
* Default Hotkey: `None`

### disableStuckArrowsRendering
Disables rendering of stuck arrows.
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

### tweakAlwaysRenderBarrierParticles
Barrier block particles will always be rendered regardless of the player's current gamemode and held item if enabled.
* Category: `FeatureToggle`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### tweakBlockBreakingParticleTweaks
Allows tweaking the block breaking particles, such as reducing the number of particles produced per block broken. Set the limit in Generic -> 'Block Breaking Particle Limit'. Ported from [1.12 Tweakeroo](https://github.com/maruohon/tweakeroo/tree/liteloader_1.12.2).
* Category: `FeatureToggle`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### tweakForceSwapGear
Allows the player to equip an armor piece in their main hand by right clicking while sneaking even if the player already has armor in the respective armor slot. This also works with elytras.
* Category: `FeatureToggle`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### tweakInsaneBlockBreakingParticles
Changes block breaking particles to have no gravity and increased velocity. This feature is originally from [UsefulMod](https://github.com/Nessiesson/UsefulMod) by [nessie](https://github.com/Nessiesson).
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

### tweakLlamaSteering
Allows the player to control Llamas while riding them. Ported from [1.12 Tweakeroo](https://github.com/maruohon/tweakeroo/tree/liteloader_1.12.2).
* Category: `FeatureToggle`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### tweakMovementHold
Emulates holding down the movement keys that were currently pressed when the tweak is enabled.
* Category: `FeatureToggle`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### tweakNameTagPiglins
Only allows player to use name tags on adult piglins holding swords.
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

### tweakOverrideSkyTime
Overrides the day time used for rendering the sky. Inspired by `tweakDayCycleOverride` in [Tweakfork](https://github.com/Andrews54757/tweakfork) by [Andrews54757](https://github.com/Andrews54757). Unlike `tweakDayCycleOverride`, this tweak allows you to see the actual time through mods such as MiniHUD or by using the Clock item.
* Category: `FeatureToggle`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### tweakOverrideWindowTitle
Replaces the current window title with the string specified in the `windowTitleOverride` generic config.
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

### tweakPreventAttackEntities
Prevents player from attacking entities with the entity types specified in the `preventAttackEntitiesList`.
* Category: `FeatureToggle`
* Type: `Boolean`
* Default Value: `False`
* Default Hotkey: `None`

### tweakRainbowLeaves
Makes leaves more colorful. This feature is originally from [UsefulMod](https://github.com/Nessiesson/UsefulMod) by [nessie](https://github.com/Nessiesson).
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
Teleports the player (using a /tp command) to the location the player is looking at. Requires operator permission to use the /tp command. Ported from [1.12 Tweakeroo](https://github.com/maruohon/tweakeroo/tree/liteloader_1.12.2).
* Category: `Hotkeys`
* Default Hotkey: `None`

### blinkDriveYLevel
Teleports the player (using a /tp command) to the location the player is looking at, but it maintains the current y-position. Requires operator permission to use the /tp command. Ported from [1.12 Tweakeroo](https://github.com/maruohon/tweakeroo/tree/liteloader_1.12.2).
* Category: `Hotkeys`
* Default Hotkey: `None`

## Additional Features
* Fixes `tweakExplosionReducedParticles` so that it works as intended when Carpet Mod is present on the client and the `OptimizedExplosion` Carpet rule is enabled on the (local) server.
* Fixes `disableSlimeBlockSlowdown` not working properly whenever restarting the client after toggling them. See this [GitHub issue](https://github.com/maruohon/malilib/issues/25) for more info.
    * The same hack-fix is used to ensure this add-on's `disableHoneyBlockSlowdown` and `disableHoneyBlockJumping` features work properly whenever restarting the client after toggling them.
* Removes the unused `Placement stuff` tab button in the [Tweakeroo](https://github.com/maruohon/tweakeroo/tree/fabric_1.16_temp_features) menu.
* Hides the potion warnings for water breathing, when using `tweakPotionWarning`, if the player is wearing a turtle helmet. See this [GitHub issue](https://github.com/maruohon/tweakeroo/issues/10) for more info.