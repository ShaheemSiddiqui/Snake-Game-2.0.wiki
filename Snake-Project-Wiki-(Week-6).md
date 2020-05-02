# List of Added Features in Task 6
## 1. Calculate total score  in Score Board every time different players play the game

Scoreboard feature enables a player to view their total score whenever the play the game. This feature adds up all the score of the player with a certain name to their old total score every time they play the game. This allows for the scoreboard to display the total score for each player that has played the game.

To make this feature possible, use of arrays, lists, file IO and Regular Expressions was needed. Two methods were created, the write file method uses the PlayerName and the userPoints to filter the text file and find the player name once the player name is found their score is added to the old score. The updated player or the new player is then added to a list from which it is passed back to the text file. The DisplayScoreBoard method reads all the content of the file and displays it on the screen when called. Regular Expressions are used to extract the name and the score of the player separately. The code for these two methods can be seen below:

![calc_method_scorboard_wk6](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Snake-Game-Changes-Screenshots/scoreboard2_calc_wk6.JPG)

![method_display_scoreboard_wk6](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Snake-Game-Changes-Screenshots/scoreboard3_display_wk6.JPG)

**The Scoreboard in Game**

![scoreboard_output_total_wk6](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Game-Screens/menu_scoreboard.JPG)

Issues could be faced as there are no validations for the username and the player can enter a name with numbers that will increase their score the next time they play. The player could also use a very lengthy name that would effect the User Interface as the name would ruin the layout. These issues need to be fixed in the future.

## 2. Main Menu Option

The list of options are created in the main program to show what options are available in the list. Then the method 'MainMenu' is called to display the output as shown in the screenshot in this section.

![list_listed_mainmenu_wk6](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Snake-Game-Changes-Screenshots/listOpts_callMain.jpeg)

The codes in the 'MainMenu' method displays the list of options on the output and is able to select by pressing arrows up and down to choose the options the players want. They can enter the game straight away to play the game by pressing enter on 'Start', review their scores in total in the 'ScoreBoard' from main menu options or enter 'Exit' to leave the game. The following codes counts the index in the list in the main program, displays them on the screen and allows the player to choose their options, which is read by the method .Readkey(). It awaits the the player or user to press the key (Up, down arrows and Enter key) to perform the next action as written in the if else statement. 

![method_menu_wk6](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Snake-Game-Changes-Screenshots/menu3_method_wk6.jpeg)

**Output as shown in screenshot:**

![menu_option_wk6](https://github.com/ShaheemSiddiqui/Snake-Game-2.0/blob/master/Game-Screens/menu2.jpeg)