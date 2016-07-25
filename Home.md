Welcome to the Vandal_Hearts_Remake wiki!

# Introduction

This project aims to recreate (or clone) Vandal Hearts in Fire Emblem top-down style.

## Dependencies

The project runs using Python 3.5.2, and depends on the Cocos2D library (version 0.6.4).  Tiled is needed if you are planning to create map files.

## Battle System

There are hidden variables which influence the battle system.  For an example see the first stage, Zoot and the bandits have the same stats but do different damage.  Without knowing the class modifiers (I presume), I have implemented a modified version of the Disgaea damage system (Reference to come).

Directional multipliers have been implemented (+0% front, +25% side, +50% back).

Support bonuses have not been implemented.  Ideally the AI will optimise the use of the support mechanic to damage the player.

Archers can now shoot in any direction.  This means the line-of-sight mechanics are harder, and I have not implemented these yet.

No magic has been implemented.  This will come with the Chapter 4, Stage 1 update.

As the view-point is 2D (currently) there is no concept of height.  Cocos2D on Python does not support Isometric natively, and I don't have the required tiles even if it did.  More work needed here.

## AI

First version of the AI is working.  Enemies will attack a (pseudo-)random enemy in range, or alternatively move towards the nearest (reachable) enemy.  If no allies are attackable, then the enemy will remain in the same place. 

I plan to calculate influence maps for allies and enemies, then use "Rally Points" to control the strategic layer.  The tactical layer will work out whether to attack or move towards the nearest Rally Point, and attempt to maximise damage among units selected to attack.  To force the pace of the game the Rally Points will move closer to the ally every turn.

## Resources

Seems like an interface could be written to extract sprites, menus, etc from an existing CD image of Vandal Hearts on the users system.

Hypothetically, menu backgrounds, some sprites, some audio and the videos are available fairly easily through the CD images. Extracting them programatically with Python may not be easy... 

Map tiles are buried in an omnibus file; likely including text, pre-battle movement, animation and triggers.  Not much hope of extracting the tiles with my level of hacking.

## Contact

Contact me at ChrisPBall1@gmail.com to discuss this project.
