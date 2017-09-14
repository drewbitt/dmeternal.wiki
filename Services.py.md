# Services

## Manages the shop, the inn, and the temple. Also manages job training and spell managing

### Contains the class for Shop, class for SpellManager, class for Inn, class for JobTraining, and the class for the Temple

File starts with listing item types of the general store, minimal store, armor store, weapon store, and magic store. These are placeholders for their types, later to be replaced with their actual object.

All of these classes focus heavily on their respective menus

#### Shop - Manages inventory/wares, identifying items, buying/selling, & the menu for the shop

```python
class Shop(object):
    def generate_item (itype, rank, magic_chance):
        # Generates items, where there is a small possibility of generating a magic item
        generates 10 items, magic chance determined by magic_chance * randomint
    def update_wares (explo):
        # Once a day wares gets updated - deletes items, makes sure there's one of each ware_type, and then fills the store up to capacity. Shopkeeper friendliness important
    def make_wares_menu (explo, myredraw):
        # Returns menu for display when making wares
    def improve_friendliness (explo, item, modifier=0):
        # Dealing with a shopkeeper will generally increase friendliness.
        Still uses randint * chraisma
    def calc_purchase_price (explo, item):
        # The sale price of an item depends on friendliness.
        returns item cost if not self.npc.
        if self.npc,
            returns self.npc.get_friendliness with weird math
    LIMITED_QUANTITY_ITEMS = (items.SCROLL, items.POTION, items.GEM)

    NOTE mymenu.query() - query returning False means selection was cancelled.

    # MOST OF THESE DEAL WITH MENUS

    def buy_items (self, explo):
       # Buy items. Remove gold. Add to inventory. If item is enhanced, get that one, otherwise youre buying a copy
       # Interacts with menu
       # Checks if you can afford, deals with shop quantity, removing wares, etc.
    def sale_price (it):
        # If item identified, return price to sell by including enhancements; else, just price to sell
        # Does similar stuff as above. Menu
    def sell_items (self, explo):
        # Sell items. Get gold. Don't get more money from identified enhanced weapons. Maybe add as feature?
        # Interacts with menu
    def identify_items(self, explo):
        # Identify items to see their true nature. Enhanced items are more expensive when buying, not selling atm
        # Interacts with menu
    def enter_shop (self, explo):
        # Find out what the PC wants to do
        # Interacts with menu
    def __call__(explo):
         # __call__ method is called when the instance is called
         # sets up charsheets, menu elements like Exit, sets self.pc
```

#### Spell Manager - Methods for learning/discarding spells, menu for library/spells

```python
class SpellManager(object):
    def learn_spell(explo):
        # Learn spell chosen from menu, adds that spell to your pcs techniques
    def discard_spell(explo):
        # Removes spell/technique from pc from menu choice
    def enter_library(explo):
        # Find out what the PC wants to do when entering library - shows menu
    def browse_spells(explo):
        # Browse shops spells
    def __call__(explo):
        # sets up charsheets, menu elements like exit, sets up set.pc
```

#### Inn - Very simply class

```python
class Inn(object):
    # Could be a method but currently is a class. Just the menu for the inn, rests you, removes gold
    # just has __init__ and __call__, menu for inn, removes gold and does camp.rest()
```

#### Job Training - Methods for choosing a job. Menu too

```python
class JobTraining(object):
    def can_take_at_least_one_job(pc):
        # Return true if this PC can take at least one of the jobs on offer, checks if can take level
    def choose_job(explo):
        # Choose job. Simple check for your level / job level
        # Shows menu. If you choose job, pc.advance
    def __call__(explo):
        # menu stuff for job training, like exit. charsheets. self.pc defining.
```

#### Temple - Class for healing, resurrecting, etc. Includes menus

```python
class Temple(object):
    def __init__():
        # sets costs of different services

    # then there's various methods for getting costs of services. need these because pc rank may change without the Temple object being updated I guess? idk, getter methods in Python is weird

    def get_return_pos(explo):
        # Returns (x,y) of the position of the first living pc. Adjusts entry points.
    def resurrection(explo):
        # Removes pcs conditions and returns them from the graveyard
        # Does menus
    def restoration(explo):
        # Heals all players for gold
        # Does menus.
    def cure_position(explo):
        # Cures posion status on all pcs for gold
        # Does menus
    def remove_curse(explo):
        # I think you know
    def __call__(explo):
        # Overall menu for choosing type of service you want
```