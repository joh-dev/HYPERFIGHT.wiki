This is a basic guide to adding a new character to HYPERFIGHT. This guide is specifically for characters; there is [another guide for projectiles and effects](https://github.com/joh-dev/HYPERFIGHT/wiki/Character-Extras:-Adding-Projectiles-and-Effects) recommended for reading after this one.

I'll be adding the v1.0 version of Shoto Goto as an example, which is basically the same character but with the Parry special replaced with Rising Fist. The sub-bullets show these example steps (sometimes duplicating things that already exist for Shoto Goto).

**Note:** New characters added will automatically appear in Arcade Mode and have their own record time and unlockable color 4.

## First steps

In the `scripts/global.gd` script:

1. Add an entry for your character to the CHAR enum. _The entry MUST be before `random` and `locked`!_
    - Added the `goto10` entry
2. Add your CHAR enum entry as a case in the `get_char_debug_name()` function. It should return the same name as the entry, except as a string.
    - Added the `CHAR.goto10` case to `get_char_debug_name()`, returning `goto10`
3. Add your CHAR enum entry as a case in the `get_char_real_name()` function. It should return the real name of your character as a string.
    - Added the `CHAR.goto10` case to `get_char_real_name()`, returning `Goto 1.0`
4. **OPTIONAL:** Add palettes to the `get_char_palette_raw()` function. Follow the format of the other characters and have a palette_num match with -1, 0, 1, and max_default_num entries. These will be palette 1, 2, 3, and 4 respectively. Palette 1 should be the colors you want to replace on your character as the following palettes will replace those colors in its order. (defaults to the original sprite colors if no palette is set)
    - Added the `CHAR.goto10` case to `get_char_palette_raw()`, copying the code from the `CHAR.goto` case
5. **OPTIONAL:** Add your CHAR enum entry as a case in the `get_char_stage()` function, returning the STAGE enum entry you want to be associated with your character in Arcade Mode. (defaults to Afternoon Dojo if an entry for your character isn't found)
    - Added the `CHAR.goto10` case to `get_char_stage()`, returning `STAGE.dojo`

## Adding a portrait to the character select screen

1. Open the `scenes/screen/charselect.tscn` scene. Duplicate one of the existing portraits and rename it whatever you wish. Reposition it to where you want it to be.
    - Duplicated a portrait, renamed it `portrait_goto10`, and positioned it below Reaper Angel's portrait
2. Restart the editor and reopen the scene. You should now be able to select your portrait and select your newly created character under the Script Variables > Character option in the right pane. Check your other portraits to make sure their selected characters are correct as the CHAR enum was reordered (the Random portrait will have to be set to Random again).
    - Restarted the editor and reopened the scene. Selected the `Goto 10` Character for `portrait_goto10` and reselected the `Random` Character for `portrait_random`
3. **OPTIONAL:** If moving between portraits is not working as you'd like (ex. it moves to the wrong portrait when you press Left), override any of the `select_up_override()`, `select_down_override()`, `select_left_override()`, or `select_right_override()` functions in the `scripts/ui/select/char/portrait.gd` script. You can see how these are used in the `scripts/ui/select/stage/portrait.gd` script as an example.

## Adding art for the character preview

- Open the `scenes/ui/select/char/preview.tscn` scene. Select `AnimationPlayer` and add animations for `(char debug name)` and `(char debug name)_select`, replacing _(char debug name)_ with the debug name of your character. The first animation will be the preview art and the second animation will play after selecting the character portrait (usually the character's idle animation). It is advised to put the preview art in the `graphics/ui/select/char/preview` folder, as the others are located there. For consistency, the preview art should be size 80x80.
    - Opened the `scenes/ui/select/char/preview.tscn` scene and added `goto10` and `goto10_select` animations to `AnimationPlayer` by duplicating the `goto` and `goto_select` animations

## Adding art for the character portrait

- Open the `scenes/ui/select/char/portrait.tscn` scene. Select `char_anim_player` and add an animation for `(char debug name)`, replacing _(char debug name)_ with the debug name of your character. This will be your character's portrait art. It is advised to put the portrait art in the `graphics/ui/select/char/portrait` folder, as the others are located there. For consistency, the portrait should be 24 pixels tall and 24 pixels or more wide.
    - Opened the `scenes/ui/select/char/portrait.tscn` scene and added a `goto10` animation to `char_anim_player` by duplicating the `goto` animation

## Creating the character scene

1. You can either duplicate an existing character scene (may be easier) or create a new scene. A character scene must have a Node2D node at the root, with the following child nodes: a Sprite node named `Sprite`, an AnimationPlayer node named `AnimationPlayer`, a Hitbox node named `hurtbox`, and two AudioStreamPlayer nodes named `AudioStreamPlayer` and `dash_player`. It is advised to save the character scene in the `scenes/char` folder, as the others are located there.
    - Duplicated the `scenes/char/goto.tscn` scene to create `scenes/char/goto10.tscn`
2. Add any Hitbox nodes you need as children of your character scene. It is recommended to have a Hitbox node for each melee attack. If an attack has multiple hitboxes, add as many ChildHitbox nodes as you need as children of its Hitbox node. When the Hitbox node is processed by the collision system, it will count all its ChildHitbox nodes as part of the same hitbox. May be self-explanatory, but `hurtbox` will be your character's hurtbox.
    - No work necessary, as `hitbox_attack_down` and `hitbox_child` already exist
3. Add any necessary animations to `AnimationPlayer`. You should have, at the very least, `idle`, `walk_forwards`, `walk_backwards`, `jump`, `fall`, `dead`, and `win` animations. Make sure these animations are looped unless you specifically don't want them to be. You can add normal, special, and super attack animations with any names you wish. For attack animations, you should be setting the Hitbox and ChildHitbox node properties throughout. For hitboxes other than `hurtbox`, you must set `monitoring` to true at some point during an animation for it to be counted during collision processing!
    - In `AnimationPlayer`, removed the existing `special` animation and duplicated the `attack_down` animation as the new `special` animation
4. Attach a new script to the root node; this will be your main character script. It is advised to put the script in the `scripts/char/character` folder, as the others are located there. The script should extend the base character script by including `extends Character` at the top. I won't explain how to write the script in detail, but it should at the very least override the base `attack()`, `special()`, `super()`, and `process_attack()` functions. Looking at the base `scripts/char/character.gd` and the specific character scripts will be very helpful when writing your own.
    - Duplicated the `scripts/char/character/goto.gd` script to create `scripts/char/character/goto10.gd`. Attached the script to the character scene and made edits to change the moveset

## Final steps

In the `scripts/global.gd` script:

1. Add an onready var for your character scene.
    - Added the `char_goto10` onready var, which equals `preload("res://scenes/char/goto10.tscn")`
2. Add your CHAR enum entry as a case in the `get_char_instance()` function, returning an instance of your character scene.
    - Added the `CHAR.goto10` case to `get_char_instance()`, returning `char_goto10.instance()`

## OPTIONAL: Add a move list for your character

In the `scripts/ui/game/move_list.gd` script:

1. Add onready vars for each sprite visual you want to use in your move list. It is advised to put the move list art in a new `graphics/ui/game/move_list/(char debug name)` folder like how the others are organized. For consistency, each sprite visual should be size 64x32.
    - No work needed, reusing Shoto Goto visuals
2. Add your global.CHAR enum entry as a case in the `_ready()` function's `match player_char`, setting the maximum pages you want your character's move list to have by setting `max_pages`.
    - No work needed, as the default maximum pages is 4 which is what we want
3. Add your global.CHAR enum entry as a case in the `set_page()` function's `match curr_char`. Inside should be a `match curr_page` with each case being a page number. These cases should set the `char_spr.texture` (sprite visual), `move_text` (move name), `desc_text` (move description), and `command_text` (input command) vars.
    - Added the `global.CHAR.goto10` case to `set_page()`'s `match curr_char`. Copied the code under the `global.CHAR.goto` case to this case, and replaced the _Parry_ move with _Inv. Rising Fist_ by changing the visual and text vars.