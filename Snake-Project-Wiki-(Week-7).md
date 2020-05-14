# Week 7 Improved Coding and Extended or Extra Features
## 1. Main Menu (Start, during and end of the game), each options result and other features contain within the method(s)

In the following codes shown in the figure below, the following method was MainMenu method with different statements for each different option made. But before adding on to the features and appearance of the options. Certain statements are needed to put on top as it is for the back menu when the game ends. The following code shows that if the points the player and the points expected are ‘0’, both the variables will be turned to null and this is for both the start main menu and pause main menu, as they both of these menus are not needed for statements such as knowing the score of the player when the player has not played or finish the game yet. But if both the player points and points expected were ‘0’ and (‘&&’) the the other variable is true, the statement of the result of the player will show the player gets ‘0 points’ with a ‘GAME OVER!’ on top. Without this block of code, the player will not know whether they won or lost the game other than the points they got.

![wk7_mainmenu1](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Snake-Game-Changes-Screenshots/wk7_mainmenu1.jpeg)

![wk7_overmenu](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Snake-Game-Changes-Screenshots/wk7_main5.jpeg)

For every option when selected, the background of that string or option will turn to dark blue and the text to red. This block of code loops the entire block from the color of the option to the keys pressed by the player.

![wk7_mainmenu2](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Snake-Game-Changes-Screenshots/wk7_mainmenu2.jpeg)

**Output (Start Game, Pause Game, End Game):**

![wk7_startMenu](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Game-Screens/wk7_startmenu.jpeg)

![wk7_GameOver](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Game-Screens/wk7_overmenu.jpeg)

**The points in the following are just for testing**

![wk7_Win](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Game-Screens/wk7_overmenuWin.jpeg)

In this block of code shown in the following, it reads the key every time the player presses the keys (Up, Down, Left, Right, Enter) to choose options and to get the expected output they wish to see.

![wk7_mainmenu3](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Snake-Game-Changes-Screenshots/wk7_mainmenu3.jpeg)

The following code shows that each option leads to a different program depending what the player wish to choose. First option will either lead to start game, continue the game or back to menu, second option will be the scoreboard where score are displayed to the players, third option to mute music and the last option to exit the game.

![wk7_mainmenu4](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Snake-Game-Changes-Screenshots/wk7_mainmenu4.jpeg)

**Output Scoreboard:**

![wk7_scoreboard_option](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Game-Screens/wk7_scoreboard.jpeg)

This list of each string are for each menu to print the list of different options depending on when the MainMenu method is called somewhere in the Main program. **Output can be shown in the output menu**

![wk7_titleAndVars](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Snake-Game-Changes-Screenshots/wk7_main1.jpeg)

![wk7_listsEachMenu](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Snake-Game-Changes-Screenshots/wk7_main3.jpeg)

The method within the InputCheck method will pause and return the game whenever the player presses the ‘Enter’ key.

![wk7_pausemenu](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Snake-Game-Changes-Screenshots/wk7_pausemenucode.jpeg)

![wk7_pausemenuMain](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Snake-Game-Changes-Screenshots/wk7_main4.jpeg)

**Output:**

![wk7_pauseMenu](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Game-Screens/wk7_pausemenu.jpeg)

## Music code
This part of the code enables the player to mute or play whenever the player wants before, during or after the game.
**Output can be shown in the Output Menu**

![wk7_music](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Snake-Game-Changes-Screenshots/wk7_music.jpeg)

## 2. Name Validation

The following block of codes shown in this figure will check the input the player enter, the name or username should be in between 3 to 12 characters of alphabets or else, the players are unable to play the game or input the name.

![wk7_validationName](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Snake-Game-Changes-Screenshots/wk7_validation.jpeg)

**These are the following Game Screenshots as shown in the following:**

![wk7_longname](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Game-Screens/wk7_12name1.jpeg)


![wk7_longnameError](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Game-Screens/wk7_12name2.jpeg)


![wk7_alphName](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Game-Screens/wk7_alphname1.jpeg)


![wk7_alphNameError](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Game-Screens/wk7_alphname2.jpeg)


![wk7_oneletter](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Game-Screens/wk7_onelettername1.jpeg)


![wk7_oneletterError](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Game-Screens/wk7_onelettername2.jpeg)

## 3. Application Icon

![wk7_icon1](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Game-Screens/wk7_icon1.jpeg)

![wk7_iconDirectory](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Game-Screens/wk7_icon2.jpeg)

## 4. Other Improved codes

The list for both obstacles and food was changed to for loop, to loop the same statement over and over until the condition is met. This is done due to one of the team's coding standards.

![wk7_obstacles_food_list](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Snake-Game-Changes-Screenshots/wk7_main2.jpeg)

The message output was changed from hardcoded '150' to '{0}' as WinScore as the team leader, Shaheem Siddiqui feels that the message is too clustered when Player wins.

![wk7_winscore](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Snake-Game-Changes-Screenshots/wk7_main6.jpeg)