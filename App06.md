Welcome to the App06zuul wiki!

My App06 consists of a game controlled by the arrows keys on the keyboard which will enable you to move your player up and down as well as sideways.

![Player](file:///Users/abdullaalqattan/Desktop/Screenshot%202021-02-24%20at%2010.04.17.png)

Also, there are different types of food for you to collect which will allow you to increase your score as you play the game. 

![Food](file:///Users/abdullaalqattan/Desktop/Screenshot%202021-02-24%20at%2010.10.39.png)

They are also bombs implanted into the game, so when you hit the bomb it's game over.

![Bomb](file:///Users/abdullaalqattan/Desktop/Screenshot%202021-02-24%20at%2010.12.28.png)

Also, the game is equipt with a timer so when the time runs out its game over as well.

![Timer](file:///Users/abdullaalqattan/Desktop/Screenshot%202021-02-24%20at%2010.12.23.png)

# App06: Zuul Game Console Application
*[Start by creating a GitHub repository by Using This BlueJ Template](https://github.com/BNU-CO452/App06-Zuul)*    
*[Start by creating a GitHub repository by Using This IntelliJ Ultimate IDEA Template](https://github.com/BNU-CO452/IJ-App06-Zuul2)*
## Description (10 Marks)

The game is based on a player which you are able to move using the arrow keys on your device using a variety amount of code and you gather points by collecting the foods and whenever you hit a bomb its game over you only have 60s.


* [Colossal Cave Adventure Play Through](https://www.youtube.com/watch?v=O3etkSoHrR8&ab_channel=GladeSwope)   
* [Colossal Cave Adventure Short Play](https://www.youtube.com/watch?v=sfGrPM5Bxeo&ab_channel=FridayNightArcade)   
* [Colossal Cave Adventure Clone GitHub Repo](https://www.youtube.com/watch?v=UFu1WGJP6rQ&ab_channel=RedHatDeveloper)  
* [GitHub Repository](https://github.com/tvall43/open-adventure)   
* [Play the Game](https://www.amc.com/shows/halt-and-catch-fire/exclusives/colossal-cave-adventure)
## User Requirements
You have been tasked with creating a new small version of Zuul to use as proof of concept.  
For this purpose you game should contain a minimum of 8 rooms for individual programmers,  12 rooms for a team of two and 16 rooms for a team of 3.  
The game prototype must include the following new features:-
1. Add a Player object with energy and a score.
2. A set of Items that the player can pick up and use (minimum of 3 individually, 5 teams of 2, 7 teams of 3)
3. A Map object that contains a set of interconnected rooms
4. An increased set of recognised command words (minimum of 4 individually, 6 teams of 2, 8 teams of 3)
5. A clear single objective.
## Example Zuul Rooms
![Zuul Starting Rooms](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Zuul-00.jpg)
## Example of Game Requirements
Out game will consist of 12 rooms based on the classic Calossal Cave Adventure and the objective is to find the hidden treasure which is in a room that is difficult to find.  Some of the rooms have items that must be used in order to progress.
### Item List
1. Tennis racquet
2. Ball can't be picked up without having a tennis racquet.

## Software Design
### UML Use Case Diagram (20 Marks for 10 use cases)
*The student should add a use case diagram summarising the functionality of the game* 
![Use Case Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App06%20Use%20Cases.jpg)  
### UML Class Diagram (20 marks for 10 classes)
*The student should replace this class diagram with a class diagram of their completed game* 
The design must be an extension of this basic design.   
![Basic Design](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App06-classes.jpg)
*The student should include a more detailed Class Diagram *
## Black Box Testing (40 marks for 20 Black Box Tests)
*Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | Up  | "arrow key pointing upwards" | Moves up |  | |    
| 02 | Down | "arrow key pointing downwards" | Moves down |  | |    
| 03 | Right  | "arrow key pointing right side" | Moves towards the right |  | |
| 04 | Left  | "arrow key pointing left side" | Moves towards the left |  | | 
| 05 | Gather foods  | "moves in front of the item" | Points increase |  | | 
| 04 | Gathers bombs  | "moves in front of the item" | Game over |  | |    
## Game Walkthroughs (Testing 40% of total)
*To test the game each member of the team must produce one example walkthrough of playing the game such as the one shown below.
These walkthroughs should include*
1. Moving the player using the arrow keys.
2. Gathering as many points as you can in 60s.
3. To gain more points you need to collect different types of food.
4. Losing the game by hitting the bomb.
5. When the timer runs out its game over
   
![Example Game](https://github.com/AbdullaAlQattan/App06zuul/blob/main/Images/Screenshot%202021-02-25%20at%2015.09.08.png)
![Example Game](https://github.com/AbdullaAlQattan/App06zuul/blob/main/Images/Screenshot%202021-02-25%20at%2015.09.36.png)
![Example Game](https://github.com/AbdullaAlQattan/App06zuul/blob/main/Images/Screenshot%202021-02-25%20at%2015.10.12.png)
![Example Game](https://github.com/AbdullaAlQattan/App06zuul/blob/main/Images/Screenshot%202021-02-25%20at%2015.10.15.png)
![Example Game](https://github.com/AbdullaAlQattan/App06zuul/blob/main/Images/Screenshot%202021-02-25%20at%2015.10.28.png)
![Example Game](https://github.com/AbdullaAlQattan/App06zuul/blob/main/Images/Screenshot%202021-02-25%20at%2015.10.31.png)
![Example Game](https://github.com/AbdullaAlQattan/App06zuul/blob/main/Images/Screenshot%202021-02-25%20at%2015.10.36.png)
![Example Game](https://github.com/AbdullaAlQattan/App06zuul/blob/main/Images/Screenshot%202021-02-25%20at%2015.10.44.png)
## Programming Issues (20 marks for 10 issues)
*Each member of the team must have posted at least 3 issues and a total of 10 issues*

1. I missed closing brackets so which made it harder for the application to understand the code and frustrated me.
2. The code wasn't well organized in the beginning.
3. Time was wasted a lot on finding a software.

## Application Evaluation (10 Marks for 5 improvements)
*An evaluation with list of at least 5 ways the game can be improved or extended.*

1. They're could be higher levels so the game gets harder and harder and lasts longer.
2. A selection of characters.
3. Could add a pause button
4. More types of food
5. Food which gives time extentions




