This is a basic guide to adding new projectiles and effects, either for existing or new characters.

# Projectiles

## Creating the projectile scene

1. A projectile scene must have a Node2D node at the root, with the following child nodes: a Sprite node named `Sprite`, an AnimationPlayer node named `AnimationPlayer`, and a Hitbox node named `hitbox`. `hitbox` will be your projectile's collision hitbox; there is no separation of hurtboxes and hitboxes like with characters. It is advised to save the character scene in the `scenes/proj/(char debug name)` folder, replacing _(char debug name)_ with the debug name of the character that will be creating this projectile.
2. Add any projectile animations to `AnimationPlayer`. The hitbox rules are the same as with characters: add any ChildHitbox nodes you need, set `monitoring` to true at some point, etc. Make sure you have your animations play either through code or setting one of them to autoplay as there is no automatic animation processing like with characters.
3. Attach a new script to the root node; this will be your main projectile script. It is advised to put the script in the `scripts/proj/(char debug name)` folder, replacing _(char debug name)_ like before. The script should extend the base projectile script by including `extends Projectile` at the top. If it's a super projectile, use `extends SuperProjectile` instead. Again, I won't go into detail about how to write the script, but it should at the very least set the base `knockback` and `effect_hit` vars in the `_ready()` function and override the base `process_move()` function. Looking at the base `scripts/proj/projectile.gd` and the specific projectile scripts will be very helpful when writing your own.

## Making a character/projectile create a projectile

- In a character/projectile script, add an onready var with a reference to your projectile scene, which is usually `preload("res://scenes/proj/(char debug name)/(proj scene)")`. Replace _(char debug name)_ like before and _(proj scene)_ with your scene's filename. Anywhere you want to create a projectile, call `create_projectile((proj), (proj_pos))`, replacing _(proj)_ with your reference var name and optionally _(proj_pos)_ with the Vector2 position you want to create it at relative to your character/projectile. If the _(proj_pos)_ argument is not given, it will create your projectile in the center of your character/projectile.

# Effects

## Creating the effect scene

1. An effect scene must have a Sprite node at the root, with an AnimationPlayer node named `AnimationPlayer` as a child. It is advised to save the character scene in the `scenes/effect/(char debug name)` folder, replacing _(char debug name)_ with the debug name of the character that will be creating this projectile.
2. Add any effect animations to `AnimationPlayer`. Most effects only have one animation as the default behavior is destroying the effect once an animation finishes. It is recommended that you set your main animation to autoplay as there is no automatic animation processing like with characters.
3. Attach the `scripts/effect/effect.gd` script to the root node. You won't need to write any code unless want specific effect behavior; in that case, you can instead attach a new script that `extends Effect` and write your custom behavior there.

## Making a character/projectile create an effect

- In a character/projectile script, add an onready var with a reference to your effect scene, which is usually `preload("res://scenes/effect/(char debug name)/(effect scene)")`. Replace _(char debug name)_ like before and _(effect scene)_ with your scene's filename. Anywhere you want to create an effect, call `create_effect((effect), (effect_pos))`, replacing _(effect)_ with your reference var name and optionally _(effect_pos)_ with the Vector2 position you want to create it at relative to your character/projectile. If the _(effect_pos)_ argument is not given, it will create your effect in the center of your character/projectile.