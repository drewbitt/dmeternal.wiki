# Documentation for effects

**Contains methods for calculating stat changes related to damage, restoration, buffs/debuffs, etc and determine success of special abilities like summoning.**

```python
import stats
import random
import animobs
import context

class NoEffect( object ):
    """An effect that does nothing. Good for placing anims, subclass of the rest."""
    # Basically all other classes build from this class
    def __init__(self, children=(), anim=None ):
        # defines initial values of variables passed into this class to be used.
        # there is a __init__ method and handle_effect method for each different effect class in this file
        if not children:
            children = list()
        self.children = children
        self.anim = anim

    def handle_effect( self, camp, originator, pos, anims, delay=0 ):
        # Do whatever is required of effect; return list of child effects.
        return self.children

    def __call__( self, camp, originator, pos, anims, delay=0 ):
        # Could be wrong but it looks like this method handles all effects that occur by returning anims
        o_anims = anims
        o_delay = delay
        if self.anim:
            this_anim = self.anim( pos = pos, delay=delay )
            anims.append( this_anim )
            # The children of this animob don't get delayed.
            anims = this_anim.children
            delay = 0

        # Send the original anim list and delay to next_fx, in case there are
        # additional anims to be added by the effect itself. "handle_effect" is
        # called after the automatic anim above so that any captions/etc get
        # drawn on top of the base anim.
        next_fx = self.handle_effect( camp, originator, pos, o_anims, o_delay )
        for nfx in next_fx:
            anims = nfx( camp, originator, pos, anims, delay )
        return anims

class PhysicalAttackRoll( NoEffect ):
    # this __init__ and handle_effect are repeated in each class formated the same way only with different
    # variables used and different effect resolution based on the effect type.
    def __init__(self, att_skill=stats.PHYSICAL_ATTACK, att_stat=stats.REFLEXES, \
      att_modifier=0, on_success=None, on_failure=None, anim=None ):
        # takes passed parameters and copy them to attributes of self
        self.att_skill = att_skill
        self.att_stat = att_stat
        self.att_modifier = att_modifier
        if not on_success:
            on_success = list()
        self.on_success = on_success
        if not on_failure:
            on_failure = list()
        self.on_failure = on_failure
        self.anim = anim

    def handle_effect( self, camp, originator, pos, anims, delay=0 ):
        # Make attack roll vs target's physical defense. 
        target = camp.scene.get_character_at_spot( pos )
        if target:
            atroll = random.randint(1,100)
            deroll = min( 51 + target.get_defense() - originator.get_stat( self.att_skill ) - originator.get_stat_bonus( self.att_stat ) - self.att_modifier , 95 )
            if target.hidden:
                deroll = min( deroll + 25, 95 )
            if atroll > deroll:
                return self.on_success
            else:
                return self.on_failure
        else:
            return self.on_failure

class OpposedRoll( NoEffect ):
    def __init__(self, att_skill=stats.MAGIC_ATTACK, att_stat=stats.INTELLIGENCE, \
      att_modifier=0, def_skill=stats.MAGIC_DEFENSE, def_stat=stats.PIETY, \
      on_success=None, on_failure=None, anim=None ):
        

    def handle_effect( self, camp, originator, pos, anims, delay=0 ):
        #Make opposed rolls by orginator, target. If no target, count as failure.
        

class PercentRoll( NoEffect ):
    def __init__(self, roll_skill=stats.CRITICAL_HIT, roll_stat=None, roll_modifier=0, \
      target_affects=True, on_success=None, on_failure=None, anim=None ):
    # Another typical initialization including roll stats
        self.roll_skill = roll_skill
        self.roll_stat = roll_stat
        self.roll_modifier = roll_modifier
        self.target_affects = target_affects
        if not on_success:
            on_success = list()
        self.on_success = on_success
        if not on_failure:
            on_failure = list()
        self.on_failure = on_failure
        self.anim = anim

    def handle_effect( self, camp, originator, pos, anims, delay=0 ):
        #Roll d100 to match a percentile score.
        #Makes num value based on originator roll skill, roll stat, and roll modifier. Compares target and originator rank
        #and decreases num if tar.rank > orig.rank then compares num to randint between 1-100. Success = num>=randint, fail otherwise
        

class SavingThrow( NoEffect ):
    def __init__(self, roll_skill=stats.AWARENESS, roll_stat=stats.REFLEXES, roll_modifier=0, \
      on_success=None, on_failure=None, on_no_target=None, anim=None ):
        

    def handle_effect( self, camp, originator, pos, anims, delay=0 ):
        #Roll d100 to match a percentile score.
        #int num based on stats vs randint(1,100) to determine whether to save
        


class HealthDamage( NoEffect ):
    def __init__(self, att_dice=(1,6,0), stat_bonus=None, stat_mod=1, element=None, \
      on_death=None, on_success=None, on_failure=None, anim=None ):
        

    def handle_effect( self, camp, originator, pos, anims, delay=0 ):
        #Apply some hurting to whoever is in the indicated tile.
        # Damage effects can clear fields, enchantments as a side effect.
        # Calculates dmg to target for an attack and handles consequent effects
        

class HealthRestore( NoEffect ):
    def __init__(self, dice=(1,6,0), stat_bonus=stats.PIETY, children=None, anim=animobs.HealthUp ):
        

    def handle_effect( self, camp, originator, pos, anims, delay=0 ):
        #Apply some healing to whoever is in the indicated tile
        

class ManaDamage( NoEffect ):
    def __init__(self, att_dice=(1,6,0), stat_bonus=None, children=None, anim=None ):
        

    def handle_effect( self, camp, originator, pos, anims, delay=0 ):
        #Apply some mana damage/mana loss to whoever is in the indicated tile
        

class ManaRestore( NoEffect ):
    def __init__(self, dice=(1,6,0), stat_bonus=None, children=None, anim=animobs.YellowSparkle ):
        

    def handle_effect( self, camp, originator, pos, anims, delay=0 ):
        #Apply some mana restoration to whoever is in the indicated tile
        

class StatDamage( NoEffect ):
    def __init__(self, stat_to_damage=stats.STRENGTH, amount=1, children=None, anim=None ):
        

    def handle_effect( self, camp, originator, pos, anims, delay=0 ):
        # Applies stat damage to target 
        

class StatRestore( NoEffect ):
    # Remove the stat damage from this model.
    def handle_effect( self, camp, originator, pos, anims, delay=0 ):
        
        target = camp.scene.get_character_at_spot( pos )
        if target:
            target.stat_damage.clear()
        return self.children


class InstaKill( NoEffect ):
    # This effect automatically kills the target. Sets target.hp_damage = to its max hp + 9999. Activates monster so any friends
    # can take revenge
    def handle_effect( self, camp, originator, pos, anims, delay=0 ):
    

class Paralyze( NoEffect ):
    # Paralyzes the target for a number of turns.
    def __init__(self, max_duration=4, children=(), anim=animobs.Paralysis ):
        

    def handle_effect( self, camp, originator, pos, anims, delay=0 ):
        # Similar effects after coded same way with change to target attribute
        """Do whatever is required of effect; return list of child effects."""
        target = camp.scene.get_character_at_spot( pos )
        if target:
            # Start by activating the target.
            camp.activate_monster( target )

            if camp.fight:
                camp.fight.cstat[target].paralysis = random.randint(1,self.max_duration)

        return self.children

class CauseSleep( NoEffect ):
    # Set the Sleep status to True."""
    def __init__(self, children=(), anim=animobs.FallAsleep ):
        

    def handle_effect( self, camp, originator, pos, anims, delay=0 ):
        

class CauseSilence( NoEffect ):
    # Set the Silence status to True.
    def __init__(self, children=(), anim=animobs.SpeakSilence ):
        

    def handle_effect( self, camp, originator, pos, anims, delay=0 ):
        


class Enchant( NoEffect ):
    # Adds an enchantment to the target's condition list.
    def __init__(self, e_type, children=(), anim=None, alt_dispel=None ):
        

    def handle_effect( self, camp, originator, pos, anims, delay=0 ):
        # Adds enchantment to target.condition if no instance of ench. currently exists
        

class PlaceField( NoEffect ):
    # Adds a field to the gameboard.
    def __init__(self, f_type, children=None, anim=None ):
        

    def handle_effect( self, camp, originator, pos, anims, delay=0 ):
        # Remove scene.contents at pos and puts new field in its place
        

class TidyEnchantments( NoEffect ):
    # Remove enchantments of a type from character, remove fields of type too.
    def __init__(self, e_type, children=None, anim=None ):

        
    @staticmethod
    def tidy( camp, pos, e_type ):
        target = camp.scene.get_character_at_spot( pos )
        if target:
            target.condition.tidy( e_type )
        target = camp.scene.get_field_at_spot( pos )
        if target and e_type in target.dispel:
            camp.scene.contents.remove( target )
    def handle_effect( self, camp, originator, pos, anims, delay=0 ):
        # Calls tidy passing parameters given with self.e_type
        


class CallMonster( NoEffect ):
    def __init__(self, habitat={ context.HAB_EVERY: True }, max_level=1, children=None, anim=None ):
        

    def handle_effect( self, camp, originator, pos, anims, delay=0 ):
        # Attempt to summon a creature for the requested pos
        target = camp.scene.get_character_at_spot( pos )
        if not target and not camp.scene.map[pos[0]][pos[1]].blocks_walking():
            # This tile is clear. Feel free to add a creature here.
            # Add to myteam if originator true and append summon to pos and let summon aid in combat
            

class RestoreMobility( NoEffect ):
    # Remove paralysis and sleep.
    def handle_effect( self, camp, originator, pos, anims, delay=0 ):
        # Drop mobility problems from targeted character.
        # camp.fight.cstat[target].paralysis 0 and .asleep false
        


class Probe( NoEffect ):
    # Places the Probe animob.
    def __init__(self, children=(), anim=None ):
        

    def handle_effect( self, camp, originator, pos, anims, delay=0 ):
        # Set target.probe_me to True
        

class MagicMap( NoEffect ):
    # Reveals all tiles; target doesn't matter. 
    def handle_effect( self, camp, originator, pos, anims, delay=0 ):
        for x in range( camp.scene.width ):
            for y in range( camp.scene.height ):
                camp.scene.map[x][y].visible = True
        return self.children

# Define Constants for mob presets
ANIMAL = {stats.UNDEAD: False, stats.DEMON: False, stats.ELEMENTAL: False, \
    stats.PLANT: False, stats.CONSTRUCT: False, stats.CELESTIAL: False}
ALIVE = {stats.UNDEAD: False, stats.DEMON: False, stats.ELEMENTAL: False, \
    stats.CONSTRUCT: False, stats.CELESTIAL: False}
CAN_DROWN = {stats.UNDEAD: False, stats.DEMON: False, stats.ELEMENTAL: False, \
    stats.PLANT: False, stats.CONSTRUCT: False, stats.WATER: False, 
    stats.CELESTIAL: False}
PLANT = {stats.PLANT: True }
UNDEAD = {stats.UNDEAD: True }
UNHOLY = {(stats.UNDEAD,stats.DEMON): True }
CONSTRUCT = {(stats.CONSTRUCT,stats.BONE): True }
OTHERWORLDLY = { (stats.UNDEAD,stats.DEMON,stats.ELEMENTAL,stats.CELESTIAL): True }

class TargetIs( NoEffect ):
    # An effect that branches depending on if target matches provided pattern.
    def __init__(self, pat=ANIMAL, on_true=(), on_false=(), anim=None ):
        

    def handle_effect( self, camp, originator, pos, anims, delay=0 ):
        # Determines whether target has certain attributes or not
        # Following classes very similar in structure
        target = camp.scene.get_character_at_spot( pos )
        if target:
            if context.matches_description( target.TEMPLATES, self.pat ):
                return self.on_true
            else:
                return self.on_false
        else:
            return self.on_false

class TargetIsAlly( NoEffect ):
    # An effect that branches depending on if target is an ally.
    def __init__(self, on_true=(), on_false=(), anim=None ):
        

    def handle_effect( self, camp, originator, pos, anims, delay=0 ):
        # Checks if target.is_enemy( camp, originator ): instead for second if
        

class TargetIsEnemy( NoEffect ):
    # An effect that branches depending on if target is an enemy.
    def __init__(self, on_true=(), on_false=(), anim=None ):
        

    def handle_effect( self, camp, originator, pos, anims, delay=0 ):
        # Checks target.is_enemy also

class TargetIsDamaged( NoEffect ):
    # An effect that branches depending on if target is damaged.
    def __init__(self, on_true=(), on_false=(), anim=None ):
        

    def handle_effect( self, camp, originator, pos, anims, delay=0 ):
        # Checks if target.hp_damage <= 0: to determine success.


# not sure what this does
if __name__=='__main__':
    dice = (1,8,0)
    total = 0
    for t in range( 2000 ):
        total += sum( random.randint(1,dice[1]) for x in range( dice[0] ) ) + dice[2]
    print float(total) / 2000.0
```