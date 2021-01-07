The following is a copy/paste of my manual. It lacks formatting and pictures.

Kevin Bagnato

March 20, 2020

CMPS 366

Dr. Kumar

5 Crowns: Python Manual

Bug Report

-	Jokers not detected in assembly – see Investigation
-	Help discard is not perfect.
o	Will suggest dropping jokers not used in an existing assembly
o	Can suggest dropping the card just picked up
	E.g.: case 2: computer will pick up QH to use with JH, then drop QH because it is the highest unused card. 
	This is because when my algorithm sees there is no single card that can be dropped to go out, it will look at all the cards remaining after assembly and check what cards are ‘useful.’ The issue is that usefulness has only one rank - there is no order of precedence for how useful a card is. A card is deemed useful if another card in the hand either: has the same face, making it useful for a book; or, has the same suit and a face within 2 face values, making it useful for a run. If all cards are deemed useful, it will drop the highest unused card. This can be the card it just picked up, resulting in a contradictory move (i.e. picking up a card because its useful, then dropping the same one because it is not currently used)
-	The Move button does not disable at times. Most cases are caught (which notify the user they mis-input) but sometimes the user can move when the round should be over.
 
Investigation – Jokers excluded from assemblies

Background

During the presentation, there was a bug where the user could not go out although they had a complete hand. It was round 1 and the hand was [3D J1 J2]. When the user tried to go out, the program explicitly said 3D J1 J2] is not a valid assembly. The bug was that the game must not include jokers in its assemblies.
Debugging
In order to debug this, I began testing the Assembler class in start.py.
My first step was checking the result of Assembler.getAllBooks, passing a hand with two 3s and three Jokers. This results includes all permutations ([3D J1 J1], [3D 3D J1], [3D 3D J1 J1], [3D 3D J1 J1 J1], etc).
Knowing that the individual books are valid, I next checked Assembler.getBestAssembly. This again resulted in the desired, valid books with no remaining cards.
Finally, I created a serialization file with the user’s hand set to these specific cases. In each instance, the game suggested going out and allowing the player to do so.
Conclusion
This bug is not repeatable and requires no further attention.
 

Features
Missing:
-	There is no file input/output pathname validation
Extra:
-	There are no extra features to report.

 
Technical Reasons for Python

This language was chosen primarily for its rapid development capabilities. Its high level allowed me to quickly create classes, write methods to read/write from files, and most importantly get started with a GUI. The Python-compatible Tkinter is also one of the leading reasons for choosing Python, because it too is relatively easy to pick up with thorough documentation. This was the only dependency, making for more streamlined development.

I had a fairly easy time recreating my project from the structure of my Java project. I created one object class at a time, with a client class to test everything incrementally. This was all tested and documented. Like I learned from Dr. Kumar’s Sunday lecture, I also left my test code and print statements in the program, commented out, to be reused if need be.

My first technical issues arrived from my constructors which used default parameters. Researching revealed that Python will create aliases for objects with the same value (the default values). This was resolved with copy.deepcopy, which is now used in all my classes constructors.

A similar issue arose when I tried to use a CardDealer class, functionally identical to Dr. Kumar’s class. I implemented this in my Java Android class with no issues, but it proved troublesome in Python. The two piles were not aliases of each other, but both decks would be decremented (a card would be removed from the pile) although the algorithm was only dealing from one at a time. I avoided this by having a Deck class which represents the entire playing deck, rather than having a pair of duplicate piles. 

Developing the Assembler first appeared to be a straightforward task but there were some complications. One of the first was that I could not remove duplicates hands from a list of all assemblies. Although this worked in getAllBooks, it would not in getAllRuns, resulting in some inefficiency. I sort the decks before comparing them; I tried overriding the comparator operators in the Card class; the algorithm is the same in getAllBooks; still I found no solution. This results in computational inefficiencies when finding the best assembly.


What I liked
-	Python can return lists, which made the Player help functions easier to manage. Instead of having class variables designed to be dedicated return values, I am able to easily return both the choice and the reason together
-	The documentation is extensive with plenty of example online.
-	The lack of punctuation makes for more readable code


What I didn’t like
-	Python does not declare variables by type. This led to many unforeseen errors when testing my Assembler class, specifically because of the Cards faces. Card.getFace would not always return the same type – sometimes an integer, sometimes a string.
-	Being an interpreted language, an IDE (Visual Studio in my case) does not acknowledge errors (syntax, type) as rapidly as, say, C++
-	Python cannot define multiple constructors, which seemed troublesome at first.
-	When objects are printed their __str__() method is not automatically called.


 
Class Descriptions

Model = Game

View/Controller = Board

Assembler

This class acts as the brains for the players by determining the best possible books/runs. It includes static functions for determining if a given hand (vector of cards) is a book or run; to get all possible books and runs from a given hand; to sort the given hand prioritized by face or by suit; to get the best set of assemblies with the lowest possible score of the remaining hands; to get the hand returned in order of the best assemblies followed by the remaining cards. 


Board

This class is the view/controller. It creates a Game object to use as the model and populates a tkinter window using the data from the model. The Board handles user input and calls appropriate API methods in the Game to handle the logic, including: user drawing from a pile; user discarding from hand; creating seriation popups to pass a filename to Game; all button input (Move, Help, Next Round, Quit, etc). The Board also begins the main loop, becoming the entrance point for the program.

Card

This class represents a single playing card with a suit, face, and wildcard status.

Computer

This class is a child of the Player class. The Computer overrides drawCard and discardCard using logic from the Assembler to make its decision. It has an extra class variable to store the reasoning behind its last move). 

Deck

This class creates the complete set of cards required for a full game (108 total Cards). 

start

This is used for developing the model’s code. It is not used in the final program.

Game

This class manages the Players and the Round to play through a complete game. It contains flags to maintain the current state (e.g. which player is next, if they have gone out, etc). It is controlled through the Board via its API methods. It used to play through the game via command line, but has since been commented out.

Player

This class represents a single Player by maintaining a score and a hand of Cards. It has functionality to pick up and put down from given piles; to determine if they can go out; to go out entirely; to offer help drawing and discarding. 

Round

This class coordinates a full round between players and card piles. It will also load and save files. 
Project Log
March 11
Create Card.py with face, suit, and toString. (15M)
Create start.py to test this out. Successfully create a list of Cards (20m).
Overload __eq__ and __lt__ in Card (10m). Don’t create __gt__ but it seems to work based off the others (5m)
Print X J Q K instead of  10 11 12 13 (5m)
Create/test isJoker is isWildcard (10m)
Create Deck.py which creates a full deck and can shuffle them (20m)
Create Deck.dealCard() which removes and returns the first card in the deck (25m)
Create CardDealer and drawcard (30m)
Remove CardDealer, change deck to be the full deck (108 cards) (5m)
Create Player with score, hand, accessors (20m)
Create Round with initializer, __str__. Cards are dealt in 2s, mistakenly (45m)
Duplicate cards are because the player’s hands share a memory address (https://stackoverflow.com/questions/16408472/print-memory-address-of-python-variable). This is easily remedied by passing empty values through the constructor (the default values caused the alias) (20m)
Testing and it seems wildcard status doesn’t work? (20m debugging, can’t find source)
Read file in python given from user string (10m) (easy)
Loop through each line in the file, grab all integer values and boolean human next (20m)
Parse string to list of cards (10m)
Successfully create a new round from file (30m)
Create save (5m)
Create Game and load (5m)
Add copy.deepcopy to all constructor arguments that are lists (15m)
Research Tkinter (30m)
Create basic frame   (20m)
Create Computer with drawCard (20m)
Research and implement inheritance in python 30m)
Implement drawCard, discardCard in both Player and Computer. Implement game.moveComputer with filler logic (45m).
Implement humanDrawCard which draws a card from the given pile. Debug problem where the new card would not stay in the human’s hand (45m)
Implement humanDiscardCard which drops a given card. Next player flag is updated after each player discards (15m)
Create Assembler with isBook, sortHandByFace (45m)

March 12
Create Assembler.sortHandBySuit(), it will not sort jokers properly although it uses the same sortJokers method that sortHandByFace does (60m)
Implement deepcopy in card constructor after alias with inRun between Jack and Joker (both face 11) (15m)
Finalize isRun (10m)
Find typo in Card, now wildcards are correctly updated (10m)
Implement Assembler.getAllBooks() (20m)
Struggle with removing duplicates from the list (25m)
Implement getAllRuns(25m)
Implement getAllAssemblies (20m), duplicates remain
Create Assembler__str__() and initializer, accessors including getPoints (45m)
Fix getAllAssemblies, find that getAllRuns goes not work (30m)
Fix getAllRuns (45m)
Fix getBestAssembly, it can compute a 13-card hand with little delay (30m)
Implement getBestHand which takes a hand and returns it in the best order (assemblies then remaining cards) (20m)
Implement Game.play with an attempted event based loop. players alternate, the computer automatically goes (2 hrs)
The computer now prints rational by returning it with the choice from help functions. (20m)
Find and correct bug where the program would crash while sorting the cards (because the joker suits are strings which cannot be compared to ints) (20m)
Load case 1 and hit error when trying to “an only concatenate str (not "int") to str”
Fix type issue by returning integers for getFace, getCard, and loading from a file (20m)
Update Player.helpDiscard() to drop a card if all the others can be assembled (20m)
Update Round.load() to update all wildcards. Update Card.updateWildcard to parse face to int (which appears to be a string after loading from file) (20m)
Update Game.play() to store the round winner and print their assemblies (10m)
Update Game.play() to have the round loser make one more move and print their assemblies. Case 1 is not detected (5T 7T 8T 4C*) (15m)
Update Board
•	add colors backgrounds of players labels (10m)
•	add padding to all children in mainframe (5)
•	add frames to contain each player (20m) 
•	add more buttons which print when clicked (15m)  

March 13
Update Board to dynamically create new button in human’s frame at the click of ‘new game’. This button will call a simple print function when clicked with an argument using lambda(15m)
Research MCV and tkinter (45m)
Update View   (45m)
Create Controller class that has a Game and Board (View) and can start the game (30m)
Add Game object to Board class. Instantiate it on New Game click and print human’s hand on Move click (20m)
Add multiline textbox to act as console. Create function to add given text to it (30m)
Create Board.updateBoard which will update the round number (15m)
Research implementing a Controller class , fail to implement (60m)

March 14
Leaning towards combining my View/Controller like I did with Android Java
Add help button (5m))
Update updateBoard to print to the user the top of the draw and discard piles, confirming this by printing to command line the full piles (10m)
Update updateBoard to update the round number and next player (5m)
Create updatePile which accepts a frame (intended for draw or discard body) and a card, and creates a button representing the given card. On click it will call a function passing the card (20m)  
Update updateBoard to update player’s scores (10m)
Create updateHand to update the cards in the player’s hand. They do not print the correct card (15m) 
Update updateBoard to update the computer’s hand (10m)
Update board by creating a button for each possible card in the human’s hand during initialization (like my Java Android app). These begin hidden and are updated with the human hand, showing only what’s necessary. On click they print the correclating card (45m)
Create updateComputerHand which will create a button for each card in the computer’s hand (10m)  
Implement load with a hardcoded value (filepath to case 1) it will load the game as it should. (5m)
Create popup for loading a game (which it will do) (30m)  
Update Round.fileToRound to include the entire score (it was only taking the first index, e.g. 1 instead of 173) (2m)
Create a popup with functionality to save a game to a given file (15m)
Code cleanup (30m)
Create userClickedPile, userClickedCard, which handle user click events. By checking the flags in game (getHumanNext, waitingForHumanDiscard) the cards can be picked up and dropped. The computer will go when it’s not the user’s turn (45m)
Implement auto scroll on the console (5m)
Players can now alternate making moves with help offered at each step (15m)
Create help methods to go with button (35m)
Debug error when getting help, find that all cards seem to be wild. No solution yet (40m)
Add go out button (2m)

March 15
Add flag to only allow human to go out after they make their moves (15m)
Track down a bug where the game could not continue past suggesting which card to draw from. There was a typo in one return case in Player.helpDraw (45m)

March 17
Fix type error bug in Assembler by forcing the new card faces in Round.stringToHand() to always be integers (10m)
Update Player.goOut to return the best assembly, and remove all cards from hand if all cards have been assembled (10m)
Update Board.move to check if the computer went out - if so, enable a flag and notify the user of their last turn (10m)
Update Board.userClickedCard to notify the user when they can go out (5m)
Try to implement proper going out functionality, 3T 9S J3 is not considered an assembly (15m)

March 18
Review and cleanup code (20m)
Fix typo in Game.humanCanGoOut() that caused the game to always recommend the user goes out (5m)
Update Board.userClickedCard to check if a player has gone out already (i.e. the computer) and if so notify the player that the next round should begin. Also update Board.userGoOut to check if the other player has already gone out and if so not allow that (20m)
Create Board.coinToss which will make a popup with Heads and Tails as buttons. They will console log their respective calls (15m)
Create popup for coinToss which will update the first player accordingly. It is created when New Game is clicked and destroyed after a call is made (25m)
Update Board.nextRound and user go out so players now go , the opponent makes one more move, and the round ends afterwards. Players earn points for the cards remaining after assemmbly (30m)
Text and tweak Board so players can properly go out, make one more move, and begin the next round (20m)
Update Player.helpDraw 

March 19
Begin implementing Player.helpDiscard using logic from my Java project. (35m)
Improve both help methods (45m) – still need to be revisited
Update Board.nextRound to stop after Game.NEXT_ROUND (5m)

Update bug in Board to show all cards in hand in rounds after 9 (previously it capped at 11 cards) (15m)
Update nextRound button to be disabled until after the player who did not go out makes their last move (10m)
Update Board.nextRound() to print assemblies and remaining cards of both players, add remaining cards score to their running score, and determine if the next round should load. If so, do it and enable the right buttons, if not print the winner (45m)
Update Board.load to set the update the game’s flags (5m)
Debug Player.helpDiscard (30m)
Update Assembler.isRun (20m)
Update Player.helpDiscard (20m)
March 20
Final code review (60m) 
How to Run the Program
The game can be played by running “python Board.py” from command line in the /src directory containing all python files. 
Screenshots:
 
Starting the program.

  
Starting a new game – the coin toss popups.

 
Losing the coin toss, enabling help, and clicking QS by accident. 
 
Loading a game – the load popup.

 
After loading the first serial case.

 
The user hitting move, the computer printing its rational, and immediately going out, and offering help to the user.
 
The user clicking the draw pile and getting advice for which card to drop.
 
The user clicks 8D and cannot go out. The next round can now be loaded.

 
The user tries to go out and loads the next round. No points are earned
 
Losing the game when both players go out.
 
Losing the round and earning points.
 
Saving the game.


