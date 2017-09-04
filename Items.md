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
# Armor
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
# Knickknacks and Potions
Knickknacks and potions have a unique element called **tech** the tech element tells the game what effect the item has, what player the item affects, and the area it covers.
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
# Scrolls
There are 9 total scroll classes. The first rank has all of the code for scrolls and the other 8 simply inherit from that and change the rank of the spell that can be cast.
## class Rank1Scroll( Stackable )
```python
class Rank1Scroll( Stackable ):
    spell_rank = 1
    mass_per_q = 2
    itemtype = SCROLL
    def __init__( self ):
        # Select a random spell for this scroll.
        candidates = list()
        for s in spells.SPELL_LIST:
            if s.rank == self.spell_rank:
                candidates.append( s )
        self.spell = random.choice( candidates )

    def cost( self, include_enhancement=True ):
        it = self.spell.mp_cost() * 25 * self.spell.rank * self.quantity
        it = int( it * self.itemtype.cost_adjust )
        if self.enhancement and include_enhancement:
            it += ( self.enhancement.cost() * self.quantity ) // 25
        return it

    def min_rank( self ):
        return int( self.spell_rank * 1.6 )

    def __str__( self ):
        if self.identified:
            if self.enhancement:
                msg = self.enhancement.get_name( self )
            else:
                msg = "Scroll of {0}".format( self.spell )
        else:
            msg = "?"+self.itemtype.name
        if self.quantity > 1:
            return "{0} [{1}]".format( msg, self.quantity )
        else:
            return msg
    def desc( self ):
        if self.identified:
            msg = self.spell.desc
            if self.enhancement:
                msg = self.enhancement.DESCPAT.format( msg )
            return msg
        else:
            return "???"
    def stat_desc( self ):
        """Return descriptions of circle + needed gems."""
        smod = ["Circle {0}".format( self.spell.rank )]
        for color,num in self.spell.gems.iteritems():
            smod.append( "{0}:{1}".format( spells.COLOR_NAME[color], num ) )
        return ", ".join( smod )

    def can_stack_with( self, other ):
        # Return True if these things can stack.
        return super(Rank1Scroll,self).can_stack_with( other) and \
         self.spell.name == other.spell.name

    def use( self, user, explo ):
        # The player wants to use this item.
        if self.spell.can_be_invoked( user, explo.camp.fight ):
            if explo.camp.fight:
                uzd = explo.pc_use_technique( user, self.spell, self.spell.com_tar )
            else:
                uzd = explo.pc_use_technique( user, self.spell, self.spell.exp_tar )
            if uzd:
                self.quantity += -1
                if self.quantity < 1:
                    user.contents.remove( self )
            return uzd
        else:
            explo.alert( "{0} cannot be used right now.".format( self.spell ) )
```
### def desc( self )
This function determines if the scroll has been identified. If it has been identified it displays the description of the spell. If not it displays three question marks.
```python
def desc( self ):
        if self.identified:
            msg = self.spell.desc
            if self.enhancement:
                msg = self.enhancement.DESCPAT.format( msg )
            return msg
        else:
            return "???"
```
### Rank 2 - Rank 3 scrolls
Rank 2-9 scrolls only change the rank of the spell that the scroll can take on
```python
class Rank2Scroll( Rank1Scroll ):
    spell_rank = 2

class Rank3Scroll( Rank1Scroll ):
    spell_rank = 3

class Rank4Scroll( Rank1Scroll ):
    spell_rank = 4

class Rank5Scroll( Rank1Scroll ):
    spell_rank = 5

class Rank6Scroll( Rank1Scroll ):
    spell_rank = 6

class Rank7Scroll( Rank1Scroll ):
    spell_rank = 7

class Rank8Scroll( Rank1Scroll ):
    spell_rank = 8

class Rank9Scroll( Rank1Scroll ):
    spell_rank = 9
```






