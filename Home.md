# NotHack
![LudumDare 48 Hour Game Contest #1](https://www.pygame.org/contests/ludum1/nothack.jpg)

Welcome to the NotHack wiki!

Roger 'Denor' Ostrander (Original NotHack author):
> ...inverse of the typical RPG...

Randel Reiss (Current NotHack developer):
> I love that Roger's OOPS architecture allows enemy AIs to attack one another.

* [Android](#android)
* [Running](#running)
* [Enhancements](#enhancements)
* [Files](#files)
* [History](#history)
* [Legality](#legality)

## Android
In 2014, Randel Reiss and Tim Enbon, made an advanced (commercial art & sound) version of NotHack for the Andriod.  Randel Reiss is working on a basic Android version of NotHack for 2019.  That coming basic Android version will available royalty-free on this project.

## Running
NotHack is developed and tested under Python 2.7 and PyGame 1.9.1.
Your version of Python can be verified with:  
`> python --version`

Python 2.7 can be installed with:  
`> sudo apt-get install python2.7`

PyGame can be verified with a little Python code.  Just make a VERSION.py file containing:  
`import pygame`

`print pygame.version.ver`

and run it with:  
`> python ./VERSION.py`

The latest version of PyGame can be installed with a:  
`> sudo apt-get install python-pygame`

NotHack itself should be run from within the NotHack directory with:  
`> python ./nothack.py`

* Use the arrow-keys to Start the Game or Quit.
* Use the h-key to bring up the Help menu.
* Use the ESC-key to quit the game.

## Enhancements
Randel Reiss is currently working on:
* Player Guardian leveling
* Crash bug that occurs when player Guardian dies during painted menu display.

Randel Reiss' prior enhancements:
* Fixed ai.py spawning bug.
* Arrow keys support for player movement.
* Return key support.
* Player's Gold amount display.
* Apply/Use command only lists non-Equippable items (potions).
* Fixed remove Potion after use bug.
* Added h-key activated Help menu.
* Startup console identification.
* Added sound support and sound files.
* Added ambient music support.
* Added Character XP, Gender, Race, and Class.

## Files
Keyboard Events are handled in gameplay.py.  Detection of movement of player Guardian character and activating various menus, such as Help, Equip, Sell, etc.

The main Character class (Which the player Guardian and invading Adventures inherit from), and loot Item class structures and their methods are in entities.py.  Character objects can move, heal, equip, and damage.  Item objects can check their value, be equipped (grant attributes to their Character instance), be uneqquiped.

The menu objects are created in invenory.py with calls to the menu class and methods of menu.py.  Sell Item, Drop Item, Equip Item and Un'Equip Item menus are all assembled from dynamic lists of items in inventory.py.  One menu exception is the titlescreen.py start menu which access the menu.py class directly.  The end screen menu is in menu.py and is an called from death within tileengine.py.

The invading Adventurers class (based on entities.py's Character class) are in ai.py.  What level, stats, weapons, armour, and path to the goal the Adventurer will have.

The play area is maintained by tileengine.py.  You'll find the language of the .map file here, the mapping of the visual sprites to that map, scrolling & centering of the map to the player Guardian, and where dropped loot gets left on the board - both coordinates and the correct layered sprites.

The main event loop is in states.py.

## History
As of 2019, Randel Reiss maintains NotHack.

July 13th, 2002, Roger 'Denor' Ostrander wrote the original NotHack as an entry to [LudumDare 48 Hour Contest](https://www.pygame.org/contests/index.shtml) #1.  Here's Roger's words:
> My game's based on the inverse of the typical RPG premise; normally at some point the heroes have to go out and defeat some guardian to get something important. In my game, you are that guardian.

> I'd picked up Python for work a few months back and fell in love with it. I'd known SDL for even longer, and while I'd had my eye on Pygame for a while I'd never really come up with a project I wanted to do with it. The 48 hour compeition seemed like a golden opportunity. Going was slow at first, because I had to learn pygame - my familiarity with SDL helped at times, but also slowed me down when I'd have to stop and say "Okay, SDL does something this way, is it the same in Pygame?" and then look it up.

> As the competition continued, however, and I figured how to convert usual C++/SDL idioms into Pygame idioms, the pace picked up rapidly. I added two features of the game (selling items and using health potions) in the last hour of the competition, for example.

> Overall, I liked my Pygame experience. There were bugs in my game, sure, but they weren't the kind of memory-trashing bugs that I'd occasionally introduce into my C++ programs. On more than one occasion, I was glad that I was tracking down mundane errors rather than dealing with the agony of getting my pointers all in a row. In the end, there's a lot of things I'd fix about the game. Selling, for example, simply picks a random number for the value of an object (so you could buy a health potion and sell it back for more). Originally, my game had a plot. But it's still a playable and fun game, so I count it as a success :) 

Roger's original untouched version is here: [nothack.tgz](https://www.pygame.org/contests/ludum1/nothack.tgz)
*** There's an ai.py bug with a raise/except typeCasting that needs to be fixed for the original to run.

## Legality
As usual, everyone owns their own code, art, sound, etc.  It means that what ever you build on top of this shouldn't be sold commercially.  Learn from this and have fun!
