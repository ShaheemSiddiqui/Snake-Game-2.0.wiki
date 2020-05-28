# Final Sprint For Week 9


**1. Limit to only Top 5 Score Players**

The scoreboard displayed in the Snake Game will save and record unlimited amount of players, but will only display the top five players who has the 1st highest score points to the 5th highest score points in the game. To make this possible a nested for loop was used that would sort the player name and score in the descending order that are extracted from the text file and saved in the “NewLine” array. This code is added at the end of the “WriteFile()” method. Once the “NewLine” array is sorted it is saved back into the text file as can be seen in the screenshot in the following images. Then the for loop in the “DisplayScoreBoard()” method is restricted to display only the first 5 players found in the text file as can be seen in the following images:
 
**Code:**

![Sorting-Scoreboard](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Snake-Game-Changes-Screenshots/Sorting-Scoreboard.jpg)

![Wk9_CodeTop_5_Players](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Snake-Game-Changes-Screenshots/Wk9_ScoreTop5.jpeg)

**Output:**

![Display-Scoreboard-after-sorting](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Game-Screens/Display-Scoreboard-after-sorting.jpg)

**2. Change Snake Body Appearance**

The snake body appearance had been changed for a better and presentable than just a simple special character like '>' or '*'.

**Code:**

![Wk9_BodySnake](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Snake-Game-Changes-Screenshots/Wk9_drawBody.jpeg)

![Wk9_SnakeHeads](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Snake-Game-Changes-Screenshots/Wk9_Heads.jpeg)

**Output Snake head:**

![Wk9_SnakeHor](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Game-Screens/Wk9_horSnake.jpeg)
![Wk9_SnakeVer](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Game-Screens/Wk9_vertSnake.jpeg)

**3. Video Presentation for Stakeholders**

After the team finalized on the project or the final product, the team then decided to use a random site (Random Wheel Picker) to pick a member to do the video presentation for the stakeholders.

https://www.youtube.com/watch?v=j64TjjClJQQ&feature=youtu.be

![Wk9_Video](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Game-Screens/Wk9_Video.jpeg)

**4. Changed codes**

The bug or error is shown that the food will mix with the other food points or the snake will immediately hit the new obstacles whenever the food is eaten by the snake. Therefore, the code is improved so that the player will have the chance to not bump into the obstacle out of the blue.

**Code:**

![Wk9_FoodandObs](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Snake-Game-Changes-Screenshots/Wk9_foodnObs.jpeg)