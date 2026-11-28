# Triggers
## Programming

### Pause
Pauses trigger execution for a given amount of time.
```json
&pause=ms
```
**ms***(number)*
: Time in milliseconds to wait before preceding.

### With
Targets the following triggers on the given entity.
```json
&with=targetname
```
**targetname***(string)*
: New target name.
**Default**: Re-targets the player.

### Variable
Updates the variable.
```json 
&var[name]=value
```
**name***(string)*
: **REQUIRED**: Name of the variable.

**value***(string)*
: New value of the variable.

### Map Variable
Updates the map variable.
```json
&mapvar[name]=value
```
**name***(string)*
: **REQUIRED**: Name of the map variable.

**value***(string)*
: New value of the map variable.

### Event Variable
Updates the event variable.
```json
&ev[name]=value
```
**name***(string)*
: **REQUIRED**: Name of the event variable.

**value***(string)*
: New value of the event variable.

## Entity Manipulation
### Freeze
Freezes the target and prevents player input.
```json
&freeze=target
```
**target***(string)*
: Target to freeze.
**Default**: Player

### Unfreeze
Unfreezes the target and allows player input.
```json
&unfreeze=target
```
**target***(string)*
: Target to unfreeze.
**Default**: Player

### Destroy
Unfreezes the target and allows player input.
```json 
&destroy=target
```
**target***(string)*
: Target to destroy.
**Default**: The current target.

### Jump
Causes the target to jump.
```json
&jump=height[,silent]
```
**height***(number)*
: Number of pixels the target will jump by.
**Default**: 8 pixels.

**silent***(number | yes | no)*
: If `1` or `yes` or `true`, the jump should not produce a sound effect.
**Default**: `false`.

### Direction
Causes the target to face the given direction.
```json title="&direction" 
&direction=u or &direction=up
&direction=d or &direction=down
&direction=l or &direction=left
&direction=r or &direction=right
&direction=npc
```
**direction***(string)*
: The name of the direction the target will face. Using `direction=npc` will cause the target to face the named npc (or the player using `&direction=player`).

### Freeze Direction
Causes the target to freeze in the given direction regardless of motion. The player can still control their character. Example: climbing down a ladder.
freeze-direction
```json title="&direction" 
&freeze-direction=yes
&freeze-direction=no
```
**freeze***(yes | no)*
: If yes, freeze the player. If no, unfreeze the player.

### Path
Moves the target along the given path.
```json
&path=path
```
**path***(path)*
: Path for the target to follow.
**Default**: Unsets the current path.

In addition to those listed under [the path datatype](<https://pokengine.readthedocs.io/en/latest/Using_This_Guide/understanding-datatypes/#paths>), you can limit the directions. For example,

`&path=0dx0lx0u`

lets the npc randomly look down, left, or up (but not right).

### Speed
Sets the targets speed. Can be used on the player.
```json
&speed=percentage
```
**percentage***(percentage)*
: Percentage of normal speed. Use `50` for half speed or `200` for double speed.
**Default**: 100

!!! note "Followers"

    By default, allies will use their leader's speed rather than this value. As an example, if you try
    ```json
    with=ally&speed=200&path=5d,5u
    ```
    the ally will move with a speed of 100% because the player moves with a speed of 100%. To allow followers to have a different speed than their leader, set the `follow_speed` variable to zero:
    ```json
    mapvar[follow_speed]=0&with=ally&speed=200
    ```

### Frequency
Sets the targets frequency of movement (in movements per second).
```json
&frequency=num
&freq=num
```
**num***(any positive number)*
: Number of times per second to move. For example, `&freq=2` (fast) or `&freq=0.5` (slow). **Default**: 1

!!! note "Usage"

    To set this value for an npc, the suggested usage is to give them a roaming area and then set the frequency once on load:
    ```json
    %random%=npc(01olvbxq,down,3x4)
    if onload
       execute(with=%random%&frequency=0.75)
    ```

### Icon Bubbles
Places an animated icon bubble above the targets head. Can be used on the player.
```json 
&icon=id[,stay[,silent]]
```
**id***(number)*
: Icon ID to display.

**stay***(number)*
: If 1, the icon does not disappear. Default: 0.

**silent***(string)*
: If `silent`, the icon plays without the sound effect. Defaults to nothing (plays sfx).

**Default**: Removes any icon.

**Usage**: 

Create a permanent icon without playing sound: `&icon=13,1,silent`

Remove any icons from the target: `&icon`

Icon Name | ID | Symbol
------------|-------------|-------------
Exclamation | 1 | ![alt text](../assets/emoticons/exclamationicon.png)
Ellipses | 2 | ![alt text](../assets/emoticons/ellipsesicon.png)
Smiley Face | 3 | ![alt text](../assets/emoticons/smileyfaceicon.png)
Music Note | 4 | ![alt text](../assets/emoticons/musicnoteicon.png)
Comma | 5 | ![alt text](../assets/emoticons/commaicon.png)
Joyful Face | 6 | ![alt text](../assets/emoticons/joyfulfaceicon.png)
Heart | 7 | ![alt text](../assets/emoticons/hearticon.png)
Sad Face| 8 | ![alt text](../assets/emoticons/sadfaceicon.png)
Smiling Face with Open Mouth | 9 | ![alt text](../assets/emoticons/smileopenicon.png)
Fish Icon | 10 | ![alt text](../assets/emoticons/fishicon.png)
Angry Face | 11 | ![alt text](../assets/emoticons/angryfaceicon.png)
Battle | 12 | ![alt text](../assets/emoticons/battleicon.png)
Haha | 13 | ![alt text](../assets/emoticons/hahaicon.png)
No. 1 | 14 | ![alt text](../assets/emoticons/1icon.png)
No. 2 | 15 | ![alt text](../assets/emoticons/2icon.png)
No. 3 | 16 | ![alt text](../assets/emoticons/3icon.png)
No. 4 | 17 | ![alt text](../assets/emoticons/4icon.png)
No. 5 | 18 | ![alt text](../assets/emoticons/5icon.png)
Poisoned | 19 | ![alt text](../assets/emoticons/poisonedicon.png)
Surprised Face | 20 | ![alt text](../assets/emoticons/surpriseicon.png)
Shaking Head | 21 |![alt text](../assets/emoticons/shakingheadicon.png)
Question Mark | 22 |![alt text](../assets/emoticons/questionmarkicon.png)
Asleep | 23 | ![alt text](../assets/emoticons/asleepicon.png)
Sweat Drop | 24 | ![alt text](../assets/emoticons/sweaticon.png)
Skull (Dead) | 25 | ![alt text](../assets/emoticons/skullicon.png)
Big Red Exclamation Mark | 26 | ![alt text](../assets/emoticons/redexclaimicon.png)
Spectating Eye | 27 | ![alt text](../assets/emoticons/spectateicon.png)
Crying/Screaming | 28 | ![alt text](../assets/emoticons/cryicon.png)
Egg | 29 | ![alt text](../assets/emoticons/eggicon.png)
Flight Icon | 30 | ![alt text](../assets/emoticons/flighticon.png)
Spanish Flag | 31 | ![alt text](../assets/emoticons/spanishflagicon.png)
Star No 1 | 32 | ![alt text](../assets/emoticons/star1icon.png)
Star No 2 | 33 | ![alt text](../assets/emoticons/star2icon.png)
Star No 3 | 34 | ![alt text](../assets/emoticons/star3icon.png)
Star No 4 | 35 | ![alt text](../assets/emoticons/star4icon.png)
Star No 5 | 36 | ![alt text](../assets/emoticons/star5icon.png)
Quest (Not Started) | 37 | ![alt text](../assets/emoticons/questnotstartedicon.png)
Quest (In Progress) | 38 | ![alt text](../assets/emoticons/questinprogressicon.png)
Quest (Completed) | 39 | ![alt text](../assets/emoticons/questcompletedicon.png)
Healer | 40 | ![alt text](../assets/emoticons/healericon.png)
Shop | 41 | ![alt text](../assets/emoticons/shopicon.png)
TM | 42 | ![alt text](../assets/emoticons/tmicon.png)
French Flag | 43 | ![alt text](../assets/emoticons/frenchflagicon.png)
Gift | 44 | ![alt text](../assets/emoticons/gifticon.png)
Quest Star | 45 | ![alt text](../assets/emoticons/queststaricon.png)

### XY Coordinates
Instantly warps the target to the specified coordinates on the current map.
```json
&xy=x,y
```
**x***(number)*
: X-coordinate to warp to.

**y***(number)*
: Y-coordinate to warp to.

### Moveto Coordinates
Moves the target to the specified coordinates on the current map by taking the straight-line path.
```json
&moveto=x,y,direction
```
**x***(number)*
: X-coordinate to move to.

**y***(number)*
: Y-coordinate to move to.

**direction***(string)*
: Direction to face while moving.

**Default**: Current Direction

### Spectate Area
Opens a menu to spectate nearby battles within a specified radius. Useful for stadium-esque areas.
```json
&spectatearea=x,y,radius
```

**x** *(number)*
: The X coordinate of the center point to search for battles.

**y** *(number)*
: The Y coordinate of the center point to search for battles.

**radius** *(number)*
: The search radius in pixels to look for active battles.

**Default**: 80

#### Examples

Spectate battles near coordinates (100, 200):
```json
&spectatearea=100,200
```

Spectate battles within 150 pixels of (100, 200):
```json
&spectatearea=100,200,150
```

**Notes**: This command only works when the player is free (not battling or already spectating). If multiple battles are found, the player will be presented with a menu to choose which battle to spectate. If no battles are found in the area, a message will indicate that no battles are currently happening.

### Follow
Forces the current target to follow another target.
```json 
&follow=target
```
**target***(string)*
: Specify the target to follow.

**Default**: Unfollows.

### Behind Player
Puts the current target behind the player.
```json
&behindplayer
```
### Outfit
Sets the target’s skin.
```json
&outfit=skin
```
**skin***(skinid)*
: Specify the skin ID for the target to change to.

### Delete Outfit
Removes a specific skin from the player's collection.
```json
&deleteskin=skinid
```

**skinid** *(string)*
: The ID of the skin to delete from the player's inventory.

**Notes**: The skin will only be deleted if the player currently owns it.

### Dye
Unlocks and/or equips outfit color variants for the player.
```json
&dye=color1,color2,...
```

**color** *(color name)*
: Name of the dye color to unlock. Can specify multiple colors separated by commas. Options are `red`, `grey`, `gray`, `orange`, `yellow`, `pink`, `green`, `lightblue`, `darkblue`, `purple`, and `teal`.

**silent**
: Suppresses the unlock notification and sound effect. Only applies to colors after the first one in the list.

**equip**
: Automatically equips the next color specified after this keyword.

**all**
: Unlocks all available dye colors at once.

**deleteall**
: Removes all unlocked dyes and unequips the current dye. Used mostly for debugging.

#### Examples

Unlock a single color:
```json
&dye=lightblue
```

Unlock multiple colors:
```json
&dye=red,green,darkblue
```

Unlock and equip a color:
```json
&dye=equip,purple
```

Unlock silently (no notification):
```json
&dye=silent,yellow
```

Unlock multiple colors, announce only the first, and equip one:
```json
&dye=lightblue,silent,equip,green,teal
```
*This unlocks lightblue (with notification), green (silently and equipped), and teal (silently).*

Unlock all colors:
```json
&dye=all
```

Remove all unlocked dyes:
```json
&dye=deleteall
```

**Notes**: Color names are case-insensitive and whitespace is ignored. `gray` and `grey` are treated as equivalent. The `equip` keyword only affects the immediately following color.

### Texture
Sets the target’s texture.
```json
&texture=sprite
```
**texture***(sprite sheet)*
: Texture sprite to change to.

### Skin Color
Sets the target’s skin color.
```json
&skincolor=id
```
**id***(number)*
: Skin color ID to change to.

**Default**: 0

### Ally
Sets the target’s allies, or following entities.
```json
&ally[=ally1 [ally2 [ally3...]]]
```
**ally***(skin)*
: Overworld skin of following ally. For multiple allies, separate with spaces.

### Floating
Causes the target to float.
```json
&floating[=height]
```
**height***(number | yes)*
: Number of pixels high to float. `yes` defaults to 10 pixels.

**Default**: Stops Floating

### Falling
Causes the target to fall, optionally spinning while they fall. The target will be teleported to the top of the screen and then fall to the center of the screen, similar to how players might fall in boulder holes from one level to the next in the canonical games.
```json
&fall[=spin]
```

**Default**: Does not spin

### Rising
Causes the target to rise to the center of the screen. This is the reverse of `&fall`, and hence is most similar to the older canonical games' warp panel animations.
```json
&rise[=spin]
```

**Default**: Does not spin

### Spin
Causes the target to rapidly change directions down, left, up, right.
```json
&spin[=choice]
```
**choice***(yes | no)*
: Should the target spin?

**Default**: No

### Rotation
Causes the target's sprite to rotate in-plane clockwise, either to the specified position or at the specified rate.
```json
&rotation=[value[,speed]]
```

**value***(number)*
: If `speed` is enabled, this is the rotational speed in degrees per second. Otherwise, this is the position (in degrees) to rotate to.

**Default**: Resets the rotation to zero

**Usage:**
```json
&rotation=90
```
![alt text](assets/rotationpos.gif)

```json
&rotation=90,speed
```
![alt text](assets/rotationspeed.gif)

!!! note "Use Wisely!"

    This is intended to animate rotating sprites such as windmills (so you don't have to create 30 frames for a fluid animation). Using it to rotate sprites such as the player is discouraged.

### Solid
Turns the target solid.
```json
&solid[=choice]
```
**choice***(yes | no)*
: Should the target be solid?

**Default**: No

### Print
Creates a fading trail behind the target.
```json
&print[=type]
```
**choice***(yes | no)*
: Type of trail to draw.

**Default**: No trail

### Outline
Creates a fading trail behind the target.
```json
&outline[=color]
```
**color***(rgb)*
: Draws a colored outline around the target.

**Default**: Removes Outline

### Color
Sets the glow color of the target.
```json
&color[=color]
```
**color***(rgb)*
: Glow color. Three RGB values separated by commas.

**Default**: Removes glow color

### Glide
Causes the target to glide, which removes the target’s walking animation.
```json
&glide[=choice]
```
**choice***(yes / no)*
: Should the target glide?

**Default**: No

### Walk Through Walls
Causes the target to walk through walls.
```json
&wtw[=choice]
```
**choice***(yes / no)*
: Should the target walk through walls?

**Default**: No

### Repel
Causes the target to repel wild Pokémon encounters.
```json
&repel[=choice]
```
**choice***(yes / no)*
: Should the target have repel activated?

**Default**: No

### Depth
Sets the depth of the target. See also [Depth (data type)](<https://pokengine.readthedocs.io/en/latest/Using_This_Guide/understanding-datatypes/#depth>).
```json
&depth[=z]
```
**z***(depth)*
: Target’s new depth. Accepted formats are:

 - `fore`
   - This has a depth of zero on the `fore` layer
 - `fore+16`
 - `fore-16`
 - `16`			
   - This goes to the "map" layer
 - `+16`
 - `-16`
 - `[empty]`	
   - map layer at zero depth

**Default**: 0

### Opacity
Sets the target’s opacity.
```json
&opacity[=percentage]
```
**percentage***(percentage)*
: Target’s opacity.

**Default**: 100

### Fading Out/In
Causes the target's opacity to fade either out to 0 or in to 100 over time.
```json
&fade[=outOrIn[,speed]]
```
**outOrIn***(string)*
: Either `out` (default) or `in`

**speed***(number)*
: The speed at which the fading occurs. Default is 0.05 (in somewhat arbitrary units).

### Untile
Removes a target’s `ontile` activation, allowing it to trigger an `ontile` condition again without needing to move.
```json
&untile[=target]
```
**target***(string)*
: Target to impact.

**Default**: Current Target

### Unspot
Resets a target who has spotted the player.
```json
&unspot[=target]
```
**target***(string)*
: Target to impact.

**Default**: Current Target

## Sprite Manipulation

### Animate
Forces the target to animate. If the target is an NPC, it will force it to perform its walk animation.
```json
&animate[=percentage]
```
**percentage***(percentage)*
: Percentage of the normal speed to animate at.

**Default**: 100

### Frame
Forces the target to pause on the given frame number.
```json
&animate[=percentage]
```
**frame***(number)*
: Frame number to pause on.

**Default**: 0

### Sprite
Adds a new (potentially animated) sprite to the map. See `animation()`.
```json
&sprite[name]=x,y,file,depth,image_x,image_y,image_width,image_height,frames,speed,loop,unsynced
```

### Shadow
Adds or removes a shadow from the target. See also [`shadow` (entity property)](<https://pokengine.readthedocs.io/en/latest/Code_Library/entities/#shadow>).
```json
&shadow[=choice]
```
**choice***(yes / no)*
: Should the target have a shadow?

## Player Events

### Warp
Warps the player to a spawn point on a different map.
```json
&warp=map,spawn
```
**map***(number)*
: Map ID to warp to.

**spawn***(number)*
: Spawn ID to warp to.

### Textbox
Displays a textbox, separate to `msg`.
```json
&textbox[=text]
```
**text***(string)*
: Destroys the current textbox

### Answers
Gives the player one or more answers to select. Answers should be separated by commas.
```json
&answers=answer1[,answer2,...]
```
**answer***(string)*
: A single answer.

### Textbox Nametags
Options for dynamically controlling the nametags in textboxes. See also [NPC Nametags](<https://pokengine.readthedocs.io/en/latest/HowTo_Guides/msg-and-textboxes/#npc-nametags>).
```json
&nametag=value[,color]
```
**value***(yes | no | string)*
: Either `yes`, `no`, or the name you want displayed.

- If `yes` (default), the cached nametag is restored (if any exists).
- If `no`, it caches the previous nametag (if any) and turns off the nametag display.
- If any other string is given, it caches the previous nametag (if any) and displays the new name.

**Example**

```json
%random%=npc(01fz5kw8)
%random%.msg(<name:Jimmy,yellow>Hi.|Jimmy looks at you suspiciously...|Can I help you?|JIMMY!!!!!|....Uh-oh...)&nametag=no&|nametag=yes&|with=%random%&icon=1&nametag=Barb,pink&|nametag=yes
```

1. Jimmy starts out with a nametag.
2. `&nametag=no` turns off Jimmy's nametag.
3. `&nametag=yes` restores Jimmy's original nametag
4. `with=%random%&icon=1&nametag=Barb,pink` puts a `!` over Jimmy's head and changes the nametag to `Barb` in pink.
    - Changing the nametag like this does not change what the "original" nametag was (`Jimmy` in yellow).
5. `&nametag=yes` restores Jimmy's original nametag.

![alt text](assets/nametagex.gif)

!!! note
    
    This trigger only executes when the textbox is active. When the textbox is inactive, the `&nametag` trigger changes the visibility of the overworld nametags (above the player's head). See also [Overworld Nametags](<https://pokengine.readthedocs.io/en/latest/Code_Library/triggers/#overworld-nametags>).

### Battle
Initiates a battle. 
```json
&battle=id
```
**id***(number)*
: Battle ID to initiate, either the trainer's battle ID (like 3378) or a Pokémon UID (like `00xchwcw` for Mewtwo).

### No Blackout
Prevents the user from "blacking out" and heading to the Pokemon Center or defined heal point.
```json
&noblackout
```

### Answers
Gives the player one or more answers to select. Answers should be separated by commas.
```json
&answers=answer1[,answer2,...]
```
**answer***(string)*
: A single answer.

### Message
Activates a target’s `name.msg()` property without the player needing to interact with them.
```json
&msg[=target]
```
**target***(string)*
: Target to activate.

**Default**: Current Target

### Item
Gives the player an item or items.
```json
&item=item[,amount[,silent]]
```
**item***(string)*
: UID of the item. If a `list`'s name is specified instead, gives a random item in that list.

**amount***(number | string)*
: Number of items to give. Use a negative number to take items away from the player. Use `-all` to throw away all of the given item in the player's bags.

**Default**: 1

**silent***(string)*
: If `silent`, don't play the slideout animation.

**Default**: Blank (not silent)

### Use Item
Uses the given item from the player's bag (provided it exists). If this is a consumable item, it will exhaust one charge.
```json
&useitem=uid
```

**uid***(string)*
: The UID of the item to use (such as `06419qe1` for Repel).

!!! note  
    Due to the arbitrary nature of item coding, items cannot be used while a textbox is active. Code like this is possible:
    ```json
    msg(Use this Repel!)&item=06419qe1,1,silent&useitem=06419qe1
    ```
    Code where an item is used between messages is not possible:
    ```json
    msg(Use this Repel!|That's a Repel, and it's on me this time!)&item=06419qe1,1,silent&useitem=06419qe1
    ```
    In this example, the player will simply be given the Repel and the `&useitem` trigger will be ignored.


### Mon
Gives the player the generated Pokémon.
```json
&mon=pokemon
```
**pokemon***(pokemon)*
: Pokémon to give.

### Show
Shows the player a Pokémon.
```json
&show=pokemon
```
**pokemon***(pokemon))*
: Pokémon to show.

### Trade
Trades one type of Pokémon in the player’s party for a new Pokémon. See also [NPC Trades How-To](<https://pokengine.readthedocs.io/en/latest/HowTo_Guides/npc-trades/>).
```json
&trade[whom]=for_whom
```
**whom***(uid))*
: UID of the Pokémon needed to trade, such as `00u1owvp` to give away the player's Caterpie. Specify `any` to have the player choose the mon regardless of species.

**for_whom***(string))*
: The Pokémon generation string the player receives, such as `009ezcs8` for a Scraggy or `00bxxu0w,level 25;male;n Sparky` for a male level 25 Pikachu named Sparky. See also [Pokemon Generation](<https://pokengine.readthedocs.io/en/latest/Code_Library/pokemon-generation/>). Notably, if you don't specify the level the traded mons will have matching levels.

### Giveaway
Gives away one Pokémon forever, removing it from the player’s party
```json
&giveaway=whom
```
**whom***(pokemon))*
: Type of Pokémon able to be given away.

### Money
Adds money to the player’s wallet.
```json
&money=amount
```
**amount***(number))*
: Amount of money to add. Use a negative number to take money away.

### Coins
Adds coins to the player’s coin case.
```json
&coins=amount
```
**amount***(number))*
: Amount of coins to add. Use a negative number to take coins away..

### Starter
Gives the Pokémon to the player as a starter. Players may only receive one starter per region.
```json
&starter=pokemon
```
**pokemon***(pokemon))*
: Starter Pokémon to give.

### Heal
Heals the target’s party.
```json
&heal
```

### Damage
Damages the target's party. See [Overworld Damage & Status Effects](<https://pokengine.readthedocs.io/en/latest/HowTo_Guides/overworld-damage-status-effects/>) for full documentation.

### Happinesss
Changes the Pokémon's [happiness](<https://pokengine.readthedocs.io/en/latest/HowTo_Guides/happiness/>).
```json
&happiness[identifier][=boost1[,boost2[,boost3]]]
```
**identifier***(number or string))*
Either the party slot number (1--6) or the species UID to affect.

**boost***(number))*
- If nothing is specified,
    - Pokémon with <100 happiness get +30 happiness
    - Pokémon with <200 happiness get +15 happiness
    - All others get +5 happiness
- If one number is given, increase the happiness by this amount.
- If two numbers are given:
    - Pokémon with <100 happiness get `boost1` happiness
    - All others get `boost2` happiness
- If three numbers are given:
    - Pokémon with <100 happiness get `boost1` happiness
    - Pokémon with <200 happiness get `boost2` happiness
    - All others get `boost3` happiness

For example:

| Command | Affects                                                                                                | Happiness < 100 | Happiness 100-199 | Happiness 200+ |
|---|--------------------------------------------------------------------------------------------------------|---|---|---|
| `&happiness[1]` | Party slot 1                                                                                           | +30 | +15 | +5 |
| `&happiness[3]=10` | Party slot 3                                                                                           | +10 | +10 | +10 |
| `&happiness[3]=10,5` | Party slot 3                                                                                           | +10 | +5 | +5 |
| `&happiness[3]=10,5,1` | Party slot 3                                                                                           | +10 | +5 | +1 |
| `&happiness[3]=-20` | Party slot 3                                                                                           | -20 | -20 | -20 |
| `&happiness[00ygwxnf]=10,5` | First party Pokémon with species UID `00ygwxnf` ([Eevee](<https://pokengine.org/mons/00ygwxnf/Eevee>)) | +10 | +5 | +5 |

### Badge
Gives the user a gym badge.
```json
&badge=badge[,animate]
```
**badge***(number))*
: Badge ID to give to the player.

**animate***(string))*
: If present, animates the badge with a jingle.

![alt text](assets/badgeanim.png)

### Achievement
Advances the given achievement by 1.
```json
&achievement=id
```
**id***(number))*
: Achievement ID to advance.

### Travel
Activates the region travel menu.
```json
&travel
```

### PC
Activates the PC.
```json
&pc
```

### Hall of Fame
Activates the Hall of Fame cutscene for the current region.
```json
&halloffame[=dex]
```
**dex***(0/1)))*
: Display Dex progress at the end?

**Default**: 0

### Move Learner
Creates a move tutor interface of either the moves the mon should be able to know based on level, or from a given list.
```json
&movelearner=max[:number];slot[:number];lock;illegal;cost[:itemUID|money|soot|coins|ev[evName]|mapVar[mapVarName] amount];moves[:moveUID,nextMoveUID,...]
```

If a region variable “move_learner_context” is set, users can right-click mons in their party to relearn moves directly.

Parameters are separated by `;`.

`&movelearner` will open the move relearn interface, with no cost, allow the user to learn multiple moves without being kicked out, and let user swap between mons.

`&movelearner=max:1;cost:money 1000;moves:07nhrhjt;` will open a “move tutor” who costs 1000 money to learn a move, kicks the user out after teaching 1 move, and only teaches Explosion.

**max***(number)))*
: The number of moves that can be learned in this instance of using the tutor. Used in conjunction with `cost:` to forcibly close the tutor after a move is learned.

**slot***(number)))*
: A number between 1 and 6, specifies which mon the tutor should open to. Defaults to 1. Ex: `slot:3` would open to the third slot.

**lock**
: Specifying just `lock;` will make it so the user cannot swap to different mons while in the interface.

**illegal**
: Allows moves in the interface to be taught regardless of whether or not the mon should be allowed to know it. USE WISELY.

**cost***(string)))*
: List of values in `type amount, type2 amount2, etc.;` format, separated by commas.

What cost should be paid per move learned. It is HIGHLY recommended you also set `max:1` when using this. The tutor interface does NOT check if the user can pay said cost, you will need proper if conditions preceeding its use.

This supports itemUIDs, money specifications such as `money,` `soot,` `coins,` or even `ev` or `mapVar` for using `ev[BP]` etc. If no amount is specified, the default value 1 will be used. If the mapVar or ev doesn’t exist, one will be made at value 0 and the amount will be subtracted from it.

Multiple costs may be defined by separating each with commas, and ALL costs will be paid upon teaching a move.

Costs will be paid upon the move being taught and saved, to avoid refresh-cheating the system’s costs.

**moves***(string)))*
: String of move UIDs separated by commas. `moves:UID,UID2,UID3,etc.;`

Optional, but if provided will change this interface from a “move relearn” interface to a “move tutor” interface.

### Shop
Creates a shop with the listed items and prices. An infinite list of items can be provided, with each item being separated by a comma. See the page on [Shop System](<https://pokengine.readthedocs.io/en/latest/HowTo_Guides/shop-system/>) for advanced options and examples.
```json
&shop=item[:price],[item[:price],...]
```
**item***(string | number)))*
: Item name or number to sell.

**price***(number)))*
: Price for one item. This price cannot be less than the item’s sell price.

**Default**: Default Price

### Replay
Replays a previous battle for the player. Basically initiates a battle where the player does nothing.
```json
&replay=id
```
**id***(number)))*
: Replay ID to watch.

### Rival
Puts the `/rival` command into the player’s chat.
```json
&rival
```
### Cycle
Causes the player to start riding a bicycle.
```json
&cycle=choice
```
**choice***(yes | no)))*
: Ride a bicycle?

**Default**: No

### Surf
Causes the target to start surfing.
```json
&surf=choice
```
**choice***(yes | no)))*
: Surf?

**Default**: No

### Fish
Causes the target to start fishing.
```json
&fish=rod[,nobobber[,noitem]]
```
**rod***(string)))*
: If not blank, causes the target to attempt to fish using the specified rod (such as `oldrod`). See also the [Fishing System Overview](<https://pokengine.readthedocs.io/en/latest/Utilities/fishing-system/>). 

**nobobber***(string)))*
: `nobobber` can be added to skip the casting and bobber animations. 

**noitem***(string)))*
: `noitem` can be added to suppress the ability to fish up items.

**Default**: Blank

**Example usage**: `&fish=oldrod,nobobber,noitem`

### Safari
Puts the player in a Safari Zone, where they have a certain number of steps before being warped away.
```json
&safari[=steps]
```
**steps***(number)))*
: Number of steps in the Safari Zone.

**Default**: Unsets the state

### Incense
Opens the incense menu for the player, allowing them to set the currently active incense. (Incense affects eggs produced in the daycare.)
```json
&incense
```

### Daycare Test
Runs unit tests for the daycare system, including incense.
```json
&dctest[=incense:id[;number:n[;subcase:c]]]
```

**i** or **incense** *(number)*
: The incense ID to test:
- `0`: No incense
- `1`: Apex Incense
- `2`: King's Incense
- `3`: Queen's Incense
- `4`: Echo Incense
- `5`: Paternal Incense
- `6`: Maternal Incense
- `7`: Heirloom Incense
- `8`: Sparkling Incense

**Default**: The currently active incense

**n** or **number** *(number)*
: Number of test iterations to run.

**Default**: 10000

**s** or **subcase** *(string)*
: Subcase identifier for the test:

- "a" (default): Use whatever mons are currently in the daycare.
- "b": Use two Bulbasaurs (87.5% male ratio). 
    - Mom has perfect IVs except for speed (0), holds a Power Bracer, is in a Love Ball, and has an OT of 1.
    - Dad has perfect IVs except for HP (0), holds a Destiny Knot, is in an Ultra Ball, and has an OT of 186753. 
- "c": Use Nidoran♀/Nidoran♂ (50% ratio, different species)
    - Parents have the same features as the Bulbasaur couple except no held items.

**Default**: "a"

#### Examples

Test Incense #7
```json
&dctest=i:7
```

Using full parameter names:
```json
&dctest=incense:7;number:1000;subcase:b
```

**Notes**: This is a development/testing command and is not allowed in any live maps.

## Quests

See also [Quest System](<https://pokengine.readthedocs.io/en/latest/HowTo_Guides/quest-system/>).

### Start Quest
Starts the given quest.
```json
&startquest=name
```
**name***(string)))*
: The name of the quest (case-insensitive).

### Complete Quest
Marks the quest as complete regardless of tracked progress.
```json
&completequest=name
```
**name***(string)))*
: The name of the quest (case-insensitive).

### Remove Quest
Removes the quest so that it's no longer tracked regardless of progress. Useful for daily quests.
```json
&removequest=name
```
**name***(string)))*
: The name of the quest (case-insensitive).

### Reset All Quests
Resets **all** quests. Useful for debugging, but should not be normally used during a playthrough.
```json
&resetquests
```

## Game Appearance

### Fadeout
Fades the screen out to a solid color.
```json
&fadeout[=color]
```
**color***(hex)))*
: Solid color to fade out to.

**Default**: Black

### Fadein
Fades the screen in, starting from the given color.
```json
&fadein[=color]
```
**color***(hex)))*
: Solid color to fade in from.

**Default**: Black

### Flash
Flashes the screen with a solid color.
```json
&flash[=color]
```
**color***(hex)))*
: Solid color to flash.

**Default**: White

### Palette
Changes the game’s palette. Used in retro maps.
```json
&palette[=hexhex]
```
**hexhex***(string)))*
: Two colors, formatted as twelve hexadecimal digits (`[0-F]{12}`) all together. The first six digits represent the primary color, and the second six digits represent the secondary color.

**Default**: Unsets

### Dawn
Changes the game time to dawn (06:00).
```json
&dawn
```

### Day
Changes the game time to day (12:00)..
```json
&day
```

### Dusk
Changes the game time to dusk (18:00).
```json
&dusk
```

### Night
Changes the game time to night (20:00).
```json
&night
```

### Time
Changes the game time.
```json
&time[=h:m]
```
**h:m***(string)))*
: Time in 24-hour format.

**Default**: Resets to server time

### Lighting
Changes the game’s overlay lighting.
```json
&lighting[=color]
```
**color***(rgb)))*
: Color of the game's overlay lighting.

**Default**: Resets to map or time lighting

### Shake
Shakes the screen, as if there was an earthquake.
```json
&shake[=x,y]
```
**x***(number)))*
: Number of pixels to shake horizontally.

**Default**: 0

**y***(number)))*
: Number of pixels to shake vertically.

**Default**: 0

### Lookat
Moves the game camera to the given coordinates on the map. 

There are four modes:
```json
&lookat
```
The default mode makes the camera look at the player. 

 - The speed is 1/10 of the distance to the player per frame.
 - The movement happens every tick, so this method is fps-dependent.

```json
&lookat=player[,px_per_frame[,frame_duration]]
```
In player mode, you can control the number of pixels moved per frame and how long each frame is. For an extreme example, use `lookat=player,64,1000`, which makes the camera move 64 pixels in 1 second increments (very choppy).

```json
&lookat=x,y[,px_per_frame[,frame_duration]]
```
Similar to player mode, you can look at a specified coordinate. For example, `&lookat=0,0,64,1000`.

```json
&lookat=npc,anything,[,px_per_frame[,frame_duration]]
```
In NPC mode, you can look at named NPCs just like you do with the player. Due to a bug, the second argument can be anything (even blank), but must exist. For example, `&lookat=lady,` or `&lookat=lady,,64,1000`.

!!! note "Recommended Values"

    To avoid fps-dependent camera `lookat`s, it's recommended that you always use the `px_per_frame` and `frame_duration` parameters. The smoothest transitions happen when `px_per_frame` is 1. Some values for `frame_duration` might be 25 (slow), 10 (medium), or 1 (fast).

!!! note "`lookat` Queue"

    If one `lookat` is triggered while another one is executing, the second one will wait until the first one is complete before it executes. An example of this is:
    ```json
    /trigger lookat=+32,+0,1,10&lookat=%player.x%-32,+0,1,10&lookat=player,1,10
    ````

### Weather
Sets the weather the player sees.
```json
&weather[=type]
```
**type***(string)))*
: Type of Weather

The canonical weather options are:

<style>
.weather-columns ul {
    margin-top: 0;
}
</style>

<div class="weather-columns" style="column-count: 3; column-gap: 20px;" markdown="1">
- `clear`
- `extremelyharshsunlight` (non-functional)
- `fog`
- `hail`
- `harshsunlight`
- `heavyrain` (non-functional)
- `rain`
- `sandstorm`
- `snow`
- `strongwinds` (non-functional)
</div>

Some custom options are:

<style>
.weather-columns ul {
    margin-top: 0;
}
</style>

<div class="weather-columns" style="column-count: 3; column-gap: 20px;" markdown="1">
- `ash`
- `blizzard`
- `cherry`
- `confetti`
- `darkovercast`
- `downpour`
- `duststorm`
- `grassblades`
- `hailstorm`
- `leaves`
- `mist`
- `overcast`
- `pink-petals`
- `soot`
- `spooky`
- `sprite`
- `storm`
- `windy`
- `yellow-petals`
</div>

**Default**: Resets to no weather.

### Overworld Nametags
Sets the visibility of the nametags above the player's head.
```json
&nametag[=visible]
```
**visible***(yes | no)*
: If yes (default), your nametag is shown.

!!! note

    This trigger only executes when the textbox is not active. When the textbox is active, the `&nametag` trigger changes the textbox nametag (denoting the person speaking). See also [Textbox Nametags](<https://pokengine.readthedocs.io/en/latest/Code_Library/triggers/#textbox-nametags>).

## Sounds

### SFX
Plays a sound file.
```json
&sfx=sound
```
**sound***(string)))*
: Some name of a `.ogg` file.

### Track
Plays a sound track.
```json
&track[=track]
```
**track***(string)))*
: Track to play. Track can be some name of a .ogg file, or it can be a hosted music piece. See Music Settings and Uploading for more details in the How To Guides. 

**Default**: Stops playing any track.

### Track Fadeout
Fades out the currently playing track.
```json
&trackfadeout[=duration:time[,replace:url]]
```
**time***(number)))*
: Fading happens over `time` ms to a final volume of zero.

**url***(string)))*
: When the fadeout ends, a replacement track (`url`) is played at full volume (if it exists).

**Default**: Fades out the currently playing track over 1000 ms.

!!! note
    
    Can be combined with `&trackfadein` to achieve cross fading via

    `&trackfadeout&trackfadein=url`

### Track Fadein
Immediately stops the current audio and fades in a new track.
```json
&trackfadein=url[,duration:time[,volume:vol[,loop[:t1[-t2]]]
```
**time***(number)))*
: Fading happens over `duration` ms.

**vol***(number)))*
: The ending volume.

**loop***(loop)))*
: If just `loop`, the new audio will loop. If `loop:t1`, the audio will loop about the ending time `t1` in ms. If `loop:t1-t2`, the loop will happen between the two times `t1` and `t2` in ms.

**Example** 
`&trackfadein=url,duration:1000,volume:100,loop:0-1000`

!!! note

    Can be combined with `&trackfadeout` to achieve cross fading via

    `&trackfadeout&trackfadein=url`

### Cry
Plays a Pokémon cry.
```json
&cry=pokemon
```
**pokemon***(ID)))*
: Plays a Pokémon’s cry based on ID of Pokemon entered.

## Client Properties

### Zoom
Changes the client’s game window scale.
```json
&zoom[=scale]
```
**track***(string)))*
: Zoom setting. Use `1` for 100%, or use `0.5` for 50%.

**Default**: `2` for 200%

### View
Sets the dimensions of the client’s game window.
```json
&view[=wxh]
```
**wxh***(string)))*
: Width and height of the game window. Use `normal` to reset.

**Default**: normal

### Filter
Generates a filter over the game screen.
```json
&filter[=type[,option1:value1[,option2:value2[,...]]]]
```

**type** *(string)*
: Filter to display.

**Options** (options and defaults):

- **crt** - `linecontrast:0, curvature:0.5, noise:0`

- **oldfilm** - `noise:0.1`

- **glitch** - _none_

- **shockwave** - `centerX:0, centerY:0, amplitude:30, brightness:1, radius:-1, speed:500, wavelength:160, time:0`

       > Note: if `centerX<1` and `centerY<1`, coordinates are treated as fractions of the screen size. They are treated as pixel distances otherwise.

- **bloom** - `threshold:0, bloomscale:1.2, strength:2, strengthx:undefined, strengthy:undefined`

- **ascii** - `size:8`

- **godray** - `angle:30, gain:0.5, lacunarity:2.5, parallel:1, centerX:0, centerY:0, time:0, alpha:1`

- **rgbsplitter** - `redX:0, redY:0, greenX:0, greenY:0, blueX:0, blueY:0`

- **pixelate** - `size:2`

- **underwater** - `count:0`

**Default**: Remove any filter

## Other

### Refresh
Refreshes the client’s game. Equivalent to pressing F5 on desktop.
```json
&refresh
```
