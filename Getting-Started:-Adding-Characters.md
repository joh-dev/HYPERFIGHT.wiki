This is a basic guide to adding a new character to HYPERFIGHT.

I'll be adding the v1.0 version of Shoto Goto as an example, which is basically the same character but with the Parry special replaced with Rising Fist. The sub-bullets show these example steps (sometimes duplicating things that already exist for Shoto Goto).

# First steps

In the `global.gd` script:

1. Add an entry for your character to the CHAR enum. _The entry MUST be before `random` and `locked`!_
    - Added the `goto10` entry
2. Add an onready var for your character scene. You can do this step later if you haven't created it yet.
    - Added the `char_goto10` onready var, which equals `preload("res://scenes/char/goto10.tscn")`
3. Add your CHAR enum entry as a case in the `get_char_instance()` function, returning an instance of your character scene. You can do this step later if you haven't created the character scene yet.
    - Added the `CHAR.goto10` case to `get_char_instance()`, returning `char_goto10.instance()`
4. Add your CHAR enum entry as a case in the `get_char_debug_name()` function. It should return the same name as the entry, except as a string.
    - Added the `CHAR.goto10` case to `get_char_debug_name()`, returning `goto10`
5. Add your CHAR enum entry as a case in the `get_char_real_name()` function. It should return the real name of your character as a string.
    - Added the `CHAR.goto10` case to `get_char_real_name()`, returning `Goto 1.0`
6. **OPTIONAL:** Add palettes to the `get_char_palette_raw()` function. Follow the format of the other characters and have a palette_num match with -1, 0, 1, and max_default_num entries. These will be palette 1, 2, 3, and 4 respectively. Palette 1 should be the colors you want to replace on your character as the following palettes will replace those colors in its order. (defaults to the original sprite colors if no palette is set)
    - Added the `CHAR.goto10` case to `get_char_palette_raw()`, copying the code from the `CHAR.goto` case
7. **OPTIONAL:** Add your CHAR enum entry as a case in the `get_char_stage()` function, returning the STAGE enum entry you want to be associated with your character in Arcade Mode. (defaults to Afternoon Dojo if an entry for your character isn't found)
    - Added the `CHAR.goto10` case to `get_char_stage()`, returning `STAGE.dojo`

# Adding a portrait to the Character Select screen

1. Open the `screen/charselect.tscn` scene. Duplicate one of the existing portraits and rename it whatever you wish. Reposition it to where you want it to be.
    - Duplicated a portrait, renamed it `portrait_goto10`, and positioned it below Reaper Angel's portrait
2. Restart the editor and reopen the scene. You should now be able to select your portrait and select your newly created character under the Script Variables > Character option in the right pane. Check your other portraits to make sure their selected characters are correct as the CHAR enum was reordered (the Random portrait will have to be set to Random again).
    - Restarted the editor and reopened the scene. Selected the `Goto 10` Character for `portrait_goto10` and reselected the `Random` Character for `portrait_random`
3. **OPTIONAL:** If moving between portraits is not working as you'd like (ex. it moves to the wrong portrait when you press Left), override any of the `select_up_override()`, `select_down_override()`, `select_left_override()`, or `select_right_override()` functions in the `ui/select/char/portrait.gd` script. You can see how these are used in `ui/select/stage/portrait.gd` script for an example.

# Adding art for the character preview

- Open the `ui/select/char/preview.tscn` scene. Select `AnimationPlayer` and add animations for `(char debug name)` and `(char debug name)_select`, replacing _(char debug name)_ with the debug name of your character. The first animation will be the large preview art and the second animation will play after selecting the character portrait (usually the character's idle animation). It is advised to put the large preview art in the `graphics/ui/select/char/preview` folder, as the others are located there.
    - Opened the `ui/select/char/preview.tscn` scene and added `goto10` and `goto10_select` animations to `AnimationPlayer` by duplicating the `goto` and `goto_select` animations

# Adding art for the character portrait

- Open the `ui/select/char/portrait.tscn` scene. Select `char_anim_player` and add an animation for `(char debug name)`, replacing _(char debug name)_ with the debug name of your character. This will be your character's portrait art. It is advised to put the portrait art in the `graphics/ui/select/char/portrait` folder, as the others are located there.
    - Opened the `ui/select/char/portrait.tscn` scene and added a `goto10` animation to `char_anim_player` by duplicating the `goto` animation