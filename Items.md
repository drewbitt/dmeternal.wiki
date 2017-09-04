# Items
Contains Documentation for the items that are in the game.

## Items(class)
Each item is its own class. Each class contains information variables about the item. Each class item has a "true name variable." This name can vary from the actual class name.

# Weapons 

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
Ammo is used for missile weapons. Once a character is out of ammo for a particular weapon that weapon can't be used until the character has more ammo in their inventory.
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
## Armor
```python
class BandedMail( Clothing ):
    true_name = "Banded Mail"
    true_desc = ""
    itemtype = HEAVY_ARMOR
    avatar_image = "avatar_heavyarmor.png"
    avatar_frame = 1
    pants_frame = 10
    statline = stats.StatMod({ stats.PHYSICAL_DEFENSE: 25, stats.MAGIC_ATTACK: -20, stats.STEALTH: -10 })
    mass = 345
```
The armor classes have the same elements as other items but they add on the **statline** element. This line tells the game what stats the item affects.  
In the above code snippet the Banded Mail adds 25 to PHYSICAL_DEFENSE but subtracts MAGIC_ATTACK and STEALTH by 20 and 10 respectively.

