Welcome to this thing I made! This is the documentation covering (hopefully) everything this program is meant to do and the functionality of the various parts of it. If you want to know WHY this was created check out this [pastebin](https://pastebin.com/zbrw0StM). The tl;dr is that this was a program I created to help me make proper recordings (and soon streams) for the Orlando Runback FGC local. It's also my first publicly available coding project so that's also neat.

[**Download this tool here**](https://drive.google.com/drive/folders/1JvRmTKB77SHc7QG66Mk4f_HW3DJGtA4N?usp=sharing) 

# How to use

So the files in that google drive folder need to all be in the same location. It's .net 6.0 and I don't know why but apparently that's how they do things. My suggestion would be to download the files, put them in a folder and then put them somewhere you can actually find it again. Then right click BracketEdit v2.exe and Send to > Desktop to create a shortcut to actually use the program.

IF YOU BREAK THIS PROGRAM I WON'T BE SURPRISED, JUST TAKE THIS [COOKIE](https://assets.stickpng.com/images/580b57fbd9996e24bc43c0fc.png), REPORT IT TO ME [@Xdrag0n95](https://twitter.com/Xdrag0n95) AND CONTINUE WITH YOUR DAY.

[How the program looks like when opened](https://i.imgur.com/JKVgVOX.png)

[How the program looks like with all parts are shown](https://i.imgur.com/izPpfqk.png)

# Setup Area
![](https://i.imgur.com/21dGxzc.png)

This area is meant for you to set how many matchup groups are visible as well as where you have set your MAIN BRACKET FOLDER as well as your SCOREBOARD folder. These two folders will be referenced quite often and leaving these blank will usually, but maybe not always, result in a box popping up to tell you to point these out. The two '...' buttons are used to point to where these folders are but you can also type that in if you're familiar with the path.

The bracket size buttons are in this area to setup up how Losers Quarterfinals players are set, because apparently that's different for larger brackets...

# Player List and Button Cluster
![](https://i.imgur.com/jsK0BHw.png)

This area is meant to be used as a place to keep your current player list as well as perform various actions tied into this program.
## Player List
The large box under the 'Player List' is your Player List (who'da thunk it right?) the way you add things to this is by typing in the box above and either clicking 'Add to List' or pressing enter when done with the current name. This name will also be added to the suggestions for many textboxes elsewhere.
## Remove/Edit/Clear Players
Each of these buttons serves a different purpose and goes as such:
**Remove**: If there is a name selected in the Player List, it will be removed from the Player List and other areas that also include it.
**Edit**: If there is a name selected in the Player List, it will be removed from the Player List and other areas that also include it and then place that name back into the input area for names to be added to the Player List. Useful for making fixes for mistyping.
**Clear**: Clicking this button will remove all names from the Player List and any other areas that the list was suggesting to.

## Create/Recreate Files

Clicking on this button will create a folder on your desktop called 'Bracket' with a popup opening afterwards telling you to select this folder to create the rest of the folder structure and files. If you click this button with a 'Bracket' named folder on the desktop finishing the Folder Select Dialog will overwrite all the files in there. If you do not select a folder using this second dialog the newly created 'Bracket' folder will be empty.

## Scoreboard

Clicking this button will show or hide the Scoreboard part of this program.

## View Bracket

Clicking this button will show or hide the Bracket part of this program.

# Match Groups
![](https://i.imgur.com/jX5hnEU.png)

This area is a match staging area that allows you to 'report' scores and save them to the files created in the folder structure. It also can send this info to the Scoreboard part of this program to be used there.

## Bracket Area

This dropdown box contains various parts of a double elimination Top 8 bracket. It can also be written into for other parts of a bracket just in case you also want to stage those matches too. When selecting an area that is within the folder structure this program will attempt to read the .txt files within that specific folder.

## Player and Score Boxes

The P1 and P2 boxes are where your players names go, simple right? They also suggest names that have been added to the player list for an easier way to fill them out. The score box is, like the P1 and P2 boxes, where the corresponding players score goes. These can only be digits of two numbers in length if you ever need a reason to do that... These can be adjusted by 1 by clicking on the '+' or '-' buttons.

## Save, Load and Clear Buttons

Another smaller cluster of buttons with the following functions:
**Save**: Clicking this button will attempt to save files to the MAIN BRACKET FOLDER\Bracket Area folders saving to the 4 files within each folder each being Player 1 Name.txt Player 2 Name.txt Player 1 Score.txt Player 2 Score.txt
**Load**: Clicking this button will attempt to load files from the MAIN BRACKET FOLDER\Bracket Area folders as with the 'Save' button
**Clear**: Clicking this button will clear out both player names and reset the scoreboxes back to '0'. THIS WILL NOT CHANGE THE BRACKET AREA, KEEP THIS IN MIND.

## Make Active Match

Clicking on this button will bring up the scoreboard portion of this program, then using the information within this group box fill out the Scoreboards Bracket area, Player Names, and set scores to 0 before attempt to save the files to the SCOREBOARD folder.

# Scoreboard
![](https://i.imgur.com/KKvOTAP.png)

This is one of two additional pieces to this program adding a bit more functionality to using it. This scoreboard portion is used to adjust the files in the SCOREBOARD folder as well as saving results for use in the BRACKET portion of this program.

## Bracket area
The top textbox is meant to say which part of the bracket this match is occurring in. Typing into it will bring up suggested parts of a bracket for this to fill the box in with. It includes extra options like 'Winners Rounds 1&2' and 'Losers Rounds 1&2' in case you also want to use the scoreboard for more than just a top 8.

##  Player Boxes
These group boxes show the Name and score of the match being played. The top textboxes showing the player name and the large box in the center their current score. The 'Losers?' checkbox is hidden until 'Grand Finals' or 'Reset Finals' is in the bracket area box above the player boxes. Checking these will indicate which player is in losers bracket and when saving will output 'PlayerName[L]'

## Switch, Save All, Finish Match and Autosaving

More button clusters, more reasoning for why.

**Switch**: Clicking this button will switch the information of the player boxes. This will also check and uncheck the 'Switched?' checkbox for when saving files is needed.

**Save All**: Clicking this button saves the information of the textboxes into the corresponding files in you SCOREBOARD folder.

**Finish Match**: Clicking this button will send the scores back to the group which it came from for saving and sends the names to where they would end up in a real top 8 bracket.

**Autosave Checkbox**: When clicking the 'Finish Match' button while this is checked it will then automatically save the group which the information came from. Ease of use is nice but leaving this unchecked can let you proofread your bracket incase something doesn't look right (aka a misreport).

# Top 8 Bracket Layout
![](https://i.imgur.com/95ny5JC.png) 

Using all of the files created through this program this area intends to show you how the bracket is going. It can be used tp point out misreports or to show what matches can be staged in the group areas.

## Load Bracket and Auto Load

Clicking on this button will allow this program to read off the files in the MAIN BRACKET FOLDER. Checking the Auto Load box will perform this action automatically every 2 seconds.

# Hidden Items

The pictures shown here have displayed everything that this program uses within itself, however some of these items are hidden from view when actually being used. **The 'Switched?' Checkbox, 'Winner and Loser To' textboxes and the 'Losers' checkboxes ** are all hidden to reduce the window size of the program to actually fit fine on a 1080P monitor. This program is built vertically and leaving in the extra textboxes and sizing appropriately for them would cause the window to spill over the taskbar.

# Suggestions? Version 3? You broke something?

So since the source code is all available here it would be nice to get some ideas on how to improve it. However most discussions I see on coding sites I can't keep up with cause of my baby programmer brain, HOWEVER if you do have ways to potentially improve this program and are also willing to explain in code baby language then please, let me know here [@Xdrag0n95](https://twitter.com/Xdrag0n95). I've learned a lot through making this program but learning more won't hurt.

I do actually have plans for a version 3 of this program, though again, code baby. I want to implement smashggs api into this program for pulling player names but I have no idea how to do that and looking at even basic api stuff was hurting my brain. Once I get over this though and actually learn and code it, there will be v3.

Seriously though if you break something in this or if somethings wrong, [@Xdrag0n95](https://twitter.com/Xdrag0n95).