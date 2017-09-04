# Items
Contains Documentation for the items that are in the game.

## Item (class)
Each item is its own class. Each class contains information variables about the item. Each class item has a "true name variable." This name can vary from the actual class name. 

```python
class Shortsword( Item ):
    true_name = "Shortsword"
    true_desc = "This light sword favors reflexes over brute strength."
    itemtype = SWORD
    avatar_image = "avatar_sword.png"
    avatar_frame = 0
    mass = 15
    attackdata = Attack( (1,6,0), skill_mod=stats.REFLEXES )
```
```python
class Shortbow( MissileWeapon ):
    true_name = "Shortbow"
    true_desc = ""
    itemtype = BOW
    AMMOTYPE = ARROW
    avatar_image = "avatar_bow.png"
    avatar_frame = 0
    mass = 32
    attackdata = Attack( (1,6,0), skill_mod=stats.REFLEXES, damage_mod=None, \
        element=stats.RESIST_PIERCING, shot_anim = animobs.Arrow, reach=8 )
```
```python
class PotionOfHealing( Consumable ):
    true_name = "Potion of Healing"
    true_desc = "This potion restores 3d8 damage instantly."
    itemtype = POTION
    mass_per_q = 4
    cost_per_q = 50
    tech = invocations.Invocation( "Healing",
        effects.HealthRestore( dice=(3,8,0) ),
        com_tar=targetarea.SelfOnly(), exp_tar=targetarea.SelfOnly() )
```
## Class Elements
* **true_name:** This is the name that the appears for the item in game
* **true_desc:** This is the description of the item that appears in game
* **itemtype:** The broad category for the item
* **avatar_image:** This tells the game what sprite to use in order to show the character holding the item
* **avatar_frame:** Have not figured this one out yet
* **mass:** Tells the game how much inventory space an item takes up
* **attackdata:** Contains information about the stats for making an attack
## Missile Weapons
Bows and Slings are classified as missile weapons and have an additional element called **AMMOTYPE** this tells the game what type of ammo the weapon uses.
### Ammo
```python
class Arrows( Ammo ):
    true_name = "Arrows"
    true_desc = "The ammunition for bows."
    itemtype = ARROW
    mass_per_shot = 2
```
```python
class Bullets( Ammo ):
    true_name = "Bullets"
    true_desc = "The ammunition for slings."
    itemtype = BULLET
```

