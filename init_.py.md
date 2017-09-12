# \_init\_

Init is the first file called upon starting the game and is thus mostly responsible for creating the window for the game ,making the main menu, and launching campaigns.

## main()
### the window
 The main function of \_init\_ configures the settings for the game window. Setting the window title, icon, and screen size in the first few lines.
``` python
    #set the window title
    pygame.display.set_caption("Dungeon Monkey Eternal","DMEternal")
    #set the window icon
    pygame.display.set_icon(pygame.image.load(util.image_dir("sys_icon.png")))
    # Set the screen size.
    if util.config.getboolean( "DEFAULT", "fullscreen" ):
        screen = pygame.display.set_mode( (0,0), pygame.FULLSCREEN )
    else:
        screen = pygame.display.set_mode( (800,600) )
```

to set fullscreen on or off one must change the fullscreen variable in "config.cfg" found in Users/"yourUser"/dmeternal in windows

### the menu
The main function then creates a menu by calling the rpgmenu module and then places at the center of the screen.
```python
    #initialize the rpgmenu
    rpgmenu.init()

    #find the center of the screen
    screen_center_x = screen.get_width() // 2
    screen_center_y = screen.get_height() // 2

    #create the menu, passing it the center of the screen and the titleScreenRedraw object which is documented below
    rpm = rpgmenu.Menu( screen,screen_center_x-100,screen_center_y + 25,200,200,predraw=TitleScreenRedraw(screen) )
```

Next individual menu items are added one at a time to the rpgmenu item. in the style of:
```python
    rpm.add_item( "x", y )
```
Where 'x' is the text to be displayed on menu and 'y' is the function to be called when it is clicked. Most of these are referring to def's in this module and will be addressed later in this document.

main() also has the code:
```python
    cmd = True
    while cmd:
        cmd = rpm.query()
        if cmd:
            cmd( screen )
        if pygwrap.GOT_QUIT:
            break
```
Which is just python waiting for clicks on the menu or the game to be exited
## PosterRedraw(object)
this class is responsible for the large images that this game uses for loading screens
```python
     def _init(self,screen):
     #loads the image and its position
     def __call__( self, screen ):
     #fills the entire screen with black and then redraws the image over it when called
```

## TitleScreenRedraw(object)
this class displays the images for the main menu
```python
    def __init__( self, screen ):
    #loads the logo and its rect(position)
    #loads the version number and its rect
    #calls big_bg_image()

    def get_bg_image( self ):
    #loads the background image and its rect
    def __call__( self, screen ):
    #fills the screen with black
    #redraws background image, logo, and version number
```

## Menu Item Definitions
each of these is a function that can be called by clicking on its menu item though some have been commented out

```python
    def choose_characters( screen ):
        #creates a new rpgmenu and adds load characters and random party options
        #load character is selected it calls the charloader module
        #if anything else is selected it calls random_party in the campaign module

    def start_campaign( init, screen ):
        #pops up a loading screen while the world is built
        #calls narrative to start creating a campaign
        #asks for campaign name
        #sets the campaign name and the party
        #places party in game
        #starts campaign

    def default_start_campaign( screen ):
        #merely calls start_campaign

    def bardic_start_campaign( screen ):
        #works exactly like start_campaign but sets the adv_type to "STUB_BARDIC" and the end_rank to 5
    
    def endless_start_campaign( screen ):
        #like start_campaign but sets the xp_scale to 0.25 and adv_type to "STUB_ENDLESS"

    def load_campaign( screen ):
        # makes new rpgmenu
        # adds and sorts all the game saves from the dmeternal file in the user's file to the menu
        # adds cancel option to back back to main menu
        # waits for input
    
    def test_campaign_generator( screen ):
        #generates a series of campaigns for testing purposes
```

NOTE: "Start Bardic Campaign", "start Gen1 Campaign", and "Test Campaign Generator" are commented out out but seem to be fully functional if re-enabled 