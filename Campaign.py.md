# Documentation for campaign

**Contains much of the methods for starting the game, party management, etc.**

## Campaign(object)

The campaign object is a holder for everything that goes into a DMS campaign.  
Starts game, restarts, and has overall party management (not individual members, but for overall stats and things)

```python

class Campaign(object):
    def __init__(self, name, scene, entrance, xp_scale):
        # initializes name, party, graveyard, scene, entrance,
        # destination, contents, scripts, known spells, fight, gold, day, and xp_scale
    def add_party(self, party):
        # Add the party, give them random spells, fill the known spell list
        for pc in self.party:
            # loops through all spells, checks if player has them, if so,
            # sets has_color[index] = True
        for spell in spells.SPELL_LIST:
            # if character has color of random spell gem, say they know spell.
            # spell is from spell list. gives spell to list if spell rank is 1.
        for t in range(3):
            # if spell rank is 2, only give them 1 rank 2 spell at random -
            # does this 3 times, no repeats.
        self.update(library)
    def first_living_pc(self)
        # returns first living PC in party
    def num_pcs(self)
        # returns number of living PCs in party
    def party_rank(self):
        # returns average party rank of all members
    def party_spokesperson(self):
        # returns PC with highest charisma
    def party_stat(self, ps_skill, ps_bonus=None):
        # Returns best stat of all party members for a certain skill
    def save(self, screen=None)
        # saves campaign to file, uses cpickle
    def activate_monster(self, mon):
        # prepares monster for combat - either fighting or not
    def place_party(self):
        # Stick the party close to the waypoint. Random entry point from options of certain
        # distance
    def remove_party_from_scene(self):
        # If any of your pcs are in the scene, remove them
    def rest(self, max_restore=1.0):
        # Increment the day counter, restore hp and mp.
    def check_adventurers_guild(self, screen):
        # game restarts. if party is all dead & you have attr, move to adventurers guild
        # (game restarts). places party if you choose them after restart
    def play(self, screen):
        # plays the game. the method that __init__ calls to start the campaign/game!
        # If the campaign is loaded without a party,& there's an adventurer's guild around,
        # try to load a party.
    def active_plots(self):
        # yields active plots either in scene scripts or campagin.scripts
    def current_root_scene(self):
        # Return the city where the action's currently taking place.
    def current_world(self):
        # Return the world where the action's currently taking place.
    def dump_info(self):
        # Print info on all scenes in this world.
    def add_story(self):
       # adds story to current plot state, builds the narrative
    def library_has_spell(self, nuspell):
        # Return True if the library already has this spell.
    def update_library(self):
        # for each player in party, for each technique of player, if spell not in library
        # then add spell to known spells
```

There is also a browse_pcs method not in a Campagin() object

```python
def browse_pcs(screen):
        # Look at the previously created characters.
        # Start by loading all characters from disk.
```

Another class, `class Random_party(list):` exists as well, used to generate random party members
```python
class Random_party(list):
        # Create a random party of adventurers
        # Has list of all classes, chooses a random fighter, thief, priest, mage in a class variable (not list var)
        # uses init to append these characters to the random_party object
    def create_pc(self, job):
        # Create a PC with the given job. Gives them random species, gender.
        # What init runs to create a char
        # checks to see if char is better than any other generated character and returns best - 5 random iterations
    def newpc_is_better(self,newpc,oldpc):
        # eturns True if stats of newpc is better than oldpc stats, using rate_stats to determine
    def rate_stats(self, canpc):
        # Return a score rating the statistics of this candidate PC
```