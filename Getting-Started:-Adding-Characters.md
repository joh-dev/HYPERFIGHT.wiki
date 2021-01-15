This is a basic guide to adding a new character to HYPERFIGHT.

I'll be adding the v1.0 version of Shoto Goto as an example. (Parry special replaced with Rising Fist)

# First steps

In the **`global.gd` script**:

- Add an entry for your character to the **CHAR enum**. _The entry MUST be before random and locked!_
    - Added the `goto10` entry
- Add an **onready var for your character scene**. You can do this step later if you haven't created it yet.
    - Added the `char_goto10` onready var, which equals `preload("res://scenes/char/goto10.tscn")`
- Add your CHAR enum entry as a case in the **get_char_instance function**, returning an instance of your character scene. You can do this step later if you haven't created the character scene yet.
    - Added the `CHAR.goto10` case to `func get_char_instance()`, returning `char_goto10.instance()`
- Add your CHAR enum entry as a case in the **get_char_debug_name function**. It should return the same name as the entry, except as a string.
    - Added the `CHAR.goto10` case to `func get_char_debug_name()`, returning `goto10`
- Add your CHAR enum entry as a case in the **get_char_real_name function**. It should return the real name of your character as a string.
    - Added the `CHAR.goto10` case to `func get_char_real_name()`, returning `Goto 1.0`
- **OPTIONAL:** Add palettes to the **get_char_palette_raw function**. Follow the format of the other characters and have a palette_num match with -1, 0, 1, and max_default_num entries. These will be palette 1, 2, 3, and 4 respectively. Palette 1 should be the colors you want to replace on your character as the following palettes will replace those colors in its order. (defaults to the original sprite colors if no palette is set)
    - Added the `CHAR.goto10` case to `func get_char_palette_raw()`, copying the code from the `CHAR.goto` case
- **OPTIONAL:** Add your CHAR enum entry as a case in the **get_char_stage function**, returning the STAGE enum entry you want to be associated with your character in Arcade Mode. (defaults to Afternoon Dojo if an entry for your character isn't found)
    - Added the `CHAR.goto10` case to `func get_char_stage()`, returning `STAGE.dojo`

# Adding a portrait to the Character Select screen

1. Open the `screen/charselect.tscn` scene. Duplicate one of the existing portraits and rename it whatever you wish. Reposition it to where you want it to be.
    - Duplicated a portrait, renamed it `portrait_goto10`, and positioned it below Reaper Angel's portrait
2. Restart the editor and reopen the scene. You should now be able to select your portrait and select your newly created character under the Script Variables > Character option in the right pane. Check your other portraits to make sure their selected characters are correct as the CHAR enum was reordered (the Random portrait will have to be set to Random again).
    - Restarted the editor and reopened the scene. Selected the `Goto 10` Character for `portrait_goto10` and reselected the `Random` Character for `portrait_random`.
3. **OPTIONAL:** If moving between portraits is not working as you'd like (ex. it moves to the wrong portrait when you press Left), override `func select_up_override()`, `func select_down_override()`, `func select_left_override()`, or `func select_right_override()` in the `ui/select/char/portrait.gd` script. You can see how these are used in `ui/select/stage/portrait.gd` script for an example.

