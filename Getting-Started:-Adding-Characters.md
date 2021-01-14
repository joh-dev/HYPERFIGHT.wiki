This is a basic guide to adding a new character to HYPERFIGHT.

I'll be adding the v1.0 version of Shoto Goto as an example. (Parry special replaced with Rising Fist)

# First steps

In the **global.gd script**:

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